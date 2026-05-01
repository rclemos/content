# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **MDN Web Docs content repository** — the source for all documentation at developer.mozilla.org. Content lives as Markdown files under `files/en-us/`, organized into folders that mirror the URL structure of the site. The build system and server are provided by the external `@mdn/yari` package.

## Commands

```bash
yarn                        # Install dependencies
yarn start                  # Start local preview server at http://localhost:5042/
yarn build                  # Build static output

# Linting
yarn lint:md                # Lint all Markdown files (markdownlint + prettier)
yarn lint:fm                # Lint all front matter
yarn lint:js                # Lint JS files (prettier check)
yarn lint:json              # Lint JSON files (prettier check)

# Auto-fixing
yarn fix:md                 # Fix all Markdown files
yarn fix:fm                 # Fix front matter attribute ordering and formatting
yarn fix:js                 # Fix JS files
yarn fix:json               # Fix JSON files

# Tests
yarn test:front-matter-linter   # Run Jest tests for the front-matter linter

# Content management (all modify _redirects.txt / _wikihistory.json automatically)
yarn content move <from-slug> <to-slug> [locale]
yarn content delete <slug> [locale] --redirect <redirect-slug>
yarn content add-redirect /en-US/old/path /en-US/new/path
yarn content flaws <page_slug>     # Show and optionally fix page flaws
```

After moving files, update cross-references with:
```bash
node scripts/update-moved-file-links.js
```

## Architecture

### Content structure

Every document is an `index.md` file inside a folder whose path matches its URL slug:

```
files/en-us/web/javascript/index.md         → /en-US/docs/Web/JavaScript
files/en-us/glossary/closure/index.md       → /en-US/docs/Glossary/Closure
files/en-us/learn/html/index.md             → /en-US/docs/Learn/HTML
```

Images are placed alongside the `index.md` they belong to. Child documents live in subfolders of the parent.

### Front matter

Every `index.md` must begin with YAML front matter between `---` delimiters. The required fields are `title`, `slug`, and `page-type`. The allowed values for `page-type` depend on the slug prefix — the mapping is defined in `front-matter-config.json`. Attribute order is enforced: `title` → `short-title` → `slug` → `page-type` → `status` → `browser-compat` → `spec-urls`.

Example:
```yaml
---
title: Array.prototype.map()
slug: Web/JavaScript/Reference/Global_Objects/Array/map
page-type: javascript-instance-method
browser-compat: javascript.builtins.Array.map
---
```

The `status` array accepts `deprecated`, `experimental`, or `non-standard`. The `browser-compat` field references a BCD key; `spec-urls` accepts one or more spec URLs.

### Front-matter linter (`scripts/`)

`scripts/front-matter_linter.js` scans all `index.md` files and validates front matter against the JSON Schema in `front-matter-config.json` using AJV. `scripts/front-matter_utils.js` exports the validator and the per-file checker used by both the linter script and the Jest tests in `tests/`.

### Redirects and wiki history

- **`files/en-us/_redirects.txt`** — never edit manually; always use `yarn content move`, `yarn content delete --redirect`, or `yarn content add-redirect`.
- **`files/en-us/_wikihistory.json`** — never edit manually; managed by `yarn content delete`.

### JSON data files (`files/jsondata/`)

Static data used by the build system: `GroupData.json` (API groupings), `InterfaceData.json` (Web API interfaces, auto-updated by `scripts/update-interface-data.js`), `SpecData.json`, `SVGData.json`, and L10n files for CSS, JS, SVG, and common strings.

## Markdown conventions

- **Internal links**: use `/en-US/docs/...` paths — not relative paths (`../`), not the full `https://developer.mozilla.org` FQDN (except for blog posts).
- **Emphasis**: `_underscores_` for italic, `**asterisks**` for bold.
- **Code blocks**: always fenced (``` ``` ```) with a language tag, never indented.
- **Unordered lists**: dashes only, 2-space indent for nesting.
- **Ordered lists**: must be sequentially numbered (1, 2, 3 …).
- **Quotes**: straight quotes only — no curly/smart quotes (`"` not `""`).
- **Dashes**: use an em dash (—) with spaces, not `--`.
- **No**: no-break spaces, trailing spaces, or double spaces in text.

Markdownlint rules are configured in `.markdownlint.jsonc`. Prettier config is in `.prettierrc.json`. A pre-commit hook (Husky + lint-staged via `.lintstagedrc.json`) auto-runs `markdownlint-cli2 --fix`, the front-matter linter, link-update check, and prettier on staged `.md` files.
