# AgentScope `message` 模块源码讲解

本文面向目录
`agentscope/message`
做一份可以直接使用的讲解稿。内容覆盖：

- 目录整体结构
- 每个文件的职责
- 主要数据结构和实现功能
- 逐行源码说明

说明：

- 文中的行号基于当前目录下这 3 个文件的现有版本。
- 如果后续代码有改动，行号可能会偏移。
- “逐行说明”按源码行号展开，重点解释每一行在整体设计中的作用。

## 1. 模块定位

`agentscope.message` 是 AgentScope 的消息抽象层，主要解决 4 个问题：

1. 统一表示一条消息是谁发的。
2. 统一表示消息内容是什么。
3. 让消息内容既能是纯文本，也能是多模态 block。
4. 让消息可以在模型、工具、Agent、格式化器之间稳定传递。

从仓库中的调用情况看，这个模块不是一个孤立工具，而是很多模块的公共基础：

- `agent/` 会读取 `Msg`，并根据 block 类型决定下一步动作。
- `formatter/` 会把 `Msg` 转成 OpenAI、Gemini、Anthropic 等模型接口
  所需格式。
- `tool/` 会使用 `ToolUseBlock` 和 `ToolResultBlock` 表达工具调用与
  工具返回。
- `rag/` 会复用 `TextBlock`、`ImageBlock` 这类结构来承载知识内容。

一句话总结：

> `message` 模块本质上是 AgentScope 的“统一消息协议层”。

## 2. 目录结构

```text
src/agentscope/message
├── __init__.py
├── _message_base.py
└── _message_block.py
```

三个文件的职责分工非常清晰：

| 文件 | 角色 | 作用 |
| --- | --- | --- |
| `__init__.py` | 对外入口 | 统一导出公共 API，让外部通过 `agentscope.message` 直接导入 |
| `_message_block.py` | 数据结构层 | 定义各种消息 block 的 TypedDict 结构 |
| `_message_base.py` | 对象封装层 | 定义 `Msg` 类，把消息头信息和 block 内容封装起来 |

## 3. 整体设计思路

### 3.1 分层关系

这个目录采用的是非常典型的三层结构：

1. `_message_block.py`
   负责定义“内容长什么样”。
2. `_message_base.py`
   负责定义“消息对象怎么管理这些内容”。
3. `__init__.py`
   负责定义“外部应该怎么导入这些能力”。

可以用下面这张图理解：

```mermaid
flowchart LR
    A["_message_block.py\n定义 block 类型"] --> B["_message_base.py\n定义 Msg 类"]
    A --> C["__init__.py\n统一导出 API"]
    B --> C
```

### 3.2 核心对象

这个模块里最核心的概念有两个：

- `ContentBlock`
  表示消息内容中的一个最小结构单元。
- `Msg`
  表示一整条消息，除了内容，还包含发送者、角色、元信息、时间戳等。

也就是说：

- `_message_block.py` 解决“内容结构”问题。
- `_message_base.py` 解决“消息对象”问题。

### 3.3 支持的 block 类型

| 类型 | 关键字段 | 作用 |
| --- | --- | --- |
| `TextBlock` | `type`, `text` | 纯文本内容 |
| `ThinkingBlock` | `type`, `thinking` | 推理过程或思考内容 |
| `ImageBlock` | `type`, `source` | 图片内容 |
| `AudioBlock` | `type`, `source` | 音频内容 |
| `VideoBlock` | `type`, `source` | 视频内容 |
| `ToolUseBlock` | `type`, `id`, `name`, `input` | 工具调用请求 |
| `ToolResultBlock` | `type`, `id`, `name`, `output` | 工具调用结果 |

其中多媒体 block 使用两种数据源：

| Source 类型 | 关键字段 | 作用 |
| --- | --- | --- |
| `Base64Source` | `type="base64"`, `media_type`, `data` | 内嵌二进制内容 |
| `URLSource` | `type="url"`, `url` | 通过 URL 引用内容 |

## 4. 功能实现拆解

### 4.1 `__init__.py`

这是一个纯导出文件，没有业务逻辑。它的价值在于：

