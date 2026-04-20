# AgentScope `_openai_model.py` 源码展开说明

本文只说明文件：

`/agentscope/model/_openai_model.py`

写法继续采用“贴一小段代码，再解释这一小段”的方式。目标不是口播，而是把
这个文件本身讲清楚。

说明：

- 文中的代码块是“带中文注释的讲解版代码”。
- 中文注释是为了说明源码含义，不是原始仓库里的原注释。
- 本文聚焦 `_openai_model.py`，只补充它理解所需的最少上下文。

## 1. 这个文件在 `model` 层里的位置

`_openai_model.py` 是 AgentScope 的 OpenAI 风格聊天模型实现文件。它的职责
不是定义“消息结构”，而是负责：

- 初始化 OpenAI / Azure OpenAI 客户端
- 接收标准化后的 `messages`
- 透传工具 schema 和 tool choice
- 调用 OpenAI Chat Completions API
- 把返回结果转成 AgentScope 自己的 `ChatResponse`
- 兼容流式输出、结构化输出、音频输出、推理输出、工具调用输出

可以先把这个文件理解成一层“适配器”：

> 上游给它 AgentScope 约定的数据，
> 它去调用 OpenAI 风格接口，
> 再把结果转换回 AgentScope 约定的数据结构。

它和上下游的关系可以简化成这样：

```mermaid
flowchart LR
    A["Formatter 产出的 messages / tools"] --> B["_openai_model.py"]
    B --> C["OpenAI / Azure OpenAI API"]
    C --> B
    B --> D["ChatResponse / ChatUsage / message blocks"]
```

---

## 2. 文件整体结构

这个文件虽然有 600 多行，但结构其实很清楚，只有 6 个核心单元：

| 单元 | 作用 |
| --- | --- |
| 导入区 | 引入 OpenAI 模型实现所需的类型、工具函数、消息 block |
| `_format_audio_data_for_qwen_omni` | 兼容 Qwen Omni 的音频入参格式 |
| `OpenAIChatModel.__init__` | 初始化客户端和模型实例配置 |
| `OpenAIChatModel.__call__` | 构建请求并发起调用 |
| `_parse_openai_stream_response` | 解析流式输出 |
| `_parse_openai_completion_response` | 解析非流式输出 |
| `_format_tools_json_schemas` / `_format_tool_choice` | 格式化工具相关请求参数 |

核心执行路径是：

1. 实例化 `OpenAIChatModel`
2. 调用 `await model(messages=..., tools=..., ...)`
3. 根据 `stream` 决定走流式还是非流式
4. 把 OpenAI 返回结果转成 `ChatResponse`

---

## 3. 文件头和导入区

### 3.1 文件头

```python
# -*- coding: utf-8 -*-              # 声明源码文件编码
# pylint: disable=too-many-branches  # 这个文件分支较多，关闭对应 lint 告警
"""OpenAI Chat model class."""       # 文件说明：OpenAI 聊天模型实现
```

这一段没有业务逻辑，但有一个值得注意的信号：

- `too-many-branches` 被禁用了

这通常说明这个文件里的主流程分支较多。结合后面的源码也能看出来，这个文件
确实同时处理了：

- OpenAI / Azure
- 流式 / 非流式
- 普通输出 / structured output
- 文本 / 音频 / reasoning / tool call

所以它的复杂度主要来自“兼容场景多”，不是算法复杂。

### 3.2 基础依赖导入

```python
import copy                      # 用于深拷贝流式输出的最终内容
import warnings                  # 用于 deprecated 参数告警
from datetime import datetime    # 记录请求开始时间，用来计算耗时
from typing import (
    Any,                         # 通用类型
    TYPE_CHECKING,               # 只在类型检查时导入真实类型
    List,                        # 列表类型
    AsyncGenerator,              # 流式输出返回异步生成器
    Literal,                     # 约束固定字符串
    Type,                        # 类类型，如 Pydantic 模型类
)
from collections import OrderedDict
# OrderedDict 用来按增量顺序存放 tool call
```

这一段基本是在为后面的核心能力做准备：

- `datetime`：计算模型调用耗时
- `AsyncGenerator`：表达流式返回
- `OrderedDict`：在 streaming 模式下按顺序累计 tool call 增量
- `copy`：在流式最后阶段做深拷贝，避免引用对象被后续修改

### 3.3 Pydantic 与内部模型层依赖

```python
from pydantic import BaseModel
# structured output 会直接接收一个 Pydantic 模型类

from . import ChatResponse
from ._model_base import ChatModelBase
from ._model_usage import ChatUsage
```

这三个内部类型非常关键：

- `ChatModelBase`
  说明这个类是 AgentScope 所有聊天模型的子类之一
- `ChatResponse`
  说明这个文件最终返回的不是 OpenAI 原生对象，而是框架自己的响应对象
- `ChatUsage`
  说明 token usage 和耗时也会被统一封装

也就是说，这个文件不是直接把 OpenAI SDK 暴露给上游，而是先转换成
AgentScope 自己的统一抽象。

### 3.4 工具函数、消息块和 tracing

```python
from .._logging import logger
from .._utils._common import (
    _json_loads_with_repair,      # 容错 JSON 解析
    _parse_streaming_json_dict,   # 流式工具参数 JSON 增量修复
)
from ..message import (
    ToolUseBlock,                 # 工具调用 block
    TextBlock,                    # 文本 block
    ThinkingBlock,                # reasoning / thinking block
    AudioBlock,                   # 音频 block
    Base64Source,                 # 音频 source 使用 base64
)
from ..tracing import trace_llm
from ..types import JSONSerializableObject
```

