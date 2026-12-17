# 辰光 Agent 平台 — 项目说明书 V2（PRD）

| 项 | 内容 |
|---|---|
| 文档名称 | `PROJECT_SPEC_V2.md` |
| 版本 | V2.0 |
| 日期 | 2026-12-17 |
| 基线文档 | `docs/PROJECT_SPEC.md`（V1） |
| 文档状态 | 评审通过（作者自审 + 用户评审） |
| 本次新增需求 | **RBAC 模块**：认证（Authentication）+ 授权（Authorization），前后端完整闭环 |

---

## 1. 背景与目标

### 1.1 项目现状

辰光 Agent 平台是企业级 AI Agent 管理平台，前后端分离：后端 FastAPI（异步）+ SQLAlchemy 2.0（本地开发 SQLite，可选 MySQL），前端 React 19 + TypeScript + Vite。平台已具备 Agent、模型/供应商、Prompt、知识库、工具、用户/角色/权限、认证/验证码等能力。

> 说明：V1 文档中「Agent/模型/Prompt/知识库/工具等业务模块待实现」等描述已过时，以本文档第 2 节校正后的现状为准。

### 1.2 问题陈述

- **认证已经打通**：`POST /api/v1/auth/login`（验证码 → bcrypt 密码校验 → JWT）、`get_current_user` 依赖、前端登录页与 `AuthGuard` 均已存在。
- **授权完全缺失**：`User`、`Role`、`Permission` 及其关联表已建好，`init_data.py` 也预置了权限码，`User.is_superuser` 字段已存在——但**没有任何接口检查权限**。目前除 `/users/me` 和知识库上传外，其余接口（包括用户/角色/权限的 CRUD）未登录或任意登录用户都可直接调用。
- **前端只有登录态控制**：侧边栏菜单静态写死，`AuthGuard` 只判断是否登录，不区分角色/权限；`apiClient` 只处理 HTTP 401，无法识别后端以 HTTP 200 + 业务码返回的 401/403。

### 1.3 本次目标

落地 **RBAC（基于角色的访问控制）**，包含两个用例，并覆盖前端到后端：

1. **认证（Authentication）**：确认并保留现有登录能力（登录即认证），补齐前端对未认证/登录过期的统一处理。
2. **授权（Authorization）**：判断「某用户是否有权限操作某资源」。用户 → 角色 → 权限（M:N / M:N），接口级强制校验（后端为准），前端菜单、路由、操作按钮按权限展示。

### 1.4 成功标准

- 除白名单外，所有后端接口未登录不可访问、无权限不可操作、有权限正常工作、超级管理员全部放行。
- 前端登录后，侧边栏菜单、可直接访问的路由、页面操作按钮均与当前用户权限一致。
- 有自动化测试保证权限覆盖（新增接口漏挂权限会导致测试失败）。
- 不破坏现有功能：管理员（超管）登录后，现有所有页面/接口行为与改动前一致。

---

## 2. 现状基线（V2 校正）

### 2.1 后端已实现模块

| 模块 | 路由前缀（`/api/v1` 下） | 状态 |
|---|---|---|
| 认证 auth | `/auth` | ✅ 已实现（登录） |
| 验证码 captcha | `/captcha` | ✅ 已实现 |
| 用户 user | `/users` | ✅ 已实现 |
| 角色 role | `/roles` | ✅ 已实现 |
| 权限 permission | `/permissions` | ✅ 已实现 |
| 供应商 provider | `/providers` | ✅ 已实现 |
| 模型 model | `/models` | ✅ 已实现 |
| Prompt prompt | `/prompts` | ✅ 已实现 |
| 知识库 knowledge | `/knowledge-bases` | ✅ 已实现（含 MinIO 上传、分段、检索测试） |
| 工具 tool | `/tools` | ✅ 已实现 |
| Agent agent | `/agents` | ✅ 已实现 |
| 健康检查 | `GET /health` | ✅ 已实现 |

### 2.2 前端现状

- 页面覆盖：工作台、Agent、模型/供应商、Prompt、知识库、工具、对话日志、数据统计、系统管理（用户/角色/权限/API 密钥/审计/告警/系统配置）、登录、个人资料/设置。
- 数据服务层通过 `VITE_USE_MOCK` 在 Mock 与真实 API 间切换（当前 `app/.env.local` 为 `VITE_USE_MOCK=false`）。
- 后端**未实现**的接口对应模块：对话日志、数据统计、API 密钥、审计日志、告警规则、系统配置（前端为 Mock/预留）。

### 2.3 与 V1 的差异校正

| 项 | V1 描述 | V2 实际情况 |
|---|---|---|
| 业务模块后端 | 待实现 | 已实现（Agent/模型/Prompt/知识库/工具/供应商） |
| 数据库 | MySQL | 本地开发默认 SQLite（`sqlite+aiosqlite:///./chenguang.db`），Docker Compose 提供可选 MySQL/Redis/MinIO |
| 缓存 | Redis | 本地默认 fakeredis（内存实现，接口与 Redis 一致） |
| 认证 / 授权 | 未区分 | 认证已实现；授权为本次新增需求（第 3、4 节） |

---

## 3. 术语与概念

| 术语 | 定义 |
|---|---|
| 认证（Authentication） | 确认请求者身份，即登录与令牌校验 |
| 授权（Authorization） | 确认已认证用户是否有权对某资源执行某操作 |
| 权限码（Permission Code） | 授权判定的最小单元，格式 `模块:操作`，如 `user:create`、`agent:list` |
| 通配权限 | `模块:*` 表示该模块全部操作权限；`*` 表示全部权限 |
| 角色（Role） | 一组权限的集合，如 `admin`（管理员）、`operator`（运营人员） |
| 超级管理员 | `User.is_superuser = true` 的用户，绕过所有权限校验 |
| 白名单 | 无需认证即可访问的接口（登录、验证码、健康检查、API 文档） |

