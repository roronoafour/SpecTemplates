# Thinking Guides For ZHI Projects

> 目的不是提供更多规则，而是在实现前提醒团队提出正确的问题。

## Available Guides

| Guide | Purpose | When to Use |
| --- | --- | --- |
| [Pre-Implementation Checklist](./pre-implementation-checklist.md) | 在动手前检查是否会引入重复、错层或遗漏 | Before starting any feature |
| [Cross-Layer Thinking Guide](./cross-layer-thinking-guide.md) | 在跨前后端、接口、数据层时提前识别边界问题 | Before changing 3+ layers |

---

## Core Principles

1. Search before write.
2. Think before abstracting.
3. Clarify ownership before adding state, type, or API.
4. Verify all affected layers, not just the file you changed.

---

## Pre-Modification Rule

修改任何常量、字段名、错误码、公共函数前，先搜索全仓库：

```bash
rg "VALUE_TO_CHANGE"
rg "FieldName|ERROR_CODE|functionName"
```

这个习惯本身就能挡掉大量漏改问题。
