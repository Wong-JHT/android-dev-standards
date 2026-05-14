# Android 工程冷启动与初始化规范

## 1. 核心架构设计

我们采用 **MVVM** 结合 **Clean Architecture** 思想。

### 1.1 目录与包结构

```text
com.project.app
 ├── core/                  # 全局基础组件
 ├── data/                  # 数据层实现
 ├── domain/                # 业务核心层 (优先纯 Kotlin)
 ├── di/                    # Hilt 依赖注入
 └── feature/               # 业务功能模块 (按功能聚合)
```

### 1.2 技术栈选型

| 维度 | 推荐方案 | 说明 |
| :--- | :--- | :--- |
| **依赖注入** | **Hilt** | 首选方案，确保编译期安全。 |
| **异步处理** | **Coroutines / Flow** | 统一标准。 |
| **网络请求** | **Retrofit / Ktor** | Retrofit 优先，Ktor 备选。 |
| **本地存储** | **Room** | 数据库首选。 |

## 2. AI 辅助生成指南

在初始化工程时，可以利用 AI 快速搭建基础结构。

### 2.1 引导 AI 生成模块
**Prompt:**
> "请基于 Hilt, Coroutines, Flow 和 Clean Architecture，为一个 Android 模块生成基本的目录结构和以下基础类：
> 1. 一个数据实体类 (Data Class)
> 2. 一个 Repository 接口及其实现类
> 3. 一个简单的 UseCase
> 4. 一个对应的 ViewModel"

### 2.2 自动生成 Hilt 模块
AI 可以高效完成繁琐的 `@Module` 和 `@InstallIn` 声明。

---

## 3. 下一步
完成基础架构搭建后，请参考 [Gradle 管理规范](./gradle-standard.md) 配置构建逻辑。