---

## 4. 需求规格

### 4.1 需求总览

| 编号 | 需求 | 类型 | 优先级 |
|---|---|---|---|
| R1 | 认证：登录、验证码、JWT 校验、未认证返回 401（保留现有能力） | 基线确认 | P0 |
| R2 | 授权模型：用户-角色-权限 + 权限码规范 + 通配规则 + 超管放行 | 新增 | P0 |
| R3 | 后端接口级鉴权：`require_permission` 依赖挂到每个业务接口 | 新增 | P0 |
| R4 | 当前用户权限查询接口：`GET /api/v1/users/me/permissions` | 新增 | P0 |
| R5 | 权限数据初始化与存量库一次性升级补齐 | 新增 | P0 |
| R6 | 前端权限数据加载与状态管理（含 Mock 模式） | 新增 | P0 |
| R7 | 前端菜单 / 路由 / 操作按钮按权限显隐 | 新增 | P0 |
| R8 | 前端统一处理业务码 401 / 403 | 新增 | P0 |
| R9 | 自动化测试：权限判定单测 + 路由权限覆盖率扫描 | 新增 | P0 |
| R10 | 授权管理防提权护栏（授予边界、自改角色、超管账号与 admin 角色保护、权限码不可变与格式校验） | 新增 | P0 |

### 4.2 用例一：认证（Authentication，即登录）

> 现有能力，本次保留并纳入需求基线；仅补齐前端对业务码 401 的处理（见 4.6）。

| 用例 | 说明 |
|---|---|
| UC-AUTH-01 获取验证码 | `GET /api/v1/captcha` 返回 `{key, image(base64)}`，验证码存缓存 5 分钟 |
| UC-AUTH-02 登录 | `POST /api/v1/auth/login`，请求体 `{username, password, captcha_key, captcha_code}`；依次校验验证码、用户存在且启用、密码（bcrypt）；更新 `last_login`；返回 `access_token`（JWT，HS256，30 分钟有效） |
| UC-AUTH-03 携带令牌访问 | 请求头 `Authorization: Bearer <token>`；`get_current_user` 解析并查询用户，用户不存在或已禁用视为未认证 |
| UC-AUTH-04 未认证 | 未携带/无效/过期令牌访问受保护接口，返回业务码 `401`（`{"code":401,"message":"未登录或 token 已过期","data":null}`，HTTP 200） |

**认证错误码（现有，保留）**：`10002` 用户不存在、`10003` 密码错误、`10004` 用户已被禁用；验证码错误由 captcha 模块返回对应业务码。

**本次不在认证范围内**（见第 5 节）：刷新令牌、服务端登出/令牌黑名单、密码找回/修改、多因素认证、第三方登录。

### 4.3 用例二：授权（Authorization）

#### 4.3.1 权限模型

```
User ──M:N──> Role ──M:N──> Permission
      user_roles      role_permissions
```

- 权限码挂在 `Permission.code` 上；用户的权限集合 = 其所有角色的权限码并集（去重）。
- `User.is_superuser = true` → 视为拥有全部权限，直接放行。
- 一个用户可以拥有多个角色；一个角色可以拥有多个权限码。

#### 4.3.2 权限码规范与匹配规则

- 格式：`模块:操作`，全小写；多单词操作使用短横线（如 `user:assign-role`、`knowledge:doc-upload`）。
- 匹配规则（`has_permission(user, code)`）：
  1. `user.is_superuser` 为真 → `true`；
  2. 用户权限码集合包含 `code` 精确匹配 → `true`；
  3. 用户权限码集合包含 `模块:*`（取 `code` 冒号前的模块部分，如 `agent:*`）或 `*` → `true`；
  4. 否则 → `false`。
- 权限码在代码中集中定义（常量/枚举），接口声明处引用常量，不允许散落裸字符串。
- 权限判定数据来源：每次请求从数据库读取当前用户的角色与权限（现有 `User.roles`、`Role.permissions` 均为 `lazy="selectin"` 立即加载），**不把权限列表写入 JWT**，因此角色/权限变更后，下一次请求立即生效，无需用户重新登录。

#### 4.3.3 授权判定流程（后端）

对每个受保护接口：

1. 依赖 `require_permission(code)` 先执行 `get_current_user`（认证）→ 失败抛业务码 `401`；
2. 加载用户权限集合并按 4.3.2 匹配 → 不通过抛业务码 `403`，消息 `无权限访问该资源`；
3. 通过 → 正常执行业务逻辑。

统一响应格式沿用现有 `BizException` 约定：HTTP 200，body `{"code": 403, "message": "无权限访问该资源", "data": null}`。

#### 4.3.4 用例清单

| 用例 | 前置 | 步骤 | 预期 |
|---|---|---|---|
| UC-AUTHZ-01 有权限访问 | 已登录，角色含所需权限码（精确或通配） | 调用接口 | 成功返回业务数据 |
| UC-AUTHZ-02 无权限访问 | 已登录，角色不含所需权限码 | 调用接口 | 业务码 `403`，消息「无权限访问该资源」，不执行业务逻辑、不写库 |
| UC-AUTHZ-03 超管放行 | `is_superuser=true` | 调用任意受保护接口 | 无需角色权限即成功 |
| UC-AUTHZ-04 未登录 | 无/无效/过期令牌 | 调用受保护接口 | 业务码 `401`（与现有一致） |
| UC-AUTHZ-05 权限变更即时生效 | 管理员修改角色权限或用户角色 | 原用户不重新登录再次请求 | 新权限立即生效（基于每次请求读库） |
| UC-AUTHZ-06 查询我的权限 | 已登录 | `GET /api/v1/users/me/permissions` | 返回当前用户的 `is_superuser`、角色编码、权限码列表（去重） |

