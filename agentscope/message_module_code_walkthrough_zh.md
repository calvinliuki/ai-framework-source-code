# AgentScope `message` 目录源码展开说明

本文只说明目录
`/Users/kunyu/ai/agentscope/src/agentscope/message`。

目标不是口播，也不是视频脚本，而是把这个目录本身讲清楚。写法上采用
“贴一小段代码，再解释这一小段”的方式展开。

说明：

- 文中的代码块是“带中文注释的讲解版代码”。
- 中文注释是为了说明源码含义，不是原仓库里的原始注释。
- 重点是说明每一段代码在这个目录里的职责、输入、输出和设计意图。

## 1. 目录总览

目录结构很简单：

```text
src/agentscope/message
├── __init__.py
├── _message_base.py
└── _message_block.py
```

三个文件的职责分别是：

| 文件 | 作用 |
| --- | --- |
| `__init__.py` | 把内部类型统一导出，形成对外入口 |
| `_message_block.py` | 定义消息内容的各种 block 结构 |
| `_message_base.py` | 定义完整消息对象 `Msg` 及其操作方法 |

可以先记住一句话：

> `_message_block.py` 负责“内容长什么样”，
> `_message_base.py` 负责“消息怎么管理这些内容”。

目录内部依赖关系如下：

```mermaid
flowchart LR
    A["_message_block.py\n定义 block 类型"] --> B["_message_base.py\nMsg 使用 block 类型"]
    A --> C["__init__.py\n统一导出"]
    B --> C
```

---

## 2. `__init__.py` 展开说明

这个文件最短，但它很重要，因为它决定了外部如何导入这个模块。

### 2.1 文件头和导入

```python
# -*- coding: utf-8 -*-  # 声明源码文件使用 UTF-8 编码
"""The message module in agentscope."""  # 当前包的简短说明

from ._message_block import (  # 从内容 block 文件里导入所有公共类型
    ContentBlock,              # block 联合类型
    TextBlock,                 # 文本 block
    ThinkingBlock,             # 思考/推理 block
    ToolUseBlock,              # 工具调用 block
    ToolResultBlock,           # 工具结果 block
    ImageBlock,                # 图片 block
    AudioBlock,                # 音频 block
    VideoBlock,                # 视频 block
    Base64Source,              # base64 数据源
    URLSource,                 # URL 数据源
)
from ._message_base import Msg  # 导入完整消息对象
```

这一段的作用很直接：

- 第一行和第二行只是文件声明，不参与业务逻辑。
- `from ._message_block import ...` 这组导入把 block 层的类型拉到包入口。
- `from ._message_base import Msg` 把最核心的消息类也拉到包入口。

这样做以后，外部代码就不需要关心内部文件名，只需要写：

```python
from agentscope.message import Msg, TextBlock
```

而不需要写：

```python
from agentscope.message._message_base import Msg
from agentscope.message._message_block import TextBlock
```

### 2.2 `__all__`

```python
__all__ = [                   # 显式声明：这个包对外公开哪些名字
    "TextBlock",
    "ThinkingBlock",
    "Base64Source",
    "URLSource",
    "ImageBlock",
    "AudioBlock",
    "VideoBlock",
    "ToolUseBlock",
    "ToolResultBlock",
    "ContentBlock",
    "Msg",
]
```

这段代码的作用有两个：

1. 明确公共 API。
2. 控制 `from agentscope.message import *` 时导出的对象。

这里可以看到，`message` 目录对外暴露的核心就是两类东西：

- block 类型
- `Msg` 类

也就是说，这个目录本身没有隐藏太多额外逻辑，它就是一个非常清晰的
“消息协议层”。

### 2.3 小结

`__init__.py` 没有复杂实现，它只做一件事：

> 把 `_message_block.py` 和 `_message_base.py` 里的公共能力整理成统一入口。

---

## 3. `_message_block.py` 展开说明

这个文件是整个目录的“数据结构定义层”。它不负责消息流转，只负责把消息
内容定义清楚。

