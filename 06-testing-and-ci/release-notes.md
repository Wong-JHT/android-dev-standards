# AI 生成 Release Notes

发版时，收集大量的 Git Commit 并在 Jira 中寻找更新点是一件繁杂的工作。你可以导出发版周期内的 Commit 历史，并让 AI 总结出面向最终用户的更新日志（Release Notes）。

## Prompt 示例

```text
这是我们即将发布的 App v1.5.0 版本中包含的 Git Commit 记录：

{粘贴 Git Log 摘要}

请帮我生成一份面向终端用户的 Release Notes（更新日志）。
要求：
1. 语言亲切生动。
2. 过滤掉纯粹的技术类改动（如 "Refactor code", "Update dependencies"）。
3. 总结出 2-3 条“新功能与优化”，以及一条统一的“问题修复与稳定性提升”。
4. 输出一段中文版本和一段英文版本。
```