#### 4.3.5 白名单与仅需登录的接口

**白名单（免认证、免权限）**：

- `POST /api/v1/auth/login`
- `GET /api/v1/captcha`、`POST /api/v1/captcha`
- `GET /health`
- FastAPI 文档：`/docs`、`/docs/oauth2-redirect`、`/redoc`、`/openapi.json`

**仅需登录（只需通过 `get_current_user`，不需要特定权限码）**：

- `GET /api/v1/users/me`
- `GET /api/v1/users/me/permissions`（本次新增）

**其余所有业务接口**（第 4.4 节矩阵内全部接口）均须挂载对应权限码。

#### 4.3.6 当前用户权限查询接口（新增）

`GET /api/v1/users/me/permissions`，仅需登录。

响应 `data`：

```json
{
  "is_superuser": false,
  "roles": ["operator"],
  "permissions": ["user:list", "role:list", "agent:list"]
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `is_superuser` | bool | 是否超级管理员 |
| `roles` | string[] | 用户的角色编码列表（`Role.code`，去重） |
| `permissions` | string[] | 用户通过角色获得的权限码列表（去重，保持稳定排序）；超管也返回其角色权限并集，前端以 `is_superuser` 为准 |

#### 4.3.7 授权管理防提权护栏

仅做「是否拥有 `role:assign` / `user:assign-role` / `permission:create` 等权限码」的判定会留下自我提权路径（有 `role:assign` 可给自己的角色加 `*`；有 `user:assign-role` 可给自己加 `admin` 角色；有 `permission:create` 可造出 `*` 权限码）。因此对授权管理类操作附加以下约束，违反时抛业务码 `403`（消息说明原因，如「不能授予超出自身权限的权限」）：

| 编号 | 规则 |
|---|---|
| G-01 | **不可授予超出自身权限的权限**：非超管调用 `PUT /api/v1/roles/{role_id}/permissions` 时，请求中的每个权限码都必须被操作者自身权限集覆盖（按 4.3.2 精确/通配规则判定）；且非超管不得授予通配权限（`*`、`模块:*`）。通配权限仅超管可授予 |
| G-02 | **不可授予超出自身权限的角色**：非超管调用 `PUT /api/v1/users/{user_id}/roles` 时，只能分配权限集是操作者自身权限集子集的角色；不得分配 `admin` 角色 |
| G-03 | **不能修改自己的角色**：非超管不得修改自己的角色列表（`user_id` 等于当前登录用户 id 时拒绝） |
| G-04 | **不能操作超管账号**：非超管不得修改超管账号的角色、不得删除超管账号；任何用户不得删除自己 |
| G-05 | **admin 角色保护**：非超管不得修改或删除 `admin` 角色、不得修改 `admin` 角色的权限 |
| G-06 | **权限码不可变且需合法**：`PUT /api/v1/permissions/{id}` 不允许修改 `code`（仅可改 name/description）；`code` 创建时校验格式 `^[a-z][a-z0-9-]*:(\*|[a-z][a-z0-9-]*)$` 或 `*`；仅超管可创建 `*` 与 `模块:*` 通配权限码 |

**超管豁免**：`is_superuser=true` 的用户不受 G-01、G-02、G-03、G-05 限制；G-04 中「不得删除自己」、G-06 格式校验对所有用户生效。护栏在后端服务层强制校验，前端过滤仅是体验优化（见 4.6.4）。

### 4.4 权限码清单与接口映射矩阵

> 下表覆盖当前后端全部业务接口。路径均为 `/api/v1` 前缀下的完整路径（不含前缀的在表格中写全）。

#### 4.4.1 用户 `/api/v1/users`

| 方法 | 路径 | 权限码 |
|---|---|---|
| POST | `/api/v1/users` | `user:create` |
| GET | `/api/v1/users/search` | `user:list` |
| GET | `/api/v1/users` | `user:list` |
| GET | `/api/v1/users/{user_id}` | `user:list` |
| GET | `/api/v1/users/{user_id}/roles` | `user:list` |
| PUT | `/api/v1/users/{user_id}/roles` | `user:assign-role` |
| DELETE | `/api/v1/users/{user_id}` | `user:delete` |
| GET | `/api/v1/users/me` | 仅需登录 |
| GET | `/api/v1/users/me/permissions` | 仅需登录（新增） |

> `user:update` 为既有种子中的预留权限码，当前无对应接口，保留定义。

#### 4.4.2 角色 `/api/v1/roles`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/roles/search` | `role:list` |
| GET | `/api/v1/roles/` | `role:list` |
| GET | `/api/v1/roles/{role_id}` | `role:list` |
| POST | `/api/v1/roles` | `role:create` |
| PUT | `/api/v1/roles/{role_id}` | `role:update` |
| DELETE | `/api/v1/roles/{role_id}` | `role:delete` |
| PUT | `/api/v1/roles/{role_id}/permissions` | `role:assign` |

#### 4.4.3 权限 `/api/v1/permissions`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/permissions/search` | `permission:list` |
| GET | `/api/v1/permissions/` | `permission:list` |
| GET | `/api/v1/permissions/{permission_id}` | `permission:list` |
| POST | `/api/v1/permissions` | `permission:create` |
| PUT | `/api/v1/permissions/{permission_id}` | `permission:update` |
| DELETE | `/api/v1/permissions/{permission_id}` | `permission:delete` |

