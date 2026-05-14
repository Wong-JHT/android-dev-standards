# 单元测试生成 (Unit Test Generation)

编写高质量的单元测试可以防止代码回退（Regression），但手写大量 Setup 和 Mock 会很枯燥。让 AI 根据已有代码生成对应的单元测试是一项非常实用的提效技巧。

## 1. 推荐实践

1. **测试框架选择**：Android 中通常使用 `JUnit4/5`, `Mockito` 或 `MockK`, 以及 `CoroutinesTestRule` 进行协程测试。
2. **一次只关注一个类**：将单个 UseCase 或 ViewModel 的代码交给 AI，不要一次性喂太多逻辑。

## 2. Prompt 示例

```text
这是我项目中的一个 ViewModel：
{粘贴 ViewModel 代码}

请帮我为它编写全面的单元测试。
要求：
1. 采用 Kotlin 语言，使用 JUnit 4 和 MockK 进行测试。
2. 因为 ViewModel 中使用了 Coroutines，请使用 `kotlinx-coroutines-test` 中的 `StandardTestDispatcher` 和 `runTest` 进行测试。
3. 需要测试：初始状态、数据加载成功的分支、网络请求失败抛出异常的分支。
4. 提供代码之前，先列出你打算编写哪几个测试用例。
```
