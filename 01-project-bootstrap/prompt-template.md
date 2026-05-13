# AI 辅助样板代码生成 Prompt 模板

在日常开发中，我们可以利用 AI 快速生成具有高度一致性的样板代码（Boilerplate）。以下是一些常用的 Prompt 模板，供大家在编写新功能时直接使用。

## 1. 生成 Repository 与 UseCase

**Prompt:**

```text
作为一位资深 Android 架构师，请帮我生成以下 Clean Architecture 相关的样板代码：

背景：
我现在需要开发一个名为 "[功能名称，例如：User Profile]" 的功能。

要求：
1. 采用 Kotlin 语言。
2. 生成一个名为 `[实体名]Repository` 的接口（Interface），包含至少两个常用方法（例如获取详情、更新数据），并返回 Kotlin `Result` 类型或者使用 `Flow`。
3. 生成该接口的实现类 `[实体名]RepositoryImpl`，内部可以通过构造函数注入 `[实体名]RemoteDataSource` 或 `[实体名]LocalDataSource`。
4. 生成对应的 UseCase，例如 `Get[实体名]UseCase` 和 `Update[实体名]UseCase`，内部调用上述 Repository。
5. 使用 Hilt / Dagger 进行依赖注入（添加相应的 @Inject 和 @Module 绑定）。
6. 请附带必要的注释，代码风格需符合 Android 官方推荐的协程最佳实践。
```

## 2. 生成 ViewModel 与 UI State

**Prompt:**

```text
作为一位资深 Android 工程师，请帮我基于 MVVM 架构生成一个 ViewModel 及对应的 UI State。

背景：
功能模块为 "[功能名称]"。

要求：
1. 使用 Kotlin 语言，继承自 Android 的 `ViewModel`。
2. 使用 `StateFlow` 或 `SharedFlow` 来管理 UI 状态（UI State）和单次事件（UI Event）。
3. 定义一个 Sealed Class / Interface 作为 UI State，包含 Loading, Success(附带数据), Error 等状态。
4. 定义一个 Sealed Class 作为 UI Action/Intent，用于接收来自 UI 层的用户操作。
5. 构造函数中注入 `[实体名]UseCase`（请使用 @HiltViewModel 和 @Inject）。
6. 包含一个处理网络请求或数据获取的协程方法（使用 `viewModelScope.launch`），并在其中处理加载态和异常态。
```

## 3. 生成基于 Jetpack Compose 的 UI 骨架

**Prompt:**

```text
请帮我生成一个基于 Jetpack Compose 的 UI 页面骨架。

要求：
1. 函数名为 `[页面名称]Screen`。
2. 接收一个 UI State 作为参数，并根据 State（Loading, Success, Error）展示不同的 UI（例如：CircularProgressIndicator, 列表/详情内容, 错误提示及重试按钮）。
3. 使用 `Scaffold` 组件，包含一个简单的 TopAppBar。
4. 代码需遵循 Material Design 3 规范。
5. 拆分出状态提取的 Wrapper Composable 和负责无状态渲染的 Stateless Composable，以便于 UI Preview 预览。
6. 提供一个带 `@Preview` 注解的预览函数。
```

## 使用建议

1. **提供具体上下文**：在使用上述模板时，将方括号 `[...]` 中的内容替换为你当前项目的实际命名。如果你能提供现成的 Entity 数据类代码给 AI，生成的代码将更加精准。
2. **审查生成的代码**：AI 生成的代码可能在细微的依赖版本或 API 上有所偏差，请确保导入的包路径和项目实际一致（特别是 Hilt 和 Coroutines 的包）。
