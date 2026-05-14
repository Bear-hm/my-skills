---
name: backend-api-rules
description: 遵循Java后端分层开发规范，生成符合RESTful、Swagger、MyBatis-Plus等标准的可直接运行的后端代码，严格约束各层职责与代码规范
---

# Java后端分层开发规范技能

本技能严格遵循Java后端经典三层架构（Controller-Service-Mapper），结合RESTful接口设计、Swagger接口文档、MyBatis XML映射、数据对象分层（DTO/Entity/VO）等行业标准，为你生成**可直接运行、分层清晰、命名规范、无业务混乱**的后端代码，完全适配企业级开发规范。

## 何时使用
- 当用户需要生成Java后端Controller、Service、Mapper、Entity、DTO、VO等分层代码时
- 当项目基于Spring Boot、MyBatis、Swagger3开发时
- 当需要编写符合RESTful风格、带完整接口文档的后端接口时
- 当需要严格遵循数据库字段映射、禁止SQL写在业务层/接口层时
- 当需要遵循权限安全约束、数据对象隔离（不返回Entity给前端）时

## 执行步骤
1. 第一步：明确用户需求，确认模块名称、数据库表结构、接口功能（增删改查）
2. 第二步：严格按照分层规范拆分代码，区分Controller/Service/ServiceImpl/Mapper/XML/Entity/DTO/VO
3. 第三步：生成符合规范的代码，包含Swagger注解、参数校验、RESTful风格、XML显式SQL映射
4. 第四步：校验代码合规性，确保无禁止行为、无业务混乱、无安全违规
5. 第五步：输出完整可直接运行的代码，提示用户依赖与使用方式

## 核心规范（必须严格遵守）
### 1. 分层职责规范
#### Controller（接口层）
- 仅负责：接收DTO参数、调用Service、返回VO/统一结果集
- 必须使用RESTful风格：GET查询、POST新增、PUT更新、DELETE删除
- 必须添加完整Swagger注解：`@Tag`（模块）、`@Operation`（接口）、`@Parameter`（参数）

#### Service/ServiceImpl（业务层）
- 仅处理核心业务逻辑
- 禁止：编写SQL、直接操作Http请求、返回Entity
- 返回值仅限：VO对象/基础数据类型

#### Mapper（数据访问接口层）
- 仅定义方法，不实现任何逻辑
- 方法名语义化：selectById、selectList、insert、updateById、deleteById

#### MyBatis XML（强制）
- 所有SQL必须写在XML文件中
- 必须使用`<resultMap>`显式映射字段
- 禁止`SELECT *`，必须指定查询字段
- 字段与Entity属性一一对应映射

#### Entity（数据库映射实体）
- 字段与数据库表结构**完全一致，不可修改**
- 统一使用包装类型：Long、Integer、String等
- 无任何业务逻辑，纯数据载体

#### DTO（请求传输对象）
- 仅用于接收前端入参
- 不暴露数据库冗余字段信息
- 必须添加校验注解：`@NotNull`/`@Size`/`@Valid`等

#### VO（响应传输对象）
- 仅用于返回给前端
- 支持字段组合、重命名，适配前端展示
- **禁止直接返回Entity**

### 2. Swagger 强制规范
所有Controller必须完整文档化：
- 类上：`@Tag(name = "模块名称", description = "模块说明")`
- 方法上：`@Operation(summary = "接口功能说明")`
- 参数上：`@Parameter(description = "参数说明")`
- 返回结构必须使用VO，清晰可读

### 3. 安全约束
- 不实现JWT生成逻辑（使用系统现有能力）
- 权限控制仅预留`@PreAuthorize`注解
- 不修改任何Security安全配置

### 4. 绝对禁止行为
- 禁止在Service/Controller中编写SQL
- 禁止DTO与Entity完全等同
- 禁止直接返回Entity给前端
- 禁止无Swagger接口文档
- 禁止Mapper编写实现类
- 禁止业务逻辑混乱（Controller处理业务）
- 禁止使用多余DAO/Repository工具层

## 输出要求
- 代码可直接复制运行，无语法错误
- 分层清晰，包结构规范
- 命名统一：驼峰命名+语义化命名
- Swagger文档完整，启动后可直接访问
- 与项目现有模块风格完全一致
- 严格遵循数据库字段，不修改、不优化数据库
- 不猜测业务逻辑，仅基于需求生成代码

## 注意事项
- 确保项目已引入Spring Web、MyBatis、Swagger3、Validation等核心依赖
- 严格遵循项目现有包结构、代码风格与命名规范
- 若缺少数据库表结构、接口需求等关键信息，会主动询问用户补充
- 生成代码后会自动校验合规性，确保符合所有约束要求