这里的核心思想是：

- 消息内容不是随意的 `dict`
- 而是“有结构约束的字典”

源码通过 `TypedDict` 来实现这种约束。

### 3.1 导入部分

```python
# -*- coding: utf-8 -*-  # 源码编码声明
# pylint: disable=R0901  # 关闭一条与这里无关的 pylint 规则
"""The content blocks of messages"""  # 文件说明：这里定义消息内容 block

from typing import Literal, List  # Literal 用来约束固定字符串，List 用于列表类型
from typing_extensions import TypedDict, Required
# TypedDict: 给 dict 增加结构化类型约束
# Required: 明确哪些字段是必填
```

这里先解决两个基础问题：

- block 的 `type` 字段必须是固定值，所以用 `Literal`
- block 虽然底层还是字典，但不能乱写字段，所以用 `TypedDict`

`Required` 的作用尤其关键。因为这里所有的 `TypedDict` 都写成了
`total=False`，意思是字段默认不是强制必填；然后再用 `Required[...]`
把真正必须的字段重新标出来。

这个组合的好处是：灵活，但关键字段不丢。

### 3.2 `TextBlock`

```python
class TextBlock(TypedDict, total=False):  # 定义文本 block，字段默认可选
    """The text block."""                 # 类型说明

    type: Required[Literal["text"]]       # type 必填，而且值只能是 "text"
    """The type of the block"""           # 字段说明
    text: str                             # text 保存真正的文本内容
    """The text content"""                # 字段说明
```

这一段定义了最常见的 block：文本块。

实际形态就是：

```python
{
    "type": "text",
    "text": "hello"
}
```

这里有两个重点：

- `type` 不是任意字符串，而只能是 `"text"`
- `text` 保存文本正文

这个设计保证了下游代码只要看到 `block["type"] == "text"`，就知道应该去
读取 `block["text"]`。

### 3.3 `ThinkingBlock`

```python
class ThinkingBlock(TypedDict, total=False):      # 定义思考过程 block
    """The thinking block."""                     # 类型说明

    type: Required[Literal["thinking"]]           # type 固定为 "thinking"
    """The type of the block"""                   # 字段说明
    thinking: str                                 # 保存推理/思考文本
```

这个 block 和 `TextBlock` 的结构很像，只是语义不同。

它想表达的是：

- 这不是最终对用户展示的普通文本
- 而是模型的思考、推理过程、内部 reasoning 信息

也就是说，`TextBlock` 更偏“结果文本”，`ThinkingBlock` 更偏“过程文本”。

### 3.4 `Base64Source`

```python
class Base64Source(TypedDict, total=False):   # 定义 base64 形式的数据源
    """The base64 source"""                   # 类型说明

    type: Required[Literal["base64"]]         # source 类型固定为 "base64"
    """The type of the src, must be `base64`"""

    media_type: Required[str]                 # MIME 类型，例如 image/jpeg
    """The media type of the data, e.g. `image/jpeg` or `audio/mpeg`"""

    data: Required[str]                       # 具体的 base64 编码数据
    """The base64 data, in format of RFC 2397"""
```

这段代码定义的是“多媒体内容的数据来源之一”。

它不是一个图片 block，也不是音频 block，它只是 source，也就是“内容从哪来”。

例如一个图片 block 可能长这样：

```python
{
    "type": "image",
    "source": {
        "type": "base64",
        "media_type": "image/jpeg",
        "data": "......"
    }
}
```

这里每个字段的意义分别是：

- `type="base64"`：告诉系统，这份数据直接内嵌在消息里
- `media_type`：告诉系统这份二进制内容是什么格式
- `data`：真正的编码内容

### 3.5 `URLSource`

```python
class URLSource(TypedDict, total=False):      # 定义 URL 形式的数据源
    """The URL source"""                      # 类型说明

    type: Required[Literal["url"]]            # source 类型固定为 "url"
    """The type of the src, must be `url`"""

    url: Required[str]                        # 资源地址
    """The URL of the image or audio"""
```