这一段揭示了 `_openai_model.py` 的输出形态：

- 文本输出会变成 `TextBlock`
- 推理输出会变成 `ThinkingBlock`
- 工具调用会变成 `ToolUseBlock`
- 音频输出会变成 `AudioBlock`

也就是说，这个文件和 `message` 目录是直接打通的。

模型层并不会返回随便一个字符串，而是把内容标准化成消息 block。

### 3.5 `TYPE_CHECKING` 分支

```python
if TYPE_CHECKING:
    from openai.types.chat import ChatCompletion
    from openai import AsyncStream
else:
    ChatCompletion = "openai.types.chat.ChatCompletion"
    AsyncStream = "openai.types.chat.AsyncStream"
```

这段代码是典型的“类型检查时用真实类型，运行时避免额外依赖压力”写法。

它的作用是：

- 静态类型检查时，IDE 和类型检查器能识别 `ChatCompletion`
  与 `AsyncStream`
- 运行时不需要在模块导入阶段就强依赖这些具体类型对象

这是一种比较稳妥的写法，尤其适合 SDK 类型比较重或者只用于注解的场景。

---

## 4. `_format_audio_data_for_qwen_omni`

这个函数是一个很小但很典型的兼容性适配器。

### 4.1 函数定义

```python
def _format_audio_data_for_qwen_omni(messages: list[dict]) -> None:
    """Qwen-omni uses OpenAI-compatible API but requires different audio
    data format than OpenAI with "data:;base64," prefix.
    ...
    """
```

函数名已经说明了它的用途：

- 输入：OpenAI 格式的 `messages`
- 输出：不返回新对象，而是原地修改 `messages`
- 目的：把音频数据调整成 Qwen Omni 兼容的格式

注意这里不是所有模型都走这条逻辑，而只是某些“OpenAI 兼容 API 但格式又不
完全相同”的模型。

### 4.2 函数内部逻辑

```python
for msg in messages:                               # 遍历每条消息
    if isinstance(msg.get("content"), list):       # 只处理 block 列表形式的 content
        for block in msg["content"]:               # 遍历消息内每个 block
            if (
                isinstance(block, dict)            # block 必须是 dict
                and "input_audio" in block         # 只处理音频输入块
                and isinstance(block["input_audio"].get("data"), str)
            ):
                if not block["input_audio"]["data"].startswith("http"):
                    block["input_audio"]["data"] = (
                        "data:;base64," + block["input_audio"]["data"]
                    )
```

这段逻辑的核心点是：

- 找到 `input_audio.data`
- 如果它不是 URL，而是原始 base64 字符串
- 那就给它补上 `data:;base64,` 前缀

这说明 Qwen Omni 对音频字段的要求是：

- 不是只要纯 base64 就行
- 而是要变成带 data URI 风格前缀的字符串

也就是说，这个函数本质上就是一个“供应商兼容补丁”。

### 4.3 这个函数为什么单独存在

因为这不是 OpenAI 标准路径的一部分，而是特定兼容逻辑。

单独抽成函数的好处是：

- 不污染主调用逻辑
- 兼容逻辑集中
- 以后要扩展别的兼容格式也容易

---

## 5. `OpenAIChatModel` 类整体定位

### 5.1 类定义

```python
class OpenAIChatModel(ChatModelBase):
    """The OpenAI chat model class."""
```

这里可以直接看出：

- `OpenAIChatModel` 继承自 `ChatModelBase`

所以它必须实现聊天模型统一接口，最核心的就是 `__call__`。

这个类可以理解为 AgentScope 里的“OpenAI 系聊天模型驱动器”。

它负责把：

- 配置参数
- 请求参数
- 响应解析逻辑

都统一封装起来。

---

## 6. `__init__`：实例初始化

`__init__` 的职责不是发请求，而是准备好一个“可调用的模型实例”。

### 6.1 构造函数签名

```python
def __init__(
    self,
    model_name: str,                                        # 模型名
    api_key: str | None = None,                             # API key
    stream: bool = True,                                    # 是否流式输出
    reasoning_effort: Literal["low", "medium", "high"] | None = None,
    organization: str = None,                               # OpenAI org
    stream_tool_parsing: bool = True,                       # 流式 tool 参数是否增量解析
    client_type: Literal["openai", "azure"] = "openai",     # 客户端类型
    client_kwargs: dict[str, JSONSerializableObject] | None = None,
    generate_kwargs: dict[str, JSONSerializableObject] | None = None,
    **kwargs: Any,                                          # 额外参数
) -> None:
```

这个签名里最重要的参数有 5 个：

- `model_name`
  决定实际调用哪个模型
- `stream`
  决定响应是一次性返回还是流式返回
- `reasoning_effort`
  给 reasoning 模型用
- `client_type`
  决定实例化 OpenAI 还是 Azure OpenAI 客户端
- `generate_kwargs`
  给每次生成请求的默认参数

另外一个很关键的参数是：

- `stream_tool_parsing`

它控制流式 tool call 参数是不是要边流边修复 JSON。

### 6.2 处理废弃参数 `client_args`

```python
# Handle deprecated client_args parameter from kwargs
client_args = kwargs.pop("client_args", None)
if client_args is not None and client_kwargs is not None:
    raise ValueError(
        "Cannot specify both 'client_args' and 'client_kwargs'. "
        "Please use only 'client_kwargs' (client_args is deprecated).",
    )

if client_args is not None:
    logger.warning(
        "The parameter 'client_args' is deprecated and will be "
        "removed in a future version. Please use 'client_kwargs' "
        "instead. Automatically converting 'client_args' to "
        "'client_kwargs'.",
    )
    client_kwargs = client_args
```

