# 实验 1-2：离线 ReAct 轨迹

## 运行

```powershell
cd D:\Develop\WorkSpace\ai-agent-book\chapter1\web-search-agent
..\..\.venv\Scripts\python.exe main.py --provider offline-demo
```

## 观察到的轨迹

1. 模型判断需要查找 Moonshot Context Caching 的官方说明。
2. 第一次 `web_search` 返回定义和基本作用。
3. 模型依据该观察判断适用场景仍不充分，再发起第二次搜索。
4. 第二次观察补充适用场景、计费和延迟信息。
5. 模型综合两次观察后生成最终回答。

## 用户理解

- 行动是两次工具调用：先查定义，再查适用场景与计费。
- 观察为后续推理提供依据，也帮助判断信息是否已足够回答用户问题。
- 没有观察可能使 Agent 在未满足用户意图时过早结束。

## 边界

输出是离线示例，不能当作真实搜索结果或真实 Provider 工具调用证据。
