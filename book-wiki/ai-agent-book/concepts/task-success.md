# 运行结束与任务完成

## 一句话定义

一次 Agent Run 的停止、`[DONE]` 或框架 `completed` 状态，只证明运行结束；任务完成需要用户目标对应的可检查业务结果。

## 数据分析例子

“分析数据集并找异常”不能只输出“我将查询数据”。至少需要真实工具结果、基于结果的异常判断，以及字段、比例、阈值或记录等可核查证据。

## ArcFrame 含义

SSE 正常结束与 Run 状态成功不足以证明业务成功。Trace、工具结果、最终产物和任务级验证应分别保留。

## 关联

- [[react-loop]]
- [[tool-availability]]
- [[../cases/experiment-1-1-ablation-glm52-case1]]