#### 4.4.4 供应商 `/api/v1/providers`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/providers` | `provider:list` |
| GET | `/api/v1/providers/{provider_id}` | `provider:list` |
| POST | `/api/v1/providers` | `provider:create` |
| PUT | `/api/v1/providers/{provider_id}` | `provider:update` |
| DELETE | `/api/v1/providers/{provider_id}` | `provider:delete` |
| POST | `/api/v1/providers/{provider_id}/test` | `provider:test` |

#### 4.4.5 模型 `/api/v1/models`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/models` | `model:list` |
| GET | `/api/v1/models/{model_id}` | `model:list` |
| POST | `/api/v1/models` | `model:create` |
| PUT | `/api/v1/models/{model_id}` | `model:update` |
| DELETE | `/api/v1/models/{model_id}` | `model:delete` |

#### 4.4.6 Prompt `/api/v1/prompts`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/prompts` | `prompt:list` |
| GET | `/api/v1/prompts/{prompt_id}` | `prompt:list` |
| GET | `/api/v1/prompts/{prompt_id}/versions` | `prompt:list` |
| POST | `/api/v1/prompts` | `prompt:create` |
| PUT | `/api/v1/prompts/{prompt_id}` | `prompt:update` |
| DELETE | `/api/v1/prompts/{prompt_id}` | `prompt:delete` |
| POST | `/api/v1/prompts/{prompt_id}/publish` | `prompt:publish` |
| POST | `/api/v1/prompts/{prompt_id}/rollback` | `prompt:rollback` |

#### 4.4.7 知识库 `/api/v1/knowledge-bases`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/knowledge-bases` | `knowledge:list` |
| GET | `/api/v1/knowledge-bases/{kb_id}` | `knowledge:list` |
| GET | `/api/v1/knowledge-bases/{kb_id}/documents` | `knowledge:list` |
| GET | `/api/v1/knowledge-bases/{kb_id}/documents/{doc_id}/segments` | `knowledge:list` |
| GET | `/api/v1/knowledge-bases/{kb_id}/segments` | `knowledge:list` |
| POST | `/api/v1/knowledge-bases` | `knowledge:create` |
| PUT | `/api/v1/knowledge-bases/{kb_id}` | `knowledge:update` |
| PUT | `/api/v1/knowledge-bases/{kb_id}/config` | `knowledge:update` |
| DELETE | `/api/v1/knowledge-bases/{kb_id}` | `knowledge:delete` |
| POST | `/api/v1/knowledge-bases/{kb_id}/documents` | `knowledge:doc-upload` |
| DELETE | `/api/v1/knowledge-bases/{kb_id}/documents/{doc_id}` | `knowledge:doc-delete` |
| POST | `/api/v1/knowledge-bases/{kb_id}/documents/{doc_id}/retry` | `knowledge:doc-retry` |
| PUT | `/api/v1/knowledge-bases/{kb_id}/segments/{seg_id}` | `knowledge:segment-update` |
| DELETE | `/api/v1/knowledge-bases/{kb_id}/segments/{seg_id}` | `knowledge:segment-delete` |
| POST | `/api/v1/knowledge-bases/{kb_id}/retrieval-test` | `knowledge:retrieval-test` |

#### 4.4.8 工具 `/api/v1/tools`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/tools` | `tool:list` |
| GET | `/api/v1/tools/{tool_id}` | `tool:list` |
| POST | `/api/v1/tools` | `tool:create` |
| PUT | `/api/v1/tools/{tool_id}` | `tool:update` |
| DELETE | `/api/v1/tools/{tool_id}` | `tool:delete` |
| POST | `/api/v1/tools/{tool_id}/enable` | `tool:enable` |
| POST | `/api/v1/tools/{tool_id}/disable` | `tool:disable` |
| POST | `/api/v1/tools/{tool_id}/test` | `tool:test` |

#### 4.4.9 Agent `/api/v1/agents`

| 方法 | 路径 | 权限码 |
|---|---|---|
| GET | `/api/v1/agents` | `agent:list` |
| GET | `/api/v1/agents/{agent_id}` | `agent:list` |
| GET | `/api/v1/agents/{agent_id}/versions` | `agent:list` |
| POST | `/api/v1/agents` | `agent:create` |
| PUT | `/api/v1/agents/{agent_id}` | `agent:update` |
| DELETE | `/api/v1/agents/{agent_id}` | `agent:delete` |
| POST | `/api/v1/agents/{agent_id}/start` | `agent:start` |
| POST | `/api/v1/agents/{agent_id}/stop` | `agent:stop` |
| POST | `/api/v1/agents/{agent_id}/publish` | `agent:publish` |
| POST | `/api/v1/agents/{agent_id}/rollback` | `agent:rollback` |

#### 4.4.10 预留权限码（前端已有页面、后端尚未实现接口）

用于前端菜单/路由显隐，后端接口实现后直接复用：

| 权限码 | 对应前端菜单 | 说明 |
|---|---|---|
| `conversation:list` | 对话日志 `/conversations` | 前端 Mock/预留 |
| `analytics:list` | 数据统计 `/analytics` | 前端 Mock/预留 |
| `apikey:list` | API 密钥 `/system/api-keys` | 前端 Mock/预留 |
| `audit:list` | 审计日志 `/system/audit` | 前端 Mock/预留 |
| `alert:list` | 告警规则 `/system/alerts` | 前端 Mock/预留 |
| `setting:list` | 系统配置 `/system/settings` | 前端 Mock/预留 |

#### 4.4.11 通配权限（兼容现有种子数据）

现有种子中已存在模块通配权限码：`agent:*`、`model:*`、`prompt:*`、`knowledge:*`、`tool:*`。它们按 4.3.2 规则继续有效（分别放行对应模块的全部 `模块:操作` 权限）。`admin` 角色拥有全部权限定义。

