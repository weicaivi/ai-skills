# ai-skills

A collection of custom skills for [Claude Code](https://claude.ai/code) — extending Claude's capabilities for personal workflows, research, and creative projects.

## What Are Skills?

Skills are reusable instruction files (a `SKILL.md` in each folder) that teach Claude how to handle a specific task. Drop a skill folder into `~/.claude/skills/` and Claude will automatically offer to use it when the right situation arises.

See the [Claude Code skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) for how skills work.

## Skills

| Skill | Description |
|-------|-------------|
| [`acquired-chapters`](./acquired-chapters/) | Convert Acquired podcast transcripts into book-quality narrative chapters in Pandoc-flavored markdown, ready for epub compilation |

## Installation

Clone this repo and symlink (or copy) any skill folder into your Claude skills directory:

```bash
git clone https://github.com/weicaivi/ai-skills.git
cp -r ai-skills/acquired-chapters ~/.claude/skills/
```

Or symlink so local edits stay in sync:

```bash
ln -s "$(pwd)/ai-skills/acquired-chapters" ~/.claude/skills/acquired-chapters
```

## Usage

Once a skill is installed, Claude will trigger it automatically when the situation matches the skill's trigger condition. You can also invoke any skill explicitly in Claude Code:

```
/acquired-chapters
```
