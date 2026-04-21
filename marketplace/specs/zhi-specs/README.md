# ZHI Development Guidelines

适用于需要快速建立 `.trellis/spec/` 规范目录的团队模板。

这个模板参考了 Trellis 官方 `specs` 模板的组织方式，提供一套可以直接落地、也方便继续裁剪的基础骨架。默认按 `frontend`、`backend`、`shared`、`guides` 四类组织，重点是让 AI 和团队成员都能快速找到“当前应该遵守什么规则”。

## Structure

### [Frontend](./frontend/index.md)

前端规范，聚焦组件、状态和交付质量：

- [Components](./frontend/components.md)
- [State Management](./frontend/state-management.md)
- [Quality Checklist](./frontend/quality.md)

### [Backend](./backend/index.md)

后端规范，聚焦接口设计、数据访问和交付质量：

- [API Design](./backend/api-design.md)
- [Data Access](./backend/data-access.md)
- [Quality Checklist](./backend/quality.md)

### [Shared](./shared/index.md)

跨层公共规范：

- [Code Quality](./shared/code-quality.md)
- [TypeScript Conventions](./shared/typescript.md)

### [Guides](./guides/index.md)

实现前思考指南：

- [Pre-Implementation Checklist](./guides/pre-implementation-checklist.md)
- [Cross-Layer Thinking Guide](./guides/cross-layer-thinking-guide.md)

## How To Customize

1. 先替换文档中的技术栈占位描述，改成你的真实框架和目录。
2. 删除与你项目无关的章节，不要保留空洞的“最佳实践”。
3. 把你们已经反复踩坑的问题，沉淀到对应 spec 文件中。
4. 如果仓库已有约定，优先以仓库现状为准，不要让 spec 和代码脱节。

## Suggested Usage

1. 新项目初始化时，把整个目录复制到 `.trellis/spec/`
2. 开始写功能前，先看 `guides/`
3. 实施时按 `frontend/` 或 `backend/` 查对应规则
4. 提交前按 `quality` 和 `shared` 清单回查
