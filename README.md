# low-ui

A skill for coding agents that makes throwaway pages. Use it when the agent needs your eyes or your decision in the middle of a project.

The agent makes a page and you answer on it. Export saves your answers as a file, the agent reads that file and goes on with the work. After that you can delete the page.

[![Twelve product photos, four of them marked as blurry](examples/_photos.png)](examples/photos.html)

Without the skill you often get cards, averages and notes that nobody asked for. With it you say "low ui" and get the same plain page every time, with only what you asked for.

## What you get

The skill holds eight finished pages. The agent copies one and puts your data in, so it does not have to interpret a style guide.

| Page | For |
|---|---|
| [look.html](skills/low-ui/look.html) | judging pictures, or picking one of several versions |
| [choose.html](skills/low-ui/choose.html) | a choice per row, with buttons or a dropdown |
| [edit.html](skills/low-ui/edit.html) | approving or rewriting texts |
| [order.html](skills/low-ui/order.html) | putting things in order |
| [adjust.html](skills/low-ui/adjust.html) | setting sizes and other values by eye |
| [table.html](skills/low-ui/table.html) | a list |
| [graphs.html](skills/low-ui/graphs.html) | numbers over time |
| [dashboard.html](skills/low-ui/dashboard.html) | several of these together, with key numbers |

Each page is a single file that works offline. The first five save your answers in the browser and have an export button. All pages are white, with a button for dark mode.

## Examples

Click a picture to see the code, or open the files in [examples](examples) in your browser. All data is made up.

### Which photos are blurry?

> Low ui page with these product photos, I need to mark the blurry ones

[![Which photos are blurry?](examples/_photos.png)](examples/photos.html)

The agent gets back:

```json
[
 { "id": "IMG_2041", "choice": null },
 { "id": "IMG_2042", "choice": "Blurry" },
 …
]
```

### Which email header?

> Make four versions of the email header and let me pick one, low ui

[![Which email header?](examples/_header.png)](examples/header.html)

The agent gets back:

```json
[
 …
 { "id": "dark", "choice": "Use this" },
 …
]
```

### Which button labels do we use?

> Rewrite our button labels and give me a low ui page to approve or change them

[![Which button labels do we use?](examples/_labels.png)](examples/labels.html)

The agent gets back:

```json
[
 …
 { "id": "order", "text": "Send it back", "choice": "Use new" },
 …
 { "id": "newsletter", "text": "Get the newsletter", "choice": "Keep old" },
 …
]
```

### In what order do we release?

> Low ui page with the open tasks, I want to put them in order

[![In what order do we release?](examples/_tasks.png)](examples/tasks.html)

The agent gets back:

```json
["new-login", "invoice-table", "search-index", "search", "emails", "drop-old-table", "api-v1"]
```

### How should the article look?

> Low ui page where I can set the font size and spacing of the article by eye

[![How should the article look?](examples/_spacing.png)](examples/spacing.html)

The agent gets back:

```json
{ "font-size": 20, "line-height": 1.6, "paragraph-gap": 20, "text-width": 600 }
```

### Is this the same customer twice?

> Find possible duplicate customers and let me decide on a low ui page: merge or keep both

[![Is this the same customer twice?](examples/_duplicates.png)](examples/duplicates.html)

The agent gets back:

```json
[
 { "id": "118-904", "choice": "Merge" },
 …
 { "id": "209-210", "choice": "Keep both" },
 …
]
```

### Where does each CSV column go?

> Low ui page to match the columns of this CSV to our fields

[![Where does each CSV column go?](examples/_columns.png)](examples/columns.html)

The agent gets back:

```json
[
 { "id": "cust_nm", "choice": "name" },
 { "id": "mail_1", "choice": "email" },
 …
]
```

### Rows before and after the migration

> Low ui table with the row counts per table before and after the migration, and the difference

[![Rows before and after the migration](examples/_migration.png)](examples/migration.html)

### A dashboard

> Low ui dashboard for the bakery: key numbers, sold per hour, the shelf, orders to pick up, what runs low and who bakes tomorrow

[![A dashboard](examples/_bakery.png)](examples/bakery.html)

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

- "Low ui page for these products, I need to pick keep or drop"
- "Put the three logo versions on a low ui page so I can choose"
- "Low ui page with these error messages, I want to rewrite some"
- "Show usage.csv as low ui graphs"
- "Make a low ui dashboard of our servers: how many are down, CPU and memory per day, and a table of all servers"

When you have answered, click Export and tell the agent you are done. It looks for the file in your downloads folder.

Name every part you want to see, because the agent adds nothing by itself. It also decides when to load a skill. In Claude Code, type `/low-ui` to be certain.

## Change the look

Colours and sizes are at the top of each page in `skills/low-ui`. The rules for what may be on a page are in [SKILL.md](skills/low-ui/SKILL.md).

## Licence

MIT, see [LICENSE](LICENSE).