这和 `Base64Source` 形成一对：

- `Base64Source` 表示“内容直接塞在消息里”
- `URLSource` 表示“内容放在外部地址里，消息里只给引用”

这个抽象很实用，因为图片、音频、视频都可以共用这两种 source。

### 3.6 `ImageBlock`

```python
class ImageBlock(TypedDict, total=False):     # 定义图片 block
    """The image block"""                     # 类型说明

    type: Required[Literal["image"]]          # type 固定为 "image"
    """The type of the block"""               # 字段说明

    source: Required[Base64Source | URLSource]
    """The src of the image"""                # 图片数据来源
```

这一段很重要，因为它说明了 block 和 source 的关系：

- block 决定“这是什么内容”
- source 决定“内容从哪来”

所以 `ImageBlock` 本质上是：

```python
{
    "type": "image",
    "source": {...}
}
```

其中 `source` 可以是：

- base64
- url

### 3.7 `AudioBlock`

```python
class AudioBlock(TypedDict, total=False):     # 定义音频 block
    """The audio block"""                     # 类型说明

    type: Required[Literal["audio"]]          # type 固定为 "audio"
    """The type of the block"""               # 字段说明

    source: Required[Base64Source | URLSource]
    """The src of the audio"""                # 音频数据来源
```

`AudioBlock` 和 `ImageBlock` 的结构完全一致，变化的只有语义：

- `type` 从 `"image"` 变成 `"audio"`
- 下游系统看到它后，会按音频而不是图片来处理

这体现出这里的设计风格很统一：同一类结构尽量用同一种模式描述。

### 3.8 `VideoBlock`

```python
class VideoBlock(TypedDict, total=False):     # 定义视频 block
    """The video block"""                     # 类型说明

    type: Required[Literal["video"]]          # type 固定为 "video"
    """The type of the block"""               # 字段说明

    source: Required[Base64Source | URLSource]
    """The src of the audio"""                # 这里原注释写成了 audio
```

这一段和前两段同理，只是 `type="video"`。

这里还可以顺手指出一个很小的细节：

- 字段注释写成了 `The src of the audio`
- 语义上这里显然应该是视频 source

这只是注释笔误，不影响运行。

### 3.9 `ToolUseBlock`

```python
class ToolUseBlock(TypedDict, total=False):   # 定义工具调用请求 block
    """The tool use block."""                 # 类型说明

    type: Required[Literal["tool_use"]]       # type 固定为 "tool_use"
    """The type of the block, must be `tool_use`"""
    id: Required[str]                         # 工具调用的唯一标识
    """The identity of the tool call"""
    name: Required[str]                       # 工具名
    """The name of the tool"""
    input: Required[dict[str, object]]        # 工具输入参数
    """The input of the tool"""
    raw_input: str                            # 可选：模型输出的原始字符串参数
    """The raw string input of the tool from the model API"""
```

这一段开始进入“工具调用协议”。

它表达的是：

- 模型准备调用哪个工具
- 工具调用 ID 是什么
- 工具参数是什么

一个典型对象长这样：

```python
{
    "type": "tool_use",
    "id": "call_001",
    "name": "get_weather",
    "input": {"city": "Shanghai"}
}
```

这里每个字段都很关键：

- `id`：后面工具结果要靠它回填
- `name`：说明调用的是哪个工具
- `input`：说明传给工具的参数是什么
- `raw_input`：保留模型原始输出，便于调试或兼容特殊模型接口

### 3.10 `ToolResultBlock`

```python
class ToolResultBlock(TypedDict, total=False):  # 定义工具执行结果 block
    """The tool result block."""                # 类型说明

    type: Required[Literal["tool_result"]]      # type 固定为 "tool_result"
    """The type of the block"""
    id: Required[str]                           # 对应哪一次工具调用
    """The identity of the tool call result"""
    output: Required[
        str | List[TextBlock | ImageBlock | AudioBlock | VideoBlock]
    ]                                           # 工具返回结果
    """The output of the tool function"""
    name: Required[str]                         # 工具名
    """The name of the tool function"""
```

