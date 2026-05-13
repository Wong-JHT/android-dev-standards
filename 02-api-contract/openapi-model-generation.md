# OpenAPI 模型生成规范

在前后端协同开发中，基于契约（API Contract）驱动可以极大提高开发效率，减少联调时的沟通成本。
我们推荐使用 OpenAPI (Swagger) 规范来定义 API 契约，并通过 AI 或代码生成工具来生成客户端模型代码。

## 1. 核心流程

1. **契约定义**：后端或前后端共同确认 OpenAPI 定义文档（YAML/JSON）。
2. **AI 解析与生成**：
    - 将 OpenAPI 定义段落提供给 AI（如 Claude/GPT）。
    - 结合项目现有的代码风格，要求 AI 生成 Kotlin Data Class（支持 Kotlinx.serialization / Gson / Moshi）。
3. **人工审查与微调**：
    - 检查可选字段（Nullable）、枚举类型映射、以及日期格式处理。

## 2. AI Prompt 示例

```text
我有一段 OpenAPI Schema 定义如下：

{OpenAPI YAML / JSON Snippet}

请作为一位资深的移动端开发工程师：
1. 帮我生成 Android 端的 Kotlin Data Class 代码，使用 Kotlinx.serialization (`@Serializable`) 注解，注意将 nullable 字段映射为 Kotlin 的 `?` 类型。
2. 请为所有的字段添加适当的注释（直接从 Schema 的 description 字段提取）。
```