这一段是兼容旧版本接口。

逻辑分两步：

1. 如果同时传 `client_args` 和 `client_kwargs`，直接报错
2. 如果只传了旧参数 `client_args`，给 warning 并自动转成
   `client_kwargs`

这是一种比较标准的 API 演进策略：

- 不立即删除旧参数
- 但开始发出废弃警告
- 同时提供自动迁移路径

### 6.3 处理未知参数

```python
if kwargs:
    logger.warning(
        "Unknown keyword arguments: %s. These will be ignored.",
        list(kwargs.keys()),
    )
```

这一段说明：

- 构造函数对多余参数比较宽容
- 不会因为有未知参数就报错
- 但会打 warning，告诉调用者这些参数被忽略了

这有利于框架升级时保持一定兼容性，但也有一个代价：

- 用户可能以为某个参数生效了
- 实际只是被默默忽略

不过这里至少通过日志把这个问题暴露出来了。

### 6.4 调用父类初始化

```python
super().__init__(model_name, stream)
```

父类 `ChatModelBase` 很轻量，主要只保存两件事：

- `self.model_name`
- `self.stream`

所以这一步是在把通用模型属性先初始化好。

### 6.5 延迟导入 `openai`

```python
import openai
```

这里把 `openai` 放在构造函数内部导入，而不是文件头导入。

这种写法通常有两个目的：

1. 避免模块导入时立刻硬依赖 SDK
2. 只有真正实例化模型时才需要 SDK

这对框架型项目是比较常见的处理。

### 6.6 校验客户端类型

```python
if client_type not in ("openai", "azure"):
    raise ValueError(
        "Invalid client_type. Supported values: 'openai', 'azure'.",
    )
```

这里明确把支持范围限定成两种客户端：

- `openai`
- `azure`

也就是说，这个类虽然叫 `OpenAIChatModel`，但实际上同时承担了 Azure
OpenAI 的适配工作。

### 6.7 初始化实际客户端

```python
if client_type == "azure":
    self.client = openai.AsyncAzureOpenAI(
        api_key=api_key,
        organization=organization,
        **(client_kwargs or {}),
    )
else:
    self.client = openai.AsyncClient(
        api_key=api_key,
        organization=organization,
        **(client_kwargs or {}),
    )
```

这里的核心点是：

- 不管是 OpenAI 还是 Azure
- 都统一创建“异步客户端”

所以这个模型类天然就是 async 风格的。

这也解释了为什么后面的 `__call__` 是：

```python
async def __call__(...)
```

### 6.8 保存实例级配置

```python
self.reasoning_effort = reasoning_effort
self.stream_tool_parsing = stream_tool_parsing
self.generate_kwargs = generate_kwargs or {}
```

这里把几个关键配置保存为实例属性：

- `reasoning_effort`
  请求时如果没显式覆盖，就作为默认值使用
- `stream_tool_parsing`
  控制 streaming tool call 的解析策略
- `generate_kwargs`
  作为请求默认参数模板

这意味着：

- 构造函数是在建立“默认行为”
- `__call__` 是在这个默认行为基础上再合并每次请求的动态参数

---

## 7. `__call__`：请求主流程

`__call__` 是这个文件最关键的入口方法。

### 7.1 方法签名

```python
@trace_llm
async def __call__(
    self,
    messages: list[dict],                                     # 输入消息
    tools: list[dict] | None = None,                          # 工具 schema
    tool_choice: Literal["auto", "none", "required"] | str | None = None,
    structured_model: Type[BaseModel] | None = None,          # 结构化输出模型
    **kwargs: Any,                                            # 本次调用附加参数
) -> ChatResponse | AsyncGenerator[ChatResponse, None]:
```

这里有几个核心信号：

- 这是 async 方法
- 可能返回 `ChatResponse`
- 也可能返回 `AsyncGenerator[ChatResponse, None]`

也就是说，调用者必须知道：

- `stream=False` 时拿到的是普通响应对象
- `stream=True` 时拿到的是异步生成器

`@trace_llm` 说明这次调用还会被 tracing 系统记录。

### 7.2 输入校验：`messages`

```python
if not isinstance(messages, list):
    raise ValueError(
        "OpenAI `messages` field expected type `list`, "
        f"got `{type(messages)}` instead.",
    )
if not all("role" in msg and "content" in msg for msg in messages):
    raise ValueError(
        "Each message in the 'messages' list must contain a 'role' "
        "and 'content' key for OpenAI API.",
    )
```

这里先保证请求最基本的合法性：

1. `messages` 必须是 `list`
2. 每条 message 至少要有 `role` 和 `content`

这一步很重要，因为后面就直接把这些对象透传给 OpenAI API 了。

如果这里不提前拦截，错误会在更深层、更难读的地方爆出来。

### 7.3 Qwen Omni 的音频格式补丁

```python
# Qwen-omni requires different base64 audio format from openai
if "omni" in self.model_name.lower():
    _format_audio_data_for_qwen_omni(messages)
```

这里的判断方式比较直接：

- 只要模型名里包含 `"omni"`
- 就对 `messages` 做一次音频格式修正

也就是说，这个兼容分支不是通过供应商类型判断，而是通过模型名关键词判断。

这是一种务实写法，但也意味着：

- 如果以后模型命名规则变了，这里可能需要跟着调整

### 7.4 合并请求参数

```python
kwargs = {
    "model": self.model_name,      # 当前实例的模型名
    "messages": messages,          # 本次请求消息
    "stream": self.stream,         # 是否流式
    **self.generate_kwargs,        # 构造函数级默认生成参数
    **kwargs,                      # 本次调用显式传入参数优先级最高
}
if self.reasoning_effort and "reasoning_effort" not in kwargs:
    kwargs["reasoning_effort"] = self.reasoning_effort
```

