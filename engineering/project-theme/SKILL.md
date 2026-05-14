---
name: project-theme
description: 统一前台页面视觉与样式规范（适用于 Vue3 + Tailwind + Elementls 项目）
---

# 柑橘前端设计系统（Citrus Design System）

> 适用于 `citrus-frontend` 项目的所有页面开发。涉及样式问题时请严格遵循本规范。

---

## 1. 颜色系统（Color Tokens）

### 主色（Primary）
```
#f97316  — 主色调（品牌橙）
#ea580c  — hover / 深色态
```
> 对应 Tailwind：`bg-orange-500` / `hover:bg-orange-600`

### 辅助色（Accent）
```
#eab308  — 点缀色（柠檬黄）
渐变     — linear-gradient(135deg, #f97316, #eab308)
```
> 渐变仅用于 Logo、CTA 按钮等视觉焦点区域，不可滥用

### 文本色（Text）
```
#111827  — 标题（text-gray-900）
#374151  — 正文（text-gray-700）
#6b7280  — 次要文本（text-gray-500）
#9ca3af  — 禁用态（text-gray-400）
```

### 背景（Background）
```
#ffffff  — 主背景
#fff7ed  — 浅互动底（orange-50 系，用于卡片、hover 态等）
```

---

## 2. 字体系统（Typography）

- **字体族**：Microsoft YaHei / PingFang SC / sans-serif
- **基准字号**：`text-sm`（14px）
- **行高**：`leading-relaxed`（≈1.6）或手动 `leading-[1.6]`
- **字重**：正文 `font-normal` / 标题 `font-semibold` / 强调 `font-bold`

**字号使用限制**（仅允许以下 4 档，禁止随意添加 `text-xl`、`text-2xl` 等）：

| 用途 | 规范 |
|------|------|
| 默认正文 | `text-sm`（14px） |
| 大正文 / 模块标题 | `text-base`（16px） |
| 页面标题 | `text-lg font-bold` |
| 辅助 / 说明文字 | `text-xs text-gray-500` |

---

## 3. 布局系统（Layout）

### 页面容器
```
max-w-6xl mx-auto p-4
```
> 移动端可额外叠加 `.mobile-padding`（左右各 1rem）

### 间距规范（Spacing）
- 页面边距：`p-4`（首页级） / `p-6`（表单页、详情页）
- 模块间距：`space-y-4`（相关卡片组） / `space-y-6`（页面级区块）
- 卡片内边距：`p-4`（信息卡） / `p-6`（表单卡、详情卡）

---

## 4. 组件规范（Component Rules）

### 按钮（Button）

**统一高度：`h-9`（36px）**

**主按钮**：
```html
<button class="h-9 rounded-lg bg-orange-500 px-4 text-white
              hover:bg-orange-600 transition-colors ...">
  按钮文案
</button>
```

**次按钮**：
```html
<button class="h-9 rounded-lg border border-gray-300 text-gray-700
              hover:bg-gray-50 transition-colors ...">
  按钮文案
</button>
```

**文字链接按钮**：
```html
<button class="text-orange-600 hover:text-orange-500 ...">文案</button>
```

### 输入框（Input）

```html
<input
  class="h-9 w-full rounded-lg border border-gray-300 px-3
         transition-colors focus:border-orange-500 focus:ring-2 focus:ring-orange-500"
  placeholder="..."
/>
```

> Element Plus 组件（`el-input` / `el-select`）已在 `src/style/index.css` 中全局覆盖为 `h-9`，直接使用即可。

### 卡片（Card）

```html
<el-card class="rounded-lg shadow-sm">
  <!-- 卡片内容 -->
</el-card>
```

> `rounded-lg`（8px）+ `shadow-sm` 是标准卡片样式；不要使用 `shadow-md` 或 `shadow-lg`。

---

## 5. 快捷类（Utility）

| 类名 | 用途 |
|------|------|
| `.citrus-gradient` | 品牌渐变背景（`linear-gradient(135deg, #f97316, #eab308)`） |
| `.mobile-padding` | 移动端安全边距 |
| `.app-container` | 等同于 `max-w-6xl mx-auto p-4` |

---

## 6. 注意事项

1. **不要混用字号**：禁止在正文中使用 `text-base` 以外的尺寸；禁止使用 `text-xl`、`text-2xl` 等，除非明确用于首页 Hero 区域。
2. **hover 态使用 `orange-600`**：主色 hover 一律使用 `hover:bg-orange-600`，而非 `orange-700`。
3. **Element Plus 覆盖**：所有 `el-input`、`el-button` 的高度已在 `index.css` 中全局覆盖为 36px，无需重复设置。
4. **暗色模式**：暂不支持，所有颜色值均针对 light mode。
