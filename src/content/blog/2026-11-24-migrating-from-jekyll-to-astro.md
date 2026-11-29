---
layout: post
title: "The Archive Outgrew Its Frame: Migrating a Decade-Old Publication to Astro"
description: "Why I moved a ten-year Jekyll archive to Astro—preserving legacy permalinks and mathematical prose while rebuilding typography, dual Editorial/Laboratory themes, search, and reader engagement from analytics data."
category: blog
tags:
  - engineering
  - web-development
  - architecture
  - design-systems
  - math
date: 2026-11-24
dropcap: true
draft: false
---

Ten years is a long time for a personal website to keep its skeleton. Mine started in the early 2010s as hand-written HTML and CSS before settling into Jekyll when writing about data science, operations research, and software engineering became the point. Over time, the archive accumulated forty-something long-form essays, fourteen mathematical posts wired to a client-side MathJax runtime, embedded JavaScript calculators, legacy Ruby plugins, and a stylesheet held together by small acts of accommodation.

Nothing about it was broken enough to trigger an emergency, which is how websites quietly turn into museums. Search pointed to a missing `search-script.js`. MathJax caused the page to jump visibly while equations parsed in the browser. Code blocks looked muddy in dark mode. Worst of all, there was no clean home for interactive simulations or engineering case studies—every experiment had to smuggle itself inside a blog post.

So I rebuilt the platform in Astro, under one non-negotiable rule: **not a single historical URL, article, or working demonstration gets left behind.**

---

## I. A museum with live wiring

Migrating a static site sounds straightforward until you respect its fossil record. Jekyll's default `date` permalink rule derives a post's public URL from front-matter `date`, even when the Markdown filename carries an earlier draft date. Four older essays in this archive carry mismatched filename versus front-matter dates (`2019-10-15`, `2021-11-10`, `2024-03-02`, and `2024-05-31`). Another (`2020-11-30-nanogenmo-2020-.md`) relies on Jekyll stripping a trailing hyphen during slugification. Another has an accidental typo in its permalink (`democritization-of-expertise`) that has lived on the open web since 2019.

Break those details and external links break silently. Preserving them meant routing `/blog/[year]/[month]/[day]/[slug].astro` directly from front-matter `date` and preserved slug overrides, paired with a small build hook that emits `.html` paths and normalizes legacy tag redirects without client-side redirect hops.

Then there were the quiet landmines inside the Markdown itself:

- **Syndication IDs:** Switching `/feed.xml` from Atom to RSS—or appending `.html` to Atom entry `<id>` tags—makes every feed reader treat the entire ten-year archive as unread. Preserving exact Atom 1.0 IDs kept subscribers undisturbed.
- **Drafts hiding in plain sight:** Two older posts carried `draft: true` in front matter yet had been live and indexed in the old Jekyll build. Rather than breaking live links with `404`s or promoting unfinished drafts to the front page, a `legacyUnlisted` flag keeps their historical URLs resolving cleanly with `noindex`, excluded from feeds, search, sitemaps, and navigation. New drafts stay omitted from the build altogether.
- **Blank lines inside HTML blocks:** CommonMark parses blank lines inside inline HTML widgets differently from Kramdown, which briefly turned half of the interactive Scaling Laws calculator table into an escaped `<pre>` block until the compatibility pass tightened those gaps.

None of this is glamorous work. All of it is what separates migrating a publication from wiping one clean and calling it a launch.

---

## II. Dollar signs are not equations

When you replace client-side MathJax 2.7.5 with build-time KaTeX (`remark-math` plus `rehype-katex`), equations arrive in the HTML already typeset with zero layout shift and zero external script blocking. The trap is immediate if you also write about consulting, economics, and GPU clusters.

An essay containing *"GPU sticker prices topping $30,000 to $40,000"* or a case study describing a *"$400MM telecom network expansion"* happens to contain two literal dollar signs in the same paragraph. Under default single-dollar inline math rules, the parser eagerly treats everything between `$30,000` and `$40,000` as LaTeX math mode, stripping spaces and italicizing business prose into unreadable gibberish.

Configuring `remark-math` with `{ singleDollarTextMath: false }` draws a hard syntactic line: `$$...$$` opens KaTeX math; literal dollar amounts remain currency. For a single 2022 finance essay containing seventy-nine AsciiMath expressions in backticks, a build-time remark compatibility pass translates those formulas cleanly to TeX so the last dependency on MathJax 2.7.5 disappears without touching the source text.

The result is faster rendering and one rule you never have to think about while writing.

---

## III. Two typefaces, two visual identities

Most technical blogs fall into one of two predictable templates: either sterile documentation grays with monospace headings trying too hard to signal engineering rigor, or glossy marketing gradients wrapped around thin copy. Neither suits a site that needs to carry four-thousand-word essays on statistical process control alongside supply-chain optimization case studies and live canvas simulations.

The design system splits the problem into **two font families** and **two harmonised visual identities** governed by semantic CSS custom properties:

