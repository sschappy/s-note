# AI Workflows

本目录用于存放与具体平台无关的 AI 执行流程文档。

这些文档的目标是：

- 记录可复用的任务流程
- 作为不同 AI / agent 的通用执行依据
- 为后续生成或维护各自平台的 skill 提供来源

## 当前流程

| 文件 | 作用 | 说明 |
|---|---|---|
| `markdown-preview-check.md` | 检查并修复 Markdown 文档网页预览问题 | 当前对应根目录 `DOC_PREVIEW_PROMPT.md` 的通用流程版本 |

## 使用建议

### 1. 只有一个流程时

可以直接让 AI 按该流程文件执行，例如：

```text
按 AI_WORKFLOWS/markdown-preview-check.md 检查并修复 docs/lisp/2026052500_Lisp的核心概念及其独特契合.md
```

### 2. 流程逐渐增多时

建议继续按“一个流程一个文件”的方式扩展，例如：

- `markdown-article-create.md`
- `markdown-article-update.md`
- `image-asset-check.md`

### 3. 与 skill 的关系

- `AI_WORKFLOWS/` 存放通用流程
- `skills/` 存放平台适配后的 skill
- skill 可以参考这些流程文档生成或维护

## 约定

- 每个流程文件只负责一个明确任务
- 优先写稳定流程，不写平台绑定细节
- 如果流程依赖仓库规则，应显式引用相关文档
- 如果流程发生变化，优先更新这里，再同步更新各平台 skill
