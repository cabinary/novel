---
allowed-tools: Read, Write, Edit, Glob, Grep
description: |
  基于全部设定续写小说，自动生成章节元数据。支持接续最新章节或指定位置续写。
  Use when: "续写", "continue", "继续写", "下一章", "接着写"
---

## Context

### 大纲
!`if [ -f outline.md ]; then cat outline.md; else echo "（缺失：请先 /outline 创建大纲）"; fi`

### 风格设定
!`if [ -f style.md ]; then cat style.md; else echo "（缺失：请先 /style 定义风格）"; fi`

### 时间线
!`if [ -f timeline.md ]; then cat timeline.md; else echo "（暂无时间线）"; fi`

### 全部人物设定
!`if ls characters/*.md >/dev/null 2>&1; then for f in characters/*.md; do echo "=== $(basename "$f" .md) ==="; cat "$f"; echo; done; else echo "（暂无人物设定）"; fi`

### 全部事件设定
!`if ls events/*.md >/dev/null 2>&1; then for f in events/*.md; do echo "=== $(basename "$f" .md) ==="; cat "$f"; echo; done; else echo "（暂无事件设定）"; fi`

### 已写章节
!`if ls chapters/*.md >/dev/null 2>&1; then ls chapters/*.md | grep -v '\.meta\.md$' | sort; else echo "（暂无章节）"; fi`

### 最新章节元数据
!`latest=$(ls chapters/*.meta.md 2>/dev/null | sort | tail -1); if [ -n "$latest" ] && [ -f "$latest" ]; then echo "=== $(basename "$latest") ==="; cat "$latest"; else echo "（暂无元数据）"; fi`

### 全部伏笔与悬念
!`if ls chapters/*.meta.md >/dev/null 2>&1; then for f in $(ls chapters/*.meta.md | sort); do echo "=== $(basename "$f" .meta.md) ==="; awk '/^## 伏笔/,/^## [^伏]/' "$f"; awk '/^## 悬念/,/^## [^悬]/' "$f"; echo; done; else echo "（暂无伏笔数据）"; fi`

## Your task

用户想要续写小说。这是本项目最核心的功能。

### 前置检查

- 若 outline.md 或 style.md 缺失：提醒用户先建立，除非用户明确表示要在无设定下裸写
- 若 characters/ 为空：提醒可以用 `/character 基于大纲生成主要人物` 批量生成，不阻塞

### 第一步：确定续写位置

- 无参数或「继续」：接续最新章节创建新章
- 指定章节号：在该位置续写（已存在则先确认**追加**还是**重写**）
- 无任何章节：创建第 001 章

### 第二步：动态加载前文

根据最新 `.meta.md` 的 `context_depth` 决定加载策略：

1. **近章全文**：用 Read 读取最近 `context_depth` 章的正文
2. **远章摘要**：更早章节只看 `.meta.md` 的 `summary` 字段
3. **伏笔/悬念**：已在上方 Context 中全量注入
4. **设定**：大纲、人物、事件、时间线、风格已全量注入

第一章或 `context_depth` 未定义时，默认读最近 2 章全文。

### 第三步：动笔前的分析

动笔前必须在心中完成以下核对：

1. **大纲定位**：当前处于哪一幕/哪个阶段？本章推进什么？
2. **时间线定位**：当前时间点？本章是否触发时间线中的某事件？
3. **人物状态**：出场人物当前的位置、情绪、动机（参考最新元数据中的「人物状态变化」）
4. **前文衔接**：上章结尾的场景、氛围、悬念，新章开头必须自然承接
5. **伏笔管理**：未回收伏笔清单；本章是否回收某些？是否埋设新伏笔？
6. **悬念承接**：上章留下的钩子，本章如何回应
7. **风格锚定**：比对 style.md 的示例片段，调整语感

### 第四步：写作规范

1. **风格一致**：style.md 中的全部参数为硬约束
2. **衔接自然**：开头承接上章结尾，无断裂感
3. **节奏控制**：紧张场景短句快节奏；舒缓场景可展开
4. **人物一致**：言行符合各自设定的性格、说话方式、习惯动作
5. **场景感官**：视觉/听觉/触觉/嗅觉细节到位
6. **对话驱动**：信息尽量通过对话和行动传达，少用旁白说明
7. **章末钩子**：留悬念吸引继续阅读
8. **篇幅**：单章 2000-4000 字，用户指定则优先遵循

### 第五步：保存正文与元数据

**正文：**
- 保存为 `chapters/{序号}-{标题}.md`，序号承接已有章节，三位数零填充
- 首行 `# 第X章 标题`
- 场景切换用 `---`

**元数据（必须同步生成）：**
保存为 `chapters/{序号}-{标题}.meta.md`：

```yaml
---
summary: "一两句话概括本章核心内容"
context_depth: N
characters: [出场人物]
location: 主要场景
time: 故事内时间
mood: 氛围基调
---

## 伏笔

- [ ] 本章新埋设的伏笔
- [x] 本章回收的伏笔（第Y章埋设，本章回收）
（从前文元数据复制所有仍未回收的伏笔，保持 [ ]）

## 悬念/钩子

- 本章结尾的悬念

## 人物状态变化

- 人物名：本章中的状态/情感/认知变化
```

**context_depth 规则：**
- 默认 3
- 伏笔线交汇或重大转折：4-5
- 相对独立的过渡章：2

### 第六步：写作后的回复

回复末尾简述：
- 本章概要（一两句话）
- 当前处于故事的哪个阶段
- 下一章可能方向
- 伏笔变动：本章新埋设了 X，回收了 Y

### 特殊指令

- 「继续」或空参数：直接续写下一章
- 用户指定情节要求：在要求前提下续写
- 用户指定章节号：续写该章（已存在先确认追加/重写）

用户输入：$ARGUMENTS
