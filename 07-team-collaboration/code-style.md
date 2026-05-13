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

### 1.5 UI 框架命名 (UI Framework Conventions)

#### Kotlin / Jetpack Compose
* **返回 `Unit` 的 Composable：** 如果充当 UI 节点，必须使用 **大驼峰命名法 (PascalCase)**。
    * 示例：`@Composable fun UserProfileScreen()`
* **返回值的 Composable：** 如果返回某个值且不生成 UI 节点，使用 **小驼峰命名法 (camelCase)**。
    * 示例：`@Composable fun rememberUiState(): UiState`
* **事件处理 Composable：** 接受 lambda 参数（如 `onClick`）的 Composable 也使用小驼峰命名。
    * 示例：`@Composable fun UserCard(onClick: () -> Unit)`

#### XML View System (Legacy)
* **布局文件命名：** 采用 **前缀 + 下划线 + 功能描述**
    * Activity 布局：`activity_<feature>.xml`（如 `activity_main.xml`）
    * Fragment 布局：`fragment_<feature>.xml`（如 `fragment_profile.xml`）
    * List Item：`item_<feature>.xml`（如 `item_user.xml`）
    * Dialog：`dialog_<feature>.xml`
    * Include 布局：`layout_<component>.xml`（如 `layout_toolbar.xml`）

* **ID 命名：** 使用 **小驼峰命名法**，格式为 `<视图类型>_<功能描述>`
    * `android:id="@+id/btn_submit"`
    * `android:id="@+id/tv_user_name"`
    * `android:id="@+id/et_input_field"`
    * `android:id="@+id/rv_user_list"`

* **视图类型前缀：**
    | 视图类型 | 前缀 | 示例 |
    |---------|------|------|
    | TextView | `tv_` | `tv_title`, `tv_error_message` |
    | EditText | `et_` | `et_username`, `et_password` |
    | Button | `btn_` | `btn_submit`, `btn_cancel` |
    | ImageView | `iv_` | `iv_avatar`, `iv_icon` |
    | RecyclerView | `rv_` | `rv_user_list` |
    | ConstraintLayout | `root_` 或无前缀 | `root_container` |
    | View | `view_` | `view_divider`, `view_loading` |

* **字符串资源命名：** 使用 **下划线分隔的小写字母**
    * 按钮文字：`btn_<action>`（如 `btn_login`）
    * 标题：`title_<screen>`（如 `title_profile`）
    * 错误提示：`error_<field>`（如 `error_username_empty`）

## 2. 代码质量与尺寸限制 (Code Quality)

### 2.1 重复代码治理 (DRY Principle)
*   **严格禁止重复代码：** 绝对不允许 Copy-Paste 式的重复代码。任何在多处出现的相似或相同的逻辑片段，必须抽离为独立的函数或扩展函数进行复用。

### 2.2 长度建议
*   **函数长度：** 建议控制在 50 行以内。超出时请考虑拆分。
*   **文件长度：** 建议控制在 500 行以内。长文件建议根据职责拆分（如抽离 UI 组件、扩展函数等）。

---

## 3. 格式化与排版 (Formatting)

建议在项目中引入 **Ktlint** 或 **Ktfmt** 作为自动化格式化工具（推荐使用 Spotless 插件配置），以减少人为格式审查的成本。

### 3.1 缩进与换行
* 使用 **4 个空格**进行缩进。禁止使用 Tab。
* 链式调用（Chain Calls）长度超过一行时，必须换行，且每个后续方法独占一行并缩进一层。
* 建议 **行宽限制 120 字符**（Google 规范推荐）。

### 3.2 括号与大括号
* 大括号应与控制结构/方法声明位于同一行（K&R 风格）。
* 单行 `if` 表达式原则上可以不加括号，但若涉及复杂的 else 逻辑，建议加上大括号。

### 3.3 Import 排序
* 推荐按以下顺序分组，并使用 Ktlint 自动处理：
    1. `android.*`
    2. `com.*`（第三方库）
    3. `kotlin.*`
    4. `javax.*` / `java.*`
    5. 其他库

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
* 不要滥用扩展函数在同一个类上构建深度的逻辑，扩展函数应保持"工具函数"的纯粹性。

### 3.5 Scope Functions
* `let`：用于对可空对象执行操作并返回结果。
* `run`：在对象上下文中执行代码块并返回结果。
* `also`：用于对对象执行附加操作（如日志打印）。
* 避免嵌套使用多个 Scope Functions，降低可读性。

### 3.6 异常处理
* 不要使用 `try-catch` 吞掉异常，建议统一日志记录后重新抛出。
* 推荐使用 `runCatching` 替代传统 try-catch。

