# s-note

基于 Markdown 的轻量文档仓库，使用 GitHub Pages 托管。

## 本地约定
- 文档放在 `docs/`
- 文档取名以`文档序号_文档名`的方式，其中文档序号是`日期+序号`(日期为yyyyMMdd，序号为两位数从00开始)
- 图片放在 `docs/assets/images/`（保证 GitHub Pages 发布时可访问）
- 文档专属图片，其命名方式为`文档序号_图片名`，方便以后对文档删除时的图片管理
- 非文档专属图片，统一前缀为`C_`，后跟图片名，图片名应使用英文尽量描述图片功能，不要包含与文档序号相同的内容，便于筛选
- 全部使用**相对路径**引用，方便后续迁移到任意平台

## 文档检查
- 文档写完后，使用 `DOC_PREVIEW_PROMPT.md` 对目标 Markdown 文档进行检查
- 如果发现问题，按 `DOC_PREVIEW_PROMPT.md` 中的流程修复
- 如果排查出新的网页预览问题类型，将确认后的问题补充到 `LOCAL_MARKDOWN_NOTES.md`

## 根目录文档说明

| 文档 | 作用 | 使用场景 |
|---|---|---|
| `LOCAL_PREVIEW_GUIDE.md` | 说明本地 Ruby / Jekyll 预览环境、构建命令和常见故障处理 | 搭建或排查本地网页预览环境 |
| `LOCAL_MARKDOWN_NOTES.md` | 记录已确认的 Markdown 网页预览问题和写作约定 | 编写文档或排查预览异常时参考 |
| `DOC_PREVIEW_PROMPT.md` | 约定 AI 检查和修复 Markdown 网页预览问题的执行动作 | 让 AI 按统一流程巡检和修复文档 |
