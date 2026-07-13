# TestimonialHub — Design Document

**Date:** 2026-02-21
**Status:** Approved
**Design System:** Obsidian Luxe

---

## 1. Product Overview

**TestimonialHub** is a production-grade SaaS for collecting, managing, and displaying customer testimonials. Target users: freelancers, SaaS founders, agencies. Positioned as the affordable, generous alternative to Testimonial.to and Senja.

### Tech Stack
- Next.js 14+ (App Router), TypeScript (strict), Tailwind CSS + shadcn/ui
- Supabase (PostgreSQL, Auth, Storage), Stripe (billing), Resend (email)
- React Three Fiber + Drei (3D landing page), Framer Motion (animations)

---

## 2. Design System — "Obsidian Luxe"

### 2.1 Design Philosophy

Dark-first, high-contrast interface with amber-gold accents. The aesthetic communicates premium quality and editorial authority. Testimonials are treated as curated endorsements — not just data rows. The dark canvas makes gold accents pop, creating a sense of luxury similar to high-end fintech or watch brand interfaces.

**Key differentiator:** Serif display typography (Spectral) for testimonial quotes gives an editorial, magazine-like quality that no competitor offers.

### 2.2 Color Palette

#### Dark Theme (Dashboard, Landing, Widgets)

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg` | `#0A0A0B` | Page backgrounds |
| `--surface` | `#141416` | Cards, panels, sidebar |
| `--surface-raised` | `#1C1C20` | Elevated elements, dialogs, dropdowns |
| `--surface-hover` | `#222228` | Hover states on surfaces |
| `--border` | `#2A2A30` | Borders, dividers |
| `--border-subtle` | `#1F1F24` | Subtle separators |
| `--accent` | `#D4A853` | Primary actions, CTAs, links, active states |
| `--accent-hover` | `#E8BC5E` | Hover on accent elements |
| `--accent-muted` | `rgba(212,168,83,0.12)` | Accent tinted backgrounds |
| `--text` | `#F5F5F7` | Primary text |
| `--text-secondary` | `#8B8B96` | Secondary/muted text |
| `--text-tertiary` | `#5C5C66` | Disabled, placeholder text |
| `--success` | `#34D399` | Approved, success states |
| `--warning` | `#FBBF24` | Pending, warning states |
| `--error` | `#F87171` | Rejected, error states |

#### Light Theme (Public Collection Form)

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-light` | `#FAFAF8` | Form background |
| `--surface-light` | `#FFFFFF` | Input fields, cards |
| `--border-light` | `#E5E5E0` | Input borders |
| `--text-light` | `#1A1A1A` | Primary text |
| `--text-secondary-light` | `#6B6B6B` | Labels, hints |
| `--accent` | `#D4A853` | CTA button, stars (shared) |

### 2.3 Typography

| Level | Font | Weight | Size (rem) | Line Height | Usage |
|-------|------|--------|------------|-------------|-------|
| Display | Spectral | 700 | 3.5 (56px) | 1.1 | Landing hero headline |
| H1 | Plus Jakarta Sans | 700 | 2.25 (36px) | 1.2 | Page titles |
| H2 | Plus Jakarta Sans | 700 | 1.75 (28px) | 1.25 | Section headings |
| H3 | Plus Jakarta Sans | 600 | 1.375 (22px) | 1.3 | Card titles, sub-sections |
| H4 | Plus Jakarta Sans | 600 | 1.125 (18px) | 1.4 | Labels, small headings |
| Body | Plus Jakarta Sans | 400 | 1 (16px) | 1.6 | Default body text |
| Body sm | Plus Jakarta Sans | 400 | 0.875 (14px) | 1.5 | Compact text, table cells |
| Caption | Plus Jakarta Sans | 500 | 0.75 (12px) | 1.4 | Badges, timestamps |
| Code | JetBrains Mono | 400 | 0.875 (14px) | 1.6 | Embed codes, technical |
| Quote | Spectral | 400 italic | 1.125 (18px) | 1.6 | Testimonial content display |

**Font loading:** Via `next/font/google` for zero-CLS performance.

### 2.4 Spacing

Base unit: 4px. Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96.

### 2.5 Border Radius

| Element | Radius |
|---------|--------|
| Cards | 12px |
| Buttons | 8px |
| Inputs | 8px |
| Badges | 9999px (pill) |
| Dialogs | 16px |
| Avatars | 9999px (circle) |

### 2.6 Shadows & Glows (Dark-Optimized)

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 0 0 1px var(--border)` | Card outlines |
| `--shadow-md` | `0 4px 24px rgba(0,0,0,0.4)` | Elevated cards |
| `--shadow-lg` | `0 8px 40px rgba(0,0,0,0.5)` | Dialogs, dropdowns |
| `--shadow-glow` | `0 0 20px rgba(212,168,83,0.15)` | Featured/hover glow |
| `--shadow-glow-strong` | `0 0 40px rgba(212,168,83,0.25)` | Hero elements |

### 2.7 Motion

| Type | Duration | Easing |
|------|----------|--------|
| Micro | 150ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Standard | 250ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Emphasis | 400ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Page enter | 500ms | `cubic-bezier(0.16, 1, 0.3, 1)` with stagger |

---

## 3. Layout Architecture

### 3.1 Dashboard Layout

- **Sidebar**: Fixed 260px wide, `--surface` background, thin gold 2px left-border on active nav item
- **Header**: Sticky, transparent with `backdrop-blur-xl` on scroll. Breadcrumbs left, ⌘K search center, avatar dropdown right
- **Content area**: Max-width 1200px, centered, 40px padding (desktop), 20px (mobile)
- **Mobile**: Sidebar collapses to bottom sheet via hamburger trigger

### 3.2 Responsive Breakpoints

| Name | Width | Layout |
|------|-------|--------|
| Mobile | < 640px | Single column, bottom nav sheet, stacked cards |
| Tablet | 640-1024px | Two columns, icon-only sidebar (64px) |
| Desktop | 1024-1440px | Full sidebar, multi-column grids |
| Wide | > 1440px | Max-width container, centered |

---

## 4. Component Designs

### 4.1 Dashboard Stats Cards

Large number in `--text`, label in `--text-secondary`, trend arrow in `--success`/`--error`. `--surface` background with `--border` outline. Hover: `--shadow-glow` + translateY(-2px).

### 4.2 Testimonial Card (Dashboard)

- Background: `--surface` with `--border`
- Star rating in gold at top-left, status badge at top-right (color-coded pill)
- Content in **Spectral italic** — editorial feel for quotes
- Avatar + name + title/company at bottom
- Divider line, then quick action row: Approve (green), Reject (red), Feature (gold star), Delete (red ghost)
- Hover: subtle glow + lift

### 4.3 Testimonial Table (Alt View)

- Zebra-striped: alternating `--surface` / `--bg`
- Gold sortable column indicators
- Checkbox column for bulk selection
- Status as colored dot + text
- Bulk action bar slides in from top when items selected (gold accent)

### 4.4 Collection Form (Public)

- Light theme (`#FAFAF8` background), max-width 580px, centered
- Project logo at top, custom questions displayed as friendly headings
- Star rating: gold outline → solid gold fill with pulse animation on select
- Video toggle: smooth switch component, reveals camera preview
- Gold CTA button with dark text
- Success: confetti burst (gold/amber particles) + thank-you message

### 4.5 Widget Components

**Wall of Love**: Masonry grid, dark cards, gold star ratings, gold left-border on featured. Hover: glow lift.

**Carousel**: Horizontal scroll, fade-out edges, gold dot indicators, auto-play with pause-on-hover.

**Single Card**: Large centered card, Spectral italic quote, decorative gold quotation marks (120px, 10% opacity) behind text.

**Badge**: Pill — "4.9/5 from 47 reviews" with gold star, dark bg. Click expands to mini wall.

