# Backend API Design Guidelines

## Define Explicit Contracts

每个接口都必须先定义清晰契约：

- 输入是什么
- 输出是什么
- 哪些字段必填
- 失败时返回什么语义
- 调用方如何区分可重试与不可重试错误

```ts
// Good
type CreateOrderInput = {
  userId: string;
  items: Array<{ skuId: string; quantity: number }>;
};

type CreateOrderResult = {
  success: true;
  orderId: string;
} | {
  success: false;
  reason: 'OUT_OF_STOCK' | 'INVALID_COUPON';
};
```

---

## One Endpoint, One Clear Responsibility

接口应该围绕一个明确动作设计，不要做“万能入口”。

```ts
// Bad
POST /api/project/action

// Good
POST /api/projects
PATCH /api/projects/:id
POST /api/projects/:id/archive
```

---

## Validate At The Boundary

请求进入系统的边界处就完成校验，不把脏数据传到业务层。

- 参数类型校验
- 枚举值合法性
- 长度和范围约束
- 权限前置校验

---

## Stable Error Semantics

不要只返回“操作失败”。调用方需要稳定可判断的错误码或错误原因。

```ts
// Bad
return { success: false, message: 'Something went wrong' };

// Good
return { success: false, reason: 'PROJECT_NOT_FOUND' };
```

---

## Backward Compatibility

变更接口前先确认：

- 是否已有多个调用方
- 字段删除会不会影响旧页面或旧任务
- 字段改名能否先做兼容期
- 错误语义改变是否会导致前端判断失效

如果无法保证兼容，至少同步修改所有已知调用方并在 spec 中记录。

---

## Review Checklist

- [ ] 输入输出是否显式定义
- [ ] 是否在边界完成校验
- [ ] 错误语义是否稳定且可判断
- [ ] 是否避免了万能接口设计
- [ ] 变更是否检查了所有调用方
