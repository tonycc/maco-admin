# AI-SaaS 数字底座开发需求文档 (PRD)

**项目代号**:maco-admin (AI-SaaS Foundation)
**版本号**: v1.0
**状态**: 待开发
**技术栈**: Vue 3 + TypeScript + Pure Admin Thin + NestJS + PostgreSQL

---

## 1. 项目背景与目标

### 1.1 项目愿景

构建一个**通用的、支持多租户的、AI原生的 SaaS 管理底座**。该底座不包含具体的垂直业务（如 ERP/CRM），但包含所有 SaaS 系统必备的通用能力（权限、租户、日志、AI 基建）。
未来，基于此底座，通过“插件式”开发，可快速孵化出面向不同行业的 AI 应用（如小型制造 ERP）。

### 1.2 核心目标 (MVP Scope)

1. 实现**多租户数据隔离**与管理能力。
2. 建立完善的 **RBAC 权限体系**。
3. 构建**AI 通用交互层**（全局 Copilot + 知识库上传）。
4. 提供**SaaS 运营后台**（平台方管理租户）。

---

## 2. 系统架构与角色

### 2.1 用户角色

1. **平台超级管理员 (Platform Admin)**: 系统的拥有者。负责开通租户、配置套餐、监控系统运行。
2. **租户管理员 (Tenant Admin)**: 购买 SaaS 服务的企业主。负责管理自己公司内部的员工、角色、数据。
3. **租户普通用户 (Tenant User)**: 企业的员工。使用具体业务功能。

### 2.2 核心模块划分

| 模块名称 | 功能简述 | 适用角色 |
| :--- | :--- | :--- |
| **认证中心 (Auth)** | 登录/注册/租户识别/JWT | 所有用户 |
| **SaaS 运营 (SaaS Ops)** | 租户列表/套餐管理/开户 | 平台管理员 |
| **系统管理 (System)** | 用户/角色/菜单/部门/字典 | 租户管理员 |
| **AI 内核 (AI Kernel)** | 全局 Copilot/知识库管理/Prompt配置 | 所有用户 |
| **监控中心 (Monitor)** | 操作日志/登录日志 | 管理员 |

---

## 3. 功能详细需求

### 3.1 认证与多租户模块 (Authentication & Tenancy)

#### [FE-AUTH-01] 租户识别登录

* **页面**: `src/views/login/index.vue`
* **需求**:
    1. 登录表单增加 **“企业代码 (Tenant ID)”** 输入框（可选）。
    2. **逻辑**:
        * 若输入 Tenant ID：登录具体租户，Token 中携带 `tenant_id`。
        * 若不输入：默认为平台管理后台登录。
    3. **体验优化**: 支持通过 URL 参数自动填充（如 `?tenant=zhangsan_factory`）。

#### [FE-AUTH-02] 动态 UI 适配

* **位置**: `src/layout/components/sidebar/logo.vue`
* **需求**:
    * 登录成功后，从后端获取当前租户的 `Logo` 和 `System Name`。
    * 左上角 Logo 区域动态渲染租户信息，而非写死的“LiteFab”。

---

### 3.2 SaaS 运营模块 (Platform Operations)

#### [FE-SAAS-01] 租户管理 (Tenant Management)

* **页面**: `src/views/saas/tenant/index.vue`
* **功能**:
    1. **列表**: 展示租户名称、代码、联系人、手机号、状态（正常/冻结）、过期时间、套餐类型。
    2. **新增**: 创建新租户，自动初始化该租户的“超级管理员”账号。
    3. **操作**:
        * **冻结/解冻**: 禁止该租户登录。
        * **一键登录**: 平台管理员可模拟登录进入该租户系统（用于排查问题）。

#### [FE-SAAS-02] 套餐管理 (Plan Management)

* **页面**: `src/views/saas/plan/index.vue`
* **功能**:
    1. 定义套餐（如：免费版、专业版）。
    2. 配置权益：最大用户数、AI 额度（Token 限制）、功能菜单权限集合。

---

### 3.3 系统管理模块 (System Management - Tenant Level)

*注：此模块是租户管理员用来管理自己公司的，需严格遵循 `tenant_id` 隔离。*