这段是整个请求参数构建的核心。

优先级关系是：

1. 先放基础参数
2. 再合并 `self.generate_kwargs`
3. 最后合并本次调用的 `kwargs`

所以“单次调用传入的参数”优先级最高。

`reasoning_effort` 又单独补了一层逻辑：

- 只有实例上配置了
- 并且本次请求没显式传入
- 才自动带上

这说明它被当成“常用默认参数”，不是强制参数。

### 7.5 处理 tools

```python
if tools:
    kwargs["tools"] = self._format_tools_json_schemas(tools)
```

这里没有直接把 `tools` 原样塞进去，而是经过了一层：

```python
self._format_tools_json_schemas(tools)
```

虽然这个类里的实现只是 `return schemas`，但这个抽象点很有价值：

- 子类或未来版本可以在这里做 schema 转换
- 主流程不用关心具体格式化细节

### 7.6 处理 `tool_choice`

```python
if tool_choice:
    # Handle deprecated "any" option with warning
    if tool_choice == "any":
        warnings.warn(
            '"any" is deprecated and will be removed in a future '
            "version.",
            DeprecationWarning,
        )
        tool_choice = "required"

    self._validate_tool_choice(tool_choice, tools)
    kwargs["tool_choice"] = self._format_tool_choice(tool_choice)
```

这里一共做了 3 件事：

1. 兼容旧值 `"any"`
2. 校验 `tool_choice` 是否合法
3. 格式化成 OpenAI API 需要的形态

其中第 2 步的 `_validate_tool_choice()` 是父类提供的通用校验：

- 支持 `"auto"`, `"none"`, `"required"`
- 或者指定某个工具名

第 3 步 `_format_tool_choice()` 则负责把字符串模式转换成接口真正需要的
字符串或字典。

### 7.7 流式模式附加 `stream_options`

```python
if self.stream:
    kwargs["stream_options"] = {"include_usage": True}
```

这里说明了流式模式下作者还希望拿到 usage 信息。

因为默认的流式 chunk 并不一定每次都带完整 usage，所以这里显式要求 API
把 usage 也纳入 streaming 返回。

### 7.8 记录起始时间

```python
start_datetime = datetime.now()
```

这一步非常朴素，但很关键。后面所有 usage 里的 `time` 都是通过：

```python
(datetime.now() - start_datetime).total_seconds()
```

算出来的。

### 7.9 `structured_model` 分支

```python
if structured_model:
    if tools or tool_choice:
        logger.warning(
            "structured_model is provided. Both 'tools' and "
            "'tool_choice' parameters will be overridden and "
            "ignored. The model will only perform structured output "
            "generation without calling any other tools.",
        )
    kwargs.pop("stream", None)
    kwargs.pop("tools", None)
    kwargs.pop("tool_choice", None)
    kwargs["response_format"] = structured_model
```

这段逻辑非常重要，因为它定义了“结构化输出优先级更高”。

也就是说，一旦你传了 `structured_model`：

- 外部传的 `tools` 会被忽略
- 外部传的 `tool_choice` 会被忽略
- 请求会改成走 `response_format=structured_model`

这实际上是把当前调用模式切换成：

> 不再做普通工具调用，而是做结构化输出生成。

### 7.10 `structured_model` 下的流式 / 非流式调用

```python
if not self.stream:
    response = await self.client.chat.completions.parse(**kwargs)
else:
    response = self.client.chat.completions.stream(**kwargs)
    return self._parse_openai_stream_response(
        start_datetime,
        response,
        structured_model,
    )
```

这里可以看到，structured output 使用了两个不同接口：

- 非流式：`parse`
- 流式：`stream`

也就是说，structured output 不是走普通的 `create()`。

这个细节很重要，它说明这个文件已经接上了 OpenAI SDK 对 structured
outputs 的专门能力。

### 7.11 普通分支

```python
else:
    response = await self.client.chat.completions.create(**kwargs)
```

如果不是 structured output，就走最普通的 chat completions `create`。

这也是整个文件的“常规主路径”。

### 7.12 根据 `stream` 决定最终解析函数

```python
if self.stream:
    return self._parse_openai_stream_response(
        start_datetime,
        response,
        structured_model,
    )

# Non-streaming response
parsed_response = self._parse_openai_completion_response(
    start_datetime,
    response,
    structured_model,
)

return parsed_response
```

这段代码很好地把“发请求”和“解析响应”分离了：

- 请求已经发出，拿到 `response`
- 之后只根据响应模式选择解析器

这使得主流程层次很清楚：

1. 校验输入
2. 拼装请求
3. 发请求
4. 解析结果

---

## 8. `_parse_openai_stream_response`：流式解析

这是整个文件里最复杂的函数，因为 streaming 天然就需要“边接收、边累计、边产出”。

### 8.1 函数签名

```python
async def _parse_openai_stream_response(
    self,
    start_datetime: datetime,                     # 请求开始时间
    response: AsyncStream,                        # OpenAI AsyncStream
    structured_model: Type[BaseModel] | None = None,
) -> AsyncGenerator[ChatResponse, None]:
```

这个函数的本质是：

- 输入一个 OpenAI SDK 的异步流
- 输出一个 AgentScope 的异步流

所以它是“流式适配器”。

### 8.2 初始化状态变量

