---
allowed-tools: Read, Write, Edit, Glob, Grep
description: |
  管理时间线，调整事件顺序，维护因果关系。
  Use when: "时间线", "timeline", "时间顺序", "事件顺序"
---

## Context

当前时间线：
!`cat timeline.md 2>/dev/null || echo "尚未创建时间线"`

当前大纲摘要：
!`head -30 outline.md 2>/dev/null || echo "尚未创建大纲"`

已有事件列表及摘要：
!`for f in events/*.md; do [ -f "$f" ] && echo "=== $(basename "$f" .md) ===" && head -15 "$f" && echo; done 2>/dev/null || echo "暂无事件设定"`

已有人物列表：
!`ls characters/ 2>/dev/null | sed 's/\.md$//' || echo "暂无人物设定"`

## Your task

用户想要管理时间线。根据用户输入操作 `timeline.md` 文件。

### 时间线文件结构

如果 timeline.md 不存在，使用以下模板创建：

```markdown
# 时间线

## 纪年说明

（描述本作品使用的时间体系，如现实年份、架空历法等）

## 主线时间线

| 时间 | 事件 | 关键人物 | 章节 |
|------|------|----------|------|
|      |      |          |      |

## 备注

-
```

### 工作要求

1. 新增时间节点时，将其插入到时间线表格的正确位置（按时间顺序）
2. 调整事件顺序时，同时检查是否会导致因果关系矛盾
3. 时间线中的事件名应与 `events/` 目录中的事件文件对应
4. 时间线中的人物名应与 `characters/` 目录中的人物文件对应
5. 如果用户要求调整顺序，分析调整后是否存在逻辑冲突，并给出建议
6. 当章节写作完成后，可在「章节」列标注对应的章节编号

用户输入：$ARGUMENTS