```kotlin
// 错误
try {
    doSomething()
} catch (e: Exception) {
    // 吞掉异常
}

// 正确
runCatching { doSomething() }
    .onFailure { logger.e("Error", it) }
    .getOrNull()
```

---

## 4. Android 架构规范 (Android Architecture)

### 4.1 ViewModel 规范
* **禁止持有强引用：** 不要在 ViewModel 中持有 Context、Activity、View 或 Drawable 的强引用。
* **Context 使用：** 如必须使用 Context，注入 `ApplicationContext`，或继承 `AndroidViewModel`。
* **状态保存：** 使用 `SavedStateHandle` 保存和恢复状态，支持进程被系统杀死后恢复。
* **状态暴露：** 推荐使用 `StateFlow` 或 `MutableStateFlow` 暴露 UI 状态，避免使用 `LiveData`（尤其在 Compose 中）。

### 4.2 协程与线程 (Coroutines & Threads)
* **Scope 管理：**
    * ViewModel 中使用 `viewModelScope`
    * UI 层（Fragment/Activity）中使用 `lifecycleScope`
    * 确保协程随生命周期自动取消
* **Dispatcher 使用：**
    * UI 操作使用 `Dispatchers.Main`（Compose 中默认）
    * IO 操作使用 `Dispatchers.IO`
    * CPU 密集型操作使用 `Dispatchers.Default`
    * 禁止在 `Dispatchers.Main` 上执行阻塞操作

### 4.3 内存泄漏防护 (Memory Leaks)
* 避免在非生命周期范围内持有对象引用。
* 使用 `WeakReference` 处理必须持有生命周期外对象的情况。
* 及时清理协程、Listener 和回调。

---

## 5. 资源与样式 (Resources & Styles)

### 5.1 字符串资源 (Strings)
* 禁止在代码或布局中硬编码字符串，必须使用 `@string/` 引用。
* 命名格式：`<前缀>_<功能描述>`（下划线分隔小写字母）。

### 5.2 颜色与尺寸 (Colors & Dimensions)
* **颜色：** 统一在 `colors.xml` 中管理，使用 `color_<用途>` 命名（如 `color_primary`）。
* **尺寸：** 统一在 `dimens.xml` 中管理，使用 `dimen_<功能>` 命名（如 `dimen_spacing_normal`）。
* 禁止在布局中硬编码颜色值或尺寸值。

### 5.3 样式与主题 (Styles & Themes)
* 使用 `parent` 属性继承 Android 主题或自定义基样式。
* 支持深色模式时，使用 `DayNight` 主题，通过 `?attr/colorPrimary` 等属性引用颜色。

### 5.4 图片资源 (Drawables)
* 图标使用 `ic_<功能>` 命名（如 `ic_action_name`）。
* 背景使用 `bg_<功能>` 命名（如 `bg_shape_name`）。
* 推荐使用 **WebP** 格式以减少 APK 体积。
* 为不同分辨率提供对应密度的资源（`mdpi`/`hdpi`/`xhdpi`/`xxhdpi`/`xxxhdpi`）。

---

## 6. XML View 布局规范 (Layouts)

### 6.1 布局结构
* **根布局：** 优先使用 `ConstraintLayout`，避免嵌套过深（层级控制在 3 层以内）。
* **复用布局：** 使用 `<include>` 标签抽取重复布局，被抽取的布局文件使用 `layout_*` 前缀命名。
* **Merge 标签：** 被 `<include>` 的根布局使用 `<merge>` 标签，避免额外嵌套层级。

### 6.2 性能规范
* **避免过度绘制：** 检查并优化布局层级，使用 Android Studio Layout Inspector 检测。
* **延迟加载：** 使用 `android:visibility="gone"` 而非手动控制显示/隐藏。
* **硬件加速：** 合理使用 `android:layerType="hardware"` 提升自定义 View 绘制性能。

### 6.3 常用属性规范
```xml
<!-- 统一使用 DP 和 SP -->
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:textSize="@dimen/text_size_body"
android:padding="@dimen/spacing_normal"

<!-- 颜色引用（禁止硬编码） -->
android:textColor="@color/text_primary"
android:background="@color/background_card"

<!-- 字符串引用（禁止硬编码） -->
android:text="@string/btn_confirm"
android:hint="@string/et_username_hint"
```

---

## 7. 日志规范 (Logging)

* 不要直接使用 `android.util.Log`。建议使用 **Timber** 或项目自定义的封装 Log 库。
* 优势：可在 release 版本中一键关闭或重定向日志输出至远程服务。
* 日志级别：`DEBUG`（开发调试）、`INFO`（重要流程）、`WARN`（潜在问题）、`ERROR`（异常错误）。
