---
name: markdown-preview-check
description: 用于检查并修复本仓库 Markdown 文档的网页预览问题。当用户要求检查 Markdown/Jekyll 预览异常、按仓库既定流程巡检文档，或修复“本地 Markdown 预览正常但网页输出异常”的问题时使用。
---

# Markdown Preview Check

Use this skill when working on Markdown documents in this repository and the goal is to verify or repair webpage preview behavior.

## Workflow

1. Read [README.md](../../README.md) for repository-level conventions if the task touches overall workflow.
2. Read [LOCAL_MARKDOWN_NOTES.md](../../LOCAL_MARKDOWN_NOTES.md).
3. Use the `约定` section in `LOCAL_MARKDOWN_NOTES.md` as the first-pass checklist.
4. Inspect the target Markdown file and fix clear violations directly.
5. Re-check the file after edits.
6. If the checklist is fully satisfied and preview problems remain, continue root-cause analysis.
7. If a new confirmed problem type is found:
   - fix the current document first
   - then update `LOCAL_MARKDOWN_NOTES.md`
8. Report what was fixed, what remains, and whether `LOCAL_MARKDOWN_NOTES.md` was updated.

## First-Pass Checks

Check these before deeper analysis:

- filename contains spaces or problematic special characters
- tables have blank lines before and after
- code fences have blank lines before and after
- lists have blank lines where needed for stable parsing
- headings are separated from adjacent block elements by blank lines

## Deeper Checks

If first-pass checks are complete and the webpage output is still wrong, inspect:

- table column count mismatches
- ambiguous Markdown structure
- incorrect relative links
- patterns that render differently in Markdown preview and Jekyll output
- generated HTML in local build output when needed

## Editing Rules

- Keep edits scoped to rendering and parsing issues.
- Do not rewrite unrelated prose.
- Preserve the document's meaning.
- Prefer minimal structural fixes first.

## Validation

When validation is needed:

1. build or serve the local Jekyll site using the documented repository workflow
2. inspect the generated output for the target page
3. confirm whether the issue is fixed in webpage output, not only in editor Markdown preview

For local preview commands and environment setup, read [LOCAL_PREVIEW_GUIDE.md](../../LOCAL_PREVIEW_GUIDE.md) only when needed.
