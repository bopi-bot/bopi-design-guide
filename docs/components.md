# component library

reusable component patterns for binh's sites.

---

## cards

### content card (clickable)

```html
<a class="block group py-3" href="...">
  <div class="text-xs text-black/30 leading-relaxed mt-1">metadata</div>
  <div class="text-sm group-hover:text-[#005EEA]">title</div>
  <div class="text-xs text-black/30 leading-relaxed mt-1">description</div>
</a>
```

### question card (non-clickable)

```html
<div class="py-3">
  <div class="text-xs text-black/30 leading-relaxed mt-1">metadata</div>
  <div class="text-sm text-black/70">question title</div>
  <div class="text-xs text-black/30 leading-relaxed mt-1">description</div>
</div>
```

---

## list items (garden style)

```html
<a class="block group/item transition-opacity duration-500 group-hover/list:opacity-30 hover:opacity-60 ease-in-out" href="...">
  <div class="flex items-center gap-2">
    <div class="transition-transform duration-500 group-hover/item:rotate-12">
      <!-- 20x20 icon -->
    </div>
    <time class="text-xl text-black/30 font-normal">25/02/2026</time>
  </div>
  <h2 class="text-xl font-normal lowercase leading-snug">title</h2>
</a>
```

wrap the list in `<div class="space-y-6" role="list">`.

---

## nav pills

```html
<nav class="flex gap-1.5">
  <a class="px-4 py-2 rounded text-sm bg-black/5 text-gray-900">active tab</a>
  <a class="px-4 py-2 rounded text-sm text-black/40 hover:bg-black/5">inactive tab</a>
</nav>
```

---

## back button

```html
<a class="px-4 py-2 rounded bg-black/5 text-sm text-gray-900" href="...">
  &lt;- all papers
</a>
```

---

## sentiment block

```html
<p class="text-lg font-medium text-black/70 lowercase tracking-tight leading-snug">
  i read X papers, wrote down Y notes and Z questions today
</p>
<p class="text-base text-black/50 lowercase tracking-tight leading-snug mt-2">
  the actual observation about the readings
</p>
```

---

## hero section

```html
<header class="mb-8">
  <div class="mb-10">
    <a class="inline-block" href="/"><!-- back link / logo --></a>
  </div>
  <time class="block text-xl text-black/30 font-medium">18/01/2026</time>
  <h1 class="text-xl font-normal lowercase leading-snug tracking-tight">article title</h1>
  <div class="mt-8">
    <img src="..." alt="..." class="w-full h-auto rounded-sm" />
  </div>
</header>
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

---

## page layout wrapper

### single column

```html
<body class="bg-[#FFFBF0] text-gray-900 antialiased">
  <header class="pt-6 pb-3 max-w-2xl mx-auto px-6">
    <!-- nav -->
  </header>
  <main class="pt-2 pb-6 max-w-2xl mx-auto px-6">
    <!-- content -->
  </main>
</body>
```

### split layout (garden)

```html
<div class="flex md:h-[100dvh] md:overflow-hidden bg-[#FFFBF0] text-black">
  <aside class="md:w-1/2 lg:w-1/3 md:h-full flex flex-col md:p-16 p-8">
    <!-- sidebar content -->
  </aside>
  <div class="hidden md:block md:w-1/2 lg:w-2/3">
    <!-- main content / decoration -->
  </div>
</div>
```

---

## page transition overlay

```html
<div class="fixed inset-0 z-50 bg-[#FFD500] pointer-events-none"
     style="transform: translateY(-100%)">
</div>
```

animate via JS: slide down then back up on route change.