这段和 `ToolUseBlock` 配套使用。

它表达的是：

- 某个工具已经执行完了
- 执行结果是什么
- 这个结果对应前面的哪一个工具调用

这里 `output` 的类型设计值得注意：

- 可以直接返回字符串
- 也可以返回多模态 block 列表

这意味着工具结果本身也可以是多模态的。比如一个工具可以返回：

- 文本说明
- 一张图片
- 一段音频

这和整个 `message` 模块的多模态设计是一致的。

### 3.11 `ContentBlock`

```python
# The content block                         # 下面定义统一内容类型
ContentBlock = (                           # 这是一个联合类型
    ToolUseBlock                           # 工具调用
    | ToolResultBlock                      # 工具结果
    | TextBlock                            # 文本
    | ThinkingBlock                        # 推理/思考
    | ImageBlock                           # 图片
    | AudioBlock                           # 音频
    | VideoBlock                           # 视频
)
```

这一段把前面所有 block 合成了一个总类型：`ContentBlock`。

这样一来，后面的 `Msg.content` 就可以写成：

```python
list[ContentBlock]
```

含义是：

- 消息内容可以由很多不同类型的 block 混合组成
- 但这些 block 必须属于系统允许的几种类型之一

### 3.12 `ContentBlockTypes`

```python
ContentBlockTypes = Literal[   # 定义所有允许的 block 类型字面量
    "text",
    "thinking",
    "tool_use",
    "tool_result",
    "image",
    "audio",
    "video",
]
```

这个类型别名主要服务于后面的筛选逻辑。

比如：

- `get_content_blocks("text")`
- `get_content_blocks(["text", "image"])`

这些接口里需要一个“合法 block 类型集合”，这里就是那个集合。

### 3.13 小结

`_message_block.py` 做的事情可以概括成三层：

1. 先定义基础内容块
   例如 `TextBlock`、`ThinkingBlock`
2. 再定义多媒体 source
   例如 `Base64Source`、`URLSource`
3. 最后定义统一联合类型
   例如 `ContentBlock`

它的本质不是算法，而是协议设计。

---

## 4. `_message_base.py` 展开说明

这个文件定义了 `Msg` 类。前面的 `_message_block.py` 只是在描述
“内容块的结构”，而这里开始描述“完整消息对象的行为”。

### 4.1 导入部分

```python
# -*- coding: utf-8 -*-  # 源码编码声明
"""The message class in agentscope."""  # 文件说明：这里定义消息类

from datetime import datetime
# 用于自动生成消息时间戳

from typing import Literal, List, overload, Sequence
# Literal: 限定 role 等固定字符串
# List: 类型注解中的列表
# overload: 给方法写多个类型签名
# Sequence: 声明 content 可以是块序列

import shortuuid
# 用于生成简短唯一 ID
```

这部分解决两个基本能力：

- 时间戳生成
- 类型约束

`shortuuid` 的作用也很直观：每条消息自动分配一个较短的唯一 ID。

### 4.2 导入 block 类型和元数据类型

```python
from ._message_block import (
    TextBlock,          # 文本 block
    ToolUseBlock,       # 工具调用 block
    ImageBlock,         # 图片 block
    AudioBlock,         # 音频 block
    ContentBlock,       # 所有 block 的联合类型
    VideoBlock,         # 视频 block
    ToolResultBlock,    # 工具结果 block
    ContentBlockTypes,  # block 类型字面量集合
)
from ..types import JSONSerializableObject
# metadata 字段的值必须是可 JSON 序列化的对象
```

这里说明了 `Msg` 对两个外部概念有依赖：

- 它依赖 `_message_block.py` 提供的 block 类型体系
- 它依赖上级 `types` 模块提供的 JSON 可序列化约束

换句话说，`Msg` 不是孤立对象，它是站在这两个基础之上的：

- block 协议
- JSON 序列化协议

### 4.3 `class Msg`

```python
class Msg:
    """The message class in agentscope."""
```

