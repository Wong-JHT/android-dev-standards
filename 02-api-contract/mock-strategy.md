# Mock 联调策略

在后端接口尚未完成开发或不稳定时，移动端可通过合理的 Mock 策略来推进 UI 与业务逻辑的开发。结合 AI，我们可以极大简化 Mock 数据的生成。

## 1. Mock 方案

- **本地 JSON 文件**：在 `assets` 目录下维护静态 JSON 文件，通过本地拦截器（如 OkHttp Interceptor）返回数据。
- **Mock 服务平台**：使用 YApi, Postman Mock Server 或 Apifox 等提供在线 Mock 接口。

## 2. 结合 AI 生成 Mock 数据

当定义了实体模型（Entity/Data Class）或 API 响应结构后，可以让 AI 根据类型生成高度逼真的 Mock 数据。

### Prompt 示例

```text
这是我们 Android 项目中的一个数据模型：

data class UserProfile(
    val id: String,
    val username: String,
    val avatarUrl: String?,
    val level: Int,
    val registerTime: Long,
    val isVip: Boolean
)

请为我生成 3 组用于 Mock 测试的 JSON 数据：
1. 组 1：包含所有字段的正常完整数据。
2. 组 2：模拟 avatarUrl 为空且是普通用户的状态。
3. 组 3：边缘测试数据（边界值、中文字符、极长文本等），以测试 UI 溢出和健壮性。
```

## 3. OkHttp Mock Interceptor 示例

(请参考代码库中的 `MockInterceptor` 实现，配置 Debug 构建环境下的注入。)
