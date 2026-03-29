# design system

the full reference for binh's visual language. everything here applies to every site and page.

---

## philosophy

- content-first. chrome exists to serve the words, not compete with them.
- no borders. spacing alone provides separation.
- lowercase everything. headings, body, labels, nav. never capitalize except proper nouns.
- grounded, not hype. specific details over vague hooks.
- no emojis in UI text. no exclamation marks.
- small border radius. binh does NOT like large radius.
- when a layout is wrong, prefer a clean restart over patching.

---

## color tokens

### base

| token | hex | tailwind | usage |
|-------|-----|----------|-------|
| cream | #FFFBF0 | `bg-[#FFFBF0]` | THE page background on every site |
| black | #111827 | `text-black` or `text-gray-900` | primary text |
| white | #FFFFFF | `text-white` | light text on dark bg |

### accents

| token | hex | tailwind | usage |
|-------|-----|----------|-------|
| bolt blue | #005EEA | `text-[#005EEA]` | links, interactive accents, bolt icon |
| citrus orange | #FF7400 | `text-[#FF7400]` | secondary accent, flower icon inner |
| flower yellow | #FFD500 | `bg-[#FFD500]` | decorative, page transitions |

### text opacity scale (on cream bg)

| level | tailwind | usage |
|-------|----------|-------|
| full | `text-black` or `text-black/90` | body text, primary content |
| 70% | `text-black/70` | count sentences, emphasized metadata |
| 50% | `text-black/50` | descriptions, sentiment, secondary metadata |
| 40% | `text-black/40` | muted text, labels, nav inactive |
| 30% | `text-black/30` | dates, subtitles, decorative text |

---

## typography tokens

### font

- **inter**, variable weight (100-900), woff2 with swap display
- fallback: system-ui, sans-serif
- body: `antialiased`, `font-smoothing: antialiased`

### text scale

| element | size | weight | tracking | leading | case |
|---------|------|--------|----------|---------|------|
| article page title | `text-xl` (20px) | `font-normal` | `tracking-tight` | `leading-snug` | lowercase |
| article section heading | `text-xl` (20px) | `font-bold` | -- | -- | sentence case |
| list/card title | `text-xl` (20px) | `font-normal` | `tracking-tight` | `leading-snug` | lowercase |
| page heading | `text-lg` (18px) | `font-normal` | `tracking-tight` | -- | lowercase |
| count sentence | `text-lg` (18px) | `font-medium` | `tracking-tight` | `leading-snug` | lowercase |
| sentiment paragraph | `text-base` (16px) | `font-normal` | `tracking-tight` | `leading-snug` | lowercase |
| body text (cards) | `text-sm` (14px) | `font-normal` | -- | `leading-relaxed` | lowercase |
| body text (article) | `text-lg` (18px) | `font-normal` | -- | `leading-relaxed` | sentence case |
| label/metadata | `text-xs` (12px) | `font-normal` | -- | `leading-relaxed` | lowercase |
| nav links | `text-xl` (20px) | `font-normal` | -- | -- | lowercase |

### links

- color: `text-[#005EEA]`
- decoration: `underline`
- hover: `hover:text-black/60` with `transition-colors`
- external: `target="_blank" rel="noopener noreferrer"`

---

## spacing tokens

### tailwind values

| purpose | value |
|---------|-------|
| page vertical padding | `py-6` or `pt-6 pb-6` |
| header area | `pt-6 pb-3` |
| section gap | `space-y-6` |
| card padding | `py-3` |
| label gap | `gap-1.5`, `gap-3`, or `gap-5` |
| label margin | `mb-1.5` |
| inline gap | `gap-2` or `gap-4` |
| page max width | `max-w-2xl` (672px) centered |

---

## layout patterns

### single column (default)

```
max-w-2xl mx-auto
mobile-first, no sidebars
```

### split layout (garden)

```
<aside class="md:w-1/2 lg:w-1/3">   nav + list
<div class="md:w-1/2 lg:w-2/3">      content / decoration
```

### nav rules

- 3-4 links maximum
- minimal, unobtrusive
- pill style: `px-4 py-2 rounded text-sm`
- active: `bg-black/5 text-gray-900`
- inactive: `text-black/40 hover:bg-black/5`

---

## border radius

| element | tailwind |
|---------|----------|
| nav pills, tags | `rounded` (0.25rem) |
| code blocks, images, pre | `rounded` (0.25rem) |
| inline code | `rounded-sm` (0.125rem) |

**never** use `rounded-lg`, `rounded-xl`, `rounded-2xl`, or larger.

---

## transitions

| type | value |
|------|-------|
| color | `transition-colors` (150ms) |
| opacity | `transition-opacity duration-500 ease-in-out` |
| transform | `transition-transform duration-500` |

### list hover (garden pattern)

```
group-hover/list:opacity-30   siblings fade
hover:opacity-60              hovered item stays
```

### icon hover

```
group-hover/item:rotate-12    icon rotates 12 degrees
transition-transform duration-500
```

---

## skeleton loading

```html
<div class="animate-pulse space-y-6">
  <div class="h-8 bg-black/5 w-32 mb-10"></div>
  <div class="h-6 bg-black/5 w-24 mb-4"></div>
  <div class="h-10 bg-black/5 w-full mb-8"></div>
  <div class="h-64 bg-black/5 w-full rounded-sm mb-8"></div>
  <div class="space-y-4">
    <div class="h-4 bg-black/5 w-full"></div>
    <div class="h-4 bg-black/5 w-full"></div>
    <div class="h-4 bg-black/5 w-3/4"></div>
  </div>
</div>
```
