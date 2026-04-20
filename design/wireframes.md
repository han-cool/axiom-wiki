# Multica Landing Page — Low-Fi Wireframes

Scope: 9 sections. Desktop-first, mobile breakpoint noted per block.
Breakpoints: sm 640 · md 768 · lg 1024 · xl 1280 · 2xl 1536.

---

## 1. Hero

```
┌──────────────────────────────────────────────────────────────┐
│ [LOGO]          Product  Agents  Docs  Pricing     [Sign in] │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│         ┌────────────────┐                                   │
│         │ NEW · beta tag │                                   │
│         └────────────────┘                                   │
│                                                              │
│   Your AI team, organized.                                   │
│   One owner. One master. Many specialists.                   │
│                                                              │
│   Multica turns one brief into a coordinated squad of        │
│   agents that design, build, ship, and review — together.    │
│                                                              │
│   [ Start free ]   [ See how it works → ]                    │
│                                                              │
│   ┌──────────────────────────────────────────────────────┐   │
│   │  > multica issue create --title "Landing page"       │   │
│   │  ✔ Routed to Jarvis → UI/UX Designer → Frontend      │   │
│   └──────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```
Mobile: nav → hamburger, CTAs stack, terminal card full-width.

---

## 2. Why Multica (pain bullets)

```
┌──────────────────────────────────────────────────────────────┐
│                    Tired of the AI chaos?                    │
├──────────────────────────────────────────────────────────────┤
│ ✗ One generic agent                │ ✓ A real org chart      │
│ ✗ Copy-paste prompts all day       │ ✓ Routed work           │
│ ✗ No accountability, no review     │ ✓ Gates + review loops  │
│ ✗ Tools scattered across tabs      │ ✓ One CLI, one board    │
└──────────────────────────────────────────────────────────────┘
```
Mobile: single column, left column stacks above right.

---

## 3. How It Works (org chart)

```
┌──────────────────────────────────────────────────────────────┐
│                        How it works                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│                         ┌────────┐                           │
│                         │ OWNER  │  you                      │
│                         └───┬────┘                           │
│                             │ brief                          │
│                         ┌───▼────┐                           │
│                         │ MASTER │  plans + gates            │
│                         └───┬────┘                           │
│                             │                                │
│                         ┌───▼────┐                           │
│                         │ JARVIS │  router                   │
│                         └───┬────┘                           │
│              ┌──────────────┼──────────────┐                 │
│              │              │              │                 │
│         ┌────▼────┐   ┌─────▼────┐   ┌─────▼────┐            │
│         │ UI/UX   │   │ Frontend │   │ Backend  │   ...      │
│         └─────────┘   └──────────┘   └──────────┘            │
│                                                              │
│   [ 1. Brief → 2. Plan → 3. Route → 4. Build → 5. Review ]   │
└──────────────────────────────────────────────────────────────┘
```
Mobile: chart scales, step list becomes vertical.

---

## 4. Features (6-tile grid)

```
┌──────────────────────────────────────────────────────────────┐
│                      Built for real work                     │
├──────────────────────────────────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐ ┌──────────┐                       │
│ │ [icon]   │ │ [icon]   │ │ [icon]   │                       │
│ │ CLI-first│ │ Org chart│ │ Gates &  │                       │
│ │          │ │ routing  │ │ reviews  │                       │
│ └──────────┘ └──────────┘ └──────────┘                       │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐                       │
│ │ [icon]   │ │ [icon]   │ │ [icon]   │                       │
│ │ Auditable│ │ Repo-    │ │ Pluggable│                       │
│ │ runs     │ │ aware    │ │ agents   │                       │
│ └──────────┘ └──────────┘ └──────────┘                       │
└──────────────────────────────────────────────────────────────┘
```
Mobile: 1 col (sm), 2 col (md), 3 col (lg+).

---

## 5. Agent Showcase (cards)

```
┌──────────────────────────────────────────────────────────────┐
│                  Meet the specialists                        │
├──────────────────────────────────────────────────────────────┤
│ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐      │
│ │ [avatar]  │ │ [avatar]  │ │ [avatar]  │ │ [avatar]  │      │
│ │ Jarvis    │ │ UI/UX     │ │ Frontend  │ │ Backend   │      │
│ │ Router    │ │ Designer  │ │ Engineer  │ │ Engineer  │      │
│ │ "Plans +  │ │ "Wires &  │ │ "Ships    │ │ "APIs &   │      │
│ │  routes"  │ │  tokens"  │ │  pixels"  │ │  data"    │      │
│ └───────────┘ └───────────┘ └───────────┘ └───────────┘      │
│ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐      │
│ │ QA        │ │ DevOps    │ │ Security  │ │ + more    │      │
│ └───────────┘ └───────────┘ └───────────┘ └───────────┘      │
└──────────────────────────────────────────────────────────────┘
```
Mobile: horizontal scroll carousel.

---

## 6. Use Cases (3 scenarios)

```
┌──────────────────────────────────────────────────────────────┐
│                    What can you ship?                        │
├──────────────────────────────────────────────────────────────┤
│ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐     │
│ │ Landing pages  │ │ Internal tools │ │ Bug triage     │     │
│ │ brief → live   │ │ idea → MVP     │ │ issue → PR     │     │
│ │ in hours       │ │ in days        │ │ in minutes     │     │
│ │ [Read more →]  │ │ [Read more →]  │ │ [Read more →]  │     │
│ └────────────────┘ └────────────────┘ └────────────────┘     │
└──────────────────────────────────────────────────────────────┘
```
Mobile: stack 1 col.

---

## 7. CLI Snippet

```
┌──────────────────────────────────────────────────────────────┐
│                  One CLI. Whole team.                        │
├──────────────────────────────────────────────────────────────┤
│ ┌──────────────────────────────────────────────────────┐     │
│ │  $ multica issue create --title "Add dark mode" \    │     │
│ │       --assignee Jarvis                              │     │
│ │                                                      │     │
│ │  ✔ SMA-42 created · routed to Jarvis                 │     │
│ │  → Jarvis: planning…                                 │     │
│ │  → UI/UX Designer: token spec ready                  │     │
│ │  → Frontend: PR #128 opened                          │     │
│ │  → QA: passed · awaiting review                      │     │
│ └──────────────────────────────────────────────────────┘     │
│   Copy: `brew install multica`                               │
└──────────────────────────────────────────────────────────────┘
```
Mobile: terminal card with horizontal scroll inside.

---

## 8. Testimonials (placeholder)

```
┌──────────────────────────────────────────────────────────────┐
│                   Trusted by builders                        │
├──────────────────────────────────────────────────────────────┤
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────┐   │
│ │ "..."            │ │ "..."            │ │ "..."        │   │
│ │ — Name, Role     │ │ — Name, Role     │ │ — Name, Role │   │
│ │ [Company logo]   │ │ [Company logo]   │ │ [Logo]       │   │
│ └──────────────────┘ └──────────────────┘ └──────────────┘   │
└──────────────────────────────────────────────────────────────┘
```
Mobile: stack 1 col.

---

## 9. CTA Footer + Waitlist

```
┌──────────────────────────────────────────────────────────────┐
│              Ready to build with a team?                     │
│                                                              │
│   [ email@domain.com         ]  [ Join waitlist ]            │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│ Multica  ·  Product  Docs  Agents  Pricing  Blog  GitHub     │
│ © 2026 · Privacy · Terms                                     │
└──────────────────────────────────────────────────────────────┘
```
Mobile: input + button stack, footer links wrap 2 cols.
