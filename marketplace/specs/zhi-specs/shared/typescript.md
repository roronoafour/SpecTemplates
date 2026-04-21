# TypeScript Conventions

## Prefer Single Source Of Truth

一个数据结构只应该有一个权威定义来源。

优先顺序：

1. schema 推导
2. 服务端导出的共享类型
3. 现有类型组合或工具类型推导
4. 最后才是新增本地类型

```ts
// Good
type User = z.infer<typeof userSchema>;

// Good
import type { ProjectSummary } from '@/shared/types';

// Bad
type ProjectSummary = {
  id: string;
  name: string;
};
// 这个结构已经在别处定义过，却又手写一份
```

---

## Narrow At The Boundary

外部输入在进入系统时尽快收窄，不把 `unknown` 或宽泛联合类型一路传下去。

```ts
function parsePayload(raw: unknown): Payload {
  return payloadSchema.parse(raw);
}
```

---

## Model Business Meaning, Not Transport Noise

类型命名应该反映业务语义，而不是“这个对象来自哪个接口”。

```ts
// Better
type OrderDraft = { ... };
type OrderListItem = { ... };

// Worse
type OrderApiResDataItem = { ... };
```

---

## Avoid Fake Safety

以下写法通常只是把问题藏起来：

- `as any`
- `as unknown as X`
- 为了通过编译强行断言

出现这些写法时，先回到源头修类型。

---

## Review Checklist

- [ ] 共享结构是否只有一个来源
- [ ] 外部输入是否在边界收窄
- [ ] 是否存在重复定义的类型
- [ ] 是否用类型名表达了业务语义
- [ ] 是否出现假安全断言
