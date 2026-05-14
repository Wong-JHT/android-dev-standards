# 客户端模型一致性保障 (Model Alignment)

在前后端协同开发中，保证数据模型（Data Model）的一致性是减少由于 API 解析导致的崩溃和逻辑错误的关键。

## 1. 核心挑战

- **字段缺失与可选性**：后端返回的字段如果是 `null` 或未下发，可能会导致端上的解析失败。
- **类型不匹配**：如 ID 字段应该是 `String` 还是 `Long`。
- **默认值问题**：基本数据类型在双端是否有默认的初始值。

## 2. 应对策略

1. **统一的数据字典**：基于 OpenAPI / Swagger 为唯一的事实来源（Single Source of Truth）。
2. **严谨的 Nullable 声明**：所有非必需（Required）字段，在 Kotlin 中必须声明为 `?` 类型。
3. **AI 辅助的代码比对（Code Review）**：

### 结构比对 Prompt 示例

```text
我们正在进行移动端的模型一致性检查。
这是 Android 端的 Kotlin Data Class：
{Kotlin Code}

这是后端的接口文档截图或 JSON Schema：
{JSON Schema}

请你作为技术专家，比对这两者的差异：
1. 是否有字段在某一端缺失？
2. 类型定义是否一致？（如一个是 String，另一个是 Int）
3. 对于可选类型（Nullable）的处理是否一致且符合后端约束？
请指出所有的差异点并给出修改建议。
```
