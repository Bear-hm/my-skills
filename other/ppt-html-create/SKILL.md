---
name: ppt-html-create
description: 生成单文件 HTML 网页演示稿，使用固定深色视觉系统（渐变背景、浅色文字、卡片面板、基础动画、键盘翻页）。在用户要求 HTML PPT、网页幻灯片、可翻页演示、或复用该配色与布局时使用。
---

# 网页演示稿主题生成器（ppt-html-create）

## 适用场景

当用户提出以下需求时，使用本技能：

- “生成 html 网页 ppt”
- “按这个风格做一版演示稿”
- “复用之前那套配色和布局”
- “把内容整理成可翻页的网页演示”
- “做一个可直接打开的网页演示稿”

目标是输出**单文件 HTML**，可直接双击打开演示。

---

## 固定视觉规范

### 1）配色方案

- 主背景渐变：`linear-gradient(135deg, #070b16 0%, #101a3a 100%)`
- 背景基底：`#0b1020`
- 主文字：`#eaf0ff`
- 次要文字：`#9fb0d8`
- 标题文字：
  - `h2`: `#d9e5ff`
  - `h3`: `#c2d5ff`
- 强调色：`#6ea8fe`
- 状态色：
  - 正向：`#5ad8a6`
  - 警示：`#ffd166`
  - 风险：`#ff7a90`
- 面板背景：`rgba(18, 26, 51, 0.78)`
- 面板边框：`rgba(126, 155, 215, 0.26)`

---

### 2）字体规范

- 字体栈：`"Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`
- 字号层级：
  - `h1`: `44px`
  - `h2`: `34px`
  - `h3`: `24px`
  - 正文 `p/li`: `20px`
  - 辅助信息：`14px`
- 行高：
  - 标题：`1.2`
  - 正文：`1.6`

---

### 3）布局规范

- 页面：`100vw x 100vh`
- 幻灯片形式：单页切换式
- 每页内边距：`56px 72px 72px`
- 卡片圆角：`12px~14px`
- 卡片边框：1px 半透明浅蓝描边
- 常用栅格：
  - 双栏：`1fr 1fr`
  - KPI 三栏：`repeat(3, 1fr)`
  - 时间轴四栏：`repeat(4, 1fr)`
- 底部固定信息区：标题 + 进度条 + 页码

---

## 动画规范

在不改变主题配色的前提下，增加适度动画，提高演示质感。

### 1）页面切换动画

每页切换时使用轻量过渡：

- 当前页进入：透明度从 `0` 到 `1`
- 内容轻微上移：`translateY(18px)` 到 `translateY(0)`
- 动画时间：`360ms ~ 520ms`
- 缓动函数：`ease-out`

推荐类名：

```css
.slide {
  opacity: 0;
  transform: translateY(18px);
  transition: opacity 0.45s ease-out, transform 0.45s ease-out;
}

.slide.active {
  opacity: 1;
  transform: translateY(0);
}
```

---

### 2）卡片入场动画

每页中的卡片、KPI、时间轴节点应支持分批出现：

* 使用 `animation-delay` 实现错峰展示
* 每个元素延迟 `80ms ~ 120ms`
* 避免复杂动画，不使用旋转、弹跳、强烈缩放

推荐效果：

```css
.panel,
.kpi-card,
.timeline-item {
  animation: fadeUp 0.52s ease-out both;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

---

### 3）强调元素动画

用于重点数字、标签、结论提示：

* 可使用轻微发光效果
* 可使用边框高亮
* 不允许使用闪烁、强跳动、高频动画

示例：

```css
.highlight {
  box-shadow: 0 0 0 1px rgba(110, 168, 254, 0.35),
              0 12px 32px rgba(110, 168, 254, 0.12);
}
```

---

### 4）进度条动画

底部进度条必须平滑更新：

```css
.progress-bar {
  transition: width 0.35s ease-out;
}
```

---

## 交互规范

必须支持以下键位：

* 下一页：`ArrowRight` / `PageDown` / `Space`
* 上一页：`ArrowLeft` / `PageUp`
* 首页：`Home`
* 末页：`End`

可选增强：

* 目录页点击跳转：使用 `data-slide`
* 底部进度条按页数动态更新
* 当前页页码自动同步

---

## 响应式规范

在 `max-width: 1100px` 下：

* 栅格全部切单列
* 页面内边距改为：`36px 26px 72px`
* `h1` 改为 `36px`
* `h2` 改为 `30px`
* 正文改为 `18px`
* 卡片之间增加垂直间距

---

## 生成流程

每次生成 HTML 网页演示稿时，按下面流程执行：

1. 整理内容结构：封面、目录、核心章节、结论页。
2. 将内容映射为“每页 1 个中心结论”。
3. 避免单页堆叠过多文字。
4. 写入固定主题变量，包括颜色、字体、间距、卡片样式。
5. 生成基础组件：`slide`、`panel`、`grid`、`timeline`、`kpi`、`footer`。
6. 加入页面切换动画、卡片入场动画、进度条动画。
7. 接入翻页脚本与页码、进度条同步逻辑。
8. 检查移动端断点是否生效。
9. 输出为单文件 `.html`。

---

## 输出约束

* 默认输出**一个完整可运行 HTML 文件**。
* 文件内必须包含 HTML、CSS、JavaScript。
* 不依赖外部框架或 CDN。
* 文案使用简体中文。
* 保持深色商务风。
* 不改变固定主题色体系。
* 动画应克制、清晰、商务化，不能影响阅读。

---

## 标准输出骨架

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>[演示标题]</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: rgba(18, 26, 51, 0.78);
      --text: #eaf0ff;
      --muted: #9fb0d8;
      --accent: #6ea8fe;
      --ok: #5ad8a6;
      --warn: #ffd166;
      --danger: #ff7a90;
    }

    /* slide / panel / grid / footer / animation 样式 */
  </style>
</head>
<body>
  <div class="deck">
    <section class="slide active">...</section>
    <section class="slide">...</section>
  </div>

  <script>
    // 键盘翻页、页码同步、进度条更新、目录跳转逻辑
  </script>
</body>
</html>
```

---

## 质量检查

生成后必须自检：
* [ ] 配色是否完全符合固定主题
* [ ] 字体层级是否统一
* [ ] 每页信息密度是否可读
* [ ] 是否包含页面切换动画
* [ ] 是否包含卡片入场动画
* [ ] 是否包含进度条动画
* [ ] 翻页按键是否全部可用
* [ ] 页码与进度条是否同步
