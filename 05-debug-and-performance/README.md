# 05-调试与性能 (Debug & Performance)

## 核心内容

### 1. 崩溃分析 (Crash Analysis)
将崩溃堆栈 (Stacktrace) 与上下文代码发给 AI 进行分析。
👉 [Crash 分析案例](./crash-analysis.md)

### 2. 性能优化建议
针对内存泄漏、过度绘制、启动时间等问题的优化方案。
👉 [性能优化指南](./performance-optimization.md)

### 3. 日志分析规范
如何让 AI 协助在复杂的 Logcat 记录中提取关键链路。
👉 [Log 分析技巧](./log-analysis.md)

---

## 最佳实践摘要

- **堆栈混淆：** 提供去混淆后的堆栈。
- **内存泄漏：** 将 LeakCanary 报告提供给 AI 分析引用链。
- **防御性编程：** 要求 AI 针对潜在的异常点生成 `runCatching` 逻辑。
