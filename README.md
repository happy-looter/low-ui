# low-ui

A skill for coding agents that builds plain HTML pages and dashboards. They show what you asked for and nothing else.

Ask an agent for "a simple dashboard" and you often get averages and notes that nobody asked for. With this skill you say "low ui" and get the same plain look every time, for a short list as well as for a dashboard with ten parts.

[![A dashboard for a bakery with key numbers, a graph and four tables](examples/bakery.png)](examples/bakery.html)

## What you get

The skill holds four finished pages. The agent copies one and puts your data in, so it does not have to interpret a style guide.

| Page | For |
|---|---|
| [table.html](skills/low-ui/table.html) | a list |
| [choose.html](skills/low-ui/choose.html) | a choice per row, saved in the browser, with JSON export |
| [graphs.html](skills/low-ui/graphs.html) | numbers over time |
| [dashboard.html](skills/low-ui/dashboard.html) | several of these together, with key numbers |

Each page is a single file that works offline. It is white, with a button for dark mode.

## Examples

Click a picture to see the code, or open the files in [examples](examples) in your browser.

### Several parts

| | |
|---|---|
| The house today<br>[![The house today](examples/house.png)](examples/house.html) | A walking trip, with a packing list<br>[![A walking trip, with a packing list](examples/trip.png)](examples/trip.html) |

### One part

| | |
|---|---|
| A moon calendar<br>[![A moon calendar](examples/moon.png)](examples/moon.html) | A year of running<br>[![A year of running](examples/running.png)](examples/running.html) |
| Daylight in four cities<br>[![Daylight in four cities](examples/daylight.png)](examples/daylight.html) | Two weeks of sleep<br>[![Two weeks of sleep](examples/sleep.png)](examples/sleep.html) |
| A bookshelf, thicker means more pages<br>[![A bookshelf, thicker means more pages](examples/books.png)](examples/books.html) | What to eat first<br>[![What to eat first](examples/fridge.png)](examples/fridge.html) |
| Flats to visit, with a choice per row<br>[![Flats to visit, with a choice per row](examples/flats.png)](examples/flats.html) | Is it Friday yet?<br>[![Is it Friday yet?](examples/friday.png)](examples/friday.html) |

The moon, the daylight and the Friday page calculate their data. The rest is made up.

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

- "Make a low ui dashboard of our servers: how many are down, CPU and memory per day, and a table of all servers"
- "Low ui page for these products, I need to pick keep or drop"
- "Show usage.csv as low ui graphs"

Name every part you want to see, because the agent adds nothing by itself. It also decides when to load a skill. In Claude Code, type `/low-ui` to be certain.

## Change the look

Colours and sizes are at the top of each page in `skills/low-ui`. The rules for what may be on a page are in [SKILL.md](skills/low-ui/SKILL.md).

## Licence

MIT, see [LICENSE](LICENSE).
