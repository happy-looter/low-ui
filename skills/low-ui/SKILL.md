---
name: low-ui
description: Use when the user says "low UI", "low-ui" or "low ui", or asks for a quick review page, preview page, simple list or simple dashboard as an HTML page. Also use when the user has to look at something or answer on a page before you can go on, such as pick, mark, compare, rewrite, match, put in order or adjust by eye, and when writing a brief for an agent that builds such a page. Not for product UI, landing pages or an app that has its own design.
---

# Low UI

A low UI page is a throwaway page for the moment you need the user to look at something or decide something. It shows what the user asked for and nothing else, in one fixed look. It can be a single table or a dashboard with ten parts. "Low UI" is about what you leave out, not about size.

## How to build one

1. Copy the closest ready-made page from this folder:

| The user wants to | Copy |
|---|---|
| see a list | `table.html` |
| choose something per row, or match each row to a value | `choose.html` |
| judge pictures, or pick one of several versions | `look.html` |
| approve or rewrite texts | `edit.html` |
| put things in order | `order.html` |
| set sizes or other values by eye | `adjust.html` |
| see numbers over time | `graphs.html` |
| see several of these together | `dashboard.html` |

2. List the parts the user asked for. Each one becomes a part of the page, and the page has no others.
3. Put in the heading and the data. The heading stands in two places, `<title>` and `<h1>`. Leave the styles and the scripts as they are, except where a comment says to replace something.
4. Show every row and every value the user asked for. Put a useful link in the cell it belongs to.
5. Run the check below.

## What is on the page, in this order

1. The heading, with the dark mode button beside it.
2. The parts, the most important first. A part is a key number, a table, a graph or another drawing.
3. Only when the user has to answer something: the control that takes the answer (buttons, a dropdown, a text field or a slider), and one export button at the end if the answers go back to you.

If the page has more than one part, each has a short bold label that names it. If you think the user also needs a total, a filter, a note or a legend, leave it out and ask in the chat.

## Look

- White background, whatever the system setting is. The button switches to black (`#000`), and the page remembers it.
- All text in one colour. Bold is for the heading, labels, column headers and key numbers only.
- Light grey 1px lines and rounded buttons. Blue is for links and focus only.
- No cards, boxes or fills. White space separates the parts. Only a chosen button is filled, in the text colour. A picture or version the user has to judge keeps its own colours.
- At most 64rem wide, centred. Parts stand in two columns, and a wide part takes both. On a phone there is one column.
- Nothing holds focus: nothing has it when the page opens, and nothing stays outlined after a click. A text field holds focus while the user types, until `Esc` or a click elsewhere. The ready-made pages do this already.

## Graphs

One plain line per graph. The axis runs from 0 to the most the number can be (100% CPU, installed memory), marked by a dashed line. The axes show only those two values and a few days or hours. Put related graphs side by side.

Data that is not a line over time gets its own drawing in the same style, such as one dot per day. A dot or bar may be filled in the text colour when the fill is the data.

## Check

Read the finished page from top to bottom. For every part, name the words in the request that asked for it. Remove a part that has none. Every other piece of text is a heading, a label, a value from the data or a button. Remove anything else. Then check that each table has as many rows as its data.

## Afterwards

Open the page once at most. After a rebuild, tell the user to reload it. Saved answers stay with the `id` of a row, so give a row a new `id` when it now shows something else.

Export downloads a file named after `KEY`, such as `task-order.json`, to the user's downloads folder. Give every page its own `KEY`. When the user says they are done, read the newest file with that name yourself. A second export is called `task-order (1).json`. `null` means the user gave no answer. If the page had only one button per item and the user marked at least one, the others are a "no". In `edit.html`, a changed `text` is an answer too, even if `choice` is `null`. Otherwise ask about those items and do not guess.

When an agent builds the page, its brief says "Use the low-ui skill" and names the page to copy. Do not describe the look in your own words, because that is how it gets lost.
