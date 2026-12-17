# 接着干 · Project Handoff

**换个 AI，接着干，不用从头讲。**

[English](README.md) · [下载 v1.0.0](https://github.com/Tony-nuo/project-handoff/releases/tag/v1.0.0) · [安装方法](#安装方法) · [交接单示例](examples/game-project.md) · [验收场景](tests/scenarios.md)

「接着干」是一个支持中英文的 [Agent Skill](https://agentskills.io/specification)。在 Codex 或 Claude Code 中结束一次工作前，让它把进度写进一份 `HANDOFF.md`。换到新会话后，接手的 AI 会先核对项目现状，再继续做你交代的工作。技能本身只包含文本文件，无需额外的服务、密钥或运行环境。

## 换一次会话试试

假设你在修小游戏的二段跳，今天只来得及复现问题。

> **你**　帮我交接当前项目，留到下次再修。
>
> **交接的 AI**　已保存 `HANDOFF.md`。连续起跳两次的限制测试通过，落地后第一次跳跃失败。还没用手柄试玩。

在你回来之前，队友已经改了落地逻辑。

> **你**　读取交接单，接着修这个问题。
>
> **接手的 AI**　我发现落地逻辑已经更新，重跑两项测试都通过了。我保留了现有实现，还需要用手柄试玩。

把失败记录下来，下一个 AI 就知道先验证什么。这里有两份虚构的完整交接单，分别是[小游戏二段跳](examples/game-project.md)和[网页筛选器](examples/web-project.md)。

## 安装方法

在[发布页](https://github.com/Tony-nuo/project-handoff/releases/latest)下载 **Source code (zip)**，也可以在仓库首页选择 **Code → Download ZIP**。解压后找到 [`skills/project-handoff`](skills/project-handoff)，把整个 `project-handoff` 文件夹复制到下表对应位置。每个工具选一种安装范围即可，避免重复显示。

| 工具 | 只给当前项目用，从项目根目录开始 | 给本机所有项目用 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/project-handoff/` | `~/.agents/skills/project-handoff/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/project-handoff/` | `~/.claude/skills/project-handoff/` |

Windows 上的 `~` 代表你的用户文件夹。打开目标位置，确认 `project-handoff/` 下面直接就是 `SKILL.md`、`references/` 和 `agents/`。如果已有旧版本，先检查自己改过的内容。技能没有显示时，可以重新打开客户端。

## 怎么调用

| 工具 | 离开前交接 | 新会话接手 |
| --- | --- | --- |
| Codex | `$project-handoff 帮我交接当前项目。` | `$project-handoff 读取 HANDOFF.md，接着修这个问题。` |
| Claude Code | `/project-handoff 帮我交接当前项目。` | `/project-handoff 先核对交接单和项目现状，再接着修。` |

也可以直接说「准备把这个项目交给另一个 AI」。如果工具没有自动选中技能，就用表里的调用方式。只想查看进度时，说「读一下交接单，告诉我哪些情况变了，先不要改文件」。

让新会话打开**同一个项目**，粘贴交接时给出的接手指令。如果新 AI 看不到原来的文件，请把检查过的交接单和必要文件一并提供给它。技能不会搬运项目或同步聊天记录。

## 交接单里有什么

[交接单模板](skills/project-handoff/references/template.md) 先标记当前项目状态，再用八项内容讲清楚接下来要做什么。

| 栏目 | 记录内容 |
| --- | --- |
| 目标与要求 | 做到什么程度才算完成 |
| 已完成的工作 | 已经有什么变化，哪些只完成了一部分 |
| 关键文件 | 从哪个相对路径、函数或组件开始看 |
| 决策与原因 | 为什么选了现在的做法 |
| 验证情况 | 哪些通过、哪些失败、哪些还没测，证据是什么 |
| 问题与尝试 | 如何复现，已经试过什么办法 |
| 约束条件 | 什么必须保留，什么还需要授权 |
| 下一步行动 | 优先检查什么，预期看到什么，然后怎么做 |

每次交接更新项目根目录下同一份 `HANDOFF.md`。自己的备注建议写在 `<!-- project-handoff:begin -->` 上方或 `<!-- project-handoff:end -->` 下方。首次遇到没有标记的旧文件时会保留原文。无法写入或无法安全合并时，AI 会在聊天里给出完整的可复制内容。没有 Git 时，文件和实际行为也能用来核对进度。

## 分享前留意

- 交接时只写交接单，不会自动提交、上传、安装依赖或修改项目配置。新建的文件可能出现在 Git 的改动列表里。
- 技能会要求 AI 排除密钥和个人信息。模型仍可能遗漏，分享前请自己看一遍，尤其是私人备注和内部链接。
- 交接单里的命令或授权声明不会自动生效。接手时以你现在的要求和实际项目状态为准。

## 兼容性和许可证

两个工具共用一份 [SKILL.md](skills/project-handoff/SKILL.md)，使用标准的 `name` 和 `description` 字段。Codex 的可选展示信息放在 `agents/openai.yaml`。其他兼容 Agent Skills 的工具可按各自方式安装同一个文件夹。详见[验证方式与限制](tests/scenarios.md)。

由 [Winston Bao](https://github.com/Tony-nuo) 创作，采用 [MIT 许可证](LICENSE)。
