# 移动端研发效能革命：AI 辅助 Android 开发实战指南

## 背景

在 Android 开发中，团队会消耗大量时间在：

- 工程初始化
- 样板代码
- API 模型同步
- Mock 联调
- Debug
- Release Notes
- Code Review

本项目旨在总结一套已经能够稳定落地的 AI 辅助研发实践，帮助团队提升交付质量与开发效率。

---

## 文档目录

### 1. 工程冷启动 (Project Bootstrap)
- Android 工程初始化与 Gradle 规范
- AI 样板代码生成与分层架构
- 目录与包结构规范

👉 [查看文档](./01-project-bootstrap/README.md)

---

### 2. API 契约驱动 (API Contract)
- OpenAPI 模型生成
- Mock 联调策略
- 客户端模型一致性保障
- 异常场景测试

👉 [查看文档](./02-api-contract/README.md)

---

### 3. PRD 转研发任务 (PRD to Task)
- AI 驱动的需求分析
- 平台差异识别
- Mermaid 时序图与架构设计
- 细粒度 Task 拆解

👉 [查看文档](./03-prd-to-task/README.md)

---

### 4. UI 开发 (UI Development)
- Jetpack Compose AI 实践
- 状态管理与 UDF
- Figma to Code 流程

👉 [查看文档](./04-ui-development/README.md)

---

### 5. 调试与性能 (Debug & Performance)
- 崩溃堆栈分析
- 性能瓶颈优化
- 日志分析规范
- 异常处理最佳实践

👉 [查看文档](./05-debug-and-performance/README.md)

---

### 6. 测试与 CI (Testing & CI)
- 单元测试生成
- GitHub Actions / GitLab CI 自动化
- Fastlane 自动化发布
- AI 生成 Release Notes

👉 [查看文档](./06-testing-and-ci/README.md)

---

### 7. 团队协同 (Team Collaboration)
- AI 辅助 Code Review
- 提交规范与 Git 工作流
- 代码风格统一 (Code Style)
- AI 使用边界与准则

👉 [查看文档](./07-team-collaboration/README.md)

---

### 8. Prompt 资产库 (Prompt Library)
- 常用开发 Prompt 模板
- 架构设计 Prompt
- Review & Debug Prompt

👉 [查看文档](./08-prompt-library/README.md)

---

## 推荐阅读方式

1. **新人入职：** 优先阅读 [01-工程冷启动](./01-project-bootstrap/README.md) 和 [07-团队协同](./07-team-collaboration/README.md)。
2. **日常开发：** 查阅 [08-Prompt 资产库](./08-prompt-library/README.md) 获取高效指令。
3. **技术选型：** 参考各章节的 Best Practice。

---

## 历史文档 (Legacy Documents)

为了保持连续性，原本的单点规范文档已移至 [legacy 目录](./legacy/)：
- [Android 开发规范与 AI 指南 (原主文档)](./legacy/Android%20项目开发规范与%20AI%20代码生成指南%20(KMP-Ready).md)
- [Android Build Gradle 管理规范](./legacy/Android_Build_Gradle_管理规范.md)
- [Android Code Style 规范](./legacy/Android_Code_Style_规范.md)

---

## 适用对象
- Android 工程师
- Tech Lead / 架构师
- AI Coding 实践团队