这里定义的是整个目录里最重要的类：`Msg`。

这个类代表一整条消息。它不只保存内容，还保存：

- 谁发的
- 角色是什么
- 什么时候发的
- 有没有额外元信息
- 和哪次调用有关

### 4.4 `__init__` 的函数签名

```python
def __init__(
    self,
    name: str,                                      # 发送者名称
    content: str | Sequence[ContentBlock],         # 内容：字符串或 block 序列
    role: Literal["user", "assistant", "system"],  # 消息角色
    metadata: dict[str, JSONSerializableObject] | None = None,
    timestamp: str | None = None,                  # 可选：外部传入时间戳
    invocation_id: str | None = None,              # 可选：调用链 ID
) -> None:
```

这一段先把 `Msg` 的输入面定义出来。

重点看三个字段：

- `name`
  表示消息是谁发的，比如 `"Jarvis"`、`"user"`、`"system"`
- `content`
  可以是简单字符串，也可以是复杂 block 列表
- `role`
  只允许 `"user"`、`"assistant"`、`"system"`

这里的设计说明 `Msg` 兼容两种使用场景：

1. 简单文本消息
2. 多模态/工具型消息

### 4.5 `__init__` 的文档字符串

```python
    """Initialize the Msg object.

    Args:
        name (`str`):
            The name of the message sender.
        content (`str | list[ContentBlock]`):
            The content of the message.
        role (`Literal["user", "assistant", "system"]`):
            The role of the message sender.
        metadata (`dict[str, JSONSerializableObject] | None`, optional):
            The metadata of the message, e.g. structured output.
        timestamp (`str | None`, optional):
            The created timestamp of the message. If not given, the
            timestamp will be set automatically.
        invocation_id (`str | None`, optional):
            The related API invocation id, if any. This is useful for
            tracking the message in the context of an API call.
    """
```

这段虽然不是运行逻辑，但信息量很大。

它明确说明：

- `metadata` 主要用于结构化输出之类的附加信息
- `timestamp` 可以由外部传入，也可以自动生成
- `invocation_id` 用来追踪 API 调用上下文

也就是说，`Msg` 不是只有“内容”的简单壳子，它还承担“上下文载体”的角色。

### 4.6 构造函数前半段：保存基础字段

```python
        self.name = name  # 先保存发送者名称

        assert isinstance(
            content,
            (list, str),
        ), "The content must be a string or a list of content blocks."
        # 运行时校验：content 只能是 list 或 str

        self.content = content  # 保存内容本体

        assert role in ["user", "assistant", "system"]
        # 运行时校验：role 必须属于三个预定义角色
        self.role = role  # 保存角色

        self.metadata = metadata or {}
        # 如果 metadata 没传，就给一个空字典，避免后面反复判空
```

这里做了 4 件很基础但很重要的事：

1. 保存 `name`
2. 校验 `content`
3. 校验 `role`
4. 处理 `metadata` 默认值

这里有一个实现细节值得注意：

- 类型标注写的是 `Sequence[ContentBlock]`
- 但运行时断言只接受 `list` 或 `str`

这意味着从“静态类型”的角度看，元组之类的序列好像也可以；
但从“运行时校验”的角度看，实际只允许 `list`。

### 4.7 构造函数后半段：生成 ID、时间戳、调用链 ID

```python
        self.id = shortuuid.uuid()  # 为每条消息生成唯一 ID
        self.timestamp = (
            timestamp                                   # 如果外部传了时间戳，就直接用
            or datetime.now().strftime(                # 否则用当前时间生成
                "%Y-%m-%d %H:%M:%S.%f",                # 格式先保留到微秒
            )[:-3]                                     # 再截掉最后 3 位，只保留毫秒
        )
        self.invocation_id = invocation_id             # 保存调用链 ID
```

这段逻辑也很清晰：

- `id` 用于唯一标识消息对象
- `timestamp` 用于记录消息创建时间
- `invocation_id` 用于关联外部一次 API 或流程调用

时间戳这里做了一个小处理：

