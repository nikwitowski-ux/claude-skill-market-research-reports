# claude-skill-market-research-reports

A Claude Code skill for generating consulting-firm-grade market research reports (50+ pages) with professional LaTeX formatting, extensive visuals, and multi-framework strategic analysis.

> **Attribution:** This skill was originally created by **[K-Dense Inc.](https://www.k-dense.ai)** under the MIT license. This repository mirrors their public distribution for easier discovery and install. All credit for the underlying skill design and prompt engineering goes to K-Dense.

## What it does

Produces deep market research reports in the style of McKinsey, BCG, and Gartner:

- **Long-form output** — 50+ page LaTeX-formatted reports with proper typography
- **Visual generation** — integrates with `scientific-schematics` and image generation tools for figures, charts, and frameworks
- **Strategic frameworks** built in:
  - Porter Five Forces
  - PESTLE analysis
  - SWOT analysis
  - TAM/SAM/SOM market sizing
  - BCG Matrix
- **Research integration** — designed to pair with `research-lookup` for primary data gathering

## Install

```bash
git clone https://github.com/nikwitowski-ux/claude-skill-market-research-reports ~/.claude/skills/market-research-reports
```

You'll also want a LaTeX distribution installed (`mactex`, `texlive`) to render the output.

Restart Claude Code; the skill auto-activates when you ask Claude to produce a market research report, competitive analysis, or strategic deep-dive.

## License

MIT — see [LICENSE](LICENSE). Copyright held by K-Dense Inc.; this repository is a redistribution mirror under the terms of the original MIT grant.