- 隐藏内部文件名；
- 收拢公共 API；
- 给外部稳定的导入路径。

例如外部不需要写：

```python
from agentscope.message._message_base import Msg
```

而是可以直接写：

```python
from agentscope.message import Msg
```

这就是包级入口文件的意义。

### 4.2 `_message_block.py`

这个文件专门定义消息内容的数据协议。它没有复杂算法，重点在于
“约束结构”。

实现方式有两个特点：

1. 使用 `TypedDict`
   让字典具备静态类型约束。
2. 使用 `Required[...]`
   明确哪些字段是必须的。

比如 `TextBlock` 本质上还是一个字典，但它不再是“随便什么键都可以”的
普通字典，而是被约束成：

```python
{
    "type": "text",
    "text": "..."
}
```

这使得后续的 formatter、toolkit、agent 在处理消息时能有统一预期。

### 4.3 `_message_base.py`

这个文件里的 `Msg` 类是整个目录的核心对象，负责：

- 保存消息发送者名字 `name`
- 保存角色 `role`
- 保存消息内容 `content`
- 保存额外元数据 `metadata`
- 自动生成消息唯一 ID
- 自动生成时间戳
- 提供序列化方法
- 提供内容提取方法

其中最重要的 5 个方法是：

| 方法 | 作用 |
| --- | --- |
| `__init__` | 初始化消息对象 |
| `to_dict` | 把消息转成字典，便于序列化 |
| `from_dict` | 从字典恢复消息对象 |
| `get_text_content` | 提取所有文本 block 并拼接 |
| `get_content_blocks` | 获取指定类型的 block |

还有一个辅助判断方法：

| 方法 | 作用 |
| --- | --- |
| `has_content_blocks` | 判断消息里是否存在某类 block |

## 5. 适合视频里强调的实现细节

这一节很适合做视频里的“设计亮点”和“实现细节”部分。

### 5.1 文本和 block 的双形态设计

`Msg.content` 不是只支持一种格式，而是支持两种：

- `str`
- `Sequence[ContentBlock]`

这意味着：

- 简单场景下可以直接传字符串，使用方便；
- 复杂场景下可以传 block 列表，支持多模态和工具调用。

### 5.2 `get_content_blocks()` 会做统一归一化

如果 `content` 是字符串，`get_content_blocks()` 会自动把它包装成一个
`TextBlock`。这一步很关键，因为它让下游处理逻辑只需要处理 block 格式，
不用分别兼容字符串和列表两套逻辑。

### 5.3 `TypedDict(total=False)` + `Required[...]`

这是一个很实用的类型设计：

- `total=False` 表示字段默认可选；
- `Required[...]` 再把真正必须的字段标出来。

这样既保留了结构灵活性，也保留了关键字段的强约束。

### 5.4 `ToolUseBlock` 和 `ToolResultBlock` 体现了“消息即协议”

这里没有单独定义一个复杂的 ToolCall 类，而是直接用 block 协议表达：

- 模型要调用工具时，输出 `ToolUseBlock`
- 系统把执行结果塞回 `ToolResultBlock`

这样一来，模型、工具系统、消息系统三者之间可以直接用同一种消息容器交互。

### 5.5 当前实现里有几个值得讲的细节

1. `to_dict()` 当前没有把 `invocation_id` 写出去，但 `from_dict()` 可以
   读取 `invocation_id`。
   这说明当前序列化和反序列化字段并不完全对称。
2. `Msg.__init__` 的类型标注写的是 `Sequence[ContentBlock]`，但运行时断言
   实际只接受 `list` 或 `str`，不接受任意 `Sequence`。
3. `has_content_blocks()` 的类型标注没有列出 `"thinking"`，但
   `ContentBlockTypes` 里是支持 `"thinking"` 的。
4. `VideoBlock` 的字段注释里写的是 `The src of the audio`，这是注释文本
   上的小笔误，不影响运行。

这些点都很适合在视频里作为“读源码时发现的小细节”。

## 6. 代码执行路径

如果从一次消息创建到消费的过程来讲，这个模块的调用链大致是：

