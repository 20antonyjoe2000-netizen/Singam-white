# Singam Academy Next.js Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Migrate the Singam Academy HTML landing page to a production-ready Next.js 15.5.19 app deployable on Vercel via GitHub.

**Architecture:** Single landing page (`/`) using App Router. Eight React Server Components + one Client Component (CTAForm with React 19 `useActionState`). Three shared UI primitives (Button, Card, Input) built with `cva`. Server Action handles form validation and logs submissions.

**Tech Stack:** Next.js 15.5.19, React 19.1.0, TypeScript 5, Tailwind CSS 3.4, lucide-react, cva, clsx, tailwind-merge, tailwindcss-animate, tw-animate-css, @base-ui-components/react, ESLint 9, Vitest (Server Action only)

---

## File Map

| Path | Action | Purpose |
|---|---|---|
| `stitch/` | Clear → scaffold | Next.js project root |
| `stitch/tailwind.config.ts` | Create | Aether Luxe design tokens |
| `stitch/postcss.config.mjs` | Create | Tailwind v3 postcss pipeline |
| `stitch/vitest.config.ts` | Create | Vitest config for Server Action tests |
| `stitch/app/globals.css` | Replace | Tailwind directives + glass-nav + card-hover |
| `stitch/app/layout.tsx` | Replace | Root layout: Inter font, metadata |
| `stitch/app/page.tsx` | Replace | Assembles all section components |
| `stitch/app/actions/apply.ts` | Create | Server Action: validate + log submission |
| `stitch/components/ui/button.tsx` | Create | cva variants: primary, secondary, ghost |
| `stitch/components/ui/card.tsx` | Create | Surface card wrapper |
| `stitch/components/ui/input.tsx` | Create | Styled input wrapper |
| `stitch/components/sections/nav.tsx` | Create | Fixed glass navigation bar |
| `stitch/components/sections/hero.tsx` | Create | Full-height hero image + CTAs |
| `stitch/components/sections/principles.tsx` | Create | 3-card bento grid |
| `stitch/components/sections/full-width-banner.tsx` | Create | Parallax greyscale banner |
| `stitch/components/sections/pricing.tsx` | Create | 3-tier pricing cards |
| `stitch/components/sections/gallery.tsx` | Create | Image + stats section |
| `stitch/components/sections/cta-form.tsx` | Create | "use client" form with useActionState |
| `stitch/components/sections/footer.tsx` | Create | Footer with links |
| `stitch/lib/utils.ts` | Create | cn() = clsx + twMerge |
| `stitch/__tests__/apply.test.ts` | Create | Vitest unit tests for Server Action |
| `stitch/next.config.ts` | Replace | No external image domains |
| `stitch/public/photos/` | Copy | All images from `../Photo/` |
| `singamwhite/reference/` | Create | Preserved code.html + screen.png |

---

### Task 1: Preserve reference files and scaffold Next.js project

**Files:**
- Create: `singamwhite/reference/code.html`, `singamwhite/reference/screen.png`
- Create: `stitch/` (scaffolded Next.js project)

- [ ] **Step 1: Preserve original files**

```bash
mkdir -p /home/joe/App/singamwhite/reference
cp /home/joe/App/singamwhite/stitch/code.html /home/joe/App/singamwhite/reference/
cp /home/joe/App/singamwhite/stitch/screen.png /home/joe/App/singamwhite/reference/
rm -rf /home/joe/App/singamwhite/stitch
```

- [ ] **Step 2: Scaffold Next.js app (no Tailwind — we install v3.4 manually)**

Run from `/home/joe/App/singamwhite`:
```bash
npx create-next-app@15.5.19 stitch \
  --typescript \
  --no-tailwind \
  --eslint \
  --app \
  --turbopack \
  --no-src-dir \
  --import-alias "@/*" \
  --no-git
```

Expected: `stitch/` created with `package.json`, `next.config.ts`, `tsconfig.json`, `eslint.config.mjs`, `app/`, `public/`.

- [ ] **Step 3: Verify scaffold**

```bash
cd /home/joe/App/singamwhite/stitch && ls
```

Expected output includes: `app  node_modules  package.json  next.config.ts  tsconfig.json  eslint.config.mjs  public`

- [ ] **Step 4: Commit scaffold**

```bash
cd /home/joe/App/singamwhite/stitch
git init
git add .
git commit -m "chore: scaffold Next.js 15 app"
```

---

### Task 2: Install dependencies

**Files:**
- Modify: `stitch/package.json`

- [ ] **Step 1: Install Tailwind CSS v3.4 + postcss**

```bash
cd /home/joe/App/singamwhite/stitch
npm install -D tailwindcss@^3.4 postcss autoprefixer
```

- [ ] **Step 2: Verify Tailwind version is 3.x (not 4)**

```bash
npx tailwindcss --version
```

Expected: `3.4.x` — if it prints `4.x`, run `npm install -D tailwindcss@3.4.17 postcss autoprefixer` with the explicit patch version.

