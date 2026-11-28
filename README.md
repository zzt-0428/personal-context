# 张梓桐 · 个人上下文（Personal Context）

一份纯文本的"我是谁"，托管在 GitHub，供任何 AI 在对话开始时读取——换一个 AI，不用再自我介绍一遍。

没有数据库、没有向量库、没有 Docker。全部是 Markdown，任何编辑器都能打开，十年后还能读。

## 怎么让 AI 读到

### 方式 1：粘贴（最快，任何聊天窗口都能用）

把 [`me.md`](me.md) 全文复制进对话框，或作为「自定义指令 / 系统提示词」。

### 方式 2：给链接（AI 能联网时）

```text
https://raw.githubusercontent.com/zzt-0428/personal-context/main/me.md
```

索引文件（让 AI 知道还有哪些细分档案）：

```text
https://raw.githubusercontent.com/zzt-0428/personal-context/main/llms.txt
```

### 方式 3：GitHub Pages（链接更短、更像正式入口）

仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，保存。之后：

```text
https://zzt-0428.github.io/personal-context/llms.txt
https://zzt-0428.github.io/personal-context/me.md
```

### 方式 4：本地 / MCP（给 Claude Code、Cursor、Codex 这类能读文件的）

```text
git clone https://github.com/zzt-0428/personal-context.git
```

- Claude Code：把 `CLAUDE.md` 放到项目根目录，或把内容合并进 `~/.claude/CLAUDE.md`
- Codex / Cursor / 通用 agent：仓库根的 `AGENTS.md` 会被自动读
- MCP 方案：接 `personal-context` 或 `personal-context-mcp` 这类 server，把 `context/` 目录当数据源

## 文件地图

| 文件 | 内容 | 是否必读 |
| --- | --- | --- |
| `me.md` | 人格档案（自画像），约 2900 字 | 必读 |
| `context/identity.md` | 背景、教育、职业、长期目标 | 按需 |
| `context/writing-style.md` | 语气、句式、词汇、正反例、输出硬要求 | 推荐 |
| `context/opinions.md` | 对工作、钱、学习、技术的立场 | 按需 |
| `context/expertise.md` | 能深聊的领域与知识盲区 | 按需 |
| `context/projects.md` | 在推进的主线与副线 | 按需 |
| `context/personality.md` | 荣格认知功能测试结果、关键分数、八字 | 推荐 |
| `context/life.md` | 家庭、资金、核心恐惧、健康、社交、婚育 | 推荐 |
| `context/communication.md` | 不同场景的沟通方式 | 按需 |
| `context/ai-role.md` | AI 该扮演什么角色、怎么配合 | 推荐 |
| `context/boundaries.md` | 禁忌与雷区 | 按需 |
| `llms.txt` | 给 AI 的索引 | 入口 |
| `llms-full.txt` | 全量合并版，约 1.9 万字符 / 1.3 万 token | 一次性注入 |
| `接入方式.md` | 各客户端怎么配、token 预算、降级协议 | 工具 |
| `AGENTS.md` / `CLAUDE.md` | 机器入口约定 | 入口 |
| `prompts/唤醒语.md` | 各客户端可粘贴的开场指令 | 工具 |

## 更新流程

```powershell
git add -A
git commit -m "更新写作风格"
git push
```

raw 链接的内容会立即生效（GitHub CDN 有几分钟缓存）。改完后不需要动其他文件，除非新增了文件要补进 `llms.txt`。

## 设计取舍

- **全公开**：选择了"任何 AI 都能直接抓取"的最大便利，代价是个人背景对外可见。只需要复制 `me.md` 给 AI 的话，其他文件删掉也不影响使用。
- **单一真相源**：所有信息只在 `context/` 里维护一份。`AGENTS.md`、`CLAUDE.md`、`llms.txt` 只做索引，不复制内容。
- **人为维护**：不接自动写入。AI 读到错的东西比读不到更糟。

## 公开范围（本人已确认）

本仓库为**公开仓库**，本人明确选择**不脱敏**：健康、收入与资产、家庭与亲密关系、公司与同事信息均可公开，不做删减。

需要知道的后果：公开仓库会被搜索引擎与爬虫收录，上线后难以收回；删除文件只影响当前版本，历史 commit 仍然保留。

## 待核对

`context/` 下所有带 `confirmed: false` 的文件，内容由历史对话归纳而来，不是本人逐条撰写。请逐条读一遍，改掉不准的、删掉不想公开的。

---

灵感来源：`personal-context`（六文件结构）、`agent-personalizer`（多平台渲染）、`llms.txt`（索引约定）。
