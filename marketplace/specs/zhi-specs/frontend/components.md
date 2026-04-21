# Frontend Component Guidelines

本规范用于约束页面、组件、布局和交互单元的职责边界。

## Component Responsibility

每个组件都应该明确自己属于哪一类：

- 页面级组件：负责路由入口、数据装配、权限和整体布局
- 领域组件：负责一个业务块的展示和交互
- 通用组件：负责可复用 UI 能力，不绑定具体业务语义

```tsx
// Good
export function OrderSummary({ order }: { order: Order }) {
  return (
    <section>
      <h2>Order Summary</h2>
      <p>Total: {order.total}</p>
    </section>
  );
}

// Bad
export function EverythingPanel() {
  // 同时处理请求、权限、表单、弹窗和列表渲染
}
```

---

## Prefer Composition Over Huge Components

组件超过一个屏幕高度时，先判断是否应该拆分：

- 是否混合了多个业务概念
- 是否出现多段条件渲染且彼此无关
- 是否同时持有太多局部状态

```tsx
// Good
export function ProjectPage() {
  return (
    <main>
      <ProjectHeader />
      <ProjectStats />
      <ProjectMembers />
    </main>
  );
}
```

---

## Semantic HTML

交互元素必须使用正确语义：

```tsx
// Bad
<div onClick={handleSave}>Save</div>

// Good
<button type="button" onClick={handleSave}>
  Save
</button>
```

表单必须有明确 label，错误提示要可关联：

```tsx
<label htmlFor="email">Email</label>
<input id="email" type="email" aria-describedby="email-error" />
<p id="email-error" role="alert">Email is required.</p>
```

---

## Props Design

- 优先传递最小必要数据，不要把整个大对象一路下传
- 回调名称用行为语义命名，如 `onSave`、`onCancel`
- 可选 props 要有明确默认行为

```tsx
// Bad
<UserCard data={hugeApiResponse} />

// Good
<UserCard name={user.name} avatarUrl={user.avatarUrl} onOpen={handleOpen} />
```

---

## Reuse Rules

在创建新组件前先搜索：

```bash
rg "export function .*Dialog|export const .*Dialog" src
rg "empty state|EmptyState" src
```

满足以下条件才抽成通用组件：

- 已经在 2 个以上场景重复出现
- 业务语义足够稳定
- 抽出后不会引入一堆只为兼容旧场景的分支

---

## Review Checklist

- [ ] 组件职责是否清晰
- [ ] 是否存在可点击 `div` / `span`
- [ ] props 是否过大、过深
- [ ] 是否出现为了复用而过度抽象的组件
- [ ] 页面级组件是否承担了过多业务细节
