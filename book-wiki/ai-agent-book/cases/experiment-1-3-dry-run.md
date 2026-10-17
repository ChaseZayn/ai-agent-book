# 实验 1-3：Responses API 请求体检查

## 已观察到的请求契约

- 模型：默认 dry-run 使用 `gpt-5.6-sol`，仅用于展示请求结构。
- 接口形态：Responses API。
- 托管工具：`web_search`、`code_interpreter`。
- 工具选择：`tool_choice=auto`，由模型决定调用时机与次数。
- 验证规则：定量结论需要真实完成的 `code_interpreter_call`，不能以文字自述代替。

## 当前边界

Dry-run 不会联网，也不会证明任何 Provider 支持 `/responses`、托管搜索或托管代码执行。

## 自定义端点配置结论

代码允许 `--backend openai` 配合 `OPENAI_BASE_URL` 将同一 Responses 请求格式发送到自定义 `/v1` 端点。模型可由 `MODEL_NAME=glm-5.2` 设置。是否接受该请求体以及是否真正运行两个托管工具，必须通过真实调用观察 Provider 返回项。

## 当前真实调用状态

对自定义端点的完整请求返回空正文 `http_error`，尚未进入模型或工具执行阶段。需要先检查最小 `/responses` 请求的 HTTP 状态码和原始响应，再判断该端点是否支持本实验。

最小、无工具的 `POST /responses` 诊断随后返回 HTTP 502。该状态说明自定义网关未能从上游获得有效响应，不能据此评价模型或托管工具能力；当前端点不适用于本实验的真实运行。