- `strftime` 先生成到微秒
- `[:-3]` 再截断到毫秒

所以最终格式大概类似：

```text
2026-04-20 14:30:12.123
```

### 4.8 `to_dict`

```python
def to_dict(self) -> dict:
    """Convert the message into JSON dict data."""
    return {
        "id": self.id,              # 消息唯一 ID
        "name": self.name,          # 发送者名称
        "role": self.role,          # 角色
        "content": self.content,    # 消息内容
        "metadata": self.metadata,  # 元数据
        "timestamp": self.timestamp,# 时间戳
    }
```

`to_dict()` 的作用是把 `Msg` 转成普通字典，方便：

- 序列化
- 持久化
- 网络传输
- 调试输出

这里导出的字段有：

- `id`
- `name`
- `role`
- `content`
- `metadata`
- `timestamp`

这里也能看出一个细节：

- `invocation_id` 在对象里有
- 但 `to_dict()` 里没有写出去

所以当前实现下，`to_dict()` 和 `from_dict()` 并不是完全对称的。

### 4.9 `from_dict`

```python
@classmethod
def from_dict(cls, json_data: dict) -> "Msg":
    """Load a message object from the given JSON data."""
    new_obj = cls(
        name=json_data["name"],                        # 恢复 name
        content=json_data["content"],                  # 恢复 content
        role=json_data["role"],                        # 恢复 role
        metadata=json_data.get("metadata", None),      # 恢复 metadata
        timestamp=json_data.get("timestamp", None),    # 恢复 timestamp
        invocation_id=json_data.get("invocation_id", None),
        # 如果字典里有 invocation_id，也尝试恢复
    )

    new_obj.id = json_data.get("id", new_obj.id)
    # 如果字典里保存了旧 id，就覆盖构造函数自动生成的新 id
    return new_obj
```

这段代码的恢复流程是：

1. 先调用构造函数生成一个新 `Msg`
2. 再把字典里的 `id` 覆盖回去

为什么要这样写？

因为构造函数里会自动生成 `id` 和时间戳，所以要想恢复旧对象，就必须在构造
完以后把原来的 `id` 再写回去。

这段实现也说明：

- `from_dict()` 是“先构造，再校正”
- 不是完全跳过构造函数直接灌属性

这样写的好处是不会绕过构造函数的初始化逻辑。

### 4.10 `has_content_blocks`

```python
def has_content_blocks(
    self,
    block_type: Literal[
        "text",
        "tool_use",
        "tool_result",
        "image",
        "audio",
        "video",
    ]
    | None = None,
) -> bool:
    """Check if the message has content blocks of the given type."""
    return len(self.get_content_blocks(block_type)) > 0
```

这个方法是一个便捷判断方法，逻辑非常短：

- 调用 `get_content_blocks(block_type)`
- 看结果列表是不是非空

它的意义在于：上层调用代码不用自己写筛选和长度判断。

例如上层可以直接写：

```python
if msg.has_content_blocks("tool_use"):
    ...
```

而不用写：

```python
if len(msg.get_content_blocks("tool_use")) > 0:
    ...
```

这里也有一个小细节：

- 这里的类型标注没有把 `"thinking"` 列进去
- 但系统整体是支持 `ThinkingBlock` 的

所以这个方法的类型提示略微偏窄。

### 4.11 `get_text_content`

```python
def get_text_content(self, separator: str = "\n") -> str | None:
    """Get the pure text blocks from the message content."""
    if isinstance(self.content, str):
        return self.content
        # 如果 content 本来就是字符串，就直接返回

    gathered_text = []                   # 用来收集所有 text block 的文本
    for block in self.content:           # 遍历所有 block
        if block.get("type") == "text":  # 只处理 type == "text" 的块
            gathered_text.append(block["text"])

    if gathered_text:
        return separator.join(gathered_text)
        # 如果收集到了文本，就用分隔符拼起来返回

    return None
    # 如果一个文本 block 都没有，就返回 None
```

这个方法只做一件事：

