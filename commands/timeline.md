---
allowed-tools: Read, Write, Edit, Glob, Grep
description: |
  管理时间线，或基于事件/大纲自动生成时间线，检查因果矛盾。
  Use when: "时间线", "timeline", "时间顺序", "事件顺序"
---

## Context

当前时间线：
!`if [ -f timeline.md ]; then cat timeline.md; else echo "（尚未创建时间线）"; fi`

大纲：
!`if [ -f outline.md ]; then cat outline.md; else echo "（尚未创建大纲）"; fi`

事件列表与摘要：
!`if ls events/*.md >/dev/null 2>&1; then for f in events/*.md; do echo "=== $(basename "$f" .md) ==="; head -20 "$f"; echo; done; else echo "（暂无事件）"; fi`

人物列表：
!`if ls characters/*.md >/dev/null 2>&1; then ls characters/*.md | sed 's|.*/||;s|\.md$||'; else echo "（暂无人物）"; fi`

## Your task

用户想要操作 `timeline.md`。

### 判断意图

1. **自动生成模式**：「从事件生成时间线」「按大纲排出时间顺序」
   → 读取 events/ 下全部事件的「时间」字段和关联事件，生成有序的时间线表格
   → 若事件间存在因果矛盾（A 的前置是 B，但 B 在 A 之后），指出并建议修正
2. **单节点录入**：用户给出时间+事件
   → 插入到正确位置
3. **顺序调整**：「把事件 X 调到 Y 之前」
   → 调整后检查因果一致性
4. **章节回填**：「把第 3 章对应到事件 X」
   → 在「章节」列填入章节编号
5. **矛盾审计**：「检查时间线是否自洽」
   → 遍历事件文件的前置/后续字段 + timeline 顺序，输出冲突列表

### 时间线模板

```markdown
# 时间线

## 纪年说明

（本作品使用的时间体系：现实年份、架空历法、相对时间等）

## 主线时间线

| 时间 | 事件 | 关键人物 | 章节 |
|------|------|----------|------|
|      |      |          |      |

## 备注

-
```

### 工作要求

1. **事件名对齐**：表格中「事件」列的名称应与 events/ 下文件名一致，便于交叉引用
2. **人物名对齐**：「关键人物」列使用 characters/ 中的文件名
3. **章节列可留空**：未写到的事件章节列留空
4. **支持多线**：若作品含多条时间线（回忆线、平行线），可在「主线时间线」下增加同级小节
5. **因果校验**：生成或调整后务必核对前置/后续关系，列出存疑点

用户输入：$ARGUMENTS
