# AOS LITE Starter Template

Zero-setup workspace for AOS LITE-tier clients on Claude Code on the web (claude.ai/code).

## What this is

A pre-populated Claude Code workspace containing the AOS LITE skill pack. Clone this repo (or fork it per client), open it in Cloud Code, and `/analyze-page` is immediately available — no install commands, no terminal, no setup.

## How to use

Open in Cloud Code:

```
https://claude.ai/code?repositories=<your-org>/<this-fork>
```

Then in the chat: `/analyze-page <URL>`

## What's inside

```
.claude/
├── skills/
│   └── analyze-page/
│       └── SKILL.md
├── agents/
│   ├── page-crawler.md
│   ├── page-schema-checker.md
│   ├── page-meta-checker.md
│   ├── page-heading-checker.md
│   ├── page-content-checker.md
│   ├── page-readability-checker.md
│   └── page-html-checker.md
├── methodology/
│   └── PAGE_ANALYSIS_SCORING.md
└── councils/
    └── page-analysis.yaml
```

Skill source: `@arcanian/aos-lite-skills@0.0.2` on public NPM.

## Required MCPs (configure as Cloud Code secrets)

`/analyze-page` uses these MCP tools — at least one of the two extraction tools must be available:

| MCP | Required for | How to set up |
|---|---|---|
| `chrome-devtools` | Primary page extraction | Configure as Cloud Code MCP |
| `firecrawl` | Fallback for bot-protected sites; bulk crawl | Configure as Cloud Code MCP + set `FIRECRAWL_API_KEY` secret |

## Sync with `@arcanian/aos-lite-skills`

`.claude/` content is duplicated from the NPM package source-of-truth. Re-sync on each NPM publish — keep this template current with the latest skill bodies.

## License

PROPRIETARY. See LICENSE.
