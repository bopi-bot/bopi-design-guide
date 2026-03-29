# checklists

## before shipping any page

- [ ] all text is lowercase (except proper nouns)
- [ ] no borders anywhere (spacing provides separation)
- [ ] border radius is small (rounded or rounded-sm only)
- [ ] max-w-2xl centered layout
- [ ] cream background (#FFFBF0)
- [ ] links use #005EEA with hover transition
- [ ] no emojis in UI text
- [ ] no exclamation marks
- [ ] no em-dashes in content
- [ ] mobile-first, single column (no sidebars unless it's the garden split layout)
- [ ] inter font loaded and applied
- [ ] text is antialiased
- [ ] nav has 3-4 links max
- [ ] muted text uses black/30 to black/50 opacity
- [ ] curl the live site and verify everything renders correctly

## before shipping a jekyll site

- [ ] index pages are `.html` not `.md` (markdown breaks liquid loops)
- [ ] `{{ page.content | remove: '<p>' | remove: '</p>' }}` for inline content in index cards
- [ ] `math_engine: nil` in `_config.yml` if using katex
- [ ] katex auto-render uses DOMContentLoaded, not defer+onload
- [ ] mermaid converter script runs before mermaid.js loads
- [ ] all internal links use `relative_url` filter
- [ ] each collection item has `layout:` in its own front matter
- [ ] no liquid variable references for runtime-changing content (hardcode instead)
- [ ] `git pull --rebase` before push (prevent conflicts)

## before shipping a next.js site

- [ ] page transition overlay uses bg-[#FFD500]
- [ ] skeleton loading states match the actual layout shape
- [ ] scrollbar hidden on desktop (md:no-scrollbar)
- [ ] interactive canvas has cursor-crosshair and select-none

## content writing

- [ ] specific and grounded, not vague or clickbaity
- [ ] name actual things: "the gaussian prior paper" not "one paper"
- [ ] conversational but detailed
- [ ] reference actual numbers, methods, findings
- [ ] first person for sentiment/personal content

## common mistakes to avoid

- do NOT use `rounded-lg` or `rounded-xl` (too round for binh's taste)
- do NOT add horizontal rules or borders (spacing only)
- do NOT use uppercase text anywhere
- do NOT use em-dashes
- do NOT make text vague or clickbaity
- do NOT assume the build worked. always verify.
- do NOT put sidebars in single-column layouts (breaks on mobile)
- do NOT use `<p>` inside liquid card layouts without stripping
- do NOT use `{{ site.collection.size }}` for runtime counts (hardcode per run)
