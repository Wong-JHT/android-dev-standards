# Jetpack Compose AI 实践

Jetpack Compose 使得声明式 UI 开发变得极其高效，结合 AI，我们可以通过自然语言描述迅速生成复杂的 UI 组件。

## 1. 使用原则

- **拆分组合**：不要让 AI 一次性生成整个页面的代码。应该将 UI 拆分为基础组件（Atom Component）、区块（Block）和页面（Screen），分层次生成。
- **状态提升**：要求 AI 始终将状态（State）和事件回调（Lambda）提取到函数的参数中，保持 Composable 无状态（Stateless）。
- **Preview**：要求 AI 必须为生成的 Composable 提供 `@Preview`。

## 2. Prompt 示例

### 基础组件生成

```text
请使用 Jetpack Compose 生成一个通用的 "用户信息卡片" 组件 `UserCard`。

要求：
1. 传入参数：`avatarUrl: String`, `userName: String`, `userSubtitle: String`, `onClick: () -> Unit`。
2. 样式：使用 Material 3 的 Card 组件，带有圆角和轻微阴影。头像需为圆形剪裁。
3. 排版：横向排列（Row），头像在左边，姓名和副标题垂直排列在右边，支持垂直居中。
4. 提供 `@Preview`，Mock 一下假数据进行展示。
```

## 3. 常见微调

AI 生成的代码可能使用了过时的 API（如较老的 Accompanist 组件库包名），开发者在粘贴代码后需留意 import 路径是否正确。