- [ ] **Step 3: Install animation packages**

```bash
npm install -D tailwindcss-animate
npm install tw-animate-css
```

- [ ] **Step 4: Install UI and utility packages**

```bash
npm install class-variance-authority clsx tailwind-merge lucide-react @base-ui-components/react
```

- [ ] **Step 5: Install Vitest**

```bash
npm install -D vitest @vitest/coverage-v8
```

- [ ] **Step 6: Add test script to package.json**

Open `stitch/package.json` and add `"test": "vitest run"` to the `scripts` section:

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "vitest run"
  }
}
```

- [ ] **Step 7: Commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add package.json package-lock.json
git commit -m "chore: install tailwind v3, cva, lucide, vitest"
```

---

### Task 3: Tailwind config with Aether Luxe design tokens

**Files:**
- Create: `stitch/tailwind.config.ts`
- Create: `stitch/postcss.config.mjs`

- [ ] **Step 1: Generate base Tailwind config**

```bash
cd /home/joe/App/singamwhite/stitch
npx tailwindcss init --ts -p
```

Expected: creates `tailwind.config.ts` and `postcss.config.js` (rename postcss below).

- [ ] **Step 2: Replace postcss config with ESM version**

Delete `postcss.config.js` and create `postcss.config.mjs`:

```bash
rm /home/joe/App/singamwhite/stitch/postcss.config.js
```

Create `stitch/postcss.config.mjs`:

```js
const config = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}

export default config
```

- [ ] **Step 3: Replace tailwind.config.ts with Aether Luxe tokens**

Replace entire `stitch/tailwind.config.ts`:

```ts
import type { Config } from "tailwindcss"
import animate from "tailwindcss-animate"

const config: Config = {
  darkMode: "class",
  content: [
    "./app/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        "surface": "#faf8fe",
        "surface-dim": "#dad9df",
        "surface-bright": "#faf8fe",
        "surface-container-lowest": "#ffffff",
        "surface-container-low": "#f4f3f8",
        "surface-container": "#eeedf3",
        "surface-container-high": "#e9e7ed",
        "surface-container-highest": "#e3e2e7",
        "on-surface": "#1a1b1f",
        "on-surface-variant": "#4c4546",
        "inverse-surface": "#2f3034",
        "inverse-on-surface": "#f1f0f5",
        "outline": "#7e7576",
        "outline-variant": "#cfc4c5",
        "surface-tint": "#5e5e5e",
        "primary": "#000000",
        "on-primary": "#ffffff",
        "primary-container": "#1b1b1b",
        "on-primary-container": "#848484",
        "inverse-primary": "#c6c6c6",
        "secondary": "#5d5e60",
        "on-secondary": "#ffffff",
        "secondary-container": "#dfdfe1",
        "on-secondary-container": "#616365",
        "tertiary": "#000000",
        "on-tertiary": "#ffffff",
        "tertiary-container": "#001b3f",
        "on-tertiary-container": "#2b82f4",
        "error": "#ba1a1a",
        "on-error": "#ffffff",
        "error-container": "#ffdad6",
        "on-error-container": "#93000a",
        "primary-fixed": "#e2e2e2",
        "primary-fixed-dim": "#c6c6c6",
        "on-primary-fixed": "#1b1b1b",
        "on-primary-fixed-variant": "#474747",
        "secondary-fixed": "#e2e2e4",
        "secondary-fixed-dim": "#c6c6c8",
        "on-secondary-fixed": "#1a1c1d",
        "on-secondary-fixed-variant": "#454749",
        "tertiary-fixed": "#d7e2ff",
        "tertiary-fixed-dim": "#abc7ff",
        "on-tertiary-fixed": "#001b3f",
        "on-tertiary-fixed-variant": "#00458f",
        "background": "#faf8fe",
        "on-background": "#1a1b1f",
        "surface-variant": "#e3e2e7",
      },
      borderRadius: {
        sm: "0.25rem",
        DEFAULT: "0.5rem",
        md: "0.75rem",
        lg: "1rem",
        xl: "1.5rem",
        full: "9999px",
        card: "32px",
      },
      spacing: {
        base: "8px",
        xs: "4px",
        sm: "12px",
        md: "24px",
        lg: "48px",
        xl: "80px",
        xxl: "120px",
        "container-max": "1440px",
        gutter: "32px",
        "margin-mobile": "20px",
      },
      maxWidth: {
        "container-max": "1440px",
      },
      fontFamily: {
        "display-lg": ["Inter", "sans-serif"],
        "display-sm": ["Inter", "sans-serif"],
        "headline-lg": ["Inter", "sans-serif"],
        "headline-lg-mobile": ["Inter", "sans-serif"],
        "body-lg": ["Inter", "sans-serif"],
        "body-md": ["Inter", "sans-serif"],
        "label-md": ["Inter", "sans-serif"],
        "label-sm": ["Inter", "sans-serif"],
      },
      fontSize: {
        "display-lg": ["64px", { lineHeight: "1.1", letterSpacing: "-0.02em", fontWeight: "600" }],
        "display-sm": ["48px", { lineHeight: "1.1", letterSpacing: "-0.02em", fontWeight: "600" }],
        "headline-lg": ["32px", { lineHeight: "1.2", letterSpacing: "-0.01em", fontWeight: "600" }],
        "headline-lg-mobile": ["24px", { lineHeight: "1.2", letterSpacing: "-0.01em", fontWeight: "600" }],
        "body-lg": ["18px", { lineHeight: "1.6", letterSpacing: "0", fontWeight: "400" }],
        "body-md": ["16px", { lineHeight: "1.6", letterSpacing: "0", fontWeight: "400" }],
        "label-md": ["14px", { lineHeight: "1.2", letterSpacing: "0.05em", fontWeight: "500" }],
        "label-sm": ["12px", { lineHeight: "1.2", letterSpacing: "0.02em", fontWeight: "500" }],
      },
    },
  },
  plugins: [animate],
}

export default config
```