```python
usage, res = None, None
response_id: str | None = None   # 响应 ID
text = ""                        # 累积文本
thinking = ""                    # 累积 reasoning 文本
audio = ""                       # 累积音频 base64
tool_calls = OrderedDict()       # 按顺序累计 tool call
last_input_objs = {}             # 记录每个 tool call 上次修复后的 input
metadata: dict | None = None     # structured output 元数据
contents: List[
    TextBlock | ToolUseBlock | ThinkingBlock | AudioBlock
] = []
last_contents = None             # 保存最后一次完整内容，供尾处理使用
```

这里最值得注意的是：

- 这是“累积式解析”
- 不是“每个 chunk 独立解析”

因为 OpenAI 的 streaming chunk 经常是增量的，例如：

- 一段文本分多次到来
- 一个 tool call 参数 JSON 分多次到来
- 音频数据也可能是增量的

所以必须把中间状态都存起来。

### 8.3 进入流上下文

```python
async with response as stream:
    async for item in stream:
```

这里使用了 OpenAI SDK 的异步 stream 上下文。

然后对每个 item 逐条处理。

### 8.4 处理 structured stream 的 chunk 包装

```python
if structured_model:
    if item.type != "chunk":
        continue
    chunk = item.chunk
else:
    chunk = item
```

这段代码说明：

- structured output 的 streaming 事件结构和普通 chat completion streaming
  不完全一样
- 所以这里先统一取出真正的 `chunk`

这一步其实就是“事件归一化”。

### 8.5 首次记录 `response_id`

```python
if response_id is None:
    response_id = getattr(chunk, "id", None)
```

只在第一次拿到可用 `id` 时记录响应 ID。

之后生成的每个 `ChatResponse` 都尽量沿用这个统一 ID。

### 8.6 提取 usage

```python
if chunk.usage:
    usage = ChatUsage(
        input_tokens=chunk.usage.prompt_tokens,
        output_tokens=chunk.usage.completion_tokens,
        time=(datetime.now() - start_datetime).total_seconds(),
        metadata=chunk.usage,
    )
```

这里把 OpenAI SDK 的 usage 对象转换成 AgentScope 自己的 `ChatUsage`。

转换后的字段包括：

- 输入 token
- 输出 token
- 从调用开始到当前时刻的耗时
- 原始 usage 对象放进 `metadata`

也就是说，`ChatUsage` 是“框架统一 usage 抽象 + 原始厂商 usage 透传”。

### 8.7 某些 chunk 没有 `choices`

```python
if not chunk.choices:
    if usage and contents:
        _kwargs: dict[str, Any] = {
            "content": contents,
            "usage": usage,
            "metadata": metadata,
        }
        if response_id:
            _kwargs["id"] = response_id
        res = ChatResponse(**_kwargs)
        yield res
    continue
```

这里在处理一种特殊情况：

- 当前 chunk 没有新增内容选择
- 但可能有 usage 更新

如果这时已经有 `contents`，就把当前状态打包成一个 `ChatResponse` yield
出去。

这体现了作者的策略：

- 尽量不要丢掉 usage 更新
- 即使内容 chunk 不完整，也要保持流式输出可消费

### 8.8 取第一个 choice

```python
choice = chunk.choices[0]
```

这说明这个实现默认只消费第一个 choice。

也就是说，虽然底层 API 可能支持多个 choices，但这里按单 choice 模式处理。

### 8.9 解析 reasoning 增量

```python
delta_reasoning = getattr(
    choice.delta,
    "reasoning_content",
    None,
)
if not isinstance(delta_reasoning, str):
    delta_reasoning = getattr(choice.delta, "reasoning", None)
if not isinstance(delta_reasoning, str):
    delta_reasoning = ""

thinking += delta_reasoning
```

这里兼容了两种可能的字段名：

- `reasoning_content`
- `reasoning`

说明不同模型或不同 OpenAI 兼容接口返回的 reasoning 字段不完全统一。

作者这里的处理策略很务实：

- 先试主字段
- 再试兼容字段
- 都没有就当空字符串

然后把增量 reasoning 追加到 `thinking` 上。

### 8.10 解析文本增量

```python
text += getattr(choice.delta, "content", None) or ""
```

文本处理最简单，就是把每个 delta 的内容一直累计起来。

这意味着 yield 出去的 `TextBlock` 不是“本次新增文本”，而是“到当前为止的
完整累计文本”。

### 8.11 解析音频增量和 transcript

```python
if (
    hasattr(choice.delta, "audio")
    and "data" in choice.delta.audio
):
    audio += choice.delta.audio["data"]
if (
    hasattr(choice.delta, "audio")
    and "transcript" in choice.delta.audio
):
    text += choice.delta.audio["transcript"]
```

这里做了两件事：

1. 把音频 base64 数据累计到 `audio`
2. 把音频转写文本追加到 `text`

也就是说，音频响应会同时形成：

- 一个 `AudioBlock`
- 一个文本转写 `TextBlock`

这是一种对上层很友好的设计，因为：

- 既保留了原始音频
- 又保留了可直接显示/检索的文本

### 8.12 增量拼装 tool call

```python
for tool_call in (
    getattr(choice.delta, "tool_calls", None) or []
):
    if tool_call.index in tool_calls:
        if tool_call.function.arguments is not None:
            tool_calls[tool_call.index][
                "input"
            ] += tool_call.function.arguments

    else:
        tool_calls[tool_call.index] = {
            "type": "tool_use",
            "id": tool_call.id,
            "name": tool_call.function.name,
            "input": tool_call.function.arguments or "",
        }
```

这段是流式 tool call 解析的关键。

因为工具参数通常是一个 JSON 字符串，在 streaming 模式下很可能被拆成：

```text
{"city"
: "Shang
hai"}
```

