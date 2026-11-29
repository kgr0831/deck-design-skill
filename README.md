# deck-design-skill

A Claude Code skill for designing 16:9 slide decks (pitch decks, proposals, reports, technical talks, case studies, portfolios) in Figma at 1920×1080 and exporting them to PDF. The goal is a deck that reads as a carefully made business document, without the generic look of AI output.

It contains a design system (one theme, one typeface, a page grid), page types and rhythm rules, rules for diagrams, tables and images, Korean copy rules, deck skeletons by type, a Figma Plugin API builder (`scripts/deck-lib.js`), PDF merge and split, and render-based QA tools. The docs are written in Korean.

For a full portfolio workflow (deck, website, CV and GitHub profile), see [portfolio-skill](https://github.com/kgr0831/portfolio-skill).

## Install

```sh
git clone https://github.com/kgr0831/deck-design-skill ~/.claude/skills/deck-design
```

Requirements: the Figma MCP server (`use_figma`, `download_assets`, `upload_assets`) and Python with PyMuPDF (`pip install pymupdf pillow`).

## Layout

- `SKILL.md`: when to use it, core rules, workflow
- `references/`: deck skeletons, design system, writing rules, Figma notes, QA brief
- `scripts/`: Figma builder, Lucide icons, PDF and QA tools

## License

MIT. `scripts/icons.json` contains Lucide icons (ISC).
