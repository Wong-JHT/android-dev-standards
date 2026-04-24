# Android 项目开发规范与 AI 代码生成指南 (Pragmatic & KMP-Ready)

> **[AI 指令集 / System Prompt]**
> 作为 AI 编程助手，在为此项目生成、重构或审查代码时，必须参考本规范作为核心指导原则。
> **核心设计哲学：** 务实的架构分层，UI 平台原生实现 (Native UI)，为未来的 KMP 迁移预留空间，避免过度设计。

---

## 1. 核心架构设计 (Architecture)

采用 **MVVM (Model-View-ViewModel)** 结合 **Clean Architecture** 思想。

### 1.1 分层职责
* **View 层 (原生 UI):** * 负责 UI 展示和交互逻辑。原则上不包含业务判断。
    * 支持 Android 原生开发，优先使用 XML (ViewBinding) 或 Jetpack Compose。
* **ViewModel 层 (逻辑中转):** * 负责管理 UI 状态 (State) 和响应用户意图 (Action/Intent)。
* **Domain 层 (业务核心):** * 负责定义业务实体与用例。
    * **务实 KMP 原则：** 尽量保持纯 Kotlin。针对涉及底层硬件（如 BLE、传感器）的能力，原则上应通过 Interface 在 Domain 层定义抽象，将具体实现下放至 Data 层。
* **Data 层 (数据实现):** * 包含：Repository 实现、网络请求、本地数据库、硬件协议解析等。

### 1.2 目录与包结构 (Package Structure)

推荐采用 **基于业务模块 (Feature)** 结合 **基于分层 (Layer)** 的混合包结构。这种方式既能保持特定业务的高内聚，又符合架构的职责划分。

```text
com.project.app
 ├── core/                  # 全局基础组件 (跨模块复用)
 │    ├── network/          # 网络请求配置基础类、拦截器
 │    ├── database/         # 数据库统一配置
 │    ├── utils/            # 扩展函数、通用工具类
 │    └── ui/               # 公共 UI 组件 (Widget)、主题配置 (Theme/Style)
 ├── data/                  # 全局数据源层 (具体实现)
 │    ├── remote/           # API 接口定义、网络响应模型 (DTO)
 │    ├── local/            # Room/SQLDelight 定义、DataStore
 │    └── repository/       # 定义在 domain 层的 Repository 接口的具体实现类
 ├── domain/                # 全局业务核心层 (遵循 KMP 原则，优先纯 Kotlin)
 │    ├── model/            # 核心业务实体类 (Entity)
 │    ├── usecase/          # 跨模块通用业务用例 (UseCase)
 │    └── repository/       # Repository 接口定义 (由 data 层实现)
 ├── di/                    # 全局依赖注入模块 (Hilt Modules)
 └── feature/               # 独立业务功能模块
      └── auth/             # 示例：认证模块 (高内聚)
           ├── ui/          # 页面层 (Activity / Fragment / Compose)
           └── viewmodel/   # 页面的 ViewModel 逻辑层
```

**架构组织指导原则：**
*   **按需内聚 (Screaming Architecture)：** 如果特定的模型 (Model)、用例 (UseCase) 或数据源仅在此单一模块（例如 `auth`）使用，建议直接将相关文件组织在 `feature/auth/` 下方，避免对顶层的 `domain` 和 `data` 全局目录造成污染。只有在跨功能需要复用时，才考虑将其提升上浮到全局目录中。
*   **模块边界隔离：** `feature` 子包下的不同功能模块之间，不应产生直接的代码互相调用与依赖。

### 1.3 响应式状态与事件流 (State & Event Flow)

在处理数据场景时，应合理区分「状态」与「事件流」：

> **💡 建议规范：**
> *   **UI State：** 使用 `StateFlow`
> *   **Event / Streaming：** 使用 `SharedFlow` 或 `Channel`

1.  **UI State (状态)：** 适用于需保持最新状态的渲染（如当前连接状态、页面数据展示）。
2.  **Event / Streaming (事件/数据流)：** 适用于一次性 UI 事件（如导航跳转、Toast 提示）或高频持续的数据推送（如蓝牙实时数据、文件下载进度）。

### 1.4 UI 与布局规范 (UI Standards)