1. 外部代码创建 `Msg(...)`
2. `Msg.__init__` 校验参数并补全 `id`、`timestamp`
3. 如果后续组件要统一处理内容，就调用 `get_content_blocks()`
4. 如果只关心文本，就调用 `get_text_content()`
5. 如果要序列化存储或传输，就调用 `to_dict()`
6. 如果要从存储中恢复，就调用 `from_dict()`

## 7. 视频讲解建议顺序

如果你要拿这份文档直接录视频，建议这样讲：

1. 先讲 `message` 模块在 AgentScope 里的地位，它是统一消息协议层。
2. 再讲目录只有 3 个文件，但分工非常明确。
3. 然后先讲 `_message_block.py`，因为它决定内容结构。
4. 再讲 `_message_base.py`，因为它把 block 装进 `Msg`。
5. 最后再讲 `__init__.py`，说明对外 API 的封装方式。
6. 收尾时强调几个实现细节：双形态 content、自动归一化、工具调用 block。

## 8. 逐行源码说明

下面进入逐行说明部分。为了便于视频讲解，说明按文件分开写。

---

## 8.1 `__init__.py` 逐行说明

文件作用：定义 `agentscope.message` 这个包的对外公开接口。

| 行号 | 说明 |
| --- | --- |
| 1 | 声明源码文件采用 UTF-8 编码。 |
| 2 | 模块文档字符串，说明这是 AgentScope 的 message 模块。 |
| 4 | 开始从 `._message_block` 导入内容 block 相关类型。 |
| 5 | 导入 `ContentBlock`，作为 block 联合类型对外暴露。 |
| 6 | 导入 `TextBlock`。 |
| 7 | 导入 `ThinkingBlock`。 |
| 8 | 导入 `ToolUseBlock`。 |
| 9 | 导入 `ToolResultBlock`。 |
| 10 | 导入 `ImageBlock`。 |
| 11 | 导入 `AudioBlock`。 |
| 12 | 导入 `VideoBlock`。 |
| 13 | 导入 `Base64Source`。 |
| 14 | 导入 `URLSource`。 |
| 15 | 结束这一组多行导入。 |
| 16 | 从 `._message_base` 导入核心消息类 `Msg`。 |
| 19 | 开始定义 `__all__`，控制 `from agentscope.message import *` 时暴露的名称。 |
| 20 | 把 `TextBlock` 加入公开导出列表。 |
| 21 | 把 `ThinkingBlock` 加入公开导出列表。 |
| 22 | 把 `Base64Source` 加入公开导出列表。 |
| 23 | 把 `URLSource` 加入公开导出列表。 |
| 24 | 把 `ImageBlock` 加入公开导出列表。 |
| 25 | 把 `AudioBlock` 加入公开导出列表。 |
| 26 | 把 `VideoBlock` 加入公开导出列表。 |
| 27 | 把 `ToolUseBlock` 加入公开导出列表。 |
| 28 | 把 `ToolResultBlock` 加入公开导出列表。 |
| 29 | 把 `ContentBlock` 加入公开导出列表。 |
| 30 | 把 `Msg` 加入公开导出列表。 |
| 31 | 结束 `__all__` 列表定义。 |

---

## 8.2 `_message_block.py` 逐行说明

文件作用：定义消息内容的标准 block 协议。