1. **Typography:** Every editorial surface—hero display headlines at weight `300`, page titles at `400`, long-form body prose at `400` (`line-height: 1.72`), and navigation links at `500`—runs in **Newsreader**. Technical details—fenced code blocks, inline code, timestamps, tag pills, and telemetry—use **JetBrains Mono** (`400`–`500`). Keeping the system strictly to two typefaces removes font bloat and forces hierarchy to come from scale, weight, and negative space.
2. **Editorial — warm Swiss / *Monocle* (default):** Warm paper (`#F3F0E7` light / `#252622` dark), charcoal ink hierarchy, restrained grey-green links, and terracotta/amber accents. Ordinary articles, the homepage, and case studies live here.
3. **Laboratory — late-1990s Japanese digital culture:** Deep blue-grey dark surfaces (`#101D2B` / `#1B3040`), muted cyan links (`#80B9D0`), and warm orange-red highlights (`#E47758`) inspired distantly by *Ridge Racer Type 4* graphic confidence—without literal CRT scanlines, glow effects, or pixel fonts. Interactive pages (`/lab/`) and embedded widgets carry `data-identity="laboratory"`, switching palette via the same token map while keeping spacing, grids, and typography intact.

A handful of muted and accent shades in the original light-mode draft fell below WCAG AA's `4.5:1` threshold against paper surfaces. Darkening those tokens slightly within their exact hue brought every text/background pairing across all four theme combinations (`Editorial` and `Laboratory`, light and dark) above `4.9:1`. Code blocks use a custom restrained dark syntax palette built around the Laboratory surface (`#1B3040`) so code feels native to the page rather than pasted from another editor.

---

## IV. Static tooling over framework weight

Every legacy Jekyll plugin or fragile client hack received a build-time or zero-framework replacement:

| Legacy Mechanism | New Implementation | Why |
| :--- | :--- | :--- |
| Broken `/search.json` script | **Pagefind** static index (`Ctrl+K` modal + `/search/`) | Sub-millisecond client-side queries with `type`, `category`, and `tag` facets across `57` content pages |
| Global jQuery / JS bundles | **Isolated Vanilla TypeScript + D3 / Canvas modules** | Ordinary blog posts ship zero visualization libraries; `ClusteringExplorer` and `GenerativeNetwork` lazy-load only where mounted |
| Fixed viewport hero images | **Interactive Canvas proximity topology + curated cards** | Replaces decorative stock banners with a `prefers-reduced-motion`-aware visual artifact |
| Commented-out Ruby ToC | **Sticky desktop Table of Contents + scroll progress** | Built from Astro headings at compile time; tracks reading progress cleanly across long essays |

One subtle bug turned up during desktop testing of that sticky Table of Contents: scrolling to the very end of a long essay caused a slight vertical jitter. Two culprits were conspiring—`100dvh` viewport units responding to scroll chrome changes alongside an automatic `scrollIntoView({ block: 'nearest' })` call inside the scroll handler that fought native smooth scrolling near bottom bounds. Moving ToC alignment to internal `scrollTop` math gated strictly on active heading changes, keeping active ToC weights constant so links never reflow, and swapping to stable `100vh` + `scrollbar-gutter: stable` eliminated the shake completely.

---

## V. Letting traffic logs edit the layout

Design intuition only gets you halfway; search and analytics logs tell you where readers actually bounce. Examining ninety days of Google Analytics 4 and Google Search Console data revealed two clear mismatches between what I assumed readers were doing and what they actually did:

- **Shallow home and single-post visits:** The homepage logged `328` views at `0.77` seconds average engagement, and top essays such as *Test-Time Training* (`42` views) and *AutoResearch* (`35` views) averaged roughly `1.00` view per user. Meanwhile, visitors who reached `/pages/about.html` stayed an average of `15` seconds.
- **High impressions, low search click-through:** Tutorials like *Fuzzy Matching in Python* (`789` impressions at `0.25%` CTR on queries like `thefuzz python`) and *Cropping an MS Teams Recording* (`497` impressions at `0.40%` CTR) ranked well enough to earn impressions while losing clicks to generic metadata.

Those numbers reshaped three parts of the layout:

1. **Surfacing credentials and reading entry points above the fold:** Rather than burying experience under vague taglines, the homepage opens with concise proof points, direct links to Selected Work, Writing, About, and Résumé, and top-read technical essays immediately reachable.
2. **Bridging articles back to the portfolio:** Every essay now closes with a compact author strip pointing readers cleanly toward background context and case studies alongside related articles, plus a collapsible outline at the top on mobile widths.
3. **Writing descriptions for search intent:** High-impression tutorials received plain-spoken front-matter descriptions stating the exact library, command, or filter (`process.extractOne()`, `ffmpeg -filter:v crop`) readers are looking for—without changing a line of historical article prose.

Where analytics are enabled, an explicit consent banner ensures tracking scripts never load before opt-in while staying configurable per deployment.

---

## VI. Infrastructure that stays out of the way

A personal publication succeeds if publishing the next article feels as frictionless as writing Markdown, while keeping a decade of prior work unbroken. Static generation with Astro, strict content schemas, zero-framework progressive enhancement, and a small verification suite covering links, feeds, contrast, and live browser transitions achieve that cleanly.

The frame finally fits what sits inside it—and leaves room for the experiments still to come.
