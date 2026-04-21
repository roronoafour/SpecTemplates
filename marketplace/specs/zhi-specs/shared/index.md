# Shared Development Guidelines

> 这些规则同时适用于前端、后端和跨层协作代码。

## Documentation Files

| File | Description | When to Read |
| --- | --- | --- |
| [code-quality.md](./code-quality.md) | 代码质量底线和命名、错误处理约定 | Always |
| [typescript.md](./typescript.md) | 类型设计、边界收窄和单一事实来源 | Type-related decisions |

---

## Core Rules

| Rule | File |
| --- | --- |
| 不使用 `any`、非空断言和吞错式 `catch` | [code-quality.md](./code-quality.md) |
| 新增代码必须有清晰命名和稳定错误语义 | [code-quality.md](./code-quality.md) |
| 类型定义优先靠 schema、现有类型或推导得到 | [typescript.md](./typescript.md) |
| 不重复定义跨层共享的数据结构 | [typescript.md](./typescript.md) |

---

## Before Every Commit

- [ ] lint 通过
- [ ] type-check 通过
- [ ] 没有调试输出和死代码
- [ ] 新增约定已经同步到对应 spec
