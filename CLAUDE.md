# Workspace context

This is an **AOS LITE workspace** — Cloud Code clean-room delivery of curated SEO + content analysis skills.

## What's available

- **`/analyze-page <URL>`** — On-page SEO diagnostics. Orchestrates 7 sub-agents (page-crawler + 6 dimension checkers) running in parallel, scores 6 dimensions, generates prioritized recommendations.

## MCPs

Before running `/analyze-page`, at least one of these MCPs must be configured in your Cloud Code session:

- `chrome-devtools` (primary, works on most sites)
- `firecrawl` (fallback for bot-protected sites — needs `FIRECRAWL_API_KEY`)

## Output

Skills write reports to `output/` in the workspace. Recommended pattern: sync `output/` to a Google Drive folder via Drive MCP if configured.

## Source

Skill bodies tracked at `@arcanian/aos-lite-skills` on NPM. See README.md for details.