> 从消息里提取纯文本内容。

它兼容两种情况：

1. `content` 本身就是字符串
2. `content` 是 block 列表，但里面混着若干 `TextBlock`

例如下面这种消息：

```python
[
    {"type": "text", "text": "第一段"},
    {"type": "image", "source": {...}},
    {"type": "text", "text": "第二段"},
]
```

调用 `get_text_content()` 后，会得到：

```python
"第一段\n第二段"
```

这说明它不是返回“第一个文本块”，而是返回“所有文本块拼接后的结果”。

### 4.12 一组 `@overload`

```python
@overload
def get_content_blocks(
    self,
    block_type: Literal["text"],
) -> Sequence[TextBlock]:
    ...

@overload
def get_content_blocks(
    self,
    block_type: Literal["tool_use"],
) -> Sequence[ToolUseBlock]:
    ...

@overload
def get_content_blocks(
    self,
    block_type: Literal["tool_result"],
) -> Sequence[ToolResultBlock]:
    ...
```

```python
@overload
def get_content_blocks(
    self,
    block_type: Literal["image"],
) -> Sequence[ImageBlock]:
    ...

@overload
def get_content_blocks(
    self,
    block_type: Literal["audio"],
) -> Sequence[AudioBlock]:
    ...

@overload
def get_content_blocks(
    self,
    block_type: Literal["video"],
) -> Sequence[VideoBlock]:
    ...

@overload
def get_content_blocks(
    self,
    block_type: None = None,
) -> Sequence[ContentBlock]:
    ...
```

这一大段不是运行逻辑，而是“给类型检查器看的接口声明”。

它想表达的是：

- 你传 `"text"`，返回值就应该被理解成 `Sequence[TextBlock]`
- 你传 `"image"`，返回值就应该被理解成 `Sequence[ImageBlock]`
- 你不传参数，返回所有 block

这类 `overload` 的价值主要在两个地方：

1. IDE 自动提示更准确
2. 静态类型检查更准确

也就是说，真正运行时只有一个 `get_content_blocks()` 实现，但静态类型层面，
它被描述成很多种不同的调用签名。

### 4.13 `get_content_blocks` 的真实实现

```python
def get_content_blocks(
    self,
    block_type: ContentBlockTypes | List[ContentBlockTypes] | None = None,
) -> Sequence[ContentBlock]:
    """Get the content in block format."""
    blocks = []  # 先准备一个本地列表
    if isinstance(self.content, str):
        blocks.append(
            TextBlock(type="text", text=self.content),
        )
        # 如果 content 是字符串，就先包装成一个 TextBlock
    else:
        blocks = self.content or []
        # 如果本来就是 block 列表，就直接使用

    if isinstance(block_type, str):
        blocks = [_ for _ in blocks if _["type"] == block_type]
        # 传单个类型时，按一个类型过滤

    elif isinstance(block_type, list):
        blocks = [_ for _ in blocks if _["type"] in block_type]
        # 传类型列表时，按多个类型过滤

    return blocks
```

这是整个 `Msg` 类里最关键的方法之一。

它干了三件事：

1. 把 `content` 统一变成 block 列表
2. 按需要过滤 block 类型
3. 返回最终结果

这里最关键的设计点是第一步：归一化。

也就是说，即使消息最开始只是：

```python
Msg(name="u", role="user", content="hello")
```

只要调用 `get_content_blocks()`，它也会被转换成：

```python
[
    {"type": "text", "text": "hello"}
]
```

这一步非常重要，因为它让下游模块只需要处理“block 形式”，不用分别处理：

- 原始字符串
- block 列表

这就是一个经典的“接口归一化”设计。

### 4.14 `__repr__`

```python
def __repr__(self) -> str:
    """Get the string representation of the message."""
    return (
        f"Msg(id='{self.id}', "
        f"name='{self.name}', "
        f"content={repr(self.content)}, "
        f"role='{self.role}', "
        f"metadata={repr(self.metadata)}, "
        f"timestamp='{self.timestamp}', "
        f"invocation_id='{self.invocation_id}')"
    )
```

