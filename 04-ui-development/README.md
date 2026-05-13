# 04-UI 开发 (UI Development)

UI 是最耗时且样板代码最多的部分。AI 可以极大地加速这个过程。

## 核心内容

### 1. Jetpack Compose AI 实践
从 UI 草图或描述直接生成 Compose 代码。
👉 [Compose 生成指南](./compose-ai.md)

### 2. 状态管理与 UDF
AI 辅助编写 ViewModel 状态流与 Action 处理逻辑。
👉 [状态管理实践](./state-management.md)

### 3. Figma to Code
如何利用插件或 AI 视觉模型快速转换设计稿。
👉 [Figma 转换工作流](./figma-to-code.md)

---

## 最佳实践摘要

- **布局扁平化：** 要求 AI 避免过度嵌套。
- **组件化：** 提示 AI 将 UI 拆分为小型的、可复用的 Composable 函数。
- **预览支持：** 始终让 AI 生成对应的 `@Preview` 代码。
