---
name: file-create-gitignore
description: 在创建新文件后，自动检查该文件是否应该加入 .gitignore，并在必要时更新 .gitignore。适用于 AI Agent / Coding Agent / 自动化开发流程。
---

# file-create-gitignore

## 目标

当 Agent 创建新文件、目录、缓存文件、构建产物、临时文件或敏感配置文件时：

1. 自动判断该文件是否应该被 Git 忽略
2. 若应该忽略：
   - 检查 `.gitignore` 是否已有对应规则
   - 若没有，则自动追加
3. 保持 `.gitignore` 结构整洁
4. 避免提交缓存、构建产物、日志、密钥等无意义或危险文件

---

# 使用时机

在以下行为后立即执行：

- 新建文件
- 新建目录
- 初始化项目
- 安装依赖
- 构建项目
- 生成缓存
- 下载模型/资源
- 创建环境变量文件
- 生成日志文件

---

# 核心规则

## 一、优先判断文件是否属于以下类别

### 1. 构建产物

应加入 `.gitignore`

示例：

```txt
dist/
build/
out/
.next/
.nuxt/
coverage/
target/
bin/
obj/
```

---

### 2. 依赖目录

```txt
node_modules/
vendor/
.pnpm-store/
.pnp/
```

---

### 3. 缓存文件

```txt
.cache/
.tmp/
temp/
.parcel-cache/
.turbo/
vite.svg
*.tsbuildinfo
```

---

### 4. 日志文件

```txt
logs/
*.log
npm-debug.log*
pnpm-debug.log*
yarn-debug.log*
```

---

### 5. 环境变量与敏感信息

```txt
.env
.env.local
.env.*
*.pem
*.key
secret.json
credentials.json
```

必须特别关注：

* API Key
* Token
* 数据库密码
* OAuth 凭证
* Firebase 配置
* 私钥

---

### 6. IDE / 系统文件

```txt
.DS_Store
.idea/
.vscode/
Thumbs.db
```

---

### 7. AI / 数据 / 模型缓存

```txt
models/
.agent/
.codex/
.cursor/
checkpoints/
*.ckpt
*.pt
*.pth
*.onnx
*.safetensors
```
### 8. 其他

输出文件夹，项目临时产物：比如ppt文件、临时数据文件，与项目代码无关联。
```txt
outputs/
```
大文件默认建议忽略。
---

# 二、判断逻辑

当创建文件后：

## Step 1

读取：

```txt
.gitignore
```

若不存在：

* 自动创建 `.gitignore`

---

## Step 2

判断新文件路径：

例如：

```txt
logs/runtime.log
```

是否匹配：

* 日志
* 缓存
* 构建产物
* 临时文件
* 密钥文件
* IDE 文件

---

## Step 3

若需要忽略：

检查 `.gitignore` 是否已有规则。

例如：

```txt
*.log
```

已经存在，则不重复添加。

---

## Step 4

若不存在规则：

自动追加最小必要规则。

例如：

```txt
logs/
```

或：

```txt
*.log
```

优先：

* 使用目录级规则
* 使用通配规则
* 避免添加具体文件名（除敏感文件）

---

# 三、规则生成规范

## 推荐

```txt
logs/
.cache/
dist/
.env.local
```

## 不推荐

```txt
logs/runtime.log
dist/main.js
```

原因：

* 规则过细
* 可维护性差
* 易遗漏

---

# 四、避免错误忽略

以下文件默认不应加入 `.gitignore`

## 源代码

```txt
src/
app/
components/
pages/
```

---

## 配置模板

```txt
.env.example
```

---

## 文档

```txt
README.md
docs/
```

---

## 锁文件（默认保留）

```txt
package-lock.json
pnpm-lock.yaml
yarn.lock
```
除非用户明确要求忽略。

---
# 白名单 (Never Ignore)

以下文件默认禁止加入 .gitignore：

```txt
README.md
LICENSE
.env.example
.env.template
package-lock.json
pnpm-lock.yaml
yarn.lock
Cargo.lock
```

除非用户明确要求。
# 五、执行输出规范

当自动更新 `.gitignore` 时：

输出：

```txt
Detected generated/cache/sensitive file.
Updated .gitignore: + logs/
```

若无需更新：

```txt
No gitignore update required.
```

---

# 六、Agent 强制行为

Agent 创建以下内容时必须触发检查：

* `.env`
* `dist`
* `build`
* `coverage`
* `logs`
* `tmp`
* `cache`
* AI 模型文件
* 下载文件
* 二进制文件
* 自动生成文件

---

# 七、最佳实践

## 推荐按类别组织 .gitignore

示例：

```gitignore
# dependencies
node_modules/

# build
dist/
.next/

# logs
*.log

# env
.env.local

# cache
.cache/
```

---

# 八、技能目标

让 Agent：

* 不再遗漏 `.gitignore`
* 避免仓库污染
* 避免提交敏感信息
* 提升工程规范
* 更符合真实开发流程

---

# 九、最终原则

> “任何自动生成、可再生、敏感、缓存、依赖、日志类文件，在创建后都必须经过 gitignore 判断流程。”

