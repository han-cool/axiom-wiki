# Design Tokens — Multica Landing

Two brand directions. Same semantic scale, different palette + type.

---

## Shared: Spacing / Radius / Shadow / Motion

### Spacing (4px base)
| Token | px |
|-------|----|
| space-0 | 0 |
| space-1 | 4 |
| space-2 | 8 |
| space-3 | 12 |
| space-4 | 16 |
| space-5 | 24 |
| space-6 | 32 |
| space-7 | 48 |
| space-8 | 64 |
| space-9 | 96 |
| space-10 | 128 |

### Radius
- r-sm 4 · r-md 8 · r-lg 12 · r-xl 16 · r-2xl 24 · r-full 9999

### Shadow
- shadow-sm: 0 1px 2px rgba(0,0,0,0.06)
- shadow-md: 0 4px 12px rgba(0,0,0,0.08)
- shadow-lg: 0 16px 40px rgba(0,0,0,0.12)
- shadow-glow: 0 0 0 4px var(--accent-alpha-20)

### Motion
- ease-standard: cubic-bezier(0.2, 0, 0, 1)
- dur-fast 120ms · dur-base 200ms · dur-slow 320ms
- Respect `prefers-reduced-motion`.

### Breakpoints
sm 640 · md 768 · lg 1024 · xl 1280 · 2xl 1536.

### Type scale (rem, 1rem=16px)
| Token | rem | line-height |
|-------|-----|-------------|
| text-xs | 0.75 | 1.1 |
| text-sm | 0.875 | 1.35 |
| text-base | 1.0 | 1.55 |
| text-lg | 1.125 | 1.5 |
| text-xl | 1.25 | 1.45 |
| text-2xl | 1.5 | 1.3 |
| text-3xl | 1.875 | 1.2 |
| text-4xl | 2.25 | 1.15 |
| text-5xl | 3.0 | 1.1 |
| text-6xl | 3.75 | 1.05 |

### Weight
400 regular · 500 medium · 600 semibold · 700 bold.

---

## Option A — Dark / Technical

**Vibe:** terminal, precise, confident. Target: builders, hackers.

### Palette
| Token | Hex | Use |
|-------|-----|-----|
| bg-0 | `#0B0F14` | page background |
| bg-1 | `#11161D` | card / section alt |
| bg-2 | `#1A2230` | elevated surface |
| line | `#233041` | borders |
| fg-0 | `#E6EDF3` | primary text |
| fg-1 | `#9AA7B5` | secondary text |
| fg-2 | `#5C6B7C` | muted text |
| accent | `#7DF9FF` | primary accent (electric cyan) |
| accent-2 | `#B794F6` | secondary accent (violet) |
| success | `#34D399` | success state |
| warn | `#FBBF24` | warning |
| danger | `#F87171` | error |

Contrast: fg-0 on bg-0 ≈ 15.3:1 (AAA). accent on bg-0 ≈ 11.8:1 (AAA). fg-1 on bg-0 ≈ 7.2:1 (AAA).

### Typography
- Display / headings: **Inter Tight** (700)
- Body: **Inter** (400/500)
- Mono (CLI): **JetBrains Mono** (500)

### Focus ring
`outline: 2px solid var(--accent); outline-offset: 2px;`

---

## Option B — Light / Friendly

**Vibe:** approachable, warm, product-marketing. Target: founders, teams new to AI.

### Palette
| Token | Hex | Use |
|-------|-----|-----|
| bg-0 | `#FBF8F3` | page background (warm cream) |
| bg-1 | `#FFFFFF` | card |
| bg-2 | `#F1ECE3` | elevated / alt section |
| line | `#E4DED3` | borders |
| fg-0 | `#1C1A17` | primary text (warm black) |
| fg-1 | `#5A534A` | secondary text |
| fg-2 | `#8A8278` | muted text |
| accent | `#FF5A1F` | primary accent (bold coral-orange) |
| accent-2 | `#2B6FD9` | secondary link blue |
| success | `#15803D` | success |
| warn | `#B45309` | warning |
| danger | `#B91C1C` | error |

Contrast: fg-0 on bg-0 ≈ 15.9:1 (AAA). accent `#FF5A1F` on bg-0 ≈ 3.6:1 — **use for large text / buttons only**, not body copy. Button text on accent: `#FFFFFF` ≈ 4.6:1 (AA large, AA normal passes at 18.66px/14pt bold).

### Typography
- Display / headings: **Geist** or **Plus Jakarta Sans** (700)
- Body: **Inter** (400/500)
- Mono (CLI): **Geist Mono** (500)

### Focus ring
`outline: 3px solid color-mix(in srgb, var(--accent) 60%, transparent); outline-offset: 2px;`

---

## Components (shared semantics)

### Button
- Primary: solid accent, fg inverse, r-md, 44px min height.
- Secondary: outlined fg-0, transparent bg.
- Ghost: text only, hover → bg-2.
- Disabled: opacity 0.5, no pointer events.

### Input
- 44px height, r-md, border line, focus ring accent.
- Label above, helper/error below (fg-2 / danger).

### Card
- bg-1, border line 1px, r-lg, padding space-5 to space-6.
- Hover: shadow-md + translate-y(-2px) on interactive cards.

### Terminal block
- bg-0 (A) / bg #101319 (B override), fg `#E6EDF3`, mono.
- Prompt `$ ` in accent. Output fg-1. r-lg, padding space-5.

---

## Accessibility checklist
- [x] All body text ≥ 4.5:1 contrast (AA)
- [x] Interactive focus visible, never outline:none without replacement
- [x] Tap targets ≥ 44×44 px
- [x] Motion respects `prefers-reduced-motion`
- [x] Nav reachable via keyboard, skip-to-content link
- [x] Form labels always visible, not placeholder-only
- [x] Semantic landmarks: header, nav, main, footer
- [x] Org-chart diagram: SVG with aria-labelledby + text description fallback
