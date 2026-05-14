# 细粒度 Task 拆解 (Task Breakdown)

将一个 Epic 或较大的 Story 拆解为细粒度的 Sub-tasks，有助于更准确地预估工时、便于并行开发以及代码审查。AI 非常适合这种结构化的拆解工作。

## 1. 拆解原则

- **独立性**：每个 Task 尽量可以独立提交代码（PR/MR）。
- **可测试**：每个 Task 完成后，可以通过单元测试或阶段性的 UI 测试进行验证。
- **纵向还是横向**：通常推荐“按层”（UI, ViewModel, Repository）进行拆分，或者“按小功能链路”（纵向切片）拆分。

## 2. Task 拆解 Prompt

```text
作为移动端资深架构师，请帮我把下面这个需求拆解成可执行的细粒度开发任务（Jira Sub-tasks）。

需求描述：
{粘贴需求或用户故事}

当前架构基座：Android (MVVM + Clean Architecture + Jetpack Compose)

要求：
1. 将任务按模块或分层划分为若干组（如 Data Layer, Domain Layer, UI Layer, Integration & Testing）。
2. 为每个 Task 提供一个清晰的标题和一段简短的内容描述（说明这个 Task 要产出什么代码/组件）。
3. 如果任务间有依赖顺序，请标明。
4. 提供每个任务大致的相对复杂度评估（如 S, M, L）。
```

## 3. 示例产出

- **Data Layer**：实现 `UserRepository` 及相关的 Retrofit Api Service。
- **Domain Layer**：创建 `LoginUseCase` 并编写相应的单元测试。
- **UI Layer**：使用 Compose 实现 `LoginScreen` 的静态 UI。
- **Integration**：连接 ViewModel 与 UI State，完成整个数据链路的对接和联调。