### 4.5 预置角色与权限（种子数据）

| 角色 code | 名称 | 默认权限 |
|---|---|---|
| `admin` | 管理员 | 全部权限码（含通配）；演示账号 `admin / 123456` 同时 `is_superuser=true` |
| `operator` | 运营人员 | 各模块的 `:list` 只读权限：`user:list`、`role:list`、`permission:list`、`provider:list`、`model:list`、`prompt:list`、`knowledge:list`、`tool:list`、`agent:list`、`conversation:list`、`analytics:list`、`apikey:list`、`audit:list`、`alert:list`、`setting:list` |

**初始化与升级策略（一次性升级，不做每次启动对账）**：

- **全新数据库**：`init_data.py` 建表并写入演示数据（含上述角色、权限定义与授权）。
- **存量数据库**：通过**一次性**升级补齐——利用已有 `alembic_version` 执行一次性数据迁移（如新增一个 alembic 数据迁移；不新增表/字段），补齐缺失的权限定义行并补全角色授权（`admin` 角色拥有全部权限、`operator` 拥有各模块 `:list` 权限），只增不删、不改已有授权，不清空已有业务数据。
- **升级后不再自动对账**：管理员之后撤销/调整的角色权限不会在下次启动时被恢复；之后通过接口新建的权限码也不会自动加入 `admin` 角色（超管用户天然全部放行，不受影响）。
- **存量无角色用户保持无角色**：升级不自动给没有任何角色的非超管用户分配角色（不静默赋权）；这些用户登录后无可见菜单、业务接口返回 403，直到管理员在用户管理中为其分配角色；超管不受影响。

### 4.6 前端权限控制需求

#### 4.6.1 权限数据加载

- 登录成功后、或页面刷新且本地已有 token 时，调用 `GET /api/v1/users/me/permissions` 获取当前用户的 `is_superuser / roles / permissions`。
- 加载中状态不得误判为「无权限」而闪隐菜单；加载失败按错误处理（401 走登录跳转）。
- 权限数据存放于前端权限上下文（见 4.7），页面通过统一的 `hasPermission(code)` 判断。
- Mock 模式（`VITE_USE_MOCK=true`）：返回全部权限且 `is_superuser=true`，保证 Mock 模式下界面完整可用。
- 权限变更的可见时机：后端即时生效；前端在重新登录或刷新页面后更新。

#### 4.6.2 菜单显隐映射

侧边栏菜单项配置权限码，无权限则隐藏；「系统管理」分组在无任何可见子菜单时整体隐藏：

| 菜单项 | 路径 | 所需权限 |
|---|---|---|
| 工作台 | `/` | 仅需登录 |
| Agent管理 | `/agents` | `agent:list` |
| 模型管理 | `/models` | `model:list` |
| Prompt管理 | `/prompts` | `prompt:list` |
| 知识库 | `/knowledge` | `knowledge:list` |
| 工具管理 | `/tools` | `tool:list` |
| 对话日志 | `/conversations` | `conversation:list` |
| 数据统计 | `/analytics` | `analytics:list` |
| 系统管理 → 用户管理 | `/system/users` | `user:list` |
| 系统管理 → 角色管理 | `/system/roles` | `role:list` |
| 系统管理 → 权限管理 | `/system/permissions` | `permission:list` |
| 系统管理 → API密钥 | `/system/api-keys` | `apikey:list` |
| 系统管理 → 审计日志 | `/system/audit` | `audit:list` |
| 系统管理 → 告警规则 | `/system/alerts` | `alert:list` |
| 系统管理 → 系统配置 | `/system/settings` | `setting:list` |

#### 4.6.3 路由守卫映射

直接输入 URL 访问无权限路由时，不得渲染页面内容，统一跳转到 403 无权限页面（新增 `/403` 页面）；`/profile`、`/settings` 仅需登录。

| 路由 | 所需权限 |
|---|---|
| `/agents`、`/agents/:id`、`/agents/:id/test`、`/agents/:id/versions`、`/agents/:id/monitor` | `agent:list` |
| `/agents/create` | `agent:create` |
| `/agents/:id/edit` | `agent:update` |
| `/models`、`/models/:id/test` | `model:list` |
| `/models/create` | `model:create` |
| `/models/:id/edit` | `model:update` |
| `/models/providers` | `provider:list` |
| `/prompts`、`/prompts/:id/versions` | `prompt:list` |
| `/prompts/create` | `prompt:create` |
| `/prompts/:id/edit` | `prompt:update` |
| `/knowledge`、`/knowledge/:id`、`/knowledge/:id/documents`、`/knowledge/:id/segments`、`/knowledge/:id/test` | `knowledge:list` |
| `/knowledge/create` | `knowledge:create` |
| `/tools`、`/tools/:id` | `tool:list` |
| `/tools/create` | `tool:create` |
| `/conversations`、`/conversations/:id` | `conversation:list` |
| `/analytics`、`/analytics/costs`、`/analytics/evaluation` | `analytics:list` |
| `/system/users` | `user:list` |
| `/system/roles` | `role:list` |
| `/system/permissions` | `permission:list` |
| `/system/api-keys` | `apikey:list` |
| `/system/audit` | `audit:list` |
| `/system/alerts` | `alert:list` |
| `/system/settings` | `setting:list` |
| `/profile`、`/settings`、`/`（工作台） | 仅需登录 |

#### 4.6.4 操作按钮显隐

页面内的操作按钮/入口按权限渲染：**无权限时不渲染该按钮**（不是仅置灰）。至少覆盖以下操作（与 4.4 权限码一致）：

