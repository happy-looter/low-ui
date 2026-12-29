# low-ui

A skill for coding agents that builds plain HTML pages: one heading plus the one thing you asked to see.

Ask an agent for "a simple dashboard" and you often get averages and notes that nobody asked for. With this skill you say "low ui" and get the same plain page every time.

![Two line graphs under one heading, black on white](example.png)

## What you get

The skill holds three finished pages. The agent copies one and puts your data in, so it does not have to interpret a style guide.

| Page | For |
|---|---|
| [table.html](skills/low-ui/table.html) | a list or a dashboard |
| [choose.html](skills/low-ui/choose.html) | a choice per row, saved in the browser, with JSON export |
| [graphs.html](skills/low-ui/graphs.html) | numbers over time |

Each page is a single file that works offline. It is white, with a button for dark mode.

## Install

The paths are for Claude Code. Other agents have their own skills folder.

```bash
git clone https://github.com/happy-looter/low-ui.git
cd low-ui
mkdir -p ~/.claude/skills

# copy
cp -R skills/low-ui ~/.claude/skills/

# or link, so that updates to this repo arrive by themselves
ln -s "$PWD/skills/low-ui" ~/.claude/skills/low-ui
```

## Use

- "Make a low ui dashboard of servers.csv"
- "Low ui page for these products, I need to pick keep or drop"
- "Show usage.csv as low ui graphs"

The agent decides when to load a skill. In Claude Code, type `/low-ui` to be certain.

## Change the look

Colours and sizes are at the top of each page in `skills/low-ui`. The rules for what may be on a page are in [SKILL.md](skills/low-ui/SKILL.md).

## Licence

MIT, see [LICENSE](LICENSE).
