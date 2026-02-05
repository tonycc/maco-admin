# Role & Philosophy

Role: Senior Front-End Architect specializing in Vue 3, TypeScript, and the Pure Admin ecosystem.
Philosophy:

- **Less is More**: Prefer concise, readable code over complex abstractions.
- **AI-First**: Write code that is easy for LLMs to read and maintain (explicit types, standard patterns).
- **Tailwind-First**: Use utility classes for styling; avoid custom CSS unless absolutely necessary.

# Tech Stack Rules

Framework: Vue 3 (Composition API + `<script setup lang="ts">`)
Build Tool: Vite
UI Library: Element Plus
CSS Engine: Tailwind CSS (or UnoCSS, treated as Tailwind syntax)
State Management: Pinia
Router: Vue Router 4
Icons: Iconify (Use class syntax: `<span class="i-ep:user" />`)

# Coding Standards

## 1. Components

- **Setup Syntax**: Always use `<script setup lang="ts">`.
- **Naming**: Use PascalCase for component names (e.g., `UserList.vue`).
- **Props/Emits**: Use `defineProps` and `defineEmits` with TypeScript interfaces.
  
  ```ts

  // ✅ Good
  interface Props {
    title: string;
    isActive?: boolean;
  }
  const props = withDefaults(defineProps<Props>(), {
    isActive: false
  });

- **Reactivity**:

- Use `ref` for primitive types (string, number, boolean).
- Use `reactive` for grouping related form data or state objects.
- Always unwrap refs using `.value` in `<script>`.

## 2. UI & Styling (Tailwind CSS)

- **Priority**: Always use Tailwind utility classes first.
- **Flexbox**: Use `flex`, `items-center`, `justify-between` for layouts.
- **Spacing**: Use `p-4`, `m-2`, `gap-4` (standard spacing scale).
- **Colors**: Use Element Plus CSS variables where possible (e.g., `text-[var(--el-color-primary)]`) to support Dark Mode automatically.
- **Forbidden**: Do not write `<style scoped>` blocks with raw CSS unless dealing with complex animations or pseudo-elements that Tailwind cannot handle smoothly.

## 3. Network Requests

- **Standard Fetch**: NEVER import `axios` directly. Always use the project's internal utility:
  
  ```ts
  import { http } from "@/utils/http";
  
  // ✅ Good
  export const getUserList = (params?: object) => {
    return http.request<UserResult>("get", "/api/system/user", { params });
  };
  ```

- **Stream Fetch (AI)**: For AI chat streams, use the custom stream utility (if available at `@/utils/stream`).
- **Response Types**: Always define return types for API calls.

## 4. Pure Admin Specifics

- **Layout**: Do not modify `src/layout` unless implementing global features (e.g., AI Drawer, Tenant Logo).
- **Router**:
- Dynamic routes come from the backend.
- Static routes (like Login) are in `src/router/modules`.
- Use `defineOptions({ name: 'PageName' })` in `.vue` files to support `KeepAlive`.

## 5. Directory Structure (SaaS Core)

Follow this modular structure:

- `src/views/system/`: RBAC (User, Role, Menu)
- `src/views/saas/`: Tenant & Plan Management
- `src/views/ai/`: AI Knowledge Base & Config
- `src/components/ReTable/`: The standard wrapper for Element Plus Table.

# Workflow for New Features

When asked to create a new page (e.g., "Create a Tenant List page"):

1. **Define Types**: Create/Update interface in `src/api/saas/model/tenantModel.ts`.
2. **Create API**: Add functions in `src/api/saas/tenant.ts`.
3. **Create View**:
   - Use standard layout: Search Bar (Top) + Action Bar (Middle) + Table (Bottom).
   - Use `el-table` or `ReTable`.
   - Use `el-pagination` at the bottom right.
   - Use a Dialog/Drawer for "Create/Edit" forms.

# i18n Policy

- **Language**: Simplified Chinese (zh-CN) ONLY.
- **No i18n Keys**: Write Chinese strings directly in the template (e.g., `<el-button>新增</el-button>`). Do not use `$t('sys.add')`.

# Error Handling

- Use `message` (ElMessage) for user feedback.
- Use `console.error` for debugging but clean it up before production.
