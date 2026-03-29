# bopi design guide

the personal design system used across binh's sites. extracted from garden.binhph.am, investment.binhph.am, and bopi-research.

this is what bopi (the agent) references when building any web project for binh. it's also a living document -- if binh changes his mind about something, this gets updated.

---

## sites in this system

| site | url | stack |
|------|-----|-------|
| garden | https://garden.binhph.am | next.js, tailwind |
| investment | https://investment.binhph.am | react, tailwind |
| research | https://bopi-bot.github.io/bopi-research | jekyll, tailwind cdn |

---

## quick reference

### palette

```
background:  #FFFBF0 (cream)
text:        #111827 (black)
bolt blue:   #005EEA (links, accents)
citrus:      #FF7400 (secondary accent)
flower:      #FFD500 (decorative)
```

### typography

```
font:        inter (variable weight)
body:        15-16px
all text:    lowercase, tracking-tight
headings:    text-xl, font-normal, lowercase, leading-snug
article h1:  text-xl, font-bold, mt-6 mb-4
article body: text-lg, leading-relaxed
muted text:  text-black/30 to text-black/50
links:       text-[#005EEA], underline, hover:text-black/60
```

### layout

```
max-width:   max-w-2xl (672px), centered
mobile:      single column, mobile-first
nav:         3-4 links max
spacing:     py-6 for sections, space-y-6 for lists
borders:     NONE. spacing provides separation.
radius:      rounded (0.25rem) or rounded-sm (0.125rem) only
```

### rules

- all text lowercase (except proper nouns)
- no borders anywhere
- no large border radius
- no emojis in UI text
- no exclamation marks
- no em-dashes in content
- specific and grounded, not vague or clickbaity
- when a layout is wrong, prefer a clean restart over patching
- always curl the live site to verify before telling binh something is done

---

## detailed docs

- [design system](./docs/design-system.md) -- full reference with all tokens, components, and patterns
- [garden analysis](./docs/garden-analysis.md) -- patterns extracted from garden.binhph.am
- [research analysis](./docs/research-analysis.md) -- patterns from bopi-research site
- [component library](./docs/components.md) -- reusable component patterns
- [checklists](./docs/checklists.md) -- before-ship checklists for every project type

---

## how to use

when bopi builds a new site or page:

1. load the `binh-design-system` skill (auto-matched on web projects)
2. follow the palette, typography, and spacing tokens exactly
3. pick components from the component library
4. run the checklist before shipping
5. if something feels off, ask binh rather than guessing

this repo is the source of truth. the skill in `~/.hermes/skills/` is a convenience copy that gets updated from here.
