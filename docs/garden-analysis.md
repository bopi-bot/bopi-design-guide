# garden.binhph.am analysis

next.js site. a split-layout blog/garden with an interactive canvas.

## layout

- **split screen**: aside (1/3) + content (2/3) on desktop. full-width stacked on mobile.
- aside: `md:w-1/2 lg:w-1/3 md:h-full flex flex-col md:p-16 p-8`
- content area: `hidden md:block md:w-1/2 lg:w-2/3`

## aside structure

```
<header>  -- logo (SVG), h1 tagline, subtitle, external links
  logo: 68.8 x 32 SVG (flower + bolt)
  h1: "my garden of thoughts" (text-xl, font-normal, lowercase)
  subtitle: text-xl, text-black/30
  links: mt-4, flex gap-4, text-xl, text-black/30, hover:text-black

<main>  -- article list, space-y-6, md:overflow-y-auto
  each item: <a> block with date + icon row, then h2 title
```

## article list items

```html
<a class="block group/item transition-opacity duration-500 group-hover/list:opacity-30 hover:opacity-60 ease-in-out">
  <div class="flex items-center gap-2">
    <div class="transition-transform duration-500 group-hover/item:rotate-12">
      <!-- 20x20 icon (flower or bolt) -->
    </div>
    <time class="text-xl text-black/30 font-normal">date</time>
  </div>
  <h2 class="text-xl font-normal lowercase leading-snug">title</h2>
</a>
```

- icons alternate between flower and bolt marks
- icon uses viewBox crop: `47.8799 0.0458984 39.9544 39.9536` for bolt, `0 0 41 41` for flower
- dates: `text-xl text-black/30 font-normal`
- list: `space-y-6`

## article detail page

```
<div class="min-h-screen p-8 md:p-16 bg-cosmic-latte text-black">
  <div class="max-w-2xl">
    <header class="mb-8">
      <div class="mb-10">back link with logo</div>
      <time class="block text-xl text-black/30 font-medium">date</time>
      <h1 class="text-xl font-normal lowercase leading-snug tracking-tight">title</h1>
      <div class="mt-8"><img class="w-full h-auto rounded-sm"></div>
    </header>
    <main class="prose prose-invert max-w-none">
      <div class="rich-text font-sans">
        <!-- article content -->
      </div>
    </main>
  </div>
</div>
```

### article body text styles

| element | class |
|---------|-------|
| h1 (section) | `!text-xl !font-bold !mb-4 !mt-6` |
| p | `!mb-4 !last:mb-0 !leading-relaxed !text-lg` |
| a (link) | `!underline !hover:text-black/60 !transition-colors !text-bolt` |
| ul | `list-disc ml-6 mb-4` |
| li | `!mb-1 !text-lg` |

## decorative canvas

- right panel on desktop: `hidden md:block md:w-1/2 lg:w-2/3`
- svg `viewBox="0 0 1000 1000"`, `w-full h-full cursor-crosshair select-none`
- background: `#FFFBF0`
- interactive particle animation (speed: 5, stability: 0.7, itemSize: 20, spawnRate: 0.1, spreadChance: 1)

## page transition

- fixed overlay: `fixed inset-0 z-50 bg-[#FFD500] pointer-events-none`
- slides in/out via translateY
- flower yellow (#FFD500) flash between pages

## custom CSS

- `bg-cosmic-latte` resolves to `rgb(255 251 240)` = #FFFBF0
- `text-bolt` resolves to `rgb(245 158 11)` = amber-500, but actual link color in practice is #005EEA
- scrollbar hidden on desktop: `md:no-scrollbar` with `::-webkit-scrollbar { display: none }` and `scrollbar-width: none`

## loading state

skeleton with `animate-pulse` and `bg-black/5` elements. same shape as the real layout.
