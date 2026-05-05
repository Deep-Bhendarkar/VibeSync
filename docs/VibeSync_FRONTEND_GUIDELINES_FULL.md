# 📄 FRONTEND_GUIDELINES.md --- **VibeSync Design System**

------------------------------------------------------------------------

# 1. 🎯 Design Principles

### 1. Minimal, Not Empty

-   Every element must have purpose\
-   Avoid clutter, but maintain clarity\
-   Use whitespace to guide attention

------------------------------------------------------------------------

### 2. Motion With Meaning

-   Animations must support user flow\
-   No decorative animations without purpose\
-   Smooth, GPU-optimized transitions only

------------------------------------------------------------------------

### 3. Cinematic Experience

-   UI should feel like a **premium music experience**
-   Dark-first design with subtle highlights\
-   Focus on immersion

------------------------------------------------------------------------

### 4. Performance First

-   Animations must not drop below **60 FPS**
-   Lazy load all heavy assets (videos/frames)

------------------------------------------------------------------------

### 5. Context-Aware UI

-   UI adapts to:
    -   mood
    -   weather
    -   time\
-   Maintain consistency across themes

------------------------------------------------------------------------

# 2. 🎨 Design Tokens

------------------------------------------------------------------------

## 🎨 Primary Color Scale

``` css
:root {
  --primary-50: #f4e8e6;
  --primary-100: #e0c2bd;
  --primary-200: #c9978f;
  --primary-300: #b16c61;
  --primary-400: #9E3C30;
  --primary-500: #8a3329;
  --primary-600: #732b22;
  --primary-700: #5c221b;
  --primary-800: #451914;
  --primary-900: #2e110d;
}
```

------------------------------------------------------------------------

## ⚫ Neutral Scale

``` css
:root {
  --neutral-50: #f2f3f2;
  --neutral-100: #d6d9d8;
  --neutral-200: #b8bdba;
  --neutral-300: #9aa19d;
  --neutral-400: #7c8580;
  --neutral-500: #5e6963;
  --neutral-600: #404d46;
  --neutral-700: #2a3330;
  --neutral-800: #141a18;
  --neutral-900: #040504;
}
```

------------------------------------------------------------------------

## 🎯 Semantic Colors

``` css
:root {
  --success: #22c55e;
  --warning: #f59e0b;
  --error: #ef4444;
  --info: #3b82f6;
}
```

------------------------------------------------------------------------

## 📏 Usage Rules

-   **Primary:** CTAs, highlights\
-   **Neutral:** Backgrounds, text\
-   **Semantic:** Feedback states

------------------------------------------------------------------------

# 🔤 Typography

``` css
font-family: 'Inter', sans-serif;
```

  Size   rem
  ------ ----------
  xs     0.75rem
  sm     0.875rem
  base   1rem
  lg     1.125rem
  xl     1.25rem
  2xl    1.5rem
  3xl    1.875rem

------------------------------------------------------------------------

# 📐 Spacing Scale

``` css
0: 0px
1: 4px
2: 8px
3: 12px
4: 16px
5: 20px
6: 24px
8: 32px
10: 40px
12: 48px
14: 56px
16: 64px
```

------------------------------------------------------------------------

# 🔘 Border Radius

``` css
none: 0
sm: 0.125rem
md: 0.375rem
lg: 0.5rem
xl: 0.75rem
2xl: 1rem
full: 9999px
```

------------------------------------------------------------------------

# 🌫️ Shadows

``` css
shadow-sm: 0 1px 2px rgba(0,0,0,0.1);
shadow-md: 0 4px 6px rgba(0,0,0,0.1);
shadow-lg: 0 10px 15px rgba(0,0,0,0.2);
shadow-xl: 0 20px 25px rgba(0,0,0,0.3);
shadow-2xl: 0 25px 50px rgba(0,0,0,0.4);
```

------------------------------------------------------------------------

# 3. 🧩 Component Library

