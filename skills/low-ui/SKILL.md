---
name: low-ui
description: Use when the user says "low UI", "low-ui" or "low ui", or asks for a quick review page, preview page, simple list or simple dashboard as an HTML page. Also use when writing a brief for an agent that builds such a page. Not for product UI, landing pages or an app that has its own design.
---

# Low UI

A low UI page is one heading plus the one thing the user asked to see. "Low UI" is a fixed look, not "minimal in general".

## How to build one

1. Copy the closest ready-made page from this folder:

| The user wants to | Copy |
|---|---|
| see a list or a dashboard | `table.html` |
| choose something per row | `choose.html` |
| see numbers over time | `graphs.html` |

2. Put in the heading and the data. The heading stands in two places, `<title>` and `<h1>`. Leave the rest of the page as it is.
3. Show every row and every value the user asked for. Put a useful link in the cell it belongs to.
4. Run the check below.

## What is on the page, in this order

1. The heading, with the dark mode button beside it.
2. The one thing: a table or a set of graphs.
3. Only when the user has to choose something: the choice buttons in each row, and one export button at the end.

That is the whole page. If you think the user also needs a total, a filter, a note or a legend, leave it out and ask in the chat.

## Look

- White background, whatever the system setting is. The button switches to black (`#000`), and the page remembers it.
- All text in one colour. Bold is for the heading, column headers and graph labels only.
- Light grey 1px lines and rounded buttons. Blue is for links and focus only.
- No fills. The page background shows through everywhere, and only a chosen button is filled, in the text colour.
- At most 64rem wide, centred.
- Nothing holds focus: nothing has it when the page opens, and nothing stays outlined after a click. A text field holds focus while the user types, until `Esc` or a click elsewhere. The ready-made pages do this already.

## Graphs

One plain line per graph. The axis runs from 0 to the most the number can be (100% CPU, installed memory), marked by a dashed line. The axes show only those two values and a few days. Each graph has a bold label above it. Put two graphs in a row, with related ones side by side.

## Check

Read the finished page from top to bottom. Every visible piece of text is one of these: the heading, a column header, a value from the data, a button, a graph label, an axis value. Remove anything else. Then check that the page has as many rows as the data.

## Afterwards

Open the page once at most. After a rebuild, tell the user to reload it.

When an agent builds the page, its brief says "Use the low-ui skill" and names the page to copy. Do not describe the look in your own words, because that is how it gets lost.