| 页面/操作 | 所需权限 |
|---|---|
| 用户管理：新建用户 | `user:create` |
| 用户管理：分配角色 | `user:assign-role` |
| 用户管理：删除用户 | `user:delete` |
| 角色管理：新建 / 编辑 / 删除角色 | `role:create` / `role:update` / `role:delete` |
| 角色管理：分配权限 | `role:assign` |
| 权限管理：新建 / 编辑 / 删除权限 | `permission:create` / `permission:update` / `permission:delete` |
| 模型管理：添加模型 / 编辑 / 删除 / 测试 | `model:create` / `model:update` / `model:delete` / `model:list` |
| 供应商管理：新建 / 编辑 / 删除 / 测试连接 | `provider:create` / `provider:update` / `provider:delete` / `provider:test` |
| Agent：新建 / 编辑 / 删除 / 启动 / 停止 / 发布 / 回滚 | `agent:create` / `agent:update` / `agent:delete` / `agent:start` / `agent:stop` / `agent:publish` / `agent:rollback` |
| Prompt：新建 / 编辑 / 删除 / 发布 / 回滚 | `prompt:create` / `prompt:update` / `prompt:delete` / `prompt:publish` / `prompt:rollback` |
| 知识库：新建 / 编辑 / 删除 / 上传文档 / 删除文档 / 重试文档 / 编辑分段 / 删除分段 / 检索测试 | `knowledge:create` / `knowledge:update` / `knowledge:delete` / `knowledge:doc-upload` / `knowledge:doc-delete` / `knowledge:doc-retry` / `knowledge:segment-update` / `knowledge:segment-delete` / `knowledge:retrieval-test` |
| 工具：新建 / 编辑 / 删除 / 启用 / 禁用 / 测试 | `tool:create` / `tool:update` / `tool:delete` / `tool:enable` / `tool:disable` / `tool:test` |

> 各页面内所有会产生写操作或管理操作的按钮均应纳入上述权限控制；列表查看类页面入口已由菜单/路由守卫控制。

**与防提权护栏对应的前端体验**：分配角色 / 分配权限弹窗中的可选项按 4.3.7 同规则过滤（非超管只展示自己可授予的角色/权限码）；非超管不显示自己所在行与超管账号行的「分配角色」按钮，不显示 `admin` 角色的「编辑/删除/分配权限」按钮，用户行「删除」按钮对自己与超管账号不显示。前端过滤仅为体验，后端仍强制校验。

#### 4.6.5 前端 401 / 403 统一处理

`apiClient`（`app/src/services/api/client.ts`）需区分业务码：

- 业务码 `401`（后端以 HTTP 200 返回）：清除本地 token，跳转 `/login`（当前只处理 HTTP 状态 401，需补充业务码判断）。
- 业务码 `403`：不跳转登录、不清 token，向调用方抛出带后端 `message` 的错误（「无权限访问该资源」），页面展示错误提示即可。
- HTTP 状态 401/403 保持现有/兼容处理。

### 4.7 设计方案（已选定）

#### 4.7.1 方案选型

| 方案 | 描述 | 取舍 | 结论 |
|---|---|---|---|
| **方案一：FastAPI 依赖注入，逐接口挂权限守卫** | `src/core/` 提供 `require_permission(code)` 依赖工厂，内部复用 `get_current_user` 并做权限判定；每个业务接口挂载所需权限码 | 改动约 70 个接口签名，机械、显式、可审计、符合 FastAPI 惯用法；可写测试扫描路由防漏挂 | **选定** |
| 方案二：集中式「路由 → 权限码」映射表 + 中间件 | 单独映射表 + 中间件统一拦截 | 映射表与真实路由两处维护易漂移；中间件需自行做路径参数匹配、重复解析 token/查库；非 FastAPI 惯用法 | 未选 |
| 方案三：Casbin 策略引擎 | 引入 casbin + 适配器，策略落库 | 现有 User-Role-Permission 表已建模，再引一套规则模型重复；接口映射照样要写；多一个依赖和概念，对当前规模过重 | 未选 |

前端权限控制采用：权限上下文（Provider + `usePermission` hook）+ 菜单配置权限字段 + 路由守卫组件 + 按钮级 `<Can>` 组件。

#### 4.7.2 后端设计要点

- **新增 `src/core/permissions.py`**：
  - 权限判定：`get_user_permission_codes(user) -> set[str]`、`has_permission(user, code) -> bool`（规则见 4.3.2）。
  - 依赖工厂：`require_permission(code: str) -> Callable`，返回 FastAPI 依赖；依赖 `get_current_user`，判定不通过抛 `BizException(code=403, message=ERR_FORBIDDEN_MSG)`；通过时返回当前登录用户对象（便于处理函数复用）。
  - 权限码常量（如 `PermissionCode` 常量类/枚举），供接口声明与种子数据共用，避免硬编码拼写错误。
- **`src/core/exceptions.py`**：新增 `ERR_FORBIDDEN = 403`、`ERR_FORBIDDEN_MSG = "无权限访问该资源"`。
- **接口绑定**：各 `src/modules/*/api.py` 中，除 4.3.5 白名单与仅需登录接口外，每个路由声明处挂载对应权限依赖（形如 `user: User = Depends(require_permission(PermissionCode.USER_CREATE))`，或使用路由装饰器 `dependencies=[Depends(...)]`，全局统一一种写法）。已使用 `Depends(get_current_user)` 的知识库上传等接口改为对应权限依赖。
- **新增接口**：`GET /api/v1/users/me/permissions`（放在 `/users/{user_id}` 路由之前），响应 Schema `UserPermissionsRead`（字段见 4.3.6）。
- **防提权护栏**：在 `RoleService`、`UserService`、`PermissionService` 的服务层实现 4.3.7 的 G-01~G-06（不只在路由层校验），违反抛 `BizException(403, ...)`。
- **数据初始化与一次性升级**：更新 `init_data.py` 供全新库使用；存量库通过一次性数据迁移（利用现有 `alembic_version`，如新增 alembic 数据迁移，只执行一次）补齐权限定义与角色授权，之后启动不再对账（见 4.5）。
- **不新增数据表/字段**：复用现有 `users`、`roles`、`permissions`、`user_roles`、`role_permissions`。

