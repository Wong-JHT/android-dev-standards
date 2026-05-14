# GitHub Actions / GitLab CI 自动化

配置 CI/CD 流程时的 YAML 语法和环境配置经常容易出错，可以利用 AI 快速生成或审查 CI 配置文件。

## Prompt 示例

```text
我们需要为 Android 项目配置 GitHub Actions 进行持续集成。

目标：
1. 监听 `main` 和 `develop` 分支的 Pull Request。
2. 在 Ubuntu 环境中运行。
3. 检查出源码并设置 JDK 17 环境。
4. 利用 Gradle Cache 加速构建。
5. 依次运行 `ktlintCheck`（代码格式检查）、`testDebugUnitTest`（单元测试）以及 `assembleDebug`（编译 Debug 包）。
6. 如果构建成功，将生成的 APK 作为 Artifact 上传。

请帮我编写符合上述要求的 `.github/workflows/ci.yml` 配置文件。
```
