# ZHI Backend Development Guidelines

> 适用于 Node.js、BFF、API 服务或传统后端应用。请根据你的服务框架、ORM 和部署方式补充细节。

## Documentation Files

| File | Description | Priority |
| --- | --- | --- |
| [api-design.md](./api-design.md) | 接口边界、输入输出、错误语义和版本兼容 | **Must Read** |
| [data-access.md](./data-access.md) | 查询、事务、幂等和数据层职责边界 | **Must Read** |
| [quality.md](./quality.md) | 提交前检查项和后端评审要点 | Reference |

---

## Quick Navigation by Task

| Task | Document |
| --- | --- |
| 新增接口或 procedure | [api-design.md](./api-design.md) |
| 改数据库读写逻辑 | [data-access.md](./data-access.md) |
| 提交前做自检 | [quality.md](./quality.md) |

---

## Core Rules Summary

| Rule | Reference |
| --- | --- |
| 输入校验和输出结构必须显式定义 | [api-design.md](./api-design.md) |
| 错误必须有稳定语义，不能只返回模糊字符串 | [api-design.md](./api-design.md) |
| 数据访问层不要混入 HTTP 或路由细节 | [data-access.md](./data-access.md) |
| 涉及多步写入时先判断是否需要事务和幂等控制 | [data-access.md](./data-access.md) |
| 提交前必须检查日志、错误处理和关键路径回归 | [quality.md](./quality.md) |