#### 4.7.3 前端设计要点

- **服务层**：在认证服务（`app/src/services/api/auth.ts` 与 `app/src/services/mock/auth.ts`、`app/src/services/auth.ts` 导出）新增 `getMyPermissions()` 对应 `GET /api/v1/users/me/permissions`；Mock 实现返回全部权限 + `is_superuser: true`。
- **权限上下文**：新增 `app/src/contexts/PermissionContext.tsx`（`PermissionProvider` + `usePermission()`），在登录后的受保护布局外/内挂载，加载权限数据并提供 `hasPermission(code)`（前端同 4.3.2 通配与超管规则）。
- **守卫组件**：新增 `RequirePermission`（路由级，无权限跳转 `/403`）、`<Can permission="...">`（按钮级，无权限不渲染）；新增 `app/src/pages/Forbidden.tsx` 并在 `App.tsx` 注册 `/403`。
- **布局菜单**：`DashboardLayout.tsx` 的 `menuItems` / `systemMenuItems` 每项加 `permission` 字段，渲染前按 `hasPermission` 过滤；系统管理分组无可见子项时隐藏。
- **路由**：`App.tsx` 按 4.6.3 映射为路由元素包裹 `RequirePermission`。
- **页面按钮**：按 4.6.4 用 `<Can>` 或 `hasPermission` 包裹操作按钮。
- **`apiClient`**：按 4.6.5 处理业务码 401 / 403。

#### 4.7.4 测试要求

- 新增 `test/test_permissions.py`（pytest + pytest-asyncio，沿用现有测试风格）：
  - `has_permission` 单元测试：超管放行、精确匹配、模块通配（`agent:*` 匹配 `agent:list`/`agent:create`）、`*` 通配、无权限、空权限。
  - `require_permission` 集成/单元测试：未认证 → 401；无权限 → 403；有权限 → 通过。
  - **路由覆盖率扫描测试**：枚举 `app.routes`，断言除白名单与「仅需登录」接口外，每个 `/api/v1` 业务路由都挂载了权限依赖；新增接口漏挂时测试失败。
  - **防提权护栏测试**：非超管授予超出自身权限的权限码 / 通配权限 / `admin` 角色 → 403；非超管修改自己角色 → 403；非超管修改超管账号角色或删除超管账号 → 403；非超管修改/删除 `admin` 角色 → 403；修改权限 `code` → 拒绝；超管可正常执行上述管理操作（「删除自己」除外）。
- 手动验收清单见第 8 节。

---

## 5. 非目标（Out of Scope）

- 数据级/行级权限（如「只能看自己的 Agent/对话」）、字段级权限；
- 多租户隔离；
- OAuth2 / SSO / LDAP 等第三方登录；
- 刷新令牌、服务端登出/令牌吊销黑名单、密码找回/修改密码、多因素认证；
- API Key 鉴权（前端有页面，后端未实现，本次仅保留 `apikey:list` 预留权限码）；
- 审计日志、告警规则、系统配置的后端实现（前端 Mock/预留，仅保留对应 `:list` 预留权限码）；
- 角色继承/权限组层次模型；
- Casbin / OPA 等外部策略引擎；
- 表单校验（React Hook Form + Zod）、图表集成（Recharts）等前端其他待办项。

## 6. 反目标（Anti-goals，出现即视为方案失败）

- 只在前端隐藏菜单/按钮，后端不校验（可绕过前端直接调接口越权）；
- 权限校验逻辑散落在各接口手写、风格不一，或新增接口可轻易漏掉校验；
- 权限码以裸字符串散落各处，拼写错误无法发现；
- 权限数据写进 JWT 导致角色/权限调整后需重新登录才生效；
- 破坏现有管理员用户的功能体验（管理员看到/能用的功能变少）。

## 7. 约束与假设

### 7.1 约束

- 技术栈：后端 FastAPI + SQLAlchemy 2.0 异步 + Pydantic v2；前端 React 19 + TypeScript（strict）+ Vite + Tailwind + Shadcn/Radix；无全局状态库（权限上下文用 React Context 实现即可）。
- 统一响应格式：`{"code": 200, "message": "success", "data": ...}`；业务异常由 `BizException` 返回 HTTP 200 + 业务 `code`（现有 401 约定；本次 403 同样走 `BizException`）。
- 现有接口路径、请求体、成功响应体保持不变；现有数据表结构不变。
- 认证沿用现有 JWT（HS256、30 分钟、`Authorization: Bearer`、`get_current_user`），本次不重构认证机制。
- `init_data.py` 现有幂等策略为「表已有数据则跳过」；存量库通过一次性升级补齐新权限定义与角色授权（见 4.5、4.7.2）。
- 前端未配置测试运行器，本次前端以手工验收为准。

### 7.2 假设

- 当前后端 10 个业务模块（user/role/permission/provider/model/prompt/knowledge/tool/agent 及 auth/captcha）是全部需要授权的接口；前端预留页面对应后端尚未实现的模块，仅用预留权限码控制前端展示。
- 演示账号 `admin / 123456` 为超级管理员且拥有 `admin` 角色。
- 权限判定按请求实时读库满足性能要求（现有 ORM 关系为 `lazy="selectin"` 立即加载，无需额外缓存）。

