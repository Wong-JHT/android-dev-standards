# 状态管理与 UDF (单向数据流)

现代移动端开发推荐遵循 UDF（Unidirectional Data Flow，单向数据流）原则。所有与 UI 的数据流向应当是单向的，UI 不能直接修改 State，而是抛出 Intent/Action 给 ViewModel 处理。

## 1. 核心模型设计

```kotlin
data class MyScreenUiState(
    val isLoading: Boolean = false,
    val data: MyData? = null,
    val errorMessage: String? = null
)

sealed interface MyScreenUiAction {
    object Refresh : MyScreenUiAction
    data class OnItemClick(val itemId: String) : MyScreenUiAction
}
```

## 2. 结合 AI 的开发姿势

如果在 ViewModel 中需要管理多个并行的网络请求并合并为最终的 `UiState`，AI 能够快速帮你写出基于 `combine` 或 `zip` 的 Flow 逻辑。

### Prompt 示例

```text
在我的 ViewModel 中，我有三个数据源的 Flow：
1. `val userFlow: Flow<User>`
2. `val settingsFlow: Flow<Settings>`
3. `val notificationsFlow: Flow<List<Notification>>`

请帮我使用 Kotlin Coroutines 的 `combine` 操作符，将这三个 Flow 组合成一个 `StateFlow<DashboardUiState>`。
DashboardUiState 的定义包含了这三个实体的数据域以及一个整体的 isLoading 状态。请注意处理异常和初始状态（SharingStarted.WhileSubscribed）。
```
