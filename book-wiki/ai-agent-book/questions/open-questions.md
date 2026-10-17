# 未解问题

## 第 1 章

1. 当 Agent 已绑定某个本地工具、但运行时没有其代码实现时，ArcFrame 应如何判定并处理？
2. 如果工具定义被错误地暴露给模型，但执行实现缺失，模型调用后会产生什么运行时行为？
3. NVIDIA 的 `deepseek-ai/deepseek-v4-flash` 是否兼容实验 1-1 所需的 Chat Completions 与 Tool Calling？

## 已解答

1. 若无代码实现的工具 Schema 被错误暴露给模型，失败发生在宿主实际分派、执行该工具时。