## 8. 验收标准

### 8.1 后端

| 编号 | 验收条件 |
|---|---|
| AC-01 | 白名单外接口不带 token / 携带无效或过期 token 访问 → 业务码 `401` |
| AC-02 | 已登录但角色无对应权限码 → 业务码 `403`，message「无权限访问该资源」，业务逻辑未执行（如未写库） |
| AC-03 | 已登录且拥有精确权限码或模块通配权限 → 接口正常返回 |
| AC-04 | `is_superuser=true` 用户访问任意受保护接口均放行 |
| AC-05 | `GET /api/v1/users/me/permissions` 返回正确的 `is_superuser`、`roles`（角色 code 去重）、`permissions`（权限 code 去重） |
| AC-06 | 管理员修改某角色权限或给用户增删角色后，该用户**无需重新登录**，下一次请求即按新权限判定 |
| AC-07 | 路由覆盖率测试通过：白名单与「仅需登录」接口之外的所有 `/api/v1` 路由均挂载权限依赖 |
| AC-08 | 权限判定单元测试全部通过（超管、精确、`模块:*`、`*`、无权限） |
| AC-09 | 已有数据库经一次性升级后，权限定义补齐、`admin` 角色拥有全部权限、`operator` 拥有各模块 `:list` 权限；原有用户/角色/业务数据不丢失 |
| AC-10 | 防提权护栏：非超管授予超出自身权限集的权限码 / 通配权限 / `admin` 角色 → 403；非超管修改自己角色、修改超管账号角色或删除超管账号、修改或删除 `admin` 角色 → 403；修改权限 `code` 被拒绝；超管不受上述限制（「不能删除自己」除外） |
| AC-11 | 升级为一次性：重启 / 再次引导不会恢复管理员已撤销的权限；通过接口新建的权限码不会自动加入 `admin` 角色 |
| AC-12 | 存量无角色用户升级后保持无角色：登录后无可见菜单、业务接口返回 403，管理员分配角色后恢复 |
| AC-13 | 使用 `admin / 123456` 登录后，现有各模块页面/接口功能回归正常，行为与改动前一致 |

### 8.2 前端

| 编号 | 验收条件 |
|---|---|
| AC-14 | 超管/`admin` 登录：侧边栏全部菜单、所有操作按钮可见，路由都可进入 |
| AC-15 | `operator` 等只读角色登录：仅显示有 `:list` 权限的菜单；无写权限的新建/编辑/删除/发布等按钮不渲染；系统管理分组按子项可见性正确显隐 |
| AC-16 | 直接输入无权限路由 URL（如 `operator` 未授予 `role:list` 时访问 `/system/roles`）→ 跳转 403 页面，不渲染目标页面 |
| AC-17 | 业务码 `401` → 清除 token 并跳转 `/login`；业务码 `403` → 提示无权限错误信息，不退出登录 |
| AC-18 | 分配角色/分配权限弹窗的可选项按 4.3.7 规则过滤；非超管看不到可越权的操作入口 |
| AC-19 | Mock 模式（`VITE_USE_MOCK=true`）：页面功能完整可用（视为拥有全部权限） |
| AC-20 | 刷新页面后权限菜单/按钮状态正确恢复 |

### 8.3 手工验收步骤（示例）

1. 以 `admin` 登录 → 各菜单可见、可进入；
2. 在「角色管理」给 `operator` 仅保留 `user:list` 等只读权限；新建一个 `operator` 角色的用户并登录；
3. 观察侧边栏仅显示有权限的菜单；直接访问 `/system/roles` 等无权限页面被拦到 403；
4. 用该用户 token 直接调用 `POST /api/v1/users`、`DELETE /api/v1/users/1` 等接口 → 业务码 403；
5. 用无 token 请求任一业务接口 → 业务码 401；
6. 用 `admin` 给该用户补上 `user:create` 权限，用户不重新登录再次调用创建用户接口 → 成功（前端刷新后按钮出现）；
7. 给该用户授予 `role:assign` 与 `user:assign-role`（但不含通配与 `admin`），尝试给自己的角色加 `*`、给自己加 `admin` 角色 → 均返回 403。

---

## 9. 留给实现者的空间

- 权限码常量/枚举的具体命名与组织方式；
- `require_permission` 的依赖签名风格（处理函数参数注入 vs 路由装饰器 `dependencies`，全项目统一即可）；
- 权限上下文、守卫组件、`<Can>` 组件的文件拆分与命名细节；
- 权限判定单元测试与路由扫描测试的具体实现方式；
- 存量库一次性升级的具体实现方式（如 alembic 数据迁移或等效只执行一次的机制），不新增表/字段，须满足 AC-09 / AC-11；
- 防提权护栏在服务层的具体拆分与错误消息文案；
- 前端按钮控件的具体呈现方式（按 4.6.4 要求隐藏）。

## 10. 变更记录

| 日期 | 版本 | 说明 |
|---|---|---|
| 2026-12-17 | V2.0 | 基于 `docs/PROJECT_SPEC.md` 创建 V2 PRD：校正现状基线；新增 RBAC 模块需求（认证 + 授权，全栈闭环，方案一），含权限码/接口映射矩阵、前端权限控制、验收标准 |
| 2026-12-17 | V2.0（评审修订） | 根据 builder-check 评审确认：新增 4.3.7 防提权护栏 G-01~G-06；存量库权限数据改为一次性升级补齐（不做每次启动对账）；存量无角色用户保持无角色；补充对应验收标准与测试要求 |
| 2026-12-17 | V2.0（评审通过） | 作者自审 + 用户评审通过，状态置为「评审通过」 |
