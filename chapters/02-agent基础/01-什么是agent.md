# 什么是 Agent

## 这个问题

"Agent"这个词现在是技术圈最高频的词之一。AI Agent、Agent 框架、Agent 编排、Multi-Agent……但如果我们把 PPT 关掉、把营销话术拿掉，问一个最简单的问题：

**Agent 到底是什么？LLM 就是 Agent 吗？**

不是。LLM（Large Language Model，大语言模型）是 Agent 的一环，但 LLM 本身不是 Agent。

## 拆开来看

Agent 这个词来自拉丁语 *agere*，意思是"去做、去驱动"。在计算机科学里，Agent 是一个经典概念——Russell 和 Norvig 在《人工智能：一种现代方法》里给出了一个最简洁的定义：

> Agent 是任何能够通过**传感器**感知环境、并通过**执行器**对环境施加影响的实体。

翻译成工程师的语言，Agent = 三个环节的循环：

```
感知环境（Perceive） → 做出决策（Decide） → 执行行动（Act） → 回到感知
```

我们把这个循环拆开来看：

### 1. 感知环境（Perceive）

Agent 需要知道自己在哪、周围发生了什么。感知的来源可能是：

- 一段文本（用户输入的消息）
- 一组工具的描述（"我能用这些函数"）
- 上一步执行的结果（"刚才调用 API 返回了什么"）
- 环境状态（"当前有哪些文件""系统时间是什么"）

这些信息汇成 Agent 的**上下文（Context）**。

### 2. 做出决策（Decide）

拿到上下文之后，Agent 需要决定下一步做什么。这里的"决策"不一定是宏伟的战略——大多数时候它就是："我需要调用哪个工具？参数是什么？"或者"我已经有答案了，直接回复用户。"

这是 LLM 主要发挥作用的环节。但注意——LLM 只是决策的**一种实现方式**。你可以用规则引擎、用强化学习模型、用规划算法，也可以组合它们。Agent 的核心能力是"做决定"，不是"用 LLM"。

### 3. 执行行动（Act）

决定了做什么，下一步就是真的去做。行动可能是：

- 调用一个函数（`search_files("*.go")`）
- 执行一段 shell 命令（`ls /tmp/sandbox/`）
- 回复一条消息给用户
- 修改一个文件

行动的结果会变成新的感知信息，进入下一轮循环。

## 一个最小 Agent 长什么样

下面是一个最简化的 Agent 循环（伪代码），帮你建立具体印象：

```python
context = get_user_request()  # 初始上下文

while not done:
    decision = llm.generate(context)  # 做决策：调用工具 or 回复用户

    if decision.is_final_answer():
        return decision.content

    result = execute_tool(decision.tool_name, decision.parameters)
    context.append(f"调用 {decision.tool_name}，返回：{result}")
```

这就是一个 Agent 的核心骨架——约 10 行代码。真正的 Agent 系统会在这个骨架上加很多东西（错误重试、并行调用、结果校验、上下文裁剪等等），但循环本身就这么简单。

## 那"Agent 基础设施"是什么

你看上面的伪代码——Agent 的核心逻辑其实很薄。LLM 的推理、工具的定义和调用、上下文的拼接裁剪——这些是属于 Agent **本身**的问题。

但我们这本书的重点不在这里。我们要解决的是一个更深的问题：

**`execute_tool()` 这一步，代码实际上跑在哪？**

如果 Agent 决定执行 `rm -rf /`，谁来拦住它？如果 Agent 同时来了 1000 个请求，谁来排队？如果 Agent 跑了 30 秒还没停，谁来杀死它？

这些不是 Agent 逻辑的问题。这些是 Agent **运行环境**的问题。

而运行环境，就是这本书的主角——Agent 基础设施。

## 小结

Agent 的核心是"感知→决策→行动"的循环。LLM 负责决策环节，但 Agent 不等于 LLM。这个循环本身很简单，复杂的是支撑它运行的底层环境。下一节我们来看：为什么这个环境的需求，和传统程序运行环境完全不同。
