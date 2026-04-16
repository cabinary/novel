# novel

Claude Code 小说写作辅助插件。提供从大纲规划到正文续写的完整创作工具链，支持伏笔追踪、动态上下文加载和风格一致性控制。

## 功能

| 命令 | 说明 |
|------|------|
| `/outline` | 编写和修改小说大纲（世界观、主题、核心冲突、结构规划） |
| `/character` | 新增或修改人物设定（性格、背景、关系网络、人物弧光） |
| `/event` | 新增或修改事件设定（参与人物、因果链、前置条件、后续影响） |
| `/timeline` | 管理时间线，调整事件顺序，检查因果矛盾 |
| `/style` | 创建或修改写作风格（叙事声音、文笔特征、对话风格） |
| `/import` | 导入已有小说原文，一次性分析生成所有设定文件 |
| `/continue` | 基于全部设定上下文续写小说，自动生成章节元数据 |

## 安装

在 Claude Code 中运行：

```
/plugin marketplace add cabinary/claude-plugins
/plugin install novel@cabinary-plugins
```

或在 `~/.claude/settings.json` 中手动添加：

```json
{
  "extraKnownMarketplaces": {
    "cabinary-plugins": {
      "source": { "source": "github", "repo": "cabinary/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "novel@cabinary-plugins": true
  }
}
```

## 使用流程

### 从零开始创作

```
/outline → /style → /character → /event → /timeline → /continue
```

1. `/outline` 建立大纲骨架
2. `/style` 定义写作风格
3. `/character` 创建主要人物
4. `/event` 规划关键事件
5. `/timeline` 梳理时间线
6. `/continue` 开始续写

### 导入已有小说

```
/import 文件路径.txt
```

一键分析原文，自动生成大纲、人物、事件、时间线、风格设定和章节元数据，然后用 `/continue` 续写。

## 项目结构

安装插件后，你的小说项目目录会形成以下结构：

```
你的项目/
├── CLAUDE.md          # 写作规范（可从插件仓库复制）
├── outline.md         # 大纲
├── style.md           # 风格设定
├── timeline.md        # 时间线
├── characters/        # 人物设定
│   └── {人物名}.md
├── events/            # 事件设定
│   └── {事件名}.md
└── chapters/          # 章节
    ├── 001-标题.md       # 正文
    └── 001-标题.meta.md  # 元数据
```

## 核心机制

### 章节元数据

每章自动生成 `.meta.md` 文件，包含：

- **摘要** — 一两句话概括本章内容
- **伏笔追踪** — `[ ]` 未回收 / `[x]` 已回收
- **悬念/钩子** — 章末留下的悬念
- **人物状态变化** — 本章中人物的情感/认知变化
- **context_depth** — 续写下一章时需要回溯多少章全文

### 动态上下文加载

续写时根据最新章节的 `context_depth` 智能加载前文：

- 近章加载全文（保证衔接质量）
- 远章只加载摘要（节省上下文窗口）
- 伏笔和悬念始终全量加载（确保不遗漏）
- 大纲、人物、事件、时间线、风格全量加载

## 协议

MIT
