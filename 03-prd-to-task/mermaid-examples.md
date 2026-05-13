# Mermaid 时序图与架构设计示例

在进行技术设计时，利用 Markdown 支持的 Mermaid 语法可以快速绘制时序图、状态机和系统架构图。AI 可以帮助我们通过文字描述一键生成 Mermaid 代码。

## 1. 让 AI 生成 Mermaid

**Prompt 示例:**

```text
请帮我用 Mermaid 语法画一个移动端登录流程的时序图。
流程如下：
1. 用户在 UI 输入账号密码，点击登录。
2. ViewModel 调用 LoginUseCase。
3. LoginUseCase 调用 AuthRepository 验证缓存，如果没有缓存则请求 Backend API。
4. Backend API 返回 Token，AuthRepository 将 Token 存入本地 LocalStorage。
5. LoginUseCase 返回成功状态给 ViewModel。
6. UI 收到状态更新，跳转到首页。
```

## 2. 示例时序图代码与展示

```mermaid
sequenceDiagram
    participant U as User / UI
    participant VM as ViewModel
    participant UC as LoginUseCase
    participant Repo as AuthRepository
    participant Local as LocalStorage
    participant API as Backend API

    U->>VM: 输入账号密码并点击登录
    VM->>UC: execute(credentials)
    UC->>Repo: login(credentials)
    Repo->>Local: 检查本地缓存
    Local-->>Repo: 无缓存
    Repo->>API: POST /login
    API-->>Repo: 成功返回 Token
    Repo->>Local: saveToken(Token)
    Repo-->>UC: 返回 Success(User)
    UC-->>VM: 返回 Result.Success
    VM-->>U: 更新 UI State -> 导航到首页
```
