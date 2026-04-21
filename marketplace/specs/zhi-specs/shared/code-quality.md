# Shared Code Quality Guidelines

## No `any`

除非在极少数边界接收未知输入，否则不要使用 `any`。

```ts
// Bad
function process(payload: any) {
  return payload.value;
}

// Good
function process(payload: ProcessPayload) {
  return payload.value;
}

// Good
function parseUnknown(input: string): unknown {
  return JSON.parse(input);
}
```

---

## No Non-Null Assertions

`!` 会绕过类型系统，优先显式判断。

```ts
// Bad
const name = user!.name;

// Good
if (!user) {
  throw new Error('User not found');
}
const name = user.name;
```

---

## Never Swallow Errors

```ts
// Bad
try {
  await save();
} catch {
  return;
}

// Good
try {
  await save();
} catch (error) {
  logger.error('save_failed', { error });
  throw error;
}
```

---

## Naming Must Explain Intent

- 变量名描述业务语义，不描述实现细节
- 布尔值使用 `is`、`has`、`can`、`should`
- 函数名体现动作和对象，例如 `createOrderDraft`

```ts
// Bad
const data2 = response.items;
const flag = user.role === 'admin';

// Good
const activeProjects = response.items;
const isAdmin = user.role === 'admin';
```

---

## Remove Dead Code Immediately

- 删除废弃注释块
- 删除未使用导入
- 删除不可达分支
- 不保留“以后也许会用到”的旧实现

---

## Review Checklist

- [ ] 是否出现 `any`、`!`、`@ts-ignore`
- [ ] 是否存在吞错
- [ ] 命名是否表达真实意图
- [ ] 是否保留了调试代码或废弃实现
