# 性能瓶颈优化 (Performance Optimization)

无论是 UI 卡顿（Jank）、内存泄漏（Memory Leak）还是应用冷启动慢，AI 都能作为我们的专家智囊提供优化思路。

## 1. 常见性能问题咨询示例

### 内存泄漏分析
你可以将 LeakCanary 导出的长篇内存泄漏路径片段丢给 AI：

```text
这是 LeakCanary 输出的内存泄漏路径：
{粘贴 LeakTrace}

请分析这个 `Activity` 是被哪个对象长期持有导致无法回收的？是匿名内部类、静态变量、还是未注销的 Listener？请给出修复建议。
```

### Compose 重组 (Recomposition) 优化
如果使用 Layout Inspector 发现过度重组：

```text
我在使用 Jetpack Compose 时发现，当滚动列表时，列表项里的某个 `Text` 组件发生了不必要的重组。
这是我列表项的 Composable 代码：
{粘贴代码}

请指出可能导致过度重组的原因？是否是因为参数列表中的状态被频繁改变但并未触发 UI 变化？或者是数据类没有标注 @Stable / @Immutable？
```
