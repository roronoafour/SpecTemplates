# Frontend Quality Checklist

## Before Every Commit

- [ ] lint 通过
- [ ] type-check 通过
- [ ] build 或至少关键页面可正常运行
- [ ] 关键交互已人工点击验证
- [ ] 空态、加载态、错误态都已检查
- [ ] 移动端和桌面端至少各检查一次关键页面
- [ ] 无调试日志、无废弃注释、无死代码

---

## UI Review Checklist

- [ ] 文案是否一致，按钮语义是否清晰
- [ ] 是否使用了正确的语义化标签
- [ ] 键盘操作和焦点状态是否可用
- [ ] 表单错误信息是否能被用户理解
- [ ] 长文本、空数据、慢网络场景是否可用

---

## Regression Checklist

- [ ] 修改共享组件时，已检查主要调用方
- [ ] 修改列表项结构时，已检查空态和 skeleton
- [ ] 修改状态逻辑时，已检查返回、刷新、切路由后的行为
- [ ] 修改 API 对接时，已检查 loading / error / retry 行为
