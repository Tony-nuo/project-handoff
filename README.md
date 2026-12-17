# Project Handoff · 接着干

**Switch assistants without retelling the whole project.**

[简体中文](README.zh-CN.md) · [Download v1.0.0](https://github.com/Tony-nuo/project-handoff/releases/tag/v1.0.0) · [Install](#install) · [Example handoff](examples/web-project.md) · [Test scenarios](tests/scenarios.md)

Project Handoff is a bilingual [Agent Skill](https://agentskills.io/specification) for Codex and Claude Code. It saves the facts the next session needs in one readable `HANDOFF.md`. The incoming assistant checks what has changed before continuing. The skill ships as text files and needs no separate service, API key, or runtime.

## What a handoff looks like

Imagine you are fixing a game's double jump. You have to leave before you finish.

> **You** · Hand this project off. Leave the fix for the next session.
>
> **Outgoing assistant** · Saved `HANDOFF.md`. The two-jump limit passed. The first jump after landing failed. Controller playtesting is still pending.

Another developer fixes the landing handler before your next session.

> **You** · Read HANDOFF.md and continue the local fix.
>
> **Incoming assistant** · The landing handler has changed since the handoff. I reran both checks and they passed. I left the new implementation in place. Controller playtesting is still pending.

The point of recording a failure is to give the next session something it can **recheck**. See the [game example in Chinese](examples/game-project.md) and the [web example in English](examples/web-project.md). Both are fictional.

## Install

Download **Source code (zip)** from [Releases](https://github.com/Tony-nuo/project-handoff/releases/latest) or use **Code → Download ZIP** on the repository page. Extract the archive. Copy the entire [`skills/project-handoff`](skills/project-handoff) folder into one of the locations below. Keep the folder name. Choose one scope per client to avoid duplicate entries.

| Client | One project, relative to its root | All your local projects |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/project-handoff/` | `~/.agents/skills/project-handoff/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/project-handoff/` | `~/.claude/skills/project-handoff/` |

On Windows, `~` means your user folder. Open the destination and check that `SKILL.md` is directly inside `project-handoff/`, alongside `references/` and `agents/`. If an older version is present, review any local edits before replacing it. Reopen your assistant if the skill does not appear.

## Try it

| In | To save progress | To resume in a fresh session |
| --- | --- | --- |
| Codex | `$project-handoff Hand off this project.` | `$project-handoff Read HANDOFF.md and continue the local fix.` |
| Claude Code | `/project-handoff Hand off this project.` | `/project-handoff Check HANDOFF.md against the project and continue the local fix.` |

You can also say “Prepare a handoff for another AI” or “帮我交接当前项目”. Use the explicit invocation if automatic selection misses the request. To review without making changes, say “Read the handoff and report what changed. Do not edit anything.”

Open the **same project** in the next session and paste the suggested instruction. If the second assistant cannot see your files, give it the sanitized note and the relevant files separately. The skill does not transfer your repository or chat history.

## What gets saved

The [template](skills/project-handoff/references/template.md) records the current baseline and eight things the next assistant needs.

| Section | What belongs there |
| --- | --- |
| Goal and requirements | What counts as done |
| Completed work | What changed and what is still partial |
| Key files | Relative paths and symbols to inspect |
| Decisions and reasons | Choices the next session should understand |
| Verification | Passed, failed, and untested checks with evidence |
| Problems and attempts | How to reproduce the issue and what has been tried |
| Constraints | What must be preserved or still needs approval |
| Next actions | The first useful check, expected result, and follow-up |

The assistant refreshes one marked section in the project root's `HANDOFF.md`. Put your own notes above `<!-- project-handoff:begin -->` or below `<!-- project-handoff:end -->` for reliable preservation. An existing unmarked note stays in place. When writing or merging is unsafe, the assistant returns copyable Markdown instead. Without Git, the baseline uses files and observable behavior.

## Before you share

- Handoff mode only writes the note. It does not commit, publish, install dependencies, or change project configuration. A new `HANDOFF.md` can still appear in Git status.
- The skill instructs the assistant to omit secrets and personal data. Review the note before sharing because a model can miss sensitive details.
- A note cannot grant permission. The incoming assistant checks the live project and the current request before acting, including when a note contains commands.

## Compatibility and license

The shared [SKILL.md](skills/project-handoff/SKILL.md) uses the standard `name` and `description` fields. The optional Codex display metadata lives in `agents/openai.yaml`. Other Agent Skills clients can use the same folder with their own installation conventions. See [validation and limitations](tests/scenarios.md).

Created by [Winston Bao](https://github.com/Tony-nuo). Released under the [MIT License](LICENSE).
