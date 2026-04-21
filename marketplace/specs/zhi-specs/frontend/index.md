# ZHI Frontend Development Guidelines

> 适用于基于现代前端框架的项目。请将这里的规则替换成你项目真实采用的框架、状态方案和 UI 约定。

## Documentation Files

| File | Description | Priority |
| --- | --- | --- |
| [components.md](./components.md) | 组件边界、职责划分、可访问性和复用规则 | **Must Read** |
| [state-management.md](./state-management.md) | 本地状态、服务端状态、URL 状态和共享状态的边界 | **Must Read** |
| [quality.md](./quality.md) | 提交前检查项和评审要点 | Reference |

---

## Quick Navigation by Task

| Task | Document |
| --- | --- |
| 新建页面或组件 | [components.md](./components.md) |
| 决定状态该放哪里 | [state-management.md](./state-management.md) |
| 提交前做自检 | [quality.md](./quality.md) |

---

## Core Rules Summary

| Rule | Reference |
| --- | --- |
| 组件默认保持单一职责，展示与数据获取不要无边界混写 | [components.md](./components.md) |
| 事件交互必须使用语义化元素，不用可点击的 `div` 代替按钮 | [components.md](./components.md) |
| 状态先区分生命周期和共享范围，再决定存放位置 | [state-management.md](./state-management.md) |
| 可分享、可刷新的状态优先考虑 URL 或路由层状态 | [state-management.md](./state-management.md) |
| 提交前必须完成 lint、类型检查和关键路径人工验证 | [quality.md](./quality.md) |

---

## Customization Notes

- 如果你的项目是 React / Next.js，请补充 Server Component / Client Component 规则。
- 如果你的项目是 Vue / Nuxt，请替换为组合式 API、store、composable 的约定。
- 如果项目有 Design System，请把组件命名、目录和 token 约定补充进来。