`__repr__()` 的作用是给 `Msg` 一个清晰的字符串表示。

比如调试时打印对象，输出会比较完整，能直接看到：

- `id`
- `name`
- `content`
- `role`
- `metadata`
- `timestamp`
- `invocation_id`

这比默认的对象地址更适合调试。

---

## 5. 把三个文件连起来看

上面是分文件拆开的。现在把三个文件串起来看，就会更清楚。

### 5.1 第一步：先定义内容结构

`_message_block.py` 先定义：

- 文本块是什么
- 图片块是什么
- 音频块是什么
- 工具调用块是什么
- 工具结果块是什么

也就是先把“内容协议”定下来。

### 5.2 第二步：再定义消息对象

`_message_base.py` 再定义 `Msg`：

- 谁发的
- 角色是什么
- 内容是什么
- 时间戳是什么
- 如何转字典
- 如何从字典恢复
- 如何抽取文本
- 如何筛选 block

也就是把“内容协议”装进“消息对象”。

### 5.3 第三步：最后统一导出

`__init__.py` 最后把这两层能力统一暴露出去：

```python
from agentscope.message import Msg, TextBlock, ToolUseBlock
```

所以整个目录的结构非常清楚：

- `_message_block.py` 是底层协议
- `_message_base.py` 是对象封装
- `__init__.py` 是对外入口

---

## 6. 这个目录真正解决了什么问题

如果不做这个目录，系统里很容易出现这样的混乱：

- 有的地方消息是字符串
- 有的地方消息是普通字典
- 有的地方图片是单独字段
- 有的地方工具调用又是另一套格式

最后所有模块都要互相适配，非常难维护。

而 `message` 目录做的事情就是：

1. 用 `TypedDict` 统一内容结构
2. 用 `Msg` 统一消息对象
3. 用 block 统一多模态、文本、工具调用三类场景

所以这个目录虽然代码不多，但它是整个框架消息流的基础协议层。

---

## 7. 当前实现里值得注意的几个点

### 7.1 `content` 的类型标注和运行时校验不完全一致

构造函数签名写的是：

```python
content: str | Sequence[ContentBlock]
```

但运行时断言写的是：

```python
assert isinstance(content, (list, str))
```

所以从代码真实行为看，它接受的是：

- `str`
- `list`

而不是任意 `Sequence`。

### 7.2 `to_dict()` 和 `from_dict()` 不是完全对称

`from_dict()` 会读取：

```python
invocation_id=json_data.get("invocation_id", None)
```

但 `to_dict()` 没有输出 `invocation_id`。

这意味着如果你先：

```python
msg.to_dict()
```

再：

```python
Msg.from_dict(...)
```

那么 `invocation_id` 未必能被保留下来。

### 7.3 `has_content_blocks()` 的类型提示少了 `"thinking"`

系统整体定义里是支持 `ThinkingBlock` 的，但 `has_content_blocks()` 的类型
标注里没有把 `"thinking"` 列进去。

这不一定会导致运行错误，但会让类型提示和真实能力之间有一点偏差。

### 7.4 设计上最漂亮的一点是“统一归一化”

`get_content_blocks()` 把字符串自动转成 `TextBlock`，这一点非常关键。

它的价值是：

- 上游输入可以简单
- 下游处理可以统一

这是这个目录里最值得单独记住的设计点之一。

---

## 8. 最终总结

如果只用一句话概括这个目录：

> `message` 目录定义了 AgentScope 的统一消息协议。

如果拆开成三句话：

- `_message_block.py` 定义消息内容结构
- `_message_base.py` 定义消息对象行为
- `__init__.py` 定义对外使用入口

如果再进一步压缩到实现层面，这个目录最核心的价值只有两点：

1. 用 block 统一文本、多模态、工具调用
2. 用 `Msg` 统一消息对象的创建、序列化和提取逻辑

从框架设计角度看，这个目录代码量不大，但位置很底层，也很关键。