所以这里不是一次性解析，而是：

- 先按 `tool_call.index` 找到同一个工具调用
- 把每一段 `arguments` 字符串继续拼接到一起

也就是说，`tool_calls` 里保存的是“正在增长的工具参数原始字符串”。

### 8.13 每轮重新构造 `contents`

```python
contents = []
```

这一句非常重要。

它说明每处理一个 chunk，作者都会重新构造一次“当前完整内容快照”，而不是
只构造本次新增部分。

所以后面 yield 的 `ChatResponse.content` 其实是当前时刻的完整视图。

### 8.14 追加 `ThinkingBlock`

```python
if thinking:
    contents.append(
        ThinkingBlock(
            type="thinking",
            thinking=thinking,
        ),
    )
```

只要当前累计 reasoning 不为空，就输出一个 `ThinkingBlock`。

注意这里输出的是累计结果，不是增量结果。

### 8.15 追加 `AudioBlock`

```python
if audio:
    media_type = self.generate_kwargs.get("audio", {}).get(
        "format",
        "wav",
    )
    contents.append(
        AudioBlock(
            type="audio",
            source=Base64Source(
                data=audio,
                media_type=f"audio/{media_type}",
                type="base64",
            ),
        ),
    )
```

这里把累计的音频字符串封装成 `AudioBlock`。

几个点值得注意：

- 音频格式从 `generate_kwargs["audio"]["format"]` 取
- 默认回落到 `wav`
- `AudioBlock` 使用 `Base64Source`

这一步把底层 OpenAI 音频字段转成了 AgentScope 的消息协议。

### 8.16 追加 `TextBlock` 与 structured metadata

```python
if text:
    contents.append(
        TextBlock(
            type="text",
            text=text,
        ),
    )

    if structured_model:
        metadata = _json_loads_with_repair(text)
```

这里又做了两层工作：

1. 文本累计结果转成 `TextBlock`
2. 如果当前是 structured output，则尝试把文本修复并解析成 JSON，
   存进 `metadata`

这说明在 structured streaming 模式下：

- 文本本身仍然会被保留
- 但更关键的是把它进一步修复成结构化对象

### 8.17 流式 tool 参数两种解析策略

```python
for tool_call in tool_calls.values():
    input_str = tool_call["input"]
    tool_id = tool_call["id"]

    # If parsing the tool input in streaming mode
    if self.stream_tool_parsing:
        repaired_input = _parse_streaming_json_dict(
            input_str,
            last_input_objs.get(tool_id),
        )
        last_input_objs[tool_id] = repaired_input

    else:
        # Otherwise, keep input as empty dict until the final
        # chunk
        repaired_input = {}
```

这里是整个 streaming tool call 处理里最有意思的一段。

它提供了两种策略：

1. `stream_tool_parsing=True`
   一边收到参数，一边尝试修复成 JSON dict
2. `stream_tool_parsing=False`
   中间阶段一律先给空 dict，等最后再统一解析

第一种模式的优势是：

- 工具参数能更早可用

第二种模式的优势是：

- 中间状态不会出现“半修复”的不稳定对象

### 8.18 生成 `ToolUseBlock`

```python
contents.append(
    ToolUseBlock(
        type=tool_call["type"],
        id=tool_id,
        name=tool_call["name"],
        input=repaired_input,
        raw_input=input_str,
    ),
)
```

这里把 streaming 中累计出来的 tool call 转成标准 `ToolUseBlock`。

其中：

- `input` 是修复后的字典对象
- `raw_input` 是累计的原始 JSON 字符串

这个双保存设计很实用，因为它同时满足：

- 上层业务直接消费 `input`
- 调试/回放/尾修复依赖 `raw_input`

### 8.19 产出当前 `ChatResponse`

```python
if contents:
    _kwargs = {
        "content": contents,
        "usage": usage,
        "metadata": metadata,
    }
    if response_id:
        _kwargs["id"] = response_id
    res = ChatResponse(**_kwargs)
    yield res
    last_contents = copy.deepcopy(contents)
```

这一段是“真正对外输出”的地方。

它把当前累计状态封装为一个 `ChatResponse`，然后 `yield` 出去。

`last_contents = copy.deepcopy(contents)` 非常关键，因为后面可能还需要：

- 在流结束后回过头修改最后一版 tool input

如果不深拷贝，就容易污染已经产出的对象引用。

### 8.20 尾处理：`stream_tool_parsing=False`

```python
# If stream_tool_parsing is False, yield last contents
if not self.stream_tool_parsing and tool_calls and last_contents:
    metadata = None
    # Update tool use blocks in last_contents inplace
    for block in last_contents:
        if block.get("type") == "tool_use":
            block["input"] = input_obj = _json_loads_with_repair(
                str(block.get("raw_input") or "{}"),
            )

            if structured_model:
                metadata = input_obj

    _kwargs = {
        "content": last_contents,
        "usage": usage,
        "metadata": metadata,
    }
    if response_id:
        _kwargs["id"] = response_id
    yield ChatResponse(**_kwargs)
```

这段逻辑只在下面条件成立时执行：

- 不做实时 tool input 解析
- 确实出现了 tool call
- 有最后一版内容快照

它的作用是：

- 在流结束后，用完整 `raw_input` 最终修复出正确的 `input`
- 再补发一次最终版 `ChatResponse`

这就是第二种策略的完整闭环：

- 中间先不给完整参数
- 结束时再一次性给最终正确结果

---

## 9. `_parse_openai_completion_response`：非流式解析

这个函数比 streaming 版本简单很多，因为它面对的是完整响应，不需要做增量累计。

### 9.1 函数签名

