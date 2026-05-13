# 架构设计规范 (Architecture Standards)

## 1. 核心分层

### 1.1 View 层 (Native UI)
- 负责展示与交互。
- 严禁包含业务逻辑。
- 优先使用 Compose 或 ViewBinding。

### 1.2 ViewModel 层
- 管理 UI 状态 (`StateFlow`)。
- 响应用户 Action。
- 禁止持有 View 或 Context 的强引用。

### 1.3 Domain 层 (纯 Kotlin)
- 业务实体 (Entity)。
- 业务用例 (UseCase)。
- 接口定义 (Repository Interfaces)。

### 1.4 Data 层
- 具体实现 (Repository Implementation)。
- 网络接口 (API)、数据库 (Local)。

## 2. 响应式原则

- **UI State:** 始终使用 `StateFlow` 进行单向流传递。
- **One-time Events:** 使用 `SharedFlow` 或 `Channel` 处理导航、弹窗等一次性事件。

## 3. KMP 适配建议

- 在 Domain 层尽量避免使用 `java.*` 或 `android.*` 的包。
- 平台相关能力（如蓝牙、存储路径）应通过接口抽象，并在 Data 层分平台实现。