------------------------------------------------------------------------

## 🔘 Button

### Variants

-   Primary
-   Secondary
-   Danger

------------------------------------------------------------------------

### Tailwind Classes

``` jsx
<button className="px-4 py-2 rounded-lg bg-[#9E3C30] text-white hover:bg-[#8a3329] focus:outline-none focus:ring-2 focus:ring-[#9E3C30] disabled:opacity-50">
  Button
</button>
```

------------------------------------------------------------------------

### Sizes

-   sm: `px-2 py-1 text-sm`
-   md: `px-4 py-2`
-   lg: `px-6 py-3 text-lg`

------------------------------------------------------------------------

### States

-   Hover: darken background\
-   Focus: ring\
-   Disabled: opacity-50\
-   Loading: spinner

------------------------------------------------------------------------

### Accessibility

-   `aria-disabled`
-   Focus visible ring

------------------------------------------------------------------------

## 🧾 Input

``` jsx
<input className="w-full px-4 py-2 bg-[#070908] border border-[#2a3330] rounded-lg text-white focus:ring-2 focus:ring-[#9E3C30]" />
```

------------------------------------------------------------------------

## 🪟 Card

``` jsx
<div className="bg-[#070908] p-6 rounded-xl shadow-lg">
  Content
</div>
```

------------------------------------------------------------------------

## 📦 Modal

``` jsx
<div className="fixed inset-0 flex items-center justify-center bg-black/60">
  <div className="bg-[#070908] p-6 rounded-xl">
    Modal Content
  </div>
</div>
```

------------------------------------------------------------------------

## 🔔 Alert

``` jsx
<div className="p-4 bg-red-500 text-white rounded-lg">
  Error message
</div>
```

------------------------------------------------------------------------

## ⏳ Loading

``` jsx
<div className="animate-spin h-6 w-6 border-2 border-white border-t-transparent rounded-full"></div>
```

------------------------------------------------------------------------

## 📭 Empty State

``` jsx
<div className="text-center text-neutral-400">
  No data available
</div>
```

------------------------------------------------------------------------

# 4. 🧱 Layout System

------------------------------------------------------------------------

## Grid

-   Max width: 1280px\
-   Columns: 12\
-   Gutter: 24px

------------------------------------------------------------------------

## Breakpoints

``` css
sm: 640px
md: 768px
lg: 1024px
xl: 1280px
2xl: 1536px
```

------------------------------------------------------------------------

## Layout Snippets

### Centered

``` jsx
<div className="max-w-7xl mx-auto px-4">
  Content
</div>
```

------------------------------------------------------------------------

### Two Column

``` jsx
<div className="grid grid-cols-2 gap-6">
  <div>Left</div>
  <div>Right</div>
</div>
```

------------------------------------------------------------------------

### Sidebar

``` jsx
<div className="grid grid-cols-[250px_1fr]">
  <aside>Sidebar</aside>
  <main>Main</main>
</div>
```

------------------------------------------------------------------------

# 5. ♿ Accessibility

-   WCAG 2.1 AA compliance\
-   Contrast ratio ≥ 4.5:1\
-   Keyboard navigation enabled\
-   Focus indicators visible

------------------------------------------------------------------------

# 6. 🎬 Animation Guidelines

------------------------------------------------------------------------

## Duration

``` css
fast: 150ms
normal: 300ms
slow: 500ms
```

------------------------------------------------------------------------

## Easing

``` css
ease-in-out
cubic-bezier(0.4, 0, 0.2, 1)
```

------------------------------------------------------------------------

## Rules

-   Animate:
    -   opacity
    -   transform\
-   Avoid:
    -   layout shifts\
-   Use:
    -   `will-change: transform`

------------------------------------------------------------------------

## Reduced Motion

``` css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
  }
}
```

------------------------------------------------------------------------

# 🧠 FINAL NOTE

This system ensures: - Consistent UI\
- Premium feel\
- High performance
