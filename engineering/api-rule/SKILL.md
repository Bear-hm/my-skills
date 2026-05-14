---
name: frontend-api-integration
description: 纯前端对接后端接口技能，后端代码已完成，根据后端接口、DTO、VO字段生成规范的前端API代码（Vue3+TS+request封装），严格以后端字段为准
---

# 前端对接后端接口规范

本技能用于 **前端对接已开发完成的后端接口**，不生成任何后端代码，仅根据后端提供的：
- 接口地址
- 请求方式
- 入参DTO
- 出参VO

自动生成**规范、可直接联调**的前端接口代码。

---

## 核心原则

| 原则 | 说明 |
|------|------|
| **以后端接口定义为绝对标准** | 前端严格遵循后端定义，不做任何主观调整 |
| **前端不修改、不自定义、不冲突** | 禁止前端私自改动字段或类型 |
| **字段不一致时跳过并询问** | 发现冲突立即停止，确认后再继续 |
| **只生成前端代码** | 不生成任何后端代码 |

---

## 何时使用

- [x] 后端接口已开发完成，需要前端对接联调时
- [x] 需要根据后端 DTO / VO 生成前端 TS 类型时
- [x] 需要在项目中创建规范化的 API 接口模块时
- [x] 使用 Vue3 + Vite + TypeScript + request 封装时
- [x] 需要按模块管理 `api/xxx/index.ts` + `type.ts` 时
- [x] 需要前后端字段严格对齐、类型安全时

---

## 执行步骤

1. **获取后端接口信息**（地址、方法、入参、出参）
2. **根据后端 DTO 生成前端请求类型**
3. **根据后端 VO 生成前端响应类型**
4. **生成规范的 API 接口方法**
5. **校验字段完全匹配**，输出可直接使用代码

---

## 输出内容（仅前端）

### 1. 前端接口文件：`api/模块/index.ts`

- 使用 `enum API` 管理接口地址
- 使用 `request` 统一发送请求
- 完整注释
- 严格对应后端接口

### 2. 类型定义文件：`api/模块/type.ts`

- **请求类型**：来自后端 DTO
- **响应类型**：来自后端 VO
- **字段、类型、名称 100% 与后端一致**

### 3. 接口对接说明

- 接口地址
- 请求方式
- 参数说明
- 返回值说明

---

## 前端项目固定规范（必须遵守）

### 目录结构
api/
  模块名/
  index.ts #接口请求方法
  type.ts # TS 类型定义

### 固定技术栈

- Vue3 + Vite + TypeScript
- 使用 `@/utils/request` 统一请求
- 接口路径使用 `enum API` 管理
- 类型统一放在 `type.ts`
- 接口方法统一以 `reqXxx` 命名

---

## 代码示例（固定格式）

### `api/xxx/index.ts`

```typescript
import request from '@/utils/request'
import type { XxxParams, XxxResponse } from './type'

enum API {
  LIST = '/xxx/list',
  DETAIL = '/xxx/detail',
  ADD = '/xxx/add',
  UPDATE = '/xxx/update',
  DELETE = '/xxx/delete',
}

// 获取列表
export function reqGetXxxList(params: XxxParams) {
  return request<XxxResponse>({
    url: API.LIST,
    method: 'get',
    params
  })
}
```
## 注意事项

>  后端接口已完成，本技能只做前端对接
> - 以后端定义为唯一标准
> - 字段冲突时会提示并询问
> - 生成代码可直接复制、直接联调