- [ ] **Step 4: Commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add tailwind.config.ts postcss.config.mjs
git commit -m "feat: add Aether Luxe design tokens to Tailwind config"
```

---

### Task 4: globals.css and lib/utils.ts

**Files:**
- Replace: `stitch/app/globals.css`
- Create: `stitch/lib/utils.ts`

- [ ] **Step 1: Replace globals.css**

Note: `tw-animate-css` must be imported in `layout.tsx` as a JS import (not `@import` in CSS) — Next.js doesn't resolve `node_modules` CSS `@import` without `postcss-import`. The import is added in Task 17.

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    background-color: #ffffff;
    color: #1a1b1f;
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
  }
  ::selection {
    background: #000000;
    color: #ffffff;
  }
}

@layer utilities {
  .glass-nav {
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
  }
  .card-hover {
    transition: transform 0.4s cubic-bezier(0.2, 0, 0, 1),
      box-shadow 0.4s cubic-bezier(0.2, 0, 0, 1);
  }
  .card-hover:hover {
    transform: translateY(-8px);
    box-shadow: 0px 10px 40px rgba(0, 0, 0, 0.04);
  }
}
```

- [ ] **Step 2: Create lib/utils.ts**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/lib
```

Create `stitch/lib/utils.ts`:

```ts
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

- [ ] **Step 3: Verify types compile**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 4: Commit**

```bash
git add app/globals.css lib/utils.ts
git commit -m "feat: add globals.css and cn utility"
```

---

### Task 5: Copy images to public/photos

**Files:**
- Create: `stitch/public/photos/*.webp`, `stitch/public/photos/*.png`

