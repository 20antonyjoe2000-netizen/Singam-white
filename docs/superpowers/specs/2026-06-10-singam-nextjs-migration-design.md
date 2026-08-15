# Singam Academy — Next.js Migration Design

**Date:** 2026-06-10  
**Status:** Approved  
**Source:** `stitch/code.html` + `stitch/DESIGN.md`  
**Deploy target:** Vercel via GitHub

---

## 1. Objective

Migrate the existing Singam Academy HTML landing page to a production-ready Next.js 15 app using the specified tech stack. Single landing page (`/`). No new features — faithful migration of existing design and content.

---

## 2. Tech Stack

| Layer | Tech | Version |
|---|---|---|
| Framework | Next.js App Router | 15.5.19 |
| Runtime | React | 19.1.0 |
| Language | TypeScript | ^5 |
| Styling | Tailwind CSS | v3.4 |
| Dev bundler | Turbopack | built-in |
| UI primitives | @base-ui/react via shadcn | ^1.5 |
| UI utils | shadcn/ui | ^4.10 |
| Icons | lucide-react | ^1.17 |
| Class utils | clsx + tailwind-merge + cva | latest |
| Animation | tw-animate-css + tailwindcss-animate | latest |
| Linting | ESLint | ^9 |

---

## 3. Project Structure

```
stitch/                          ← replaces existing stitch/ directory
├── app/
│   ├── layout.tsx               # root layout: Inter font, metadata, global styles
│   ├── page.tsx                 # assembles all section components
│   ├── globals.css              # @tailwind directives + glass-nav utility
│   └── actions/
│       └── apply.ts             # Server Action: validate → log → return {success|error}
├── components/
│   ├── ui/                      # shadcn primitives
│   │   ├── button.tsx           # cva: primary | secondary | ghost variants
│   │   ├── card.tsx             # surface-container-low, 32px radius, card-hover
│   │   └── input.tsx            # grey surface, black focus ring
│   └── sections/
│       ├── nav.tsx              # fixed glass nav, logo, links, CTA button
│       ├── hero.tsx             # full-height image + headline + 2 CTAs
│       ├── principles.tsx       # 3-card bento grid
│       ├── full-width-banner.tsx# parallax greyscale image + overlay text
│       ├── pricing.tsx          # 3-tier pricing cards ($199/$349/$599)
│       ├── gallery.tsx          # image + stats (400+ PBs, 12 podiums)
│       ├── cta-form.tsx         # "use client" — useActionState + Server Action
│       └── footer.tsx           # logo, copyright, nav links
├── public/
│   └── photos/                  # local images copied from ../Photo/
│       ├── *.webp               # athlete/event photos
│       └── *.png                # generated images
├── lib/
│   └── utils.ts                 # cn() = clsx + twMerge
├── tailwind.config.ts           # Aether Luxe design tokens
├── next.config.ts               # no external image domains (all local)
├── tsconfig.json
├── package.json
└── .eslintrc / eslint.config.mjs
```

---

## 4. Design Tokens (Tailwind Config)

All tokens sourced directly from `stitch/DESIGN.md` frontmatter:

- **Colors:** Full Aether Luxe palette (`primary: #000000`, `surface: #faf8fe`, etc.)
- **Typography:** Inter, mapped as `fontSize` tokens with lineHeight/letterSpacing/fontWeight
- **Spacing:** 8px base grid (`xs: 4px` → `xxl: 120px`, `container-max: 1440px`)
- **Border radius:** `sm: 0.25rem` → `full: 9999px`, `card: 32px`

---

## 5. Component Architecture

### Server Components (default)
All section components are React Server Components. No client-side JS except where required.

### Client Components
- `cta-form.tsx` — `"use client"` for React 19 `useActionState` pending/error state

### UI Primitives (shadcn/cva)

**Button** variants:
```ts
primary:   bg-primary text-on-primary rounded-full
secondary: bg-surface-container-low text-primary rounded-full
ghost:     text-[#0071E3] no background
```

**Card:** `bg-surface-container-low rounded-card p-lg card-hover`

**Input/Select:** `bg-surface-container-low rounded-xl focus:ring-2 focus:ring-black`

### Icons
Replace Material Symbols with `lucide-react` equivalents:
- `schedule` → `Clock`
- `energy` → `Zap`
- `analytics` → `BarChart2`
- `check` → `Check`

---

## 6. Server Action: apply.ts

```ts
"use server"

export type ApplyState = {
  success?: boolean
  error?: string
  fieldErrors?: { name?: string; email?: string }
}

export async function applyAction(
  _prev: ApplyState,
  formData: FormData
): Promise<ApplyState> {
  const name = formData.get("name")?.toString().trim()
  const email = formData.get("email")?.toString().trim()
  const goal = formData.get("goal")?.toString()

  if (!name) return { fieldErrors: { name: "Name is required" } }
  if (!email || !email.includes("@")) return { fieldErrors: { email: "Valid email required" } }

  console.log("New application:", { name, email, goal })
  // TODO: wire Resend/DB here
  return { success: true }
}
```

`cta-form.tsx` uses `useActionState(applyAction, {})` to drive pending spinner, field errors, and success message.

---

## 7. Images

- All `Photo/*.webp` and `Photo/*.png` copied to `public/photos/`
- **Hero** → `563078644_18317029069244543_4058199573077167125_n.webp` (Delhi Half Marathon intense race action — fits "Elite Performance" tone)
- **Full-width banner** → `581298331_18322985206244543_2709068831253750549_n.webp` (road running, palm trees — grayscale + overlay looks premium)
- **Gallery** → `604344481_18326351719244543_6720992223840369289_n.webp` (Tata Steel World 25K medal finish — perfect for "Proof of Concept" stats section)
- Remaining photos (`530689059`, `530695276`, `530836487`, `573087803`, `581521707`, Gemini PNG) available in `public/photos/` for future use
- All via `next/image` with `fill` + `sizes` prop for responsive optimization
- `next.config.ts`: no external domains (all local) — `images: {}` default

---

## 8. Animations

- Replace vanilla `IntersectionObserver` scroll-reveal with `tw-animate-css` classes
- `animate-fade-up` on section wrappers
- CSS transitions preserved: `card-hover` lift (0.4s cubic-bezier), nav backdrop-filter
- `glass-nav` defined in `globals.css` as `@layer utilities`

---

## 9. Vercel Deployment

- Push `stitch/` as repo root (or configure Vercel root directory to `stitch/`)
- Server Action deploys as Vercel Serverless Function automatically
- `next/image` uses Vercel Image Optimization CDN — no extra config
- `NEXT_PUBLIC_*` env vars: none needed for current scope
- Future: add `RESEND_API_KEY` secret in Vercel dashboard when wiring email

---

## 10. Out of Scope

- Multiple pages/routes (only `/`)
- Email delivery (Server Action logs only — add Resend later)
- Auth, database, CMS
- Dark mode (Aether Luxe is light-only)
- Animations beyond scroll-reveal and card-hover