| 行号 | 说明 |
| --- | --- |
| 1 | 声明源码编码为 UTF-8。 |
| 2 | 关闭 pylint 的 `R0901` 检查，避免对这些结构定义产生不必要告警。 |
| 3 | 模块文档字符串，说明本文件定义消息内容 block。 |
| 5 | 从 `typing` 导入 `Literal` 和 `List`，用于类型约束。 |
| 6 | 从 `typing_extensions` 导入 `TypedDict` 和 `Required`，用于定义带约束的字典结构。 |
| 9 | 定义 `TextBlock` 类型，它本质上是一个受约束的字典。 |
| 10 | `TextBlock` 的文档字符串。 |
| 12 | 声明 `type` 字段是必填项，且值必须是字面量 `"text"`。 |
| 13 | 对 `type` 字段补充说明。 |
| 14 | 声明 `text` 字段，用于存放文本内容。 |
| 15 | 对 `text` 字段补充说明。 |
| 18 | 定义 `ThinkingBlock` 类型。 |
| 19 | `ThinkingBlock` 的文档字符串。 |
| 21 | 声明 `type` 字段必须是 `"thinking"`。 |
| 22 | 对 `type` 字段补充说明。 |
| 23 | 声明 `thinking` 字段，用于表示思考内容。 |
| 26 | 定义 `Base64Source`，用于描述 base64 形式的数据源。 |
| 27 | `Base64Source` 的文档字符串。 |
| 29 | 声明 `type` 字段必须是 `"base64"`。 |
| 30 | 说明这个 source 的类型固定为 `base64`。 |
| 32 | 声明 `media_type` 必填，表示 MIME 类型。 |
| 33 | 说明 `media_type` 的典型取值，例如图片或音频类型。 |
| 35 | 声明 `data` 必填，表示 base64 编码后的原始内容。 |
| 36 | 补充说明 `data` 的格式约束。 |
| 39 | 定义 `URLSource`，用于描述 URL 形式的数据源。 |
| 40 | `URLSource` 的文档字符串。 |
| 42 | 声明 `type` 字段必须是 `"url"`。 |
| 43 | 说明该 source 类型固定为 `url`。 |
| 45 | 声明 `url` 字段必填，表示资源地址。 |
| 46 | 说明这个 URL 用来指向图片或音频等资源。 |
| 49 | 定义 `ImageBlock`。 |
| 50 | `ImageBlock` 的文档字符串。 |
| 52 | 声明 `type` 字段必须是 `"image"`。 |
| 53 | 对 `type` 字段做文字说明。 |
| 55 | 声明 `source` 字段必填，且只能是 `Base64Source` 或 `URLSource`。 |
| 56 | 说明 `source` 就是图片的数据来源。 |
| 59 | 定义 `AudioBlock`。 |
| 60 | `AudioBlock` 的文档字符串。 |
| 62 | 声明 `type` 字段必须是 `"audio"`。 |
| 63 | 对 `type` 字段做文字说明。 |
| 65 | 声明 `source` 字段必填，支持 base64 或 URL。 |
| 66 | 说明 `source` 是音频数据来源。 |
| 69 | 定义 `VideoBlock`。 |
| 70 | `VideoBlock` 的文档字符串。 |
| 72 | 声明 `type` 字段必须是 `"video"`。 |
| 73 | 对 `type` 字段做文字说明。 |
| 75 | 声明 `source` 字段必填，支持 base64 或 URL。 |
| 76 | 注释写成了 `audio`，实际这里描述的是视频 source，这是注释层面的笔误。 |
| 79 | 定义 `ToolUseBlock`，表示一次工具调用请求。 |
| 80 | `ToolUseBlock` 的文档字符串。 |
| 82 | 声明 `type` 字段必须是 `"tool_use"`。 |
| 83 | 说明该 block 的类型是工具调用。 |
| 84 | 声明 `id` 字段必填，用于标识本次工具调用。 |
| 85 | 说明 `id` 是工具调用的唯一标识。 |
| 86 | 声明 `name` 字段必填，表示工具名。 |
| 87 | 说明 `name` 是工具的名称。 |
| 88 | 声明 `input` 字段必填，表示工具输入参数。 |
| 89 | 对 `input` 字段做说明。 |
| 90 | 声明 `raw_input` 字段，可选，用于保留模型原始字符串输入。 |
| 91 | 说明 `raw_input` 的用途。 |
| 94 | 定义 `ToolResultBlock`，表示一次工具执行结果。 |
| 95 | `ToolResultBlock` 的文档字符串。 |
| 97 | 声明 `type` 字段必须是 `"tool_result"`。 |
| 98 | 对 `type` 字段做说明。 |
| 99 | 声明 `id` 字段必填，用于关联对应的工具调用。 |
| 100 | 说明这个 `id` 是工具结果对应的调用标识。 |
| 101 | 开始声明 `output` 字段的类型。 |
| 102 | 说明 `output` 可以是字符串，也可以是文本、图片、音频、视频 block 列表。 |
| 103 | 结束 `output` 的联合类型定义。 |
| 104 | 对 `output` 字段做说明。 |
| 105 | 声明 `name` 字段必填，表示工具函数名。 |
| 106 | 对 `name` 字段做说明。 |
| 109 | 注释说明下面要定义统一的内容 block 联合类型。 |
| 110 | 开始定义 `ContentBlock` 联合类型。 |
| 111 | 将 `ToolUseBlock` 纳入联合类型。 |
| 112 | 将 `ToolResultBlock` 纳入联合类型。 |
| 113 | 将 `TextBlock` 纳入联合类型。 |
| 114 | 将 `ThinkingBlock` 纳入联合类型。 |
| 115 | 将 `ImageBlock` 纳入联合类型。 |
| 116 | 将 `AudioBlock` 纳入联合类型。 |
| 117 | 将 `VideoBlock` 纳入联合类型。 |
| 118 | 结束 `ContentBlock` 联合类型定义。 |
| 120 | 开始定义 `ContentBlockTypes`，用于约束 block 类型字面量。 |
| 121 | 列出 `"text"`。 |
| 122 | 列出 `"thinking"`。 |
| 123 | 列出 `"tool_use"`。 |
| 124 | 列出 `"tool_result"`。 |
| 125 | 列出 `"image"`。 |
| 126 | 列出 `"audio"`。 |
| 127 | 列出 `"video"`。 |
| 128 | 结束 `ContentBlockTypes` 定义。 |

