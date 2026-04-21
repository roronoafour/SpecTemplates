# Frontend State Management Guidelines

状态管理的核心不是“用哪个库”，而是先判断状态的来源、生命周期和共享范围。

## State Classification

写代码前先判断状态属于哪一类：

| State Type | Typical Examples | Recommended Location |
| --- | --- | --- |
| 临时 UI 状态 | modal 开关、hover、loading spinner | 组件本地状态 |
| 表单状态 | 输入值、校验错误、脏状态 | 表单层 / 组件树局部 |
| 服务端状态 | 列表数据、详情数据、权限信息 | 请求缓存层 / query 层 |
| 可分享状态 | 筛选条件、分页、排序、标签页 | URL / 路由状态 |
| 跨页面全局状态 | 当前用户、主题、语言 | 顶层 provider / store |

---

## Decision Rules

### Keep Local State Local

不要把只在单个组件里使用的状态放进全局 store。

```tsx
// Good
const [open, setOpen] = useState(false);

// Bad
useGlobalStore.setState({ isSettingsDialogOpen: true });
```

### Server State Is Not App State

后端返回的数据不要手动复制一份进全局 store，优先使用请求层缓存作为单一事实来源。

```tsx
// Bad
const data = await fetchProjects();
projectStore.setProjects(data);

// Good
const { data: projects } = useProjectsQuery();
```

### Shareable State Belongs In URL

能通过链接复现的页面状态，优先放到 URL。

- 搜索关键词
- 排序方式
- 分页页码
- 当前 tab

---

## Avoid Derived-State Drift

能从已有数据推导出来的值，不要再存一份。

```tsx
// Bad
const [completedCount, setCompletedCount] = useState(0);

// Good
const completedCount = tasks.filter((task) => task.done).length;
```

---

## Global State Rules

只有满足下列条件之一才放入全局状态：

- 多个远距离页面或布局层都要读取
- 刷新后不需要依赖后端重新拉取也要保留
- 与用户会话级体验直接相关

否则优先使用：

- 组件本地状态
- 父组件提升状态
- URL 状态
- 请求缓存

---

## Review Checklist

- [ ] 这个状态真的需要全局共享吗
- [ ] 是否把服务端状态错误地复制进了 store
- [ ] 是否存在两个来源同时维护同一份数据
- [ ] 页面刷新后应该保留的状态是否可复现
- [ ] 是否有本可推导却被额外存储的状态
