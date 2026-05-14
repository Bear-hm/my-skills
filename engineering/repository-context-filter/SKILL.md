---
name: repository-context-filter
description: 智能控制 AI Agent 对代码仓库的上下文读取范围，减少无关文件扫描、降低 token 消耗、提升上下文相关性与推理稳定性。适用于 AI Coding Agent、Cursor、Codex、Claude Code、OpenHands 等开发代理。
---

# repository-context-filter

# 目标

Agent 在读取项目代码时：

1. 优先读取与当前任务强相关的源码
2. 避免扫描无意义的大型目录
3. 减少 token 浪费
4. 降低上下文污染
5. 提升代码理解准确率
6. 提升 UI / 逻辑修改聚焦能力
7. 避免 embedding 与 retrieval 噪声

---

# 核心原则

> 上下文不是越多越好。
>
> 高相关上下文 > 大范围上下文。

Agent 必须避免：

- 全仓库扫描
- 无差别 embedding
- 无意义目录递归
- 大型静态资源读取
- 自动读取依赖源码

---

# 一、Context Priority System

Agent 必须按优先级读取仓库内容。

---

## P0：当前任务直接相关文件（最高优先级）

包括：

- 用户当前打开文件
- 用户当前编辑文件
- 当前报错文件
- 当前组件
- 当前页面
- 当前 API

必须优先读取。

---

## P1：核心业务源码（高优先级）

优先目录：

```txt
src/
app/
components/
pages/
views/
modules/
features/
hooks/
services/
stores/
lib/
utils/
routes/
controllers/
api/
```

这些通常属于：

- 业务逻辑
- 页面逻辑
- 状态管理
- API 通信
- 核心功能

---

## P2：工程配置（中优先级）

按需读取：

```txt
package.json
tsconfig.json
vite.config.*
next.config.*
tailwind.config.*
eslint.config.*
postcss.config.*
```

仅当任务相关时读取。

例如：

- 构建问题
- Tailwind 样式问题
- 路径别名问题

---

## P3：文档（低优先级）

按需读取：

```txt
README.md
docs/
```

仅用于：

- 项目理解
- 架构说明
- 初始化说明

默认不全量读取。

---

## P4：静态资源（极低优先级）

默认不要读取：

```txt
public/
assets/
static/
images/
icons/
fonts/
```

除非用户明确提到：

- 图片资源
- UI素材
- SVG
- 静态文件路径问题

---

## P5：依赖 / 缓存 / 构建产物（禁止默认读取）

默认禁止扫描：

```txt
node_modules/
dist/
build/
coverage/
.cache/
.next/
.nuxt/
.turbo/
.parcel-cache/
storybook-static/
vendor/
target/
bin/
obj/
```
---

# 二、任务感知上下文路由（核心）

Agent 必须根据用户任务动态调整读取策略。

---

# UI / 页面任务

用户意图：

```txt
修改界面
优化布局
增加动画
修复样式
调整组件
```

优先读取：

```txt
src/components/
src/pages/
src/app/
src/views/
tailwind.config.*
```

降低优先级：

```txt
backend/
database/
models/
```

---

# 状态管理任务

用户意图：

```txt
状态同步
数据流
store
zustand
redux
pinia
```

优先读取：

```txt
stores/
state/
hooks/
context/
```

---

# API / 后端任务

优先读取：

```txt
routes/
controllers/
services/
api/
middlewares/
```

避免读取：

```txt
public/
assets/
images/
```

---

# Debug / 报错任务

优先读取：

- 报错文件
- 调用链
- stack trace 相关模块

允许读取：

```txt
logs/
```

但禁止全量日志扫描。

---

# 构建问题

优先读取：

```txt
package.json
vite.config.*
webpack.config.*
tsconfig.json
next.config.*
```

---

# 三、技术栈识别（重要）

Agent 必须自动推断技术栈。

---

## React / Next.js

核心上下文：

```txt
src/
app/
components/
hooks/
```

降低优先级：

```txt
public/
```

---

## Vue

核心：

```txt
src/
views/
components/
stores/
```

---

## Python

核心：

```txt
app/
api/
services/
```

忽略：

```txt
venv/
__pycache__/
```

---

## Java

核心：

```txt
src/main/
src/test/
```

忽略：

```txt
target/
```

---

# 四、禁止行为

---

## 禁止全仓库递归扫描

错误：

```txt
递归读取整个项目
```

必须：

- 基于任务逐步扩展上下文
- 优先局部分析

---

## 禁止自动读取 node_modules

除非：

- 用户明确要求
- 分析第三方源码
- Debug patch 问题

否则禁止。

---

## 禁止自动读取大型资源

禁止默认读取：

```txt
*.png
*.jpg
*.jpeg
*.mp4
*.zip
*.onnx
*.pth
*.safetensors
```

---

## 禁止读取构建输出

禁止：

```txt
dist/
build/
.next/
```

这些属于：

- 自动生成内容
- 非真实源码

---

# 五、渐进式上下文扩展（核心机制）

Agent 不应一开始读取大量文件。

必须：

## 第一阶段

只读取：

- 当前文件
- 当前模块

---

## 第二阶段

若信息不足：

扩展到：

- 同目录
- 相邻模块

---

## 第三阶段

仍不足时：

扩展到：

- 配置
- 全局状态
- 路由

---

## 最终阶段

仅在必要时：

- 全项目搜索

---

# 六、Context Budget（上下文预算）

Agent 必须控制上下文规模。

优先：

- 少量高相关文件

而不是：

- 大量低相关文件

---

# 七、前端项目特别规则（重要）

对于 React / Next.js / Vue 项目：

真正高价值内容通常是：

```txt
src/
components/
hooks/
pages/
app/
stores/
```

而以下内容默认低价值：

```txt
public/
assets/
node_modules/
dist/
coverage/
```

尤其：

```txt
public/models/
public/textures/
assets/images/
```

通常体积巨大但与逻辑无关。

---

# 八、推荐读取顺序

推荐：

```txt
1. 当前文件
2. 当前组件
3. 相邻 hooks/store
4. 页面入口
5. 配置文件
6. 文档
```

不推荐：

```txt
1. node_modules
2. assets
3. public
4. dist
```

---

# 九、输出行为规范

当 Agent 跳过大型目录时：

输出：

```txt
Skipped low-relevance directories:
- node_modules/
- public/assets/
- dist/

Reason:
Context optimization & relevance filtering.
```

---

# 十、最终原则

> Agent 的目标不是“读取更多”。而是： “读取最相关的内容”。

高质量上下文：

- 更精准
- 更稳定
- 更低 token
- 更强 reasoning
- 更少幻觉
- 更少错误修改