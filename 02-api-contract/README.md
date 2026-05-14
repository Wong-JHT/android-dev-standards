# 02-API 契约驱动 (API Contract)

后端接口往往是研发瓶颈。通过 AI 辅助，我们可以实现“契约先行”，提前开启双端开发。

## 核心内容

### 1. OpenAPI 模型生成
将 Swagger/OpenAPI 定义直接转换为 Kotlin (Data Class)。
👉 [模型生成实践](./openapi-model-generation.md)

### 2. Mock 联调策略
在后端接口未就绪时，使用 AI 生成 Mock 数据拦截器。
👉 [Mock 实践案例](./mock-strategy.md)

### 3. 客户端模型一致性保障
确保 Android 客户端与后端接口定义使用相同的业务模型与逻辑。
👉 [模型对齐指南](./model-alignment.md)

---

## 最佳实践摘要

- **契约优先：** 在开发前先对齐 API JSON。
- **Mock 拦截：** 在 OkHttp 层进行拦截，模拟各种异常码。
- **AI 角色：** 将 JSON Schema 提供给 AI，生成对应的 Data Class。
