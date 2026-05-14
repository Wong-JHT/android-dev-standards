# Git 工作流与协同规范

为保持代码历史的清晰可读，并配合自动化的任务追踪，团队必须遵循以下 Git 规范。

## 1. 分支命名 (Branch Naming)

*   **基本格式：** `<type>/<jira-id>-<short-description>`
*   **示例：** 
    * `feature/TAS-123-login-ui`
    * `bugfix/PROJ-456-crash-fix`
    * `chore/update-dependencies`

## 2. 提交规范 (Commit Message)

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 2.1 格式要求
`<scope>: <subject>`

### 2.2 类型约定 (Type)
*   **`story`**：基于 user story 的业务功能开发（日常需求首选）。
*   **`bug`**：Bug 修复。
*   **`feature`**：底层或框架级的全新功能。
*   **`chore`**：构建配置、依赖升级、文档更新等。

### 2.3 示例
* `TAS-123: add login UI components`
* `PROJ-456: fix crash in user profile rotation`

---

## 3. AI 辅助建议

- **生成 Commit Message:** 可以将 `git diff` 的内容发给 AI，并要求其按上述规范生成提交信息。
- **PR 描述生成:** 使用 AI 总结分支变更，自动生成高质量的 Pull Request 说明文档。