```python
def _parse_openai_completion_response(
    self,
    start_datetime: datetime,                     # 请求开始时间
    response: ChatCompletion,                     # 完整 ChatCompletion 对象
    structured_model: Type[BaseModel] | None = None,
) -> ChatResponse:
```

这里不再返回生成器，而是直接返回一个 `ChatResponse`。

### 9.2 初始化返回容器

```python
content_blocks: List[
    TextBlock | ToolUseBlock | ThinkingBlock | AudioBlock
] = []
metadata: dict | None = None
```

这说明非流式最终也只会返回四类 block：

- 文本
- 工具调用
- 推理
- 音频

### 9.3 处理第一个 choice

```python
if response.choices:
    choice = response.choices[0]
```

同样，这里也是只消费第一个 choice。

### 9.4 解析 reasoning

```python
reasoning = getattr(choice.message, "reasoning_content", None)
if not isinstance(reasoning, str):
    reasoning = getattr(choice.message, "reasoning", None)
if not isinstance(reasoning, str):
    reasoning = None

if reasoning is not None:
    content_blocks.append(
        ThinkingBlock(
            type="thinking",
            thinking=reasoning,
        ),
    )
```

这和 streaming 版本的思路一致：

- 先尝试 `reasoning_content`
- 再尝试 `reasoning`
- 如果成功，封装成 `ThinkingBlock`

### 9.5 解析文本

```python
if choice.message.content:
    content_blocks.append(
        TextBlock(
            type="text",
            text=response.choices[0].message.content,
        ),
    )
```

这里把普通文本响应转成 `TextBlock`。

没有做任何复杂处理，因为非流式下文本已经是完整结果。

### 9.6 解析音频与 transcript

```python
if choice.message.audio:
    media_type = self.generate_kwargs.get("audio", {}).get(
        "format",
        "mp3",
    )
    content_blocks.append(
        AudioBlock(
            type="audio",
            source=Base64Source(
                data=choice.message.audio.data,
                media_type=f"audio/{media_type}",
                type="base64",
            ),
        ),
    )

    if choice.message.audio.transcript:
        content_blocks.append(
            TextBlock(
                type="text",
                text=choice.message.audio.transcript,
            ),
        )
```

这里和 streaming 版本类似，也是：

- 保留原始音频
- 同时把 transcript 作为文本 block 保留下来

但有一个默认值差异值得注意：

- streaming 默认格式回退是 `wav`
- non-streaming 默认格式回退是 `mp3`

这说明作者对两种路径的默认音频格式假设并不完全一致。

### 9.7 解析工具调用

```python
for tool_call in choice.message.tool_calls or []:
    content_blocks.append(
        ToolUseBlock(
            type="tool_use",
            id=tool_call.id,
            name=tool_call.function.name,
            input=_json_loads_with_repair(
                tool_call.function.arguments,
            ),
        ),
    )
```

非流式下 tool call 参数已经是完整字符串了，所以这里直接：

- 读取 `tool_call.function.arguments`
- 用 `_json_loads_with_repair()` 做容错 JSON 解析
- 生成 `ToolUseBlock`

相比 streaming 模式，这里不需要：

- 累积字符串
- 保存 `raw_input`
- 做尾修复

因为完整响应已经一次性到齐了。

### 9.8 结构化输出 metadata

```python
if structured_model:
    metadata = choice.message.parsed.model_dump()
```

这说明在 structured output 非流式模式下，SDK 已经把结果解析成了
Pydantic 模型实例，所以这里直接：

- `parsed`
- `model_dump()`

最终放进 `metadata`

也就是说，在 structured output 模式中：

- `content` 仍然是 block 形式
- `metadata` 保存结构化对象

### 9.9 usage 封装

```python
usage = None
if response.usage:
    usage = ChatUsage(
        input_tokens=response.usage.prompt_tokens,
        output_tokens=response.usage.completion_tokens,
        time=(datetime.now() - start_datetime).total_seconds(),
        metadata=response.usage,
    )
```

usage 的封装和 streaming 模式一致，都是统一转成 `ChatUsage`。

### 9.10 组装最终响应

```python
resp_kwargs: dict[str, Any] = {
    "content": content_blocks,
    "usage": usage,
    "metadata": metadata,
}
response_id = getattr(response, "id", None)
if response_id:
    resp_kwargs["id"] = response_id

return ChatResponse(**resp_kwargs)
```

这里就是非流式路径的最终出口：

- 内容
- usage
- metadata
- 可选 id

最后统一封装成 `ChatResponse` 返回。

---

## 10. `_format_tools_json_schemas`

### 10.1 方法实现

```python
def _format_tools_json_schemas(
    self,
    schemas: list[dict[str, Any]],
) -> list[dict[str, Any]]:
    """Format the tools JSON schemas to the OpenAI format."""
    return schemas
```

这个方法当前实现非常简单，直接返回原对象。

但这个方法仍然有意义，因为它提供了一个“格式转换挂点”。

也就是说，作者虽然现在没做额外转换，但已经把扩展点预留好了。未来如果：

- OpenAI schema 格式变了
- Azure 需要额外包装
- 某个兼容厂商需要定制 schema

就可以只改这里，而不用改主流程。

---

## 11. `_format_tool_choice`

### 11.1 方法签名

```python
def _format_tool_choice(
    self,
    tool_choice: Literal["auto", "none", "required"] | str | None,
) -> str | dict | None:
```

这个方法负责把调用层传进来的 `tool_choice` 转成 API 兼容格式。

### 11.2 `None` 情况

```python
if tool_choice is None:
    return None
```

最简单的情况：没传就不加。

