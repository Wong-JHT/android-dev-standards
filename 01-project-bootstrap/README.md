# 01-工程冷启动 (Project Bootstrap)

本章节涵盖了从零开始创建一个移动端项目时的 AI 辅助实践与工程规范。

## 核心内容

### 1. Android 工程初始化与 Gradle 规范
统一的构建配置是项目稳定性的基石。我们强制使用 Version Catalog (`libs.versions.toml`) 并采用约定插件 (Convention Plugins) 来复用构建逻辑。

👉 [查看 Android 规范](./android-bootstrap.md) | [Gradle 管理规范](./gradle-standard.md)

### 2. 分层架构与目录结构
采用 MVVM + Clean Architecture 思想，并为 KMP (Kotlin Multiplatform) 迁移做好了务实准备。

👉 [查看架构规范](../07-team-collaboration/README.md#架构设计)

### 3. AI 辅助样板代码生成
通过预设的 Prompt 模板，快速生成 Repository, UseCase, ViewModel 等样板代码。

👉 [Prompt 示例](./prompt-template.md)

---

## 最佳实践摘要

- **依赖管理：** 必须使用 `libs.versions.toml`。
- **架构分层：** 遵循 Domain 层纯 Kotlin 原则。
- **代码生成：** 使用 AI 生成 DI (Hilt) 绑定代码。