#### [FE-SYS-01] 组织架构与用户

* **页面**: `src/views/system/user/index.vue` & `dept/index.vue`
* **需求**:
    * **部门树**: 左侧树形结构展示公司部门。
    * **用户列表**: 增删改查员工。支持重置密码。

#### [FE-SYS-02] 角色与权限 (RBAC)

* **页面**: `src/views/system/role/index.vue`
* **需求**:
    1. **角色管理**: 创建角色（如“生产主管”、“销售员”）。
    2. **权限分配**:
        * **菜单权限**: 勾选该角色能看到的页面（树形选择器）。
        * **数据权限**: (预留) 仅看本人、仅看本部门、看全部。

#### [FE-SYS-03] 菜单管理 (Menu)

* **页面**: `src/views/system/menu/index.vue`
* **需求**:
    * 管理系统的路由表。支持配置：路由路径、组件路径、图标、是否缓存、排序。
    * **关键**: 按钮级权限标识配置（如 `system:user:add`）。

---

### 3.4 AI 内核模块 (AI Kernel)

#### [FE-AI-01] 全局 Copilot 悬浮窗

* **组件**: `src/components/AiCopilot/index.vue`
* **位置**: `src/layout` (全局注入)
* **需求**:
    1. **入口**: 顶部 Navbar 右侧 ✨ 图标，或右下角悬浮球。
    2. **交互**: 点击滑出右侧 Drawer（无遮罩，不阻挡主屏操作）。
    3. **对话**:
        * 支持流式（SSE）打字机效果。
        * 支持 Markdown 渲染（代码块高亮、表格渲染）。
        * 支持“停止生成”按钮。
    4. **上下文**: 发送请求时，自动携带当前路由路径 `current_path`，以便 AI 知道用户在看哪个页面。

#### [FE-AI-02] 知识库管理 (RAG Entry)

* **页面**: `src/views/ai/knowledge/index.vue`
* **需求**:
    1. **列表**: 展示已上传的文件（文件名、大小、上传时间、向量化状态）。
    2. **上传**: 支持拖拽上传 PDF/Excel/Word/Txt。
    3. **状态反馈**: 实时显示处理进度（上传中 -> 解析中 -> 索引完成）。

---

## 4. 非功能性需求 (NFR)

### 4.1 前端工程规范

1. **CSS**: 强制使用 **Tailwind CSS**，禁止在 `.vue` 文件中编写超过 10 行的 `<style>`。
2. **HTTP**: 必须封装 **Axios** (常规请求) 和 **Fetch** (流式请求) 两个工具类。
3. **图标**: 全面使用 **Iconify**。
4. **代码风格**: 严格遵循 ESLint + Prettier，Git 提交时触发 Husky 检查。

### 4.2 性能要求

1. **首屏加载**: FCP (First Contentful Paint) < 1.5s。
2. **包体积**: 生产环境 Gzip 后主包体积 < 500KB。

---

## 5. 开发阶段规划 (Roadmap)

### 阶段一：地基搭建 (Week 1)

* 初始化 Pure Admin Thin。
* 配置 Tailwind, Iconify, Proxy。
* 完成 Login 页面改造（多租户入口）。
* 完成主 Layout 搭建（动态 Logo，AI 入口占位）。

### 阶段二：SaaS 核心 (Week 2)

* 开发“租户管理”和“套餐管理”。
* 开发 RBAC（用户、角色、菜单）。
* 实现前端路由的动态加载（基于后端返回的菜单树）。

### 阶段三：AI 能力注入 (Week 3)

* 封装 SSE 流式请求工具。
* 开发全局 Copilot Drawer 组件。
* 开发知识库上传页面，联调后端向量化接口。

---

## 6. 附录：数据结构示例 (Mock)

**租户信息对象 (TenantInfo)**

```typescript
interface TenantInfo {
  id: string;
  name: string; // "张三机械厂"
  code: string; // "zhangsan_fab"
  logo?: string;
  status: 'active' | 'frozen';
  expireTime: string;
}
```

**AI 消息对象 (ChatMessage)**

```typescript
interface ChatMessage {
  id: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: number;
  loading?: boolean; // 是否正在生成
}
```