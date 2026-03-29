# Kova — UI/UX Design System & Guidelines

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [Design Philosophy](#1-design-philosophy)
2. [Personality Modes](#2-personality-modes)
3. [Design Tokens](#3-design-tokens)
4. [Typography](#4-typography)
5. [Color System](#5-color-system)
6. [Spacing & Layout](#6-spacing--layout)
7. [Component Library](#7-component-library)
8. [Navigation Patterns](#8-navigation-patterns)
9. [Key Screens — Candidate Side](#9-key-screens--candidate-side)
10. [Key Screens — Company Side](#10-key-screens--company-side)
11. [Interaction & Animation](#11-interaction--animation)
12. [Dark Mode](#12-dark-mode)
13. [Responsive & Mobile](#13-responsive--mobile)
14. [Iconography](#14-iconography)
15. [Implementation Notes](#15-implementation-notes)

---

# 1. Design Philosophy

## 1.1 Core Principles

| Principle | What It Means |
|-----------|---------------|
| **Two personalities, one system** | Candidates get warmth (rounded, spacious, friendly). Companies get tool energy (compact, dense, sharp). Same tokens, different modes. |
| **shadcn energy** | HSL colors, subtle borders, minimal shadows, frosted glass, black primary buttons. The modern standard. |
| **Speed is visible** | Instant transitions, skeleton loaders (not spinners), optimistic updates. The UI should feel faster than it is. |
| **Content over chrome** | Minimize UI decoration. Let job data, candidate profiles, and match scores be the visual focus. |
| **Accessible by default** | WCAG 2.1 AA. Color contrast, keyboard nav, screen reader support built in from day one. |

## 1.2 Design Inspirations

| Source | What We Take |
|--------|-------------|
| **shadcn/ui** | Component patterns, HSL color system, border styling, minimal shadows |
| **Linear** | Speed, keyboard shortcuts, dense data layouts, sidebar nav |
| **Vercel** | Deploy UX, frosted glass nav, clean marketing pages |
| **Notion** | Workspace switcher, clean typography, flexible layouts |
| **Superhuman** | Half-second interactions, email UX patterns |
| **Cal.com** | Open-source energy, contributor-friendly design |

## 1.3 Technology

- **Component framework**: React + shadcn/ui (Radix primitives + Tailwind)
- **Styling**: Tailwind CSS 4 with design tokens as CSS variables
- **Icons**: Lucide (consistent with shadcn ecosystem)
- **Animation**: Framer Motion (layout animations, page transitions)
- **Charts**: Recharts (for analytics dashboards)
- **Forms**: React Hook Form + Zod validation
- **Drag-and-drop**: dnd-kit (kanban boards)

---

# 2. Personality Modes

Every app applies one of two personality modes. The modes share all base tokens but override spacing, radius, and density.

| Property | Candidate Mode | Company Mode |
|----------|---------------|-------------|
| **Apps** | `web` (aggregated platform) | `board` admin, `cloud` dashboard, `admin` dashboard |
| **Feel** | Warm, spacious, approachable | Dense, sharp, tool-like |
| **Radius** | 12-16px (rounded) | 4-8px (medium) |
| **Density** | Comfortable (generous padding) | Compact (tight padding) |
| **Card hover** | Shadow lift + border tint | Border darken only |
| **Max content width** | 720px (centered) | Fluid (full width with sidebar) |
| **Navigation** | Top nav bar + bottom tabs (mobile) | Left sidebar (collapsible) |
| **Primary button** | `#18181b` (black) rounded-xl | `#18181b` (black) rounded-md |
| **Target user** | Job seekers browsing casually | Hiring managers/recruiters in workflow |

Applied via a Tailwind theme class on the root:
```html
<!-- Candidate app -->
<body class="kova-candidate">

<!-- Company app -->
<body class="kova-company">
```

---

# 3. Design Tokens

All tokens are CSS custom properties set on `:root`. Personality modes override specific tokens.

## 3.1 Token Architecture

```
:root                          (base tokens — shared)
  .kova-candidate              (candidate overrides)
  .kova-company                (company overrides)
  .dark                        (dark mode overrides)
  .dark .kova-candidate        (dark + candidate)
  .dark .kova-company          (dark + company)
```

## 3.2 Base Tokens

```css
:root {
  /* Primary — Indigo */
  --primary: 238.7 83.5% 66.7%;          /* #6366f1 */
  --primary-foreground: 0 0% 100%;
  --primary-50: 225.9 100% 96.7%;        /* #eef2ff */
  --primary-100: 226.5 100% 93.9%;       /* #e0e7ff */
  --primary-500: 238.7 83.5% 66.7%;      /* #6366f1 */
  --primary-600: 243.4 75.4% 58.6%;      /* #4f46e5 */
  --primary-900: 243.5 47.1% 20%;        /* #1e1b4b */

  /* Neutral — Zinc (shadcn default) */
  --background: 0 0% 100%;               /* white */
  --foreground: 240 10% 3.9%;            /* #09090b */
  --muted: 240 4.8% 95.9%;              /* #f4f4f5 */
  --muted-foreground: 240 3.8% 46.1%;   /* #71717a */
  --border: 240 5.9% 90%;               /* hsl(0 0% 89.8%) */
  --input: 240 5.9% 90%;
  --ring: 238.7 83.5% 66.7%;            /* indigo focus ring */
  --card: 0 0% 100%;
  --card-foreground: 240 10% 3.9%;
  --secondary: 240 4.8% 95.9%;
  --secondary-foreground: 240 5.9% 10%;
  --accent: 240 4.8% 95.9%;
  --accent-foreground: 240 5.9% 10%;
  --destructive: 0 84.2% 60.2%;         /* red */
  --destructive-foreground: 0 0% 98%;

  /* Semantic */
  --success: 160 84% 39%;               /* #10b981 emerald */
  --success-bg: 152 81% 96%;            /* #dcfce7 */
  --warning: 38 92% 50%;                /* #f59e0b amber */
  --warning-bg: 48 96% 89%;             /* #fef3c7 */
  --error: 0 84% 60%;                   /* #ef4444 red */
  --error-bg: 0 93% 94%;                /* #fee2e2 */
  --info: 217 91% 60%;                  /* #3b82f6 blue */
  --info-bg: 214 95% 93%;               /* #dbeafe */

  /* Spacing (4px grid) */
  --space-1: 0.25rem;    /* 4px */
  --space-2: 0.5rem;     /* 8px */
  --space-3: 0.75rem;    /* 12px */
  --space-4: 1rem;       /* 16px */
  --space-5: 1.25rem;    /* 20px */
  --space-6: 1.5rem;     /* 24px */
  --space-8: 2rem;       /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
}
```

## 3.3 Candidate Mode Overrides

```css
.kova-candidate {
  --radius-sm: 0.5rem;     /* 8px */
  --radius-md: 0.75rem;    /* 12px */
  --radius-lg: 1rem;       /* 16px */
  --radius-xl: 1.25rem;    /* 20px */
  --radius-full: 9999px;

  --card-padding: 1.25rem;  /* 20px */
  --card-gap: 1rem;         /* 16px */
  --table-row-height: 3.25rem; /* 52px */
  --content-max-width: 45rem;  /* 720px */
  --button-height-sm: 2rem;    /* 32px */
  --button-height-md: 2.5rem;  /* 40px */
  --button-height-lg: 3rem;    /* 48px */
  --input-height: 2.75rem;     /* 44px */
}
```

## 3.4 Company Mode Overrides

```css
.kova-company {
  --radius-sm: 0.25rem;    /* 4px */
  --radius-md: 0.375rem;   /* 6px */
  --radius-lg: 0.5rem;     /* 8px */
  --radius-xl: 0.75rem;    /* 12px */
  --radius-full: 9999px;

  --card-padding: 1rem;     /* 16px */
  --card-gap: 0.75rem;      /* 12px */
  --table-row-height: 2.5rem; /* 40px */
  --content-max-width: 100%;   /* fluid */
  --sidebar-width: 15rem;      /* 240px */
  --button-height-sm: 1.75rem; /* 28px */
  --button-height-md: 2.25rem; /* 36px */
  --button-height-lg: 2.75rem; /* 44px */
  --input-height: 2.25rem;     /* 36px */
}
```

---

# 4. Typography

## 4.1 Font Stack

```css
:root {
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: 'Geist Mono', 'SF Mono', 'Fira Code', monospace;
}
```

- **Inter**: All body text, headings, UI elements
- **Geist Mono**: Match scores, salary ranges, stats, code snippets, timestamps

## 4.2 Type Scale

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `text-xs` | 12px | 16px | 400 | Labels, timestamps, metadata, badges |
| `text-sm` | 14px | 20px | 400 | Body small, table cells, descriptions |
| `text-base` | 16px | 24px | 400 | Body text, form inputs, paragraphs |
| `text-lg` | 18px | 28px | 600 | Card titles, section headings |
| `text-xl` | 20px | 28px | 600 | Page section titles |
| `text-2xl` | 24px | 32px | 700 | Page titles |
| `text-3xl` | 30px | 36px | 700 | Hero headings (sub) |
| `text-4xl` | 36px | 40px | 800 | Hero headings (main) |
| `text-5xl` | 44px | 48px | 800 | Landing page hero (candidate homepage only) |

## 4.3 Font Weight Usage

| Weight | Usage |
|--------|-------|
| 400 (regular) | Body text, descriptions, secondary content |
| 500 (medium) | Nav items, table headers, form labels, button text |
| 600 (semibold) | Card titles, section headings, active nav items |
| 700 (bold) | Page titles, emphasis, match scores |
| 800 (extrabold) | Hero headings, logo wordmark |

## 4.4 Monospace Usage

The mono font appears specifically in:
- Match score badges: `96%`
- Salary ranges: `$150–200k`
- Stats/metrics: `12,847 jobs`
- Timestamps in compact views: `2h ago`
- Code snippets in docs

---

# 5. Color System

## 5.1 Primary Palette — Indigo

| Shade | HSL | Hex | Usage |
|-------|-----|-----|-------|
| 50 | 225.9 100% 96.7% | #eef2ff | Match score bg, subtle highlights, hover states |
| 100 | 226.5 100% 93.9% | #e0e7ff | Unread badge bg, selected row bg |
| 200 | 228 96.5% 88.8% | #c7d2fe | Hover borders, focus ring tint |
| 300 | 229.7 93.5% 81.8% | #a5b4fc | Dark mode primary text |
| 400 | 234.5 89.5% 73.9% | #818cf8 | Dark mode links, secondary indigo |
| 500 | 238.7 83.5% 66.7% | #6366f1 | Primary color — buttons, links, active states |
| 600 | 243.4 75.4% 58.6% | #4f46e5 | Hover on primary |
| 700 | 244.5 57.9% 50.6% | #4338ca | Active/pressed states |
| 900 | 243.5 47.1% 20% | #1e1b4b | Dark mode backgrounds |

## 5.2 Neutral Palette — Zinc

| Shade | Hex | Usage |
|-------|-----|-------|
| 50 | #fafafa | Page background (secondary) |
| 100 | #f4f4f5 | Muted backgrounds, tags, table headers |
| 200 | #e4e4e7 | Borders (alternative) |
| 300 | #d4d4d8 | Disabled states, placeholder borders |
| 400 | #a1a1aa | Placeholder text, tertiary text |
| 500 | #71717a | Secondary text, muted foreground |
| 600 | #52525b | Body text (secondary) |
| 700 | #3f3f46 | Dark mode secondary text |
| 800 | #27272a | Dark mode borders, dark mode card bg |
| 900 | #18181b | Primary button bg, dark mode secondary bg |
| 950 | #09090b | Text primary, dark mode primary bg |

## 5.3 Semantic Colors

| Color | Token | Hex | Usage |
|-------|-------|-----|-------|
| Success | `--success` | #10b981 | Hired, verified, completed, remote badge, AI: Strong Yes |
| Success bg | `--success-bg` | #dcfce7 | Success badge backgrounds |
| Warning | `--warning` | #f59e0b | In review, pending, stale, AI screen pending |
| Warning bg | `--warning-bg` | #fef3c7 | Warning badge backgrounds |
| Error | `--error` | #ef4444 | Rejected, failed, errors, destructive actions |
| Error bg | `--error-bg` | #fee2e2 | Error badge backgrounds |
| Info | `--info` | #3b82f6 | Applied stage, informational, new feature |
| Info bg | `--info-bg` | #dbeafe | Info badge backgrounds |
| Purple | — | #7c3aed | Interview stage, scheduled events |
| Purple bg | — | #ede9fe | Interview badge backgrounds |

## 5.4 Stage Colors (Pipeline)

| Stage | Text | Background | Usage |
|-------|------|-----------|-------|
| Applied | #3b82f6 (blue) | #dbeafe | New applications |
| Screening | #f59e0b (amber) | #fef3c7 | Under review |
| Interview | #7c3aed (purple) | #ede9fe | Active interviews |
| Offer | #10b981 (green) | #dcfce7 | Offer extended |
| Hired | #059669 (emerald dark) | #d1fae5 | Completed hire |
| Rejected | #71717a (zinc) | #f4f4f5 | Declined/rejected |

---

# 6. Spacing & Layout

## 6.1 Grid System

All spacing uses a **4px base grid**. Every margin, padding, gap, and size is a multiple of 4px.

## 6.2 Layout Patterns

### Candidate Side (centered content)

```
+----------------------------------------------------------+
|  [Top Nav — full width, frosted glass]                   |
+----------------------------------------------------------+
|                                                          |
|          [Content — max-width: 720px, centered]          |
|                                                          |
+----------------------------------------------------------+
|  [Bottom Tab Bar — mobile only]                          |
+----------------------------------------------------------+
```

### Company Side (sidebar + content)

```
+------+---------------------------------------------------+
|      |  [Top Bar — breadcrumb, actions, search]          |
| Side |---------------------------------------------------+
| bar  |                                                   |
| 240px|  [Content — fluid width]                          |
|      |                                                   |
|      |                                                   |
+------+---------------------------------------------------+
```

## 6.3 Responsive Breakpoints

| Token | Width | Usage |
|-------|-------|-------|
| `sm` | 640px | Mobile landscape |
| `md` | 768px | Tablet portrait |
| `lg` | 1024px | Tablet landscape, small desktop |
| `xl` | 1280px | Desktop |
| `2xl` | 1536px | Large desktop |

**Sidebar behavior:**
- `>= lg`: Sidebar visible, full width
- `md–lg`: Sidebar collapsed to icons only (48px)
- `< md`: Sidebar hidden, hamburger menu → slide-out overlay

**Candidate content width:**
- `>= lg`: 720px max-width, centered
- `md–lg`: 720px or 100% with 24px padding
- `< md`: 100% with 16px padding

## 6.4 Spacing Guidelines

| Context | Candidate | Company |
|---------|-----------|---------|
| Page padding | 24-32px | 16-20px |
| Card padding | 20px | 16px |
| Card gap (between cards) | 12px | 8px |
| Section gap | 32px | 24px |
| Form field gap | 16px | 12px |
| Inline element gap | 8px | 6px |
| Table cell padding | 12px 16px | 8px 12px |

---

# 7. Component Library

All components built on shadcn/ui primitives (Radix + Tailwind). Mode-specific overrides via CSS variables.

## 7.1 Buttons

| Variant | Style |
|---------|-------|
| **Primary** | `bg-zinc-900 text-white hover:bg-zinc-800`. The shadcn default black button. |
| **Secondary** | `bg-secondary text-secondary-foreground border hover:bg-accent`. Subtle bordered. |
| **Outline** | `border border-input bg-background hover:bg-accent`. Ghost with border. |
| **Ghost** | `hover:bg-accent hover:text-accent-foreground`. No border, no bg. |
| **Destructive** | `bg-destructive text-destructive-foreground hover:bg-destructive/90`. Red. |
| **Link** | `text-primary underline-offset-4 hover:underline`. Text-only link style. |

**Sizes:**

| Size | Candidate | Company |
|------|-----------|---------|
| sm | h-8 px-3 text-xs rounded-lg | h-7 px-3 text-xs rounded-md |
| md (default) | h-10 px-4 text-sm rounded-xl | h-9 px-4 text-sm rounded-md |
| lg | h-12 px-6 text-base rounded-xl | h-11 px-5 text-sm rounded-md |
| icon | h-10 w-10 rounded-xl | h-9 w-9 rounded-md |

**States:**
- Hover: `opacity-90` or `bg` shade change
- Active: `scale-[0.98]` (50ms transition)
- Focus: `ring-2 ring-ring ring-offset-2`
- Disabled: `opacity-50 pointer-events-none`
- Loading: Spinner icon replaces text, same dimensions

## 7.2 Cards

### Candidate Job Card

```
+--------------------------------------------------+
|  [Logo 40x40]  Title                    [96%]    |
|                Company · Location      $150-200k  |
|                [Go] [Python] [Postgres]  [Remote] |
+--------------------------------------------------+
```

- Radius: `rounded-xl` (16px)
- Padding: 20px
- Border: `1px border`
- Hover: `shadow-sm border-indigo-200` (shadow lift + tint)
- Match score: mono font, gradient indigo bg, `rounded-lg`

### Company Pipeline Card

```
+----------------------------------+
|  Name                     [96%]  |
|  Title @ Company · Nyr           |
|  [Go] [Python] [K8s]            |
|  2h ago                          |
+----------------------------------+
```

- Radius: `rounded-md` (6px)
- Padding: 10px 12px
- Border: `1px border`
- Hover: `border-indigo-200` (no shadow)
- Compact: less vertical space, smaller type

## 7.3 Badges / Pills

| Type | Style | Example |
|------|-------|---------|
| **Match score** | `font-mono font-bold text-primary bg-primary-50 border border-primary-200 rounded-lg px-2.5 py-1` | `96%` |
| **Verified** | `text-success bg-success-bg text-[10px] font-semibold uppercase rounded px-1.5 py-0.5` | `VERIFIED` |
| **Stage** | Stage color text + bg (see 5.4). `text-xs font-medium rounded px-2 py-0.5` | `Interview` |
| **Remote/Location** | `text-xs bg-muted text-muted-foreground rounded-md px-2 py-0.5` | `Remote` |
| **Skill tag** | `text-[11.5px] bg-zinc-100 text-zinc-600 rounded-md px-2 py-0.5 font-medium` | `Python` |
| **Count** | `text-[11px] bg-muted text-muted-foreground rounded px-1.5 py-0.5` | `12` |
| **Unread** | `text-[11px] bg-primary-50 text-primary font-semibold rounded px-1.5 py-0.5` | `3` |

## 7.4 Form Inputs

Built on shadcn `<Input>`, `<Select>`, `<Textarea>` components.

| Property | Candidate | Company |
|----------|-----------|---------|
| Height | h-11 (44px) | h-9 (36px) |
| Radius | rounded-xl | rounded-md |
| Border | `border border-input` | Same |
| Focus | `ring-2 ring-ring ring-offset-2` | Same |
| Label | `text-sm font-medium mb-1` | `text-xs font-medium mb-0.5` |
| Error | `border-destructive` + red help text | Same |
| Placeholder | `text-muted-foreground` | Same |

## 7.5 Modals & Drawers

| Property | Candidate | Company |
|----------|-----------|---------|
| Type (desktop) | Centered dialog | Right-side sheet (480px) |
| Type (mobile) | Bottom sheet (slides up) | Full-screen overlay |
| Overlay | `bg-black/40 backdrop-blur-sm` | Same |
| Radius | `rounded-2xl` (dialog), `rounded-t-2xl` (bottom sheet) | `rounded-none` (flush to edge) |
| Animation | Fade + scale (dialog), slide-up (bottom sheet) | Slide from right |
| Close | X + click outside + Esc | X + Esc |

## 7.6 Tables (Company Side Only)

| Property | Value |
|----------|-------|
| Row height | 40px (`--table-row-height`) |
| Header | `sticky top-0 bg-muted text-xs uppercase tracking-wider font-medium text-muted-foreground` |
| Row hover | `hover:bg-muted/50` |
| Row border | `border-b border-border` |
| Cell padding | `px-3 py-2` |
| Sort indicator | Chevron up/down icon in header, `text-muted-foreground` |
| Selection | Checkbox column, `bg-primary-50` on selected rows |

## 7.7 Toast Notifications

Using shadcn `<Sonner>` (sonner.emilkowal.ski).

| Property | Value |
|----------|-------|
| Position | Bottom-right (desktop), top-center (mobile) |
| Duration | 4s auto-dismiss, persistent for errors |
| Style | `bg-card border border-border shadow-lg` with colored left accent border |
| Types | Success (green border), Error (red), Info (indigo), Warning (amber) |
| Action | Optional action button ("Undo", "View") |

## 7.8 Kanban Board

Using `dnd-kit` for drag-and-drop.

| Property | Candidate (tracker) | Company (pipeline) |
|----------|--------------------|--------------------|
| Column bg | `bg-muted/30` | `bg-muted/30` |
| Column radius | `rounded-xl` | `rounded-lg` |
| Column header | `text-xs font-semibold uppercase tracking-wider text-muted-foreground` + count badge |
| Column gap | 8px between columns | 8px between columns |
| Card gap | 8px between cards | 4px between cards |
| Card drag | Whole card is draggable. Cursor changes to `grab`/`grabbing`. |
| Drop indicator | `border-2 border-dashed border-primary/30 rounded-lg` |
| Empty column | Dashed border + "Drag candidates here" centered text |
| Drag overlay | Card at 95% opacity with `shadow-xl`, slight rotation (1deg) |

## 7.9 Message Bubbles (Inbox)

| Property | Outgoing (company sent) | Incoming (candidate sent) |
|----------|------------------------|--------------------------|
| Background | `bg-zinc-900 text-white` | `bg-card border border-border` |
| Radius | `rounded-lg rounded-br-sm` | `rounded-lg rounded-bl-sm` |
| Max width | 70% of container | 70% of container |
| Padding | `px-3.5 py-2.5` | `px-3.5 py-2.5` |
| Timestamp | `text-[10px] text-zinc-400` (inside) | `text-[10px] text-muted-foreground` (inside) |
| Read receipt | "Read" in `text-zinc-500` | — |

System events (stage changes, applications) appear as centered pills:
```
text-[11px] text-muted-foreground bg-muted px-2.5 py-1 rounded-full
```

---

# 8. Navigation Patterns

## 8.1 Candidate Top Nav

```
+----------------------------------------------------------------------+
|  kova (logo)    [Jobs] [Companies] [Salaries]        [Sign in] [CTA] |
+----------------------------------------------------------------------+
```

- Full width, `h-14`
- Frosted glass: `bg-background/80 backdrop-blur-xl border-b`
- Sticky top
- Logo: "kova" in `text-lg font-extrabold tracking-tight`
- Nav items: `text-sm font-medium`. Active = `text-foreground`, inactive = `text-muted-foreground`
- CTA button: primary (black) `rounded-lg`
- Mobile: collapses to logo + hamburger. Nav items move to a slide-down sheet.

## 8.2 Candidate Bottom Tabs (Mobile)

```
+----------------------------------------------------------------------+
|  [Search]   [Applications]   [Inbox]   [Matches]   [Profile]        |
+----------------------------------------------------------------------+
```

- Fixed bottom, `h-16`, `bg-background border-t`
- Icons (Lucide) + label below, `text-[10px]`
- Active: `text-primary`, inactive: `text-muted-foreground`
- Max 5 tabs
- Badge on Inbox for unread count

## 8.3 Company Sidebar

```
+-------------------+
|  [Logo] Acme Inc  |
|                   |
|  > Pipeline       |
|    Jobs        6  |
|    Inbox       3  |
|    Activity       |
|    Team           |
|  ──────────────   |
|    Settings       |
+-------------------+
```

- Width: 220px (`--sidebar-width`)
- `bg-background border-r`
- Logo + company name at top
- Nav items: `text-sm py-1.5 px-4`. Icons from Lucide.
- Active: `bg-muted font-medium text-foreground` + `border-r-2 border-primary`
- Inactive: `text-muted-foreground`
- Count badges: `text-[11px] bg-muted rounded px-1.5` (or `bg-primary-50 text-primary` for unread)
- Collapsible: `lg` and up = full, `md` = icon-only (48px), `< md` = hidden
- Workspace switcher at top (if multi-workspace): dropdown under company name

---

# 9. Key Screens — Candidate Side

## 9.1 Homepage (kova.sh)

**Layout:** Centered, no sidebar. Top nav. Hero + search + job listings.

**Sections:**
1. **Frosted top nav**: logo, nav links, sign in / get started
2. **Hero**: Large heading (`text-5xl font-extrabold tracking-tight`), subtitle, stat pill badge above heading
3. **Search bar**: Bordered container with icon + input + search button. Rounded-xl. Subtle shadow.
4. **Filter tags**: Row of bordered pills below search. Hover: indigo border tint.
5. **Job feed**: Stacked job cards, 720px max-width. Each card shows logo, title, company, location, salary, skills, match score, verified badge, time.
6. **Footer**: Minimal. "Powered by open source" + stats.

## 9.2 Job Detail (kova.sh/jobs/...)

**Layout:** Centered, 720px. Expandable from job card (sheet or full page).

**Sections:**
1. **Header**: Company logo (large), job title, company name (linked), location, salary range, remote badge, posted date, match score (large).
2. **Apply bar**: Sticky bottom on mobile, inline on desktop. "Apply with Kova" primary button + "Save" secondary.
3. **Description**: Rich text (markdown rendered). Standard prose styling.
4. **Requirements**: Bulleted list. Skills cross-referenced with candidate profile (matched skills highlighted in indigo).
5. **About company**: Company card with description, funding, size, tech stack.
6. **Similar jobs**: 3 related job cards at bottom.

## 9.3 Candidate Dashboard (kova.sh/dashboard)

**Layout:** Centered, 720px. Top nav.

**Sections:**
1. **Greeting**: "Good morning, Sarah. 6 new matches." Personalized.
2. **Application tracker**: Kanban board (horizontal scroll). Columns: Applied, In Review, Interview, Offer. Cards: company logo, job title, stage time, match score.
3. **Top matches**: Vertical list of new match cards. "View all" link.
4. **Saved jobs**: Compact list. Company + title + date saved.
5. **Profile completeness**: Progress bar + "Add skills to improve matches" CTA.

## 9.4 Candidate Inbox (kova.sh/inbox)

**Layout:** Split-pane at `lg+`, stacked on mobile.

**Left pane**: Thread list. Company name, job title, preview text, unread dot, timestamp. Filters: All / Unread / Companies / System.

**Right pane**: Conversation view. Header (company + job + match score). Message bubbles. System event pills. Compose bar with reply input.

**Mobile**: Thread list full screen. Tap thread → full screen conversation with back arrow.

---

# 10. Key Screens — Company Side

## 10.1 Pipeline (board/admin/pipeline)

**Layout:** Sidebar + full-width kanban.

**Top bar**: "Pipeline" title, job selector dropdown, candidate count, filter button, sort dropdown.

**Kanban**: Horizontal scroll, 5+ columns. Dense cards (name, match score, headline, skills, stage-specific info). Drag-and-drop between columns. "+N more" overflow link per column.

**Click card → Side sheet**: Candidate detail (profile tab, messages tab, activity tab, notes tab, scorecard tab). Quick actions: Advance, Reject, Message.

## 10.2 Inbox (board/admin/inbox)

**Layout:** Sidebar + split-pane (thread list + conversation).

**Thread list**: 320px wide. Unread indicator (indigo dot). Company-side shows candidate name + job + preview + time. Filters.

**Conversation**: Header with candidate name, match score, stage, quick actions. Message bubbles. System events. Compose bar with template picker, attachments, schedule send.

## 10.3 Activity Feed (board/admin/activity)

**Layout:** Sidebar + centered feed (max-width 640px).

**Feed**: Chronological, grouped by day. Each entry: icon (stage change, message, application, AI event), description, timestamp. Filterable by event type.

## 10.4 Jobs Management (board/admin/jobs)

**Layout:** Sidebar + table view.

**Table columns**: Title, Department, Location, Remote, Salary, Applications, Views, Status, Posted Date. Sortable. Filterable.

**Actions**: Create job (modal/page), edit job, archive job, view pipeline for job.

## 10.5 Settings (board/admin/settings)

**Layout:** Sidebar + centered form (max-width 640px).

**Tabs**: Company Profile, Team, License Key, Board Theme, Distribution (visibility controls), Notifications, Integrations.

---

# 11. Interaction & Animation

## 11.1 Principles

| Principle | Implementation |
|-----------|---------------|
| **Fast by default** | All transitions < 200ms. No animation > 300ms except page transitions. |
| **Physics-based** | Use spring animations (Framer Motion `type: "spring"`) for natural feel. |
| **Purposeful** | Animation communicates state change (card moving between columns, modal appearing). Never decorative. |
| **Reducible** | Respect `prefers-reduced-motion`. Disable all non-essential animation when set. |

## 11.2 Specific Animations

| Element | Animation | Duration | Easing |
|---------|----------|----------|--------|
| **Button hover** | `opacity-90` | 100ms | ease-out |
| **Button press** | `scale-[0.98]` | 50ms | ease-in |
| **Card hover** | Border color + shadow (candidate) | 150ms | ease-out |
| **Modal open** | Fade + scale from 95% to 100% | 200ms | spring (stiffness: 300, damping: 30) |
| **Sheet open** | Slide from right (company) / bottom (candidate mobile) | 250ms | spring |
| **Kanban drag** | Card lifts with `shadow-xl`, slight rotation | Continuous | spring |
| **Kanban drop** | Card settles into new position | 200ms | spring |
| **Page transition** | Fade (opacity 0→1) | 150ms | ease-out |
| **Toast appear** | Slide up + fade | 200ms | spring |
| **Toast dismiss** | Slide right + fade | 150ms | ease-in |
| **Skeleton loader** | Shimmer (left-to-right gradient pulse) | 1.5s loop | ease-in-out |
| **Match score counter** | Count up from 0 to final value | 400ms | ease-out (decelerate) |

## 11.3 Loading States

| State | Treatment |
|-------|-----------|
| **Initial page load** | Skeleton screens matching the layout shape. No spinners. |
| **Data fetching** | Skeleton for the specific section being loaded. Rest of page remains interactive. |
| **Form submission** | Button shows spinner icon, disabled state. Input remains visible. |
| **Optimistic update** | UI updates immediately (e.g., stage change). Reverts on error with toast. |
| **Search** | Results appear as they arrive. No loading state if < 200ms. Skeleton if > 200ms. |
| **Empty state** | Illustration (optional) + descriptive text + CTA. "No candidates yet. Share your job listing to start receiving applications." |

---

# 12. Dark Mode

## 12.1 Strategy

- Light-first everywhere. Dark mode available via toggle.
- Toggle location: settings (persistent), also in nav dropdown for quick access.
- Stored in `localStorage`. Checked on page load before paint (avoid flash).
- Applied via `.dark` class on `<html>`.

## 12.2 Dark Mode Tokens

```css
.dark {
  --background: 240 10% 3.9%;            /* #09090b */
  --foreground: 0 0% 98%;                /* #fafafa */
  --muted: 240 3.7% 15.9%;              /* #27272a */
  --muted-foreground: 240 5% 64.9%;     /* #a1a1aa */
  --border: 240 3.7% 15.9%;             /* #27272a */
  --input: 240 3.7% 15.9%;
  --card: 240 10% 3.9%;
  --card-foreground: 0 0% 98%;
  --secondary: 240 3.7% 15.9%;
  --secondary-foreground: 0 0% 98%;
  --accent: 240 3.7% 15.9%;
  --accent-foreground: 0 0% 98%;

  /* Primary adjusts for dark */
  --primary: 238.7 83.5% 66.7%;          /* Same indigo */
  --primary-foreground: 0 0% 100%;
  --ring: 238.7 83.5% 66.7%;

  /* Semantic colors lighten slightly */
  --success: 160 84% 45%;
  --success-bg: 160 40% 15%;
  --warning: 38 92% 55%;
  --warning-bg: 38 40% 15%;
  --error: 0 84% 65%;
  --error-bg: 0 40% 15%;
}
```

## 12.3 Dark Mode Rules

- Backgrounds go dark (not inverted — carefully chosen dark zinc scale)
- Borders lighten slightly for visibility
- Shadows change from dark-on-light to subtle glow (or removed)
- Primary indigo stays the same (high contrast on both backgrounds)
- Match score badges: `bg-primary-900 text-primary-300` in dark mode
- Images: no filter. Company logos displayed as-is.
- Frosted glass nav: `bg-background/80 backdrop-blur-xl` works in both modes

---

# 13. Responsive & Mobile

## 13.1 Breakpoint Behavior

| Breakpoint | Candidate Side | Company Side |
|-----------|---------------|-------------|
| **< 640px (mobile)** | Single column. Bottom tab bar. Search full-width. Job cards stack. | Full-screen overlay for nav. Kanban horizontal scroll with snap. |
| **640-768px** | Same as mobile, wider cards. | Same as mobile. |
| **768-1024px** | Two-column where useful (matches sidebar). No bottom tabs. | Sidebar icon-only (48px). Content fluid. |
| **1024-1280px** | Full layout. 720px content. | Full sidebar (220px). Content fluid. |
| **> 1280px** | Same, more whitespace. | Same, wider kanban columns. |

## 13.2 Touch Targets

- Minimum touch target: 44x44px (WCAG)
- Buttons on mobile: full-width or minimum 44px height
- Kanban cards: minimum 48px height for comfortable dragging
- Links in body text: adequate line-height (24px) to prevent mis-taps

## 13.3 Mobile-Specific Patterns

| Pattern | Implementation |
|---------|---------------|
| **Pull to refresh** | On job feed and inbox. Native-feeling pull animation. |
| **Swipe actions** | Candidate tracker: swipe right on card = quick apply, swipe left = dismiss. Company pipeline: swipe right = advance, left = reject. |
| **Bottom sheet** | All modals become bottom sheets on mobile. Draggable handle at top. |
| **Search** | Full-screen search overlay on tap. Keyboard auto-opens. Recent searches shown. |
| **Sticky apply button** | Job detail page: "Apply" button sticks to bottom of screen. |

## 13.4 Performance Targets

| Metric | Target |
|--------|--------|
| First Contentful Paint | < 1.5s on 3G |
| Largest Contentful Paint | < 2.5s on 3G |
| Time to Interactive | < 3.5s on 3G |
| Cumulative Layout Shift | < 0.1 |
| Lighthouse Performance | > 90 |
| Initial JS bundle | < 150KB gzipped |

---

# 14. Iconography

## 14.1 Icon System

**Library**: Lucide Icons (open-source, consistent with shadcn ecosystem).

**Sizes:**
| Context | Size |
|---------|------|
| Inline with text | 16px |
| Button icon | 16px (sm), 18px (md), 20px (lg) |
| Nav items | 18px |
| Empty states | 48px |
| Feature highlights | 24px |

**Style**: Stroke-based, 2px stroke width, `currentColor`. Never filled unless specifically needed (e.g., a "star" filled = saved).

**Key icons:**

| Concept | Icon |
|---------|------|
| Search | `Search` |
| Jobs | `Briefcase` |
| Pipeline | `LayoutGrid` (or `Kanban`) |
| Inbox | `Mail` |
| Activity | `Activity` |
| Team | `Users` |
| Settings | `Settings` |
| Profile | `User` |
| Companies | `Building2` |
| Remote | `Globe` |
| Salary | `DollarSign` |
| Match score | `Zap` |
| Verified | `BadgeCheck` |
| Applied | `Send` |
| Interview | `Calendar` |
| Offer | `Gift` |
| Hired | `PartyPopper` |
| Rejected | `XCircle` |
| Filter | `SlidersHorizontal` |
| Sort | `ArrowUpDown` |
| More actions | `MoreHorizontal` |
| External link | `ExternalLink` |
| Copy | `Copy` |
| Edit | `Pencil` |
| Delete | `Trash2` |
| Close | `X` |
| Back | `ArrowLeft` |
| Chevron | `ChevronRight` |

---

# 15. Implementation Notes

## 15.1 shadcn/ui Setup

```bash
# Initialize shadcn in a Next.js app
npx shadcn@latest init

# Add components as needed
npx shadcn@latest add button card input select dialog sheet
npx shadcn@latest add sonner dropdown-menu avatar badge
npx shadcn@latest add table tabs tooltip command
```

shadcn components live in `packages/ui/components/` and are shared across all Next.js apps.

## 15.2 Theme Configuration (tailwind.config)

```js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', ...defaultTheme.fontFamily.sans],
        mono: ['Geist Mono', ...defaultTheme.fontFamily.mono],
      },
      colors: {
        // All colors reference CSS variables for theme switching
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
          50: 'hsl(var(--primary-50))',
          // ... full scale
        },
        // ... semantic colors
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
      },
    },
  },
}
```

## 15.3 Mode Application

```tsx
// In each app's root layout:

// Candidate app (apps/web)
<html className="kova-candidate">

// Company apps (apps/board, apps/cloud, apps/admin)
<html className="kova-company">

// Dark mode toggle adds/removes .dark on <html>
```

## 15.4 Shared Component Package

All UI components live in `packages/ui/`:
```
packages/ui/
  components/
    button.tsx
    card.tsx
    input.tsx
    badge.tsx
    kanban/
      board.tsx
      column.tsx
      card.tsx
    inbox/
      thread-list.tsx
      conversation.tsx
      message-bubble.tsx
    job-card.tsx
    match-score.tsx
    stage-badge.tsx
    ...
  lib/
    utils.ts         (cn() helper, etc.)
  styles/
    globals.css      (token definitions)
    candidate.css    (candidate overrides)
    company.css      (company overrides)
    dark.css         (dark mode overrides)
```

## 15.5 File Naming Convention

- Components: `PascalCase.tsx` (e.g., `JobCard.tsx`, `MatchScore.tsx`)
- Styles: `kebab-case.css`
- Hooks: `use-kebab-case.ts` (e.g., `use-dark-mode.ts`)
- Utils: `kebab-case.ts`
