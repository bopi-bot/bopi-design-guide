# bopi-research site analysis

jekyll + tailwind cdn on github pages. a research paper digest site.

## layout

- single column, `max-w-2xl` centered
- cream background (#FFFBF0)
- mobile-first, no sidebars

## page structure

```
<header>     -- pt-6 pb-3
  <nav>      -- count pills (papers, notes, questions)
<main>       -- pt-2 pb-6
  content    -- cards, lists, detail views
```

## index pages

papers (homepage), notes, and angles each have their own index page.

### nav pills

```html
<a class="px-4 py-2 rounded text-sm bg-black/5 text-gray-900">active</a>
<a class="px-4 py-2 rounded text-sm text-black/40 hover:bg-black/5">inactive</a>
```

### sentiment block

two `<p>` tags above the nav (hidden on detail pages):

1. count sentence: `text-lg font-medium text-black/70 lowercase tracking-tight leading-snug`
2. sentiment: `text-base text-black/50 lowercase tracking-tight leading-snug mt-2`

### paper cards (clickable)

```html
<a class="block group">
  <!-- metadata row -->
  <div class="text-xs text-black/30">date / arxiv link / categories</div>
  <!-- title -->
  <div class="text-sm group-hover:text-bolt py-3">paper title</div>
</a>
```

### note cards (clickable)

- metadata: date, type, source links
- title: hover turns bolt blue
- full description (no truncation): `text-xs text-black/30 leading-relaxed mt-1`

### angle/question cards (non-clickable)

- `<div>` not `<a>`
- no links, no hover effects
- metadata: date, potential rating, source links
- read inline

## detail pages

- back button: `<- all papers` style `px-4 py-2 rounded bg-black/5 text-sm text-gray-900`
- liquid conditional for back button visibility

## technical

- tailwind via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- index pages MUST be `.html` not `.md` (jekyll wraps markdown in `<p>` tags, breaks liquid loops)
- `{{ page.content | remove: '<p>' | remove: '</p>' }}` to strip jekyll's auto-wrapped `<p>` tags
- `math_engine: nil` in kramdown config (uses katex instead)
- `relative_url` filter for all internal links

## latex support

- KaTeX v0.16.22 via CDN
- auto-render via DOMContentLoaded listener at body bottom
- critical underscore escaping: `}_` becomes `}\_` in inline `$...$` math

## mermaid diagrams

- v11.9.0 via CDN
- requires JS converter before mermaid loads
- earthy color palette (not bolt blue/citrus)
- `flowchart LR` for linear, `flowchart TD` for hierarchical

## jekyll collections

| collection | folder | url pattern |
|------------|--------|-------------|
| digests | `_digests/` | `/papers/:title/` |
| notes | `_notes/` | `/notes/:title/` |
| angles | `_angles/` | `/angles/:title/` |
