# Android 项目 `build.gradle` 管理规范

本规范旨在统一 Android 项目的构建配置，提升构建速度、降低维护成本，并确保构建流程的安全性与可复用性。

---

## 1. 依赖管理 (Dependency Management)

### 1.1 强制使用 Version Catalog (`libs.versions.toml`)
自 Gradle 7.4 起，官方推荐使用 Version Catalog 进行统一的依赖管理。所有新建项目及多模块项目**必须**采用此方式，废弃传统的 `ext` 或 `buildSrc` 声明依赖版本的方式。

* **位置：** `gradle/libs.versions.toml`
* **原则：** 所有的第三方库版本号、插件版本号必须集中在此文件中管理。
* **命名规范：**
    * `[versions]` 块：小写或驼峰命名（如 `compose-bom = "2024.02.00"`）。
    * `[libraries]` 块：使用 `-` 分隔，按逻辑分组（如 `androidx-core-ktx`）。
    * `[plugins]` 块：同上（如 `android-application`）。

### 1.2 正确使用依赖修饰符
在 `build.gradle.kts` 中声明依赖时，必须严格区分可见性：
* **`implementation`**：默认选项。依赖对当前模块可见，不对依赖此模块的父模块暴露（减少编译时间）。
* **`api`**：仅当本模块的公共接口 (Public API) 中暴露了该库的类型时才使用，以传递依赖。
* **`ksp`**：取代 `kapt`，用于 Kotlin Symbol Processing（如 Room、Hilt）。
* **`compileOnly`**：仅编译时需要，运行时不打包（如注解库）。
* **`testImplementation` / `androidTestImplementation`**：严格区分单元测试与 UI 测试代码依赖。

---

## 2. 构建逻辑复用 (Convention Plugins)

对于多模块 (Multi-module) 项目，严禁在各个模块的 `build.gradle.kts` 中复制粘贴相同的配置（如 `compileSdk`, `minSdk`, `kotlinOptions` 等）。

* **方案：** 使用 **`build-logic`** (或 `buildSrc`) 目录下的约定插件 (Convention Plugins)。
* **做法：** 创建如 `AndroidApplicationConventionPlugin`, `AndroidLibraryConventionPlugin`, `AndroidFeatureConventionPlugin`。
* **优势：** 当需要升级 `targetSdk` 或开启新的编译器特性时，只需在一个插件脚本中修改即可全局生效。

---

## 3. 签名与密钥管理 (Signing Config & Secrets)

**绝对禁止**将任何明文密码、私钥或 KeyStore 文件硬编码在 `build.gradle.kts` 中并提交至版本控制系统 (Git)。

* **本地开发：** 密钥信息应存储在项目根目录的 `local.properties` 文件中，并通过代码在 Gradle 脚本中动态读取。此文件**必须**被添加到 `.gitignore`。
* **CI/CD 环境：** 使用系统环境变量或 CI 平台的 Secret 变量（如 GitHub Secrets）动态注入配置。

```kotlin
// 读取 local.properties 示例
val keystoreProperties = Properties()
val keystorePropertiesFile = rootProject.file("local.properties")
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

signingConfigs {
    create("release") {
        storeFile = file(keystoreProperties["storeFile"] ?: "")
        storePassword = keystoreProperties["storePassword"]?.toString()
        keyAlias = keystoreProperties["keyAlias"]?.toString()
        keyPassword = keystoreProperties["keyPassword"]?.toString()
    }
}
```

---

## 4. 构建变体 (Build Variants & Flavors)

项目通常需要区分不同的环境（开发、测试、生产）。

* **Build Types：** 默认保留 `debug`（用于开发测试）和 `release`（用于线上生产，开启 R8 代码混淆和压缩）。
* **Product Flavors：** 用于区分不同版本（如 `dev`, `qa`, `prod` 或 免费/付费版）。不同 flavor 可以配置不同的 API Base URL 并在代码中通过 `BuildConfig` 获取。

> **注意：** 避免组合过多的 Flavor 和 Build Type，因为这会呈指数级增加 Gradle Sync 和编译时间。

---

## 5. Gradle 性能优化配置 (`gradle.properties`)

为最大化构建性能，项目根目录的 `gradle.properties` 必须包含以下配置：

```properties
# 开启 Gradle Daemon，加快后续构建
org.gradle.daemon=true
# 开启并行编译
org.gradle.parallel=true
# 开启构建缓存
org.gradle.caching=true
# 开启配置阶段缓存 (Configuration Cache)
org.gradle.configuration-cache=true
# 按需配置
org.gradle.configureondemand=true

# 分配足够的 JVM 内存给 Gradle 进程（根据开发机配置调整）
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8

# 为 Kotlin 提供统一配置
kotlin.code.style=official
kotlin.incremental.multiplatform=true
```

---

## 6. 代码混淆与压缩 (R8 / ProGuard)

在 `release` 构建类型中，必须开启 `minifyEnabled` 和 `shrinkResources`。
* 混淆规则文件 `proguard-rules.pro` 应保持精简，优先依赖第三方库自带的 Consumer ProGuard 规则。
* 使用 `@Keep` 注解来防止特定的 Data Class 或 JNI 调用的方法被混淆，而非在 proguard 文件中写长串正则表达式，以提高代码内聚性和可读性。