---

## 8.3 `_message_base.py` 逐行说明

文件作用：定义完整消息对象 `Msg` 以及与消息内容相关的辅助方法。

| 行号 | 说明 |
| --- | --- |
| 1 | 声明源码编码为 UTF-8。 |
| 2 | 模块文档字符串，说明本文件定义消息类。 |
| 3 | 导入 `datetime`，用于自动生成时间戳。 |
| 4 | 导入 `Literal`、`List`、`overload`、`Sequence`，用于类型约束与重载声明。 |
| 6 | 导入 `shortuuid`，用于生成更短的唯一消息 ID。 |
| 8 | 开始从 `._message_block` 导入消息 block 相关类型。 |
| 9 | 导入 `TextBlock`。 |
| 10 | 导入 `ToolUseBlock`。 |
| 11 | 导入 `ImageBlock`。 |
| 12 | 导入 `AudioBlock`。 |
| 13 | 导入 `ContentBlock`，作为消息内容的联合类型。 |
| 14 | 导入 `VideoBlock`。 |
| 15 | 导入 `ToolResultBlock`。 |
| 16 | 导入 `ContentBlockTypes`，用于 block 类型参数约束。 |
| 17 | 结束这一组多行导入。 |
| 18 | 从上级 `types` 模块导入 `JSONSerializableObject`，用于约束 `metadata`。 |
| 21 | 定义 `Msg` 类，它是这个文件的核心对象。 |
| 22 | `Msg` 类的文档字符串。 |
| 24 | 开始定义构造函数 `__init__`。 |
| 25 | 构造函数的第一个参数 `self`。 |
| 26 | 声明 `name` 参数，表示发送者名字。 |
| 27 | 声明 `content` 参数，支持字符串或 block 序列。 |
| 28 | 声明 `role` 参数，只允许 `user`、`assistant`、`system`。 |
| 29 | 声明 `metadata` 参数，可选，类型为可 JSON 序列化的字典。 |
| 30 | 声明 `timestamp` 参数，可选。 |
| 31 | 声明 `invocation_id` 参数，可选，用于关联调用链。 |
| 32 | 结束函数签名，并声明返回值为 `None`。 |
| 33 | 构造函数文档字符串开始。 |
| 35 | 文档字符串里开始列出 `Args`。 |
| 36 | 文档里开始说明 `name` 参数。 |
| 37 | 说明 `name` 表示消息发送者名称。 |
| 38 | 文档里开始说明 `content` 参数。 |
| 39 | 说明 `content` 表示消息内容。 |
| 40 | 文档里开始说明 `role` 参数。 |
| 41 | 说明 `role` 表示消息发送者角色。 |
| 42 | 文档里开始说明 `metadata` 参数。 |
| 43 | 说明 `metadata` 可保存结构化输出等附加信息。 |
| 44 | 文档里开始说明 `timestamp` 参数。 |
| 45 | 说明 `timestamp` 是消息创建时间的第一部分。 |
| 46 | 补充说明如果未传入则自动生成时间戳。 |
| 47 | 文档里开始说明 `invocation_id` 参数。 |
| 48 | 说明 `invocation_id` 与 API 调用关联。 |
| 49 | 补充说明这个字段可用于调用上下文追踪。 |
| 50 | 结束构造函数文档字符串。 |
| 52 | 把传入的 `name` 保存到实例属性 `self.name`。 |
| 54 | 开始通过 `assert` 校验 `content` 的运行时类型。 |
| 55 | 指定被校验的对象是 `content`。 |
| 56 | 规定 `content` 只能是 `list` 或 `str`。 |
| 57 | 如果校验失败，抛出断言错误并给出错误信息。 |
| 59 | 把校验通过的 `content` 保存到 `self.content`。 |
| 61 | 断言 `role` 必须在三个允许值之中。 |
| 62 | 把 `role` 保存到 `self.role`。 |
| 64 | 如果 `metadata` 为 `None`，则用空字典代替。 |
| 66 | 通过 `shortuuid.uuid()` 自动生成消息唯一 ID。 |
| 67 | 开始设置 `self.timestamp`。 |
| 68 | 如果传入了 `timestamp` 就直接使用，否则进入自动生成逻辑。 |
| 69 | 开始调用 `datetime.now().strftime(...)` 构造当前时间字符串。 |
| 70 | 指定时间格式为年-月-日 时:分:秒.微秒。 |
| 71 | 截断最后 3 位，只保留毫秒精度。 |
| 72 | 结束时间戳赋值表达式。 |
| 73 | 把 `invocation_id` 保存到实例属性。 |
| 75 | 开始定义 `to_dict()` 方法。 |
| 76 | `to_dict()` 的文档字符串，说明要把消息转成 JSON 字典。 |
| 77 | 返回一个字典对象。 |
| 78 | 将 `id` 写入字典。 |
| 79 | 将 `name` 写入字典。 |
| 80 | 将 `role` 写入字典。 |
| 81 | 将 `content` 写入字典。 |
| 82 | 将 `metadata` 写入字典。 |
| 83 | 将 `timestamp` 写入字典。 |
| 84 | 结束返回字典。 |
| 86 | 使用 `@classmethod`，让 `from_dict` 以类方法形式调用。 |
| 87 | 开始定义 `from_dict(cls, json_data)`。 |
| 88 | `from_dict()` 的文档字符串，说明从字典恢复消息对象。 |
| 89 | 调用类构造器创建新对象，并赋给 `new_obj`。 |
| 90 | 从 `json_data["name"]` 读取发送者名字。 |
| 91 | 从 `json_data["content"]` 读取消息内容。 |
| 92 | 从 `json_data["role"]` 读取角色。 |
| 93 | 尝试从字典读取 `metadata`，没有则传 `None`。 |
| 94 | 尝试从字典读取 `timestamp`，没有则传 `None`。 |
| 95 | 尝试从字典读取 `invocation_id`，没有则传 `None`。 |
| 96 | 结束构造器调用。 |
| 98 | 如果字典里已有 `id`，就覆盖自动生成的 `new_obj.id`。 |
| 99 | 返回恢复后的消息对象。 |
| 101 | 开始定义 `has_content_blocks()` 方法。 |
| 102 | `self` 参数。 |
| 103 | 开始声明 `block_type` 允许的字面量类型。 |
| 104 | 允许 `"text"`。 |
| 105 | 允许 `"tool_use"`。 |
| 106 | 允许 `"tool_result"`。 |
| 107 | 允许 `"image"`。 |
| 108 | 允许 `"audio"`。 |
| 109 | 允许 `"video"`。 |
| 110 | 结束这一组字面量定义。 |
| 111 | 声明 `block_type` 默认为 `None`。 |
| 112 | 声明方法返回布尔值。 |
| 113 | `has_content_blocks()` 的文档字符串开始。 |
| 115 | 文档字符串开始说明参数。 |
| 116 | 说明 `block_type` 类型定义的第一部分。 |
| 117 | 说明 `block_type` 类型定义的第二部分。 |
| 118 | 说明当参数为 `None` 时的行为第一部分。 |
| 119 | 补充说明当参数为 `None` 时表示检查是否存在任意 block。 |
| 120 | 结束方法文档字符串。 |
| 121 | 调用 `get_content_blocks(block_type)`，只要长度大于 0 就返回 `True`。 |
| 123 | 开始定义 `get_text_content()` 方法。 |
| 124 | `get_text_content()` 的文档字符串开始。 |
| 126 | 文档里开始说明参数。 |
| 127 | 开始说明 `separator` 参数。 |
| 128 | 说明 `separator` 用于拼接多个文本 block。 |
| 129 | 说明默认分隔符是换行符。 |
| 131 | 文档里开始说明返回值。 |
| 132 | 声明返回类型是 `str | None`。 |
| 133 | 说明有文本时返回拼接后的字符串。 |
| 134 | 说明无文本时返回 `None`。 |
| 135 | 结束方法文档字符串。 |
| 136 | 如果 `self.content` 本来就是字符串，直接走简单路径。 |
| 137 | 直接返回原始字符串内容。 |
| 139 | 初始化 `gathered_text` 列表，用来收集所有文本 block。 |
| 140 | 遍历 `self.content` 中的每一个 block。 |
| 141 | 只处理 `type == "text"` 的 block。 |
| 142 | 把该文本 block 里的 `text` 字段追加到列表中。 |
| 144 | 如果最终收集到了文本内容，就进入拼接逻辑。 |
| 145 | 使用指定分隔符把所有文本片段拼接成一个字符串返回。 |
| 147 | 如果没有任何文本 block，就返回 `None`。 |
| 149 | 使用 `@overload` 声明 `get_content_blocks` 的第一种重载签名。 |
| 150 | 开始定义第一种重载。 |
| 151 | 第一种重载的 `self` 参数。 |
| 152 | 指定参数传入 `"text"` 时的类型签名。 |
| 153 | 声明此时返回 `Sequence[TextBlock]`。 |
| 154 | 用 `...` 作为仅类型声明的占位实现。 |
| 156 | 第二个 `@overload`，声明 `"tool_use"` 场景。 |
| 157 | 开始定义第二种重载。 |
| 158 | 第二种重载的 `self` 参数。 |
| 159 | 指定参数传入 `"tool_use"`。 |
| 160 | 声明此时返回 `Sequence[ToolUseBlock]`。 |
| 161 | 占位实现。 |
| 163 | 第三个 `@overload`，声明 `"tool_result"` 场景。 |
| 164 | 开始定义第三种重载。 |
| 165 | 第三种重载的 `self` 参数。 |
| 166 | 指定参数传入 `"tool_result"`。 |
| 167 | 声明此时返回 `Sequence[ToolResultBlock]`。 |
| 168 | 占位实现。 |
| 170 | 第四个 `@overload`，声明 `"image"` 场景。 |
| 171 | 开始定义第四种重载。 |
| 172 | 第四种重载的 `self` 参数。 |
| 173 | 指定参数传入 `"image"`。 |
| 174 | 声明此时返回 `Sequence[ImageBlock]`。 |
| 175 | 占位实现。 |
| 177 | 第五个 `@overload`，声明 `"audio"` 场景。 |
| 178 | 开始定义第五种重载。 |
| 179 | 第五种重载的 `self` 参数。 |
| 180 | 指定参数传入 `"audio"`。 |
| 181 | 声明此时返回 `Sequence[AudioBlock]`。 |
| 182 | 占位实现。 |
| 184 | 第六个 `@overload`，声明 `"video"` 场景。 |
| 185 | 开始定义第六种重载。 |
| 186 | 第六种重载的 `self` 参数。 |
| 187 | 指定参数传入 `"video"`。 |
| 188 | 声明此时返回 `Sequence[VideoBlock]`。 |
| 189 | 占位实现。 |
| 191 | 第七个 `@overload`，声明不传类型参数的场景。 |
| 192 | 开始定义第七种重载。 |
| 193 | 第七种重载的 `self` 参数。 |
| 194 | 指定 `block_type` 默认为 `None`。 |
| 195 | 声明这时返回全部 `Sequence[ContentBlock]`。 |
| 196 | 占位实现。 |
| 198 | 开始给出 `get_content_blocks()` 的真实实现。 |
| 199 | 真实实现的 `self` 参数。 |
| 200 | 声明 `block_type` 支持单个类型、类型列表或 `None`。 |
| 201 | 真实实现统一返回 `Sequence[ContentBlock]`。 |
| 202 | 方法文档字符串开始，说明返回 block 格式内容。 |
| 203 | 补充说明如果原始内容是字符串，会自动转换为文本 block。 |
| 205 | 文档里开始说明参数。 |
| 206 | 说明 `block_type` 类型定义的第一部分。 |
| 207 | 继续说明 `block_type` 类型定义。 |
| 208 | 说明 `None` 表示返回所有 block。 |
| 209 | 结束参数说明。 |
| 211 | 文档里开始说明返回值。 |
| 212 | 声明返回值类型说明。 |
| 213 | 说明返回的是内容 block 列表。 |
| 214 | 结束方法文档字符串。 |
| 215 | 初始化本地变量 `blocks` 为空列表。 |
| 216 | 如果消息内容当前是字符串，则需要先做归一化。 |
| 217 | 开始向 `blocks` 里追加转换后的文本 block。 |
| 218 | 把字符串内容包装成 `TextBlock(type="text", text=self.content)`。 |
| 219 | 结束追加操作。 |
| 220 | 如果消息内容本身不是字符串，就进入 `else` 分支。 |
| 221 | 直接使用已有 block 列表；若为空则退回空列表。 |
| 223 | 如果 `block_type` 是单个字符串，就按单一类型过滤。 |
| 224 | 使用列表推导式筛选出 `type` 与目标值相同的 block。 |
| 226 | 如果 `block_type` 是列表，就按多类型过滤。 |
| 227 | 使用列表推导式筛选出 `type` 在目标列表中的 block。 |
| 229 | 返回处理后的 block 列表。 |
| 231 | 开始定义 `__repr__()` 方法。 |
| 232 | `__repr__()` 的文档字符串。 |
| 233 | 开始构造字符串表示。 |
| 234 | 在结果字符串中写入 `id` 字段。 |
| 235 | 在结果字符串中写入 `name` 字段。 |
| 236 | 在结果字符串中写入 `content` 的 `repr` 表达。 |
| 237 | 在结果字符串中写入 `role` 字段。 |
| 238 | 在结果字符串中写入 `metadata` 的 `repr` 表达。 |
| 239 | 在结果字符串中写入 `timestamp`。 |
| 240 | 在结果字符串中写入 `invocation_id`。 |
| 241 | 结束整个字符串拼接并返回。 |

## 9. 模块总结

`src/agentscope/message` 这个目录虽然小，但设计很完整，结构也很适合做
源码讲解视频。

如果用一句话概括三个文件：

- `_message_block.py` 定义“消息内容的结构标准”；
- `_message_base.py` 定义“消息对象的行为和生命周期”；
- `__init__.py` 定义“外部如何使用这套能力”。

如果用一句话概括整个模块：

> 它把 AgentScope 里的文本、多模态内容、工具调用、工具结果都统一进了
> 一套消息协议。

## 10. 录视频时可直接复述的结尾

可以直接用下面这段做视频收尾：

> `message` 模块的代码量不大，但它承担的是 AgentScope 里非常底层的协议
> 角色。上层的 agent、tool、formatter、rag 都要依赖这套消息结构。
> 它的设计重点不在复杂算法，而在于把消息抽象得足够统一、足够清晰，
> 既能表达简单文本，也能表达多模态和工具调用流程。这也是为什么这个
> 目录虽然只有 3 个文件，却在整个框架里非常关键。