- [ ] **Step 1: Copy all images**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/public/photos
cp /home/joe/App/singamwhite/Photo/* /home/joe/App/singamwhite/stitch/public/photos/
```

- [ ] **Step 2: Verify files copied**

```bash
ls /home/joe/App/singamwhite/stitch/public/photos/
```

Expected: 8 `.webp` files + 1 `.png` file listed.

- [ ] **Step 3: Commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add public/photos/
git commit -m "feat: add local athlete photos to public/photos"
```

---

### Task 6: Button UI primitive

**Files:**
- Create: `stitch/components/ui/button.tsx`

- [ ] **Step 1: Write a failing type test**

Create `stitch/__tests__/button.typecheck.tsx`:

```tsx
import { Button } from "@/components/ui/button"

// These lines will fail with TS error until button.tsx exists:
const _a = <Button variant="primary">Click</Button>
const _b = <Button variant="secondary" size="full">Click</Button>
const _c = <Button variant="ghost">Click</Button>
```

- [ ] **Step 2: Run tsc to confirm it fails**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit 2>&1 | head -5
```

Expected: error about missing module `@/components/ui/button`.

- [ ] **Step 3: Create the Button component**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/components/ui
```

Create `stitch/components/ui/button.tsx`:

```tsx
import { cva, type VariantProps } from "class-variance-authority"
import { ButtonHTMLAttributes } from "react"
import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center justify-center font-label-md text-label-md uppercase tracking-widest rounded-full transition-all active:scale-95 duration-200 cursor-pointer disabled:opacity-60 disabled:cursor-not-allowed",
  {
    variants: {
      variant: {
        primary: "bg-primary text-on-primary hover:opacity-90",
        secondary: "bg-surface-container-low text-primary hover:bg-surface-container-highest",
        ghost: "text-[#0071E3] hover:opacity-80",
      },
      size: {
        default: "px-xl py-md",
        sm: "px-md py-sm",
        full: "w-full py-md",
      },
    },
    defaultVariants: {
      variant: "primary",
      size: "default",
    },
  }
)

interface ButtonProps
  extends ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```

- [ ] **Step 4: Run tsc to confirm it passes**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 5: Delete the type test file (it served its purpose)**

```bash
rm /home/joe/App/singamwhite/stitch/__tests__/button.typecheck.tsx
```

- [ ] **Step 6: Commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add components/ui/button.tsx
git commit -m "feat: add Button UI primitive with cva variants"
```

---

### Task 7: Card and Input UI primitives

**Files:**
- Create: `stitch/components/ui/card.tsx`
- Create: `stitch/components/ui/input.tsx`

- [ ] **Step 1: Create Card component**

Create `stitch/components/ui/card.tsx`:

```tsx
import { HTMLAttributes } from "react"
import { cn } from "@/lib/utils"

interface CardProps extends HTMLAttributes<HTMLDivElement> {}

export function Card({ className, ...props }: CardProps) {
  return (
    <div
      className={cn("bg-surface-container-low rounded-card p-lg card-hover", className)}
      {...props}
    />
  )
}
```

- [ ] **Step 2: Create Input component**

Create `stitch/components/ui/input.tsx`:

```tsx
import { InputHTMLAttributes } from "react"
import { cn } from "@/lib/utils"

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {}

export function Input({ className, ...props }: InputProps) {
  return (
    <input
      className={cn(
        "bg-surface-container-low border-none rounded-xl p-md focus:ring-2 focus:ring-black focus:bg-white transition-all outline-none w-full",
        className
      )}
      {...props}
    />
  )
}
```

- [ ] **Step 3: Verify types**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 4: Commit**

```bash
git add components/ui/card.tsx components/ui/input.tsx
git commit -m "feat: add Card and Input UI primitives"
```

---

### Task 8: Server Action with Vitest TDD

**Files:**
- Create: `stitch/vitest.config.ts`
- Create: `stitch/__tests__/apply.test.ts`
- Create: `stitch/app/actions/apply.ts`

- [ ] **Step 1: Create vitest.config.ts**

Create `stitch/vitest.config.ts`:

```ts
import { defineConfig } from "vitest/config"
import path from "path"

export default defineConfig({
  test: {
    environment: "node",
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "."),
    },
  },
})
```

- [ ] **Step 2: Write failing tests**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/__tests__
```

Create `stitch/__tests__/apply.test.ts`:

```ts
import { describe, it, expect } from "vitest"
import { applyAction } from "@/app/actions/apply"

function makeFormData(data: Record<string, string>): FormData {
  const fd = new FormData()
  Object.entries(data).forEach(([k, v]) => fd.append(k, v))
  return fd
}

describe("applyAction", () => {
  it("returns name field error when name is empty", async () => {
    const result = await applyAction(
      {},
      makeFormData({ name: "", email: "a@b.com", goal: "Sub-3 Marathon" })
    )
    expect(result.fieldErrors?.name).toBe("Name is required")
  })

  it("returns email field error when email has no @", async () => {
    const result = await applyAction(
      {},
      makeFormData({ name: "Sivabalan", email: "notanemail", goal: "Sub-3 Marathon" })
    )
    expect(result.fieldErrors?.email).toBe("Valid email required")
  })

  it("returns success for valid name and email", async () => {
    const result = await applyAction(
      {},
      makeFormData({ name: "Sivabalan", email: "siva@singam.com", goal: "Sub-3 Marathon" })
    )
    expect(result.success).toBe(true)
  })
})
```

- [ ] **Step 3: Run tests to confirm they fail**

```bash
cd /home/joe/App/singamwhite/stitch && npm test
```

Expected: FAIL — `Cannot find module '@/app/actions/apply'`

- [ ] **Step 4: Create the Server Action**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/app/actions
```

Create `stitch/app/actions/apply.ts`:

```ts
"use server"

export type ApplyState = {
  success?: boolean
  error?: string
  fieldErrors?: {
    name?: string
    email?: string
  }
}

export async function applyAction(
  _prev: ApplyState,
  formData: FormData
): Promise<ApplyState> {
  const name = formData.get("name")?.toString().trim() ?? ""
  const email = formData.get("email")?.toString().trim() ?? ""
  const goal = formData.get("goal")?.toString() ?? ""

  if (!name) return { fieldErrors: { name: "Name is required" } }
  if (!email || !email.includes("@")) {
    return { fieldErrors: { email: "Valid email required" } }
  }

  console.log("New application:", { name, email, goal })
  return { success: true }
}
```

- [ ] **Step 5: Run tests to confirm they pass**

```bash
cd /home/joe/App/singamwhite/stitch && npm test
```

Expected:
```
✓ applyAction > returns name field error when name is empty
✓ applyAction > returns email field error when email has no @
✓ applyAction > returns success for valid name and email

Test Files  1 passed (1)
Tests  3 passed (3)
```

- [ ] **Step 6: Commit**

```bash
git add vitest.config.ts __tests__/apply.test.ts app/actions/apply.ts
git commit -m "feat: add apply Server Action with Vitest tests"
```

---

### Task 9: Nav section

**Files:**
- Create: `stitch/components/sections/nav.tsx`

- [ ] **Step 1: Create nav.tsx**

```bash
mkdir -p /home/joe/App/singamwhite/stitch/components/sections
```

Create `stitch/components/sections/nav.tsx`:

```tsx
import { Button } from "@/components/ui/button"

export function Nav() {
  return (
    <nav className="fixed top-0 w-full z-50 glass-nav bg-surface/80">
      <div className="max-w-container-max mx-auto px-lg py-md flex justify-between items-center">
        <div className="text-body-lg font-black tracking-tighter text-primary">
          SINGAM ACADEMY
        </div>
        <div className="hidden md:flex gap-lg items-center">
          <a
            className="font-label-md text-label-md uppercase tracking-widest text-primary font-bold border-b-2 border-primary pb-1"
            href="#"
          >
            Programs
          </a>
          {["Trainers", "Facilities", "Journal"].map((link) => (
            <a
              key={link}
              className="font-label-md text-label-md uppercase tracking-widest text-secondary hover:text-primary transition-colors"
              href="#"
            >
              {link}
            </a>
          ))}
        </div>
        <Button variant="primary" size="sm">
          Join Elite
        </Button>
      </div>
    </nav>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/nav.tsx
git commit -m "feat: add Nav section component"
```

---

### Task 10: Hero section

**Files:**
- Create: `stitch/components/sections/hero.tsx`

- [ ] **Step 1: Create hero.tsx**

Create `stitch/components/sections/hero.tsx`:

```tsx
import Image from "next/image"
import { Button } from "@/components/ui/button"

export function Hero() {
  return (
    <section className="pt-xxl px-margin-mobile md:px-xl min-h-screen flex flex-col items-center justify-center text-center">
      <div className="max-w-[1000px] w-full mb-lg overflow-hidden rounded-card relative group">
        <Image
          src="/photos/563078644_18317029069244543_4058199573077167125_n.webp"
          alt="Elite performance coach Sivabalan Elango racing at Delhi Half Marathon"
          width={1000}
          height={700}
          className="w-full h-[70vh] object-cover transition-transform duration-700 group-hover:scale-105"
          priority
        />
        <div className="absolute inset-0 bg-gradient-to-t from-black/20 to-transparent" />
      </div>
      <div className="max-w-4xl px-md">
        <h1 className="font-display-lg text-display-lg mb-md leading-tight">
          Pain is temporary.{" "}
          <br className="hidden md:block" />
          Finishing isn&apos;t.
        </h1>
        <p className="font-body-lg text-body-lg text-secondary max-w-2xl mx-auto mb-lg">
          A data-driven performance sanctuary designed for those who refuse to
          compromise. We specialize in transforming raw effort into elite results
          through science, grit, and discipline.
        </p>
        <div className="flex flex-col md:flex-row gap-sm justify-center">
          <Button variant="primary">Start Your Journey</Button>
          <Button variant="secondary">View Curriculum</Button>
        </div>
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/hero.tsx
git commit -m "feat: add Hero section with local image"
```

---

### Task 11: Principles section

**Files:**
- Create: `stitch/components/sections/principles.tsx`

- [ ] **Step 1: Create principles.tsx**

Create `stitch/components/sections/principles.tsx`:

```tsx
import { Clock, Zap, BarChart2 } from "lucide-react"
import type { LucideIcon } from "lucide-react"
import { Card } from "@/components/ui/card"

const principles: Array<{ Icon: LucideIcon; title: string; body: string }> = [
  {
    Icon: Clock,
    title: "Built around your life",
    body: "Customized periodization that flows with your career, family, and travel. No excuses, just adaptation.",
  },
  {
    Icon: Zap,
    title: "Recovery is training",
    body: "Sophisticated protocols including mobility work and sleep optimization are non-negotiable pillars of our strategy.",
  },
  {
    Icon: BarChart2,
    title: "Metrics over moods",
    body: "Every session is tracked, every physiological marker measured. We don't guess; we know your capacity.",
  },
]

export function Principles() {
  return (
    <section className="py-xxl px-margin-mobile md:px-xl max-w-container-max mx-auto">
      <div className="mb-xl">
        <span className="font-label-md text-label-md uppercase tracking-widest text-secondary">
          The Singam Way
        </span>
        <h2 className="font-display-sm text-display-sm mt-sm">
          Built for the obsessive.
        </h2>
      </div>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-md">
        {principles.map(({ Icon, title, body }) => (
          <Card key={title} className="flex flex-col justify-between h-80">
            <Icon className="w-9 h-9" strokeWidth={1.5} />
            <div>
              <h3 className="font-headline-lg text-headline-lg mb-sm">{title}</h3>
              <p className="text-secondary">{body}</p>
            </div>
          </Card>
        ))}
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/principles.tsx
git commit -m "feat: add Principles bento grid section"
```

---

### Task 12: Full-Width Banner section

**Files:**
- Create: `stitch/components/sections/full-width-banner.tsx`

- [ ] **Step 1: Create full-width-banner.tsx**

Create `stitch/components/sections/full-width-banner.tsx`:

```tsx
export function FullWidthBanner() {
  return (
    <section className="relative h-[80vh] w-full overflow-hidden flex items-center justify-center">
      <div
        className="absolute inset-0 bg-fixed bg-center bg-cover grayscale brightness-75"
        style={{
          backgroundImage:
            "url('/photos/581298331_18322985206244543_2709068831253750549_n.webp')",
        }}
      />
      <div className="relative z-10 text-center text-white px-md">
        <h2 className="font-display-lg text-display-lg mb-md">
          Transcend your limits.
        </h2>
        <p className="font-body-lg text-body-lg max-w-xl mx-auto opacity-90">
          Join the elite athletes of Singam Academy on the roads and in the
          facility.
        </p>
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/full-width-banner.tsx
git commit -m "feat: add FullWidthBanner section"
```

---

### Task 13: Pricing section

**Files:**
- Create: `stitch/components/sections/pricing.tsx`

- [ ] **Step 1: Create pricing.tsx**

Create `stitch/components/sections/pricing.tsx`:

```tsx
import { Check } from "lucide-react"
import { Button } from "@/components/ui/button"
import { cn } from "@/lib/utils"

const plans = [
  {
    name: "Foundational",
    tagline: "Precision programmed workouts.",
    price: "$199",
    features: ["TrainingPeaks Access", "Weekly Plan Updates", "Basic Mobility Plan"],
    featured: false,
  },
  {
    name: "Championship",
    tagline: "1-on-1 performance management.",
    price: "$349",
    features: [
      "Daily Bio-Feedback Review",
      "Bi-Weekly Strategy Calls",
      "Race Nutrition Strategy",
      "Video Form Analysis",
    ],
    featured: true,
  },
  {
    name: "Olympic",
    tagline: "White-glove executive coaching.",
    price: "$599",
    features: [
      "All Championship Features",
      "Unlimited Text Coaching",
      "In-Person Clinic Access",
    ],
    featured: false,
  },
]

export function Pricing() {
  return (
    <section className="py-xxl px-margin-mobile md:px-xl max-w-container-max mx-auto">
      <div className="text-center mb-xl">
        <span className="font-label-md text-label-md uppercase tracking-widest text-secondary">
          Coaching Plans
        </span>
        <h2 className="font-display-sm text-display-sm mt-sm">
          Select your tier of mastery.
        </h2>
      </div>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-lg max-w-6xl mx-auto items-start">
        {plans.map((plan) => (
          <div
            key={plan.name}
            className={cn(
              "rounded-card p-lg flex flex-col",
              plan.featured
                ? "border-2 border-primary scale-105 shadow-xl bg-white relative"
                : "border border-outline-variant/30"
            )}
          >
            {plan.featured && (
              <div className="absolute -top-4 left-1/2 -translate-x-1/2 bg-black text-white px-md py-1 rounded-full text-label-sm uppercase tracking-widest whitespace-nowrap">
                Most Requested
              </div>
            )}
            <div className="mb-lg">
              <h3 className="font-headline-lg text-headline-lg">{plan.name}</h3>
              <p className="text-secondary mt-xs">{plan.tagline}</p>
              <div className="mt-md font-bold">
                <span className="font-display-sm text-display-sm">{plan.price}</span>
                <span className="font-label-md text-label-md font-normal text-secondary">
                  /mo
                </span>
              </div>
            </div>
            <ul className="space-y-md mb-xl flex-grow">
              {plan.features.map((f) => (
                <li key={f} className="flex items-center gap-sm">
                  <Check className="w-5 h-5 text-primary shrink-0" strokeWidth={2} />
                  {f}
                </li>
              ))}
            </ul>
            <Button
              variant={plan.featured ? "primary" : "secondary"}
              size="full"
              className={
                !plan.featured ? "hover:!bg-black hover:!text-white" : ""
              }
            >
              Apply Now
            </Button>
          </div>
        ))}
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/pricing.tsx
git commit -m "feat: add Pricing section with 3 tiers"
```

---

### Task 14: Gallery section

**Files:**
- Create: `stitch/components/sections/gallery.tsx`

- [ ] **Step 1: Create gallery.tsx**

Create `stitch/components/sections/gallery.tsx`:

```tsx
import Image from "next/image"

export function Gallery() {
  return (
    <section className="py-xxl bg-surface-container-low">
      <div className="max-w-container-max mx-auto px-margin-mobile md:px-xl grid grid-cols-1 md:grid-cols-2 gap-lg items-center">
        <div className="order-2 md:order-1">
          <Image
            src="/photos/604344481_18326351719244543_6720992223840369289_n.webp"
            alt="Sivabalan Elango finishes Tata Steel World 25K with medal"
            width={800}
            height={1000}
            className="rounded-card w-full h-[600px] object-cover shadow-2xl"
          />
        </div>
        <div className="order-1 md:order-2 space-y-md">
          <span className="font-label-md text-label-md uppercase tracking-widest text-secondary">
            Proof of Concept
          </span>
          <h2 className="font-display-sm text-display-sm leading-tight">
            The finish line is the only objective data point.
          </h2>
          <p className="text-body-lg text-secondary">
            Our athletes consistently dominate regional and national events. We
            don&apos;t just coach runners; we build finishers.
          </p>
          <div className="flex gap-md pt-md">
            <div className="text-center">
              <div className="font-headline-lg text-headline-lg font-black">400+</div>
              <div className="font-label-sm text-label-sm uppercase text-secondary">
                Personal Bests
              </div>
            </div>
            <div className="text-center">
              <div className="font-headline-lg text-headline-lg font-black">12</div>
              <div className="font-label-sm text-label-sm uppercase text-secondary">
                Podiums 2023
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/gallery.tsx
git commit -m "feat: add Gallery section with stats"
```

---

### Task 15: CTA Form section (Client Component)

**Files:**
- Create: `stitch/components/sections/cta-form.tsx`

- [ ] **Step 1: Create cta-form.tsx**

Create `stitch/components/sections/cta-form.tsx`:

```tsx
"use client"

import { useActionState } from "react"
import { applyAction, type ApplyState } from "@/app/actions/apply"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"

const initialState: ApplyState = {}

export function CTAForm() {
  const [state, formAction, isPending] = useActionState(applyAction, initialState)

  if (state.success) {
    return (
      <div className="text-center py-xl">
        <h3 className="font-headline-lg text-headline-lg mb-sm">
          Application received.
        </h3>
        <p className="text-body-lg text-secondary">
          We&apos;ll be in touch within 48 hours.
        </p>
      </div>
    )
  }

  return (
    <form action={formAction} className="space-y-md">
      <div className="grid grid-cols-1 md:grid-cols-2 gap-md text-left">
        <div className="flex flex-col">
          <label className="font-label-sm text-label-sm mb-xs uppercase tracking-widest text-secondary">
            Full Name
          </label>
          <Input name="name" placeholder="Janardhan Singh" type="text" />
          {state.fieldErrors?.name && (
            <p className="text-error font-label-sm text-label-sm mt-xs">
              {state.fieldErrors.name}
            </p>
          )}
        </div>
        <div className="flex flex-col">
          <label className="font-label-sm text-label-sm mb-xs uppercase tracking-widest text-secondary">
            Email Address
          </label>
          <Input
            name="email"
            placeholder="janardhan@singam.com"
            type="email"
          />
          {state.fieldErrors?.email && (
            <p className="text-error font-label-sm text-label-sm mt-xs">
              {state.fieldErrors.email}
            </p>
          )}
        </div>
      </div>
      <div className="flex flex-col text-left">
        <label className="font-label-sm text-label-sm mb-xs uppercase tracking-widest text-secondary">
          Current Goal
        </label>
        <select
          name="goal"
          className="bg-surface-container-low border-none rounded-xl p-md focus:ring-2 focus:ring-black focus:bg-white transition-all outline-none"
        >
          <option>Sub-3 Marathon</option>
          <option>First Ironman</option>
          <option>Ultra-Endurance</option>
          <option>General Fitness</option>
        </select>
      </div>
      <Button
        type="submit"
        variant="primary"
        size="full"
        disabled={isPending}
        className="mt-md shadow-lg hover:scale-[1.01]"
      >
        {isPending ? "Submitting…" : "Submit Application"}
      </Button>
      <p className="font-label-sm text-label-sm text-secondary mt-md">
        By submitting, you agree to our elite performance standards and terms of
        training.
      </p>
    </form>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/cta-form.tsx
git commit -m "feat: add CTAForm client component with useActionState"
```

---

### Task 16: Footer section

**Files:**
- Create: `stitch/components/sections/footer.tsx`

- [ ] **Step 1: Create footer.tsx**

Create `stitch/components/sections/footer.tsx`:

```tsx
const footerLinks = ["Privacy", "Terms", "Membership", "Contact"]

export function Footer() {
  return (
    <footer className="w-full px-lg py-xl flex flex-col md:flex-row justify-between items-center border-t border-outline-variant/30 bg-surface">
      <div className="mb-lg md:mb-0">
        <div className="font-headline-lg text-headline-lg text-primary">
          SINGAM ACADEMY
        </div>
        <p className="font-label-sm text-label-sm tracking-normal text-secondary mt-xs">
          © 2024 SINGAM ACADEMY. ENGINEERED FOR PERFORMANCE.
        </p>
      </div>
      <div className="flex gap-lg">
        {footerLinks.map((link) => (
          <a
            key={link}
            href="#"
            className="text-on-secondary-fixed-variant font-label-sm text-label-sm tracking-normal hover:text-primary transition-colors uppercase"
          >
            {link}
          </a>
        ))}
      </div>
    </footer>
  )
}
```

- [ ] **Step 2: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add components/sections/footer.tsx
git commit -m "feat: add Footer section"
```

---

### Task 17: layout.tsx and page.tsx

**Files:**
- Replace: `stitch/app/layout.tsx`
- Replace: `stitch/app/page.tsx`

- [ ] **Step 1: Replace app/layout.tsx**

```tsx
import type { Metadata } from "next"
import { Inter } from "next/font/google"
import "./globals.css"
import "tw-animate-css"

const inter = Inter({ subsets: ["latin"] })

export const metadata: Metadata = {
  title: "SINGAM ACADEMY | Elite Performance Coaching",
  description:
    "A data-driven performance sanctuary designed for those who refuse to compromise.",
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body
        className={`${inter.className} bg-white text-on-surface antialiased overflow-x-hidden`}
      >
        {children}
      </body>
    </html>
  )
}
```

- [ ] **Step 2: Replace app/page.tsx**

```tsx
import { Nav } from "@/components/sections/nav"
import { Hero } from "@/components/sections/hero"
import { Principles } from "@/components/sections/principles"
import { FullWidthBanner } from "@/components/sections/full-width-banner"
import { Pricing } from "@/components/sections/pricing"
import { Gallery } from "@/components/sections/gallery"
import { CTAForm } from "@/components/sections/cta-form"
import { Footer } from "@/components/sections/footer"

export default function Page() {
  return (
    <>
      <Nav />
      <main>
        <Hero />
        <Principles />
        <FullWidthBanner />
        <Pricing />
        <Gallery />
        <section className="py-xxl px-margin-mobile md:px-xl max-w-container-max mx-auto text-center">
          <div className="max-w-2xl mx-auto">
            <h2 className="font-display-sm text-display-sm mb-md">
              Find your finish line.
            </h2>
            <p className="text-body-lg text-secondary mb-xl">
              Tell us where you are, and where you want to go. We&apos;ll build
              the road in between.
            </p>
            <CTAForm />
          </div>
        </section>
      </main>
      <Footer />
    </>
  )
}
```

- [ ] **Step 3: Type check**

```bash
cd /home/joe/App/singamwhite/stitch && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 4: Commit**

```bash
git add app/layout.tsx app/page.tsx
git commit -m "feat: assemble layout and page from section components"
```

---

### Task 18: next.config.ts

**Files:**
- Replace: `stitch/next.config.ts`

- [ ] **Step 1: Replace next.config.ts**

```ts
import type { NextConfig } from "next"

const nextConfig: NextConfig = {
  images: {
    // All images are served locally from public/photos/ — no external domains needed
  },
}

export default nextConfig
```

- [ ] **Step 2: Commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add next.config.ts
git commit -m "chore: configure next.config.ts"
```

---

### Task 19: Full build and lint verification

- [ ] **Step 1: Run all Vitest tests**

```bash
cd /home/joe/App/singamwhite/stitch && npm test
```

Expected:
```
Test Files  1 passed (1)
Tests  3 passed (3)
```

- [ ] **Step 2: Run TypeScript check**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Run ESLint**

```bash
npm run lint
```

Expected: no errors or warnings. If `@typescript-eslint` rules flag the `_prev` parameter in `apply.ts`, rename it to `_previousState` or prefix with `_` — both are ignored by convention.

- [ ] **Step 4: Run production build**

```bash
npm run build
```

Expected:
```
✓ Compiled successfully
✓ Linting and checking validity of types
Route (app) ...
○ / (static)
```

If build fails with image errors: verify all filenames in `public/photos/` exactly match the strings in `hero.tsx` and `gallery.tsx`.

- [ ] **Step 5: Smoke test dev server**

```bash
npm run dev
```

Open `http://localhost:3000` in browser. Verify:
- Nav renders, glass blur effect visible
- Hero image loads (Delhi Half Marathon shot)
- 3 principle cards render with icons
- Full-width banner renders greyscale
- Pricing cards render (Championship card elevated/featured)
- Gallery renders with medal photo + stats
- Form renders with 4 fields
- Footer renders

- [ ] **Step 6: Final commit**

```bash
cd /home/joe/App/singamwhite/stitch
git add -A
git commit -m "chore: verified build, lint, and tests pass"
```

---

### Task 20: GitHub setup for Vercel deployment

- [ ] **Step 1: Create GitHub repository**

Go to github.com → New repository → name it `singam-academy` → private or public → no README (we have files already).

- [ ] **Step 2: Push to GitHub**

```bash
cd /home/joe/App/singamwhite/stitch
git remote add origin https://github.com/<your-username>/singam-academy.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: Connect Vercel**

1. Go to vercel.com → Add New Project
2. Import the `singam-academy` GitHub repository
3. Framework Preset: **Next.js** (auto-detected)
4. Root Directory: leave blank (project root is `stitch/`) — OR if Vercel can't find `package.json`, set Root Directory to `/` (it's already the project root)
5. Build Command: `npm run build` (default)
6. Output Directory: `.next` (default)
7. Click **Deploy**

- [ ] **Step 4: Verify Vercel deploy**

Wait for build to complete. Open the provided `.vercel.app` URL. Verify the live site matches local `npm run dev`.

- [ ] **Step 5: Done**

Future deploys happen automatically on every `git push` to `main`.