#### 1.4.1 布局规范
* **布局扁平化：** 尽量避免深层嵌套。单层布局深度建议不超过 3 层。
* **ConstraintLayout 优先：** 复杂布局推荐使用 `ConstraintLayout`。避免 `LinearLayout`、`RelativeLayout`、`FrameLayout` 等布局的过度嵌套。
* **视图绑定：** 推荐全面使用 `ViewBinding`，除维护遗留代码外，应避免使用 `findViewById`。
* **资源引用：** 颜色、间距、字符串等应优先定义在 `res/values` 下，减少硬编码，局部一次性使用的极小间距或调试信息除外。

#### 1.4.2 响应式状态管理 (UDF)
无论是 XML 还是 Compose，必须遵循单向数据流 (Unidirectional Data Flow)：
1. State (状态)： ViewModel 暴露唯一的 StateFlow<UiState> 供 View 订阅。
2. Action (动作)： View 通过调用 ViewModel 的函数或发送 Action/Intent 触发逻辑。

---

## 2. 技术栈选型 (Tech Stack)

| 维度 | 推荐方案 | 说明 |
| :--- | :--- | :--- |
| **依赖注入** | **Hilt** | 现阶段首选方案。确保编译期安全与性能。 |
| **异步处理** | **Coroutines / Flow** | 统一的异步编程标准。 |
| **网络请求** | **Ktor / Retrofit** | Retrofit是现阶段的首选方案。Ktor 更利于未来 KMP 演进。 |
| **本地存储** | **Room** | Room 与 Hilt 结合更深。 |
| **UI 框架** | **Native UI** | 不强制跨平台 UI，强调原生性能与体验。 |

---

## 3. 代码质量 (Code Quality)

### 3.1 尺寸限制与重复代码治理 (Size Limits & DRY)
*   **严格禁止重复代码 (DRY Principle)：** 绝对不允许 Copy-Paste 式的重复代码。任何在多处出现的相似或相同的逻辑片段，必须抽离为独立的 fun (函数) 或扩展函数进行复用调用。
*   **函数与文件长度建议：** 以「单一责任原则」与代码的「可读性」为主，行数限制作强烈建议而非强制规范：
    *   **函数长度 (Function Size)：** **建议**控制在 50 行以内。若超出，请考虑是否违反单一职责并适时拆分提取子函数。
    *   **文件长度 (File Size)：** **建议**控制在 500 行以内。当文件过长时，强烈建议根据业务职责进行拆分（如：抽离出 UI Components、Extension 扩展文件、Delegate 代理类或 Helper 工具类）。

### 3.2 异常处理规范
*   **异常处理：** 不得静默处理异常。Data 层捕获异常后应封装为 `Result<T>` 或自定义 `Resource` 类抛给上层。代码实践中如遇预期的特定忽略场景，也务必要在 catch 代码块内部辅以明确的追踪日志及详细注释解释原因。

---

## 4. Git 工作流与协同规范 (Git Workflow)

为保持代码历史的清晰可读，配合自动化的 Issue (Jira) 追踪，请遵循以下规范：

### 4.1 分支命名 (Branch Naming)
*   **基本格式：** `<type>/<jira-id>-<short-description>`
*   **示例：** `feature/TAS-123-login-ui` 或 `bugfix/PROJ-456-crash-fix`
*   若无关联的 Jira Ticket，可以省略 ID，但建议以业务模块简写为前缀。

### 4.2 提交规范 (Commit Message)
遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范，强烈推荐将 Jira ID 或功能模块名作为 Scope：
*   **Type 约定：**
    *   `story`：基于 user story 的业务功能开发（**日常需求首选类型**，慎用 `feature`）。
    *   `bug`：Bug 修复。
    *   `feature`：全新功能开发。
    *   `chore`：杂项（构建配置、依赖升级等）。
*   **头部格式：** `<scope>: <subject>`
    *   正确示例：`TAS-123: add login UI components`
    *   正确示例：`PROJ-456: resolve crash during rotation`
*   **Subject 要求：**
    *   英文使用祈使句（动词原形，如 add, fix, update）。
    *   首字母小写开头，句末不加句号。
    *   一次 commit 只做一件事，避免模糊描述（如 `fix bug` 或 `update file`）。

---

## 5. AI 生成协议 (AI Generation Protocol)

*   **DI Implementation:** Default to Hilt annotations.
*   **State vs. Event:** Appropriately distinguish between StateFlow and SharedFlow/Channel.
*   **DRY & Flexibility:** Actively avoid duplicate code, but prioritize logical cohesion over strict line limits for complex algorithms.
*   **Native UI:** Prioritize efficient XML with ViewBinding or Compose as requested. Avoid deep nesting.
*   **Interface-Driven:** Keep Domain layer free of Android dependencies where possible.