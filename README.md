# Literature Blocks

An Obsidian plugin that renders `paper` codeblocks as cards for tracking academic papers and research.

## `paper` blocks

**Usage:**

Use the command palette (`Cmd+P`) → "Insert paper" to insert a template, or manually create:

```
```paper
title: Attention Is All You Need
authors: Vaswani et al.
date: 2017
link: https://arxiv.org/abs/1706.03762
```
```

**Outline:**

Each card is listed in Obsidian's core Outline view by its title and date, nested under the heading it sits below. Selecting it scrolls to the card. The card button at the top of the Outline view shows or hides these entries. This hooks into internals of the core Outline view, so it may stop working after an Obsidian update; the outline then falls back to headings only.

## Installation

```bash
cd your-vault/.obsidian/plugins/
bun create varunneal/literature-blocks
cd literature-blocks
bun run build
```

## License

0-BSD
