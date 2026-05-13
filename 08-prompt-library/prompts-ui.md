# UI 开发 Prompt

在 UI 开发阶段，尤其是编写 Jetpack Compose 时，AI 是不可或缺的效率工具。

## 1. 复杂动画生成

```text
请帮我用 Jetpack Compose 实现一个点赞动画。
要求：
1. 未点赞时是空心心形图标（颜色为 Gray）。
2. 点击时，图标变为实心心形（颜色变为 Red），同时有一个放大再回弹缩小的缩放动画（使用 `spring` 动画）。
3. 请将动画状态封装在这个 Composable 内部，接收一个 `isLiked` 和 `onLikeChanged` 参数。
```

## 2. 自定义 View / Modifier

```text
我需要一个 Modifier，用来实现类似“骨架屏（Skeleton/Shimmer）”的闪烁加载效果。
请使用 Compose 的 `animateFloat` 和 `drawWithContent` / `Brush.linearGradient` 帮我编写这个扩展 Modifier：`fun Modifier.shimmerEffect(): Modifier`。
```