**Popup**: Bottom-right slide-in, gold left accent bar, auto-dismiss 8s, rotating testimonials.

### 4.6 Interactive Patterns

- **Toast**: Dark surface, gold left stripe, slide-in from top-right
- **Dialog**: Dark backdrop blur, `--surface-raised` bg, gold CTA
- **Dropdown**: Dark surface, gold hover highlight, spring animation
- **Empty state**: Abstract geometric shapes (gold), friendly copy, gold CTA
- **Skeleton**: Shimmer with gold pulse gradient on dark surface
- **Approve/Reject**: Optimistic UI — immediate status change with smooth color transition
- **Star rating input**: Liquid gold fill animation left-to-right on hover
- **Video recorder**: Dark overlay, gold record button, pulsing red dot recording, gold timer
- **Drag reorder**: Ghost card with gold outline follows cursor
- **Submit confetti**: Gold and amber particles burst from CTA button

---

## 5. Page Designs

### 5.1 Landing Page

1. **Nav**: Transparent → glassmorphism on scroll. Logo gold wordmark. Ghost "Sign In" + Gold "Get Started Free"
2. **Hero**: 3D scene (60% right) + text (40% left). Spectral serif headline. Gold CTA.
3. **Social proof**: "Trusted by 500+ businesses" + grayscale logo strip with infinite scroll
4. **Demo**: Embedded wall-of-love widget (self-referential showcase)
5. **Features (x4)**: Scroll-animated with framer-motion. Alternating layout. Icons + heading + description + screenshot
6. **How it works**: 3 numbered steps, gold circles connected by gold line
7. **Pricing**: 3 dark columns, gold "Popular" badge on Pro
8. **FAQ**: Accordion with gold chevrons
9. **Final CTA**: Gold gradient background, dark text, large CTA
10. **Footer**: `--surface` bg, gold logo, link columns

### 5.2 3D Hero — Floating Glass Cards

- 5-6 testimonial card meshes in 3D space using `Float` from drei
- Glass material: `MeshPhysicalMaterial` with transmission, roughness, IOR
- Gold-tinted edges via rim lighting from amber point lights
- Cards show: star rating, short quote, mini avatar (via `Html` or `Text` from drei)
- Background gradient: `#0A0A0B` → `#1a1520` (slight purple undertone for depth)
- Gold dust particles floating slowly (custom particle system)
- Mouse parallax: cards shift with cursor movement
- Performance: `AdaptiveDpr`, `Suspense`, `Preload`
- Mobile fallback: static gradient + 2D CSS cards with `transform: perspective()` parallax

### 5.3 Auth Pages

- Dark background with centered card (`--surface-raised`)
- Gold accent on input focus borders
- Logo at top, magic link input + "Sign in with Google" button
- Subtle animated gradient mesh behind the card (gold/purple tones)

### 5.4 Pricing Page

- 3-column grid on dark background
- Free = `--surface` card, Pro = `--surface-raised` with gold border + "Popular" badge, Agency = `--surface` card
- Feature comparison checklist with gold checkmarks
- Gold CTA buttons on Pro, ghost buttons on Free/Agency

---

## 6. Branding

- **Logo**: Wordmark "TestimonialHub" — "Testimonial" in Plus Jakarta Sans 700, "Hub" in Spectral italic 400 gold
- **Favicon**: Gold "T" on dark circle
- **Free plan watermark**: "Powered by TestimonialHub" — subtle, gold "TestimonialHub", links to landing page

---

## 7. Accessibility

- All color combinations meet WCAG AA contrast (gold #D4A853 on #0A0A0B = 8.5:1 ratio)
- Focus rings: 2px gold outline with 2px offset
- Keyboard navigable: all interactive elements
- ARIA labels on all icon-only buttons
- Reduced motion: respect `prefers-reduced-motion` — disable parallax, 3D, confetti
- Screen reader: semantic HTML, proper heading hierarchy, live regions for status changes
