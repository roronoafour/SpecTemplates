# Backend Data Access Guidelines

## Separate Data Access From Transport Logic

数据访问层只处理数据读写和领域规则，不关心 HTTP、路由对象或页面表现。

```ts
// Bad
export async function getProject(req: Request) {
  const id = req.params.id;
  return db.project.findUnique({ where: { id } });
}

// Good
export async function getProjectById(id: string) {
  return db.project.findUnique({ where: { id } });
}
```

---

## Query Only What You Need

查询字段要尽量最小化，避免把整张表的字段都捞出来。

- 列表接口优先查摘要字段
- 详情接口再查扩展字段
- 避免无意义的联表和深层 include

---

## Think About Transactions Early

以下场景默认先考虑事务：

- 多表写入
- 余额、库存、配额变更
- “创建主记录 + 创建子记录”
- 删除时需要同步清理关联数据

如果不使用事务，必须明确说明为什么可接受部分成功。

---

## Design For Idempotency

重试可能来自：

- 用户重复点击
- 前端自动重试
- 消息重复投递
- 网络超时后客户端重放

需要考虑：

- 是否有唯一键或幂等键
- 是否会创建重复记录
- 重试后返回结果是否稳定

---

## Avoid Hidden N+1 Problems

在列表、批量详情、统计接口中，优先检查是否出现循环内查询。

```ts
// Bad
for (const order of orders) {
  order.user = await db.user.findUnique({ where: { id: order.userId } });
}
```

优先使用批量查询、预加载或聚合查询策略。

---

## Review Checklist

- [ ] 数据访问层是否与 transport 层解耦
- [ ] 查询字段是否最小必要
- [ ] 多步写入是否评估了事务
- [ ] 是否考虑了重试和幂等
- [ ] 是否存在明显 N+1 风险