### 11.3 模式映射

```python
mode_mapping = {
    "auto": "auto",
    "none": "none",
    "required": "required",
}
if tool_choice in mode_mapping:
    return mode_mapping[tool_choice]
```

这段本质上是在保留 OpenAI API 支持的三种原生模式：

- `auto`
- `none`
- `required`

这些值可以直接传给 API。

### 11.4 指定具体工具名

```python
return {"type": "function", "function": {"name": tool_choice}}
```

如果不是三种模式之一，那就认为传入的是具体函数名，于是转换成：

```python
{
    "type": "function",
    "function": {
        "name": "具体工具名"
    }
}
```

这就是 OpenAI API 的“强制指定调用某个函数”格式。

---

## 12. 把整个文件串起来看

如果把 `_openai_model.py` 当成一条完整数据流，它的执行过程可以概括成下面这样。

### 12.1 初始化阶段

创建模型实例时：

1. 保存模型名和 `stream`
2. 处理废弃参数
3. 初始化 OpenAI / Azure 异步客户端
4. 保存实例级默认生成参数

### 12.2 请求阶段

调用 `await model(...)` 时：

1. 校验 `messages`
2. 必要时修正 Qwen Omni 音频格式
3. 组装请求参数
4. 格式化 tools 和 tool choice
5. 根据 `structured_model` 决定走普通生成还是结构化输出

### 12.3 响应阶段

如果 `stream=False`：

1. 调用 `create()` 或 `parse()`
2. 用 `_parse_openai_completion_response()` 一次性解析
3. 返回一个 `ChatResponse`

如果 `stream=True`：

1. 调用 `create(..., stream=True)` 或 `stream()`
2. 用 `_parse_openai_stream_response()` 逐块解析
3. 连续 yield 多个 `ChatResponse`

---

## 13. 这个文件里最重要的几个设计点

### 13.1 它不是“直接用 OpenAI SDK”，而是“做统一协议适配”

这个文件的真正价值不在“调用 SDK”本身，而在“统一输出协议”：

- reasoning 统一变成 `ThinkingBlock`
- text 统一变成 `TextBlock`
- tool call 统一变成 `ToolUseBlock`
- audio 统一变成 `AudioBlock`
- usage 统一变成 `ChatUsage`
- 最终统一封装成 `ChatResponse`

这让上层不必关心 OpenAI SDK 的细节。

### 13.2 streaming 的核心是“累计 + 重建当前完整快照”

这个实现不是只返回本次 delta，而是每轮都把当前完整内容重建出来再 yield。

这对上层消费很友好，因为上层拿到的是“当前完整状态”，不是难处理的零散增量。

### 13.3 `stream_tool_parsing` 提供了两种 tool 参数处理哲学

这是这个文件最有辨识度的设计之一：

- 要么尽早修复并暴露参数
- 要么一直延迟到流结束再给最终正确结果

这为不同上层需求留出了空间。

### 13.4 structured output 被视为一种独立调用模式

一旦传入 `structured_model`：

- 工具调用能力被压制
- 请求方式改成 SDK 的 structured output 路径
- 响应结果除了 block，还会把结构化对象写进 `metadata`

这说明作者把“structured output”当成与“tool calling”并列但互斥的一种模式。

### 13.5 兼容性处理比较务实

这个文件里可以看到很多“兼容而不是追求绝对纯粹”的写法：

- 兼容废弃参数 `client_args`
- 兼容 `tool_choice="any"`
- 兼容 `reasoning_content` / `reasoning`
- 兼容 OpenAI / Azure
- 兼容 Qwen Omni 的音频格式差异

说明这个文件面对的不是单一厂商纯净接口，而是“OpenAI 风格生态”的真实场景。

---

## 14. 当前实现里值得额外注意的点

### 14.1 只消费第一个 choice

无论 streaming 还是 non-streaming，这个文件都默认只使用：

```python
choice = ...[0]
```

所以如果底层返回多个候选，这里不会全部暴露给上层。

### 14.2 streaming 和 non-streaming 的音频默认格式不同

- 流式默认回退：`wav`
- 非流式默认回退：`mp3`

这是一个实现细节，未必是 bug，但阅读源码时值得注意。

### 14.3 `messages` 会被原地修改

Qwen Omni 音频兼容函数会直接修改传入的 `messages`。

这意味着调用方如果复用同一个 `messages` 对象，理论上会观察到内容被改过。

### 14.4 `ChatResponse.metadata` 的语义在不同模式下不完全相同

这个字段在不同路径里承担的内容不一样：

- structured output 非流式：保存 `parsed.model_dump()`
- structured output 流式：保存修复后的 JSON
- 普通模式：通常为 `None`
- usage 原始对象并不放 metadata，而放到 `usage.metadata`

也就是说，`metadata` 在这里更像“额外结构化产物”，不是统一含义的字段。

---

## 15. 最终总结

如果只用一句话概括 `_openai_model.py`：

> 它是 AgentScope 对 OpenAI 风格聊天接口的一层统一适配器。

如果拆成三句话：

- 上游把标准消息、工具和结构化输出要求交给它
- 它负责调用 OpenAI / Azure OpenAI API
- 它再把返回结果标准化成 AgentScope 的 `ChatResponse + block` 协议

如果从工程设计角度再压缩一下，这个文件最核心的价值其实只有两点：

1. 统一调用入口
2. 统一响应协议

而它的复杂度几乎全部来自现实兼容性：

- streaming
- tool call
- structured output
- 音频
- reasoning
- OpenAI / Azure / Qwen Omni

所以这个文件不是“模型算法实现”，而是一个很典型的“框架适配层实现”。
