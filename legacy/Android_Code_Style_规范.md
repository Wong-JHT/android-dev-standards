# Android 项目代码风格规范 (Android Code Style)

本规范主要参考 [Google 官方 Kotlin 编码规范](https://developer.android.com/kotlin/style-guide)，旨在统一团队代码风格，提升代码可读性与可维护性。

---

## 1. 命名规范 (Naming Conventions)

### 1.1 包名与目录 (Packages & Directories)
* **规则：** 全小写，且单词之间**不要**使用下划线。
* **示例：** `com.project.app.network` (正确) / `com.project.app.net_work` (错误)。

### 1.2 类与接口 (Classes & Interfaces)
* **规则：** 使用 **大驼峰命名法 (PascalCase)**。
* **示例：** `class UserProfile`, `interface DataRepository`。

### 1.3 方法与变量 (Methods & Variables)
* **规则：** 使用 **小驼峰命名法 (camelCase)**。
* **示例：** `val userName: String`, `fun fetchUserData()`。

### 1.4 常量 (Constants)
* **规则：** `const val` 或具有顶层/伴生对象作用域且无自定义 `get()` 的深度不可变数据，必须使用 **全大写下划线命名法 (UPPER_SNAKE_CASE)**。
* **示例：** `const val MAX_RETRY_COUNT = 3`

### 1.5 Compose 命名规范 (Jetpack Compose)
* **返回 `Unit` 的可组合函数：** 如果 Composable 充当一个 UI 节点（返回 Unit），必须使用 **大驼峰命名法 (PascalCase)**。
    * 示例：`@Composable fun UserProfileScreen()`
* **返回值的可组合函数：** 如果 Composable 返回某个值且不生成 UI 节点，则使用 **小驼峰命名法 (camelCase)**。
    * 示例：`@Composable fun rememberUiState(): UiState`

---

## 2. 格式化与排版 (Formatting)

建议在项目中引入 **Ktlint** 或 **Ktfmt** 作为自动化格式化工具（推荐使用 Spotless 插件配置），以减少人为格式审查的成本。

### 2.1 缩进与换行
* 使用 **4 个空格**进行缩进。禁止使用 Tab。
* 链式调用（Chain Calls）长度超过一行时，必须换行，且每个后续方法独占一行并缩进一层。

### 2.2 括号与大括号
* 大括号应与控制结构/方法声明位于同一行（K&R 风格）。
* 单行 `if` 表达式原则上可以不加括号，但若涉及复杂的 else 逻辑，建议加上大括号。

```kotlin
// 正确
if (isReady) {
    doSomething()
} else {
    doOtherThing()
}

// 单行表达式 (正确)
val message = if (isError) "Error" else "Success"
```

---

## 3. Kotlin 语言特性最佳实践

### 3.1 不可变性优先 (Immutability)
* 优先使用 `val` 而非 `var`。只有在变量必须在其生命周期内被重新赋值时，才使用 `var`。
* 对于集合，优先暴露只读集合（例如：内部使用 `MutableList`，外部暴露为 `List`）。

### 3.2 空安全 (Null Safety)
* 绝不滥用 `!!` 操作符，这是导致 NullPointerException 的罪魁祸首。
* 使用安全调用 `?.` 和 Elvis 操作符 `?:` 来处理可空性。

```kotlin
// 错误
val length = text!!.length

// 正确
val length = text?.length ?: 0
```

### 3.3 数据类与密封类 (Data Classes & Sealed Classes)
* 对于承载数据的模型（如 DTO，Domain Entity，UI State），优先使用 `data class` 以自动获得 `equals()`, `hashCode()`, `toString()`, 和 `copy()` 方法。
* 对于有限状态或受限的类层级体系（如 UI 状态：Loading, Success, Error），优先使用 `sealed class` 或 `sealed interface`，配合 `when` 表达式进行穷举校验。

### 3.4 扩展函数 (Extension Functions)
* 鼓励使用扩展函数来丰富类的功能，特别是第三方库类或平台类库。
* 不要滥用扩展函数在同一个类上构建深度的逻辑，扩展函数应保持“工具函数”的纯粹性。

---

## 4. Android 特有规范

### 4.1 资源命名 (XML Resources)
尽管全面推行 Compose，但在维护 XML 资源时，必须遵循特定前缀命名以示区分：
* **布局文件 (Layout)：** `activity_main.xml`, `fragment_profile.xml`, `item_user.xml`
* **字符串 (String)：** `module_action_description` (例：`auth_btn_login`)
* **图片 (Drawable)：** `ic_action_name` (图标), `bg_shape_name` (背景)

### 4.2 避免内存泄漏 (Memory Leaks)
* 永远不要在 ViewModel 中持有 Context、Activity、View 或 Drawable 的强引用。
* 如必须使用 Context（如获取系统服务或资源），请注入/传入 `ApplicationContext`，或者在使用 `ViewModel` 时继承 `AndroidViewModel`。
* 合理管理 Coroutine Scope。在 ViewModel 中必须使用 `viewModelScope`，在 UI（Fragment/Activity）中使用 `lifecycleScope`，确保协程随生命周期自动取消。

### 4.3 Log 输出
* 不要直接使用 `android.util.Log`。建议使用 Timber 或项目自定义的封装 Log 库，以便在 release 版本中一键关闭或重定向日志输出至远程服务。
