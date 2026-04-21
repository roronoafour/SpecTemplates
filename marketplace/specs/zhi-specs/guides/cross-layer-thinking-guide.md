# Cross-Layer Thinking Guide

> 当一个需求会同时影响页面、状态、接口和数据库时，不先想清楚边界，后面往往会进入补洞模式。

## Typical Layers

在大多数全栈项目里，常见链路是：

```text
UI / Route
  -> Frontend State
  -> API Boundary
  -> Service / Domain Logic
  -> Data Access
  -> Database / External Service
```

## Questions To Ask Before Coding

### Data Flow

- 数据从哪一层产生
- 中间哪些层只是透传，哪些层负责转换
- 哪一层才是这个字段的真实来源

### Ownership

- 权限判断应该放在哪一层
- 默认值应该由前端补，还是后端给
- 错误语义由谁定义，谁来消费

### Failure Modes

- 如果第三方接口超时，前端看到什么
- 如果数据库写入成功但后续步骤失败，会不会留下脏状态
- 如果用户刷新页面，当前操作会不会丢失或重复执行

### Compatibility

- 改字段名时，旧页面是否还在用
- 改排序、分页、筛选逻辑时，前端 URL 状态是否也要同步
- 改错误码时，调用方判断是否会失效

---

## Verification Table

| Layer | Verify |
| --- | --- |
| UI | 交互路径、空态、错误态、加载态是否完整 |
| State | 是否只有一个事实来源，是否存在重复维护 |
| API | 输入输出契约和错误语义是否稳定 |
| Service | 业务规则是否集中，是否混入传输细节 |
| Data | 查询范围、事务、幂等和性能是否合理 |

---

## Common Failure Patterns

### 前端自己猜后端类型

后果：字段一改，前端静默出错。

### 状态和接口返回各维护一份数据

后果：更新时只改了一边，界面出现旧数据。

### API 返回语义模糊

后果：前端只能弹统一错误提示，无法做精确处理。

### 数据层混入页面语义

后果：复用困难，测试边界不清楚。

---

## Rule Of Thumb

如果一个改动跨了 3 层以上，就不要只验证“代码能跑”，而要逐层确认：

1. 输入是否正确进入系统
2. 中间转换是否丢信息
3. 错误是否被稳定表达
4. 重试、刷新、回退后行为是否一致
