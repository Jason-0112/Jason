# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a single-file static website: `index.html`, an Apple retail store landing page written in Simplified Chinese (`lang="zh-CN"`). It is a design demo — the footer explicitly states it is not affiliated with Apple Inc.

There is no build system, package manager, test suite, or linter. There are no dependencies and no external network requests: all CSS lives in one `<style>` block in `<head>`, all JavaScript in one `<script>` block at the end of `<body>`, and every graphic is inline SVG.

## Development

Preview by opening `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

There are no build, lint, or test commands.

## Architecture and Conventions

Everything is in `index.html`, organized top to bottom as: design tokens and CSS (grouped by section with `/* ===== 名称 ===== */` comment headers), then the page sections, then the JavaScript.

- **Design tokens**: All colors, shadows, and the border radius are CSS custom properties on `:root`. Dark mode works by overriding these variables in a `@media (prefers-color-scheme: dark)` block — new styles must use the variables (`var(--text)`, `var(--card-bg)`, etc.) rather than hard-coded colors, or they will break in dark mode.
- **Page sections**: Nav → Hero → 店内服务 (`#services`) → Today at Apple (`#today`) → 门店 (`#stores`) → 预约条幅 → FAQ (`#faq`) → Footer. The nav and footer link to these anchor IDs, so keep them in sync when adding or renaming sections.
- **Scroll-reveal animation**: Elements with the `reveal` class fade/slide in via an `IntersectionObserver` registered at load. Add `class="reveal"` to new sections/cards to get the same entrance animation. A `prefers-reduced-motion` media query disables all animation — keep that working for any new motion.
- **FAQ accordion**: Follows the `.faq-item` > `.faq-q` (button) + `.faq-a` pattern; the script toggles the `open` class, `aria-expanded`, and `max-height`. New FAQ entries just need the same markup.
- **Alternating backgrounds**: Sections alternate white and gray via the `alt-bg` class; preserve the alternation when inserting sections.
- **Responsive breakpoints**: 860px (3-column card/session grids collapse to 1 column) and 720px (nav links hide, store grid collapses).

## Style Notes

- Page copy is Simplified Chinese; HTML comments and CSS section headers are also in Chinese. Match this for new content.
- Visual language mimics Apple's: system font stack (`-apple-system`, `PingFang SC`, ...), `#0071e3` accent, pill buttons (`.btn`), 18px-radius cards with hover lift.
- Accessibility patterns in use: `aria-hidden="true"` on decorative SVGs, `aria-label` on icon-only links and illustrative SVGs, `aria-expanded` on accordion buttons. Follow them in new markup.

## Git

The default branch is `claude/Projects`.
