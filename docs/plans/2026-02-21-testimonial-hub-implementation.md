# TestimonialHub Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build TestimonialHub — a production-grade SaaS for collecting, managing, and displaying customer testimonials with the "Obsidian Luxe" design system.

**Architecture:** Next.js 14 App Router with Server Components by default, client components only when interactivity is needed. Supabase handles auth, database, and storage. Stripe for billing with webhook-driven state sync. 3D landing page via React Three Fiber with mobile fallback. All mutations via Server Actions with Zod validation.

**Tech Stack:** Next.js 14+, TypeScript strict, Tailwind CSS, shadcn/ui, Supabase (@supabase/ssr), Stripe, Resend, React Three Fiber + Drei, Framer Motion, pnpm

**Design System:** Obsidian Luxe — see `docs/plans/2026-02-21-testimonial-hub-design.md`

---

## Phase 1: Project Initialization

### Task 1.1: Scaffold Next.js Project

**Files:**
- Create: `testimonialhub/` (entire project scaffold)

**Step 1: Create Next.js app**

```bash
cd "E:/Saad/Testimonial Project"
pnpm create next-app@latest testimonialhub --typescript --tailwind --app --src-dir=no --import-alias="@/*"
```

Select defaults: Yes to ESLint, Yes to Tailwind, No to src directory, Yes to App Router, Yes to Turbopack, default import alias.

**Step 2: Install core dependencies**

```bash
cd testimonialhub
pnpm add @supabase/supabase-js @supabase/ssr stripe resend lucide-react date-fns zod canvas-confetti
pnpm add -D @types/node @types/canvas-confetti
```

**Step 3: Verify build**

```bash
pnpm build
```
Expected: Build succeeds with zero errors.

**Step 4: Commit**

```bash
git init
git add -A
git commit -m "chore: scaffold Next.js project with core dependencies"
```

---

### Task 1.2: Initialize shadcn/ui

**Files:**
- Modify: `tailwind.config.ts`
- Create: `components/ui/` (auto-generated)
- Modify: `app/globals.css`

**Step 1: Initialize shadcn**

```bash
pnpm dlx shadcn@latest init
```

When prompted:
- Style: Default
- Base color: Neutral (we'll override with Obsidian Luxe)
- CSS variables: Yes

**Step 2: Add required components**

```bash
pnpm dlx shadcn@latest add button card dialog dropdown-menu input label textarea select badge tabs table toast avatar separator sheet skeleton switch tooltip accordion popover command
```

**Step 3: Verify build**

```bash
pnpm build
```
Expected: Build succeeds.

**Step 4: Commit**

```bash
git add -A
git commit -m "chore: initialize shadcn/ui with all required components"
```

---

### Task 1.3: Configure Obsidian Luxe Design System

**Files:**
- Modify: `app/globals.css`
- Modify: `tailwind.config.ts`
- Modify: `app/layout.tsx`

**Step 1: Set up CSS variables and global styles in `app/globals.css`**

Replace the entire file with:

```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--bg);
  --color-foreground: var(--text);
  --font-sans: var(--font-plus-jakarta);
  --font-serif: var(--font-spectral);
  --font-mono: var(--font-jetbrains);

  --color-card: var(--surface);
  --color-card-foreground: var(--text);
  --color-popover: var(--surface-raised);
  --color-popover-foreground: var(--text);
  --color-primary: var(--accent);
  --color-primary-foreground: #0A0A0B;
  --color-secondary: var(--surface);
  --color-secondary-foreground: var(--text);
  --color-muted: var(--surface);
  --color-muted-foreground: var(--text-secondary);
  --color-accent: var(--accent-muted);
  --color-accent-foreground: var(--accent);
  --color-destructive: var(--error);
  --color-destructive-foreground: #F5F5F7;
  --color-border: var(--border);
  --color-input: var(--border);
  --color-ring: var(--accent);

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
}

:root {
  /* Obsidian Luxe - Dark Theme */
  --bg: #0A0A0B;
  --surface: #141416;
  --surface-raised: #1C1C20;
  --surface-hover: #222228;
  --border: #2A2A30;
  --border-subtle: #1F1F24;
  --accent: #D4A853;
  --accent-hover: #E8BC5E;
  --accent-muted: rgba(212, 168, 83, 0.12);
  --text: #F5F5F7;
  --text-secondary: #8B8B96;
  --text-tertiary: #5C5C66;
  --success: #34D399;
  --warning: #FBBF24;
  --error: #F87171;

  /* Shadows & Glows */
  --shadow-sm: 0 0 0 1px var(--border);
  --shadow-md: 0 4px 24px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 8px 40px rgba(0, 0, 0, 0.5);
  --shadow-glow: 0 0 20px rgba(212, 168, 83, 0.15);
  --shadow-glow-strong: 0 0 40px rgba(212, 168, 83, 0.25);

  /* Motion */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-micro: 150ms;
  --duration-standard: 250ms;
  --duration-emphasis: 400ms;
}

/* Light theme for public collection forms */
[data-theme="light"] {
  --bg: #FAFAF8;
  --surface: #FFFFFF;
  --surface-raised: #F5F5F3;
  --surface-hover: #EFEFED;
  --border: #E5E5E0;
  --border-subtle: #EBEBEB;
  --text: #1A1A1A;
  --text-secondary: #6B6B6B;
  --text-tertiary: #9B9B9B;
  /* Accent stays gold */
  --accent: #D4A853;
  --accent-hover: #C49A48;
  --accent-muted: rgba(212, 168, 83, 0.08);
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.08);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.12);
  --shadow-glow: 0 0 20px rgba(212, 168, 83, 0.1);
}

body {
  background-color: var(--bg);
  color: var(--text);
  font-family: var(--font-plus-jakarta), system-ui, sans-serif;
}

/* Gold focus ring */
*:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: var(--bg);
}

::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--text-tertiary);
}

/* Selection */
::selection {
  background-color: var(--accent-muted);
  color: var(--accent);
}
```

**Step 2: Update root layout with fonts in `app/layout.tsx`**

```tsx
import type { Metadata } from "next";
import { Plus_Jakarta_Sans, Spectral, JetBrains_Mono } from "next/font/google";
import "./globals.css";

const plusJakarta = Plus_Jakarta_Sans({
  subsets: ["latin"],
  variable: "--font-plus-jakarta",
  weight: ["400", "500", "600", "700"],
  display: "swap",
});

const spectral = Spectral({
  subsets: ["latin"],
  variable: "--font-spectral",
  weight: ["400", "700"],
  style: ["normal", "italic"],
  display: "swap",
});

const jetbrains = JetBrains_Mono({
  subsets: ["latin"],
  variable: "--font-jetbrains",
  weight: ["400"],
  display: "swap",
});

export const metadata: Metadata = {
  title: "TestimonialHub — Turn Happy Customers Into Your Best Marketing",
  description:
    "Collect, manage, and showcase customer testimonials that convert. Beautiful widgets for your website in minutes.",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html
      lang="en"
      className={`${plusJakarta.variable} ${spectral.variable} ${jetbrains.variable}`}
    >
      <body className="antialiased">{children}</body>
    </html>
  );
}
```

**Step 3: Verify build**

```bash
pnpm build
```

**Step 4: Commit**

```bash
git add -A
git commit -m "feat: configure Obsidian Luxe design system with custom fonts"
```

---

### Task 1.4: Create Environment Variables

**Files:**
- Create: `.env.local`
- Modify: `.gitignore` (verify .env.local is listed)

**Step 1: Create `.env.local`**

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://yrnrgottyfddgnchgqvr.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_PRO_PRICE_ID=
STRIPE_AGENCY_PRICE_ID=

# Resend
RESEND_API_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Step 2: Verify `.gitignore` includes `.env.local`**

Check that `.env*.local` is already in `.gitignore` (Next.js default includes it).

**Step 3: Commit** (do NOT commit .env.local)

```bash
git add .gitignore
git commit -m "chore: verify env file gitignore"
```

---

### Task 1.5: Create Supabase Clients

**Files:**
- Create: `lib/supabase/client.ts`
- Create: `lib/supabase/server.ts`
- Create: `lib/supabase/admin.ts`

**Step 1: Create browser client `lib/supabase/client.ts`**

```typescript
import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

**Step 2: Create server client `lib/supabase/server.ts`**

```typescript
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // The `setAll` method was called from a Server Component.
            // This can be ignored if you have middleware refreshing sessions.
          }
        },
      },
    }
  );
}
```

**Step 3: Create admin client `lib/supabase/admin.ts`**

```typescript
import { createClient } from "@supabase/supabase-js";

export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    {
      auth: {
        autoRefreshToken: false,
        persistSession: false,
      },
    }
  );
}
```

**Step 4: Verify build**

```bash
pnpm build
```

**Step 5: Commit**

```bash
git add lib/supabase/
git commit -m "feat: create Supabase client utilities (browser, server, admin)"
```

---

### Task 1.6: Create TypeScript Types

**Files:**
- Create: `lib/types.ts`

**Step 1: Create `lib/types.ts`**

```typescript
export interface Profile {
  id: string;
  full_name: string | null;
  email: string;
  avatar_url: string | null;
  plan: "free" | "pro" | "agency";
  stripe_customer_id: string | null;
  stripe_subscription_id: string | null;
  stripe_price_id: string | null;
  subscription_status: "active" | "inactive" | "past_due" | "canceled" | "trialing";
  created_at: string;
  updated_at: string;
}

export interface Project {
  id: string;
  owner_id: string;
  name: string;
  slug: string;
  logo_url: string | null;
  primary_color: string;
  website_url: string | null;
  custom_domain: string | null;
  thank_you_message: string;
  questions: string[];
  settings: Record<string, unknown>;
  created_at: string;
  updated_at: string;
}

export type TestimonialType = "text" | "video" | "imported";
export type TestimonialSource =
  | "form"
  | "import_twitter"
  | "import_linkedin"
  | "import_google"
  | "import_manual"
  | "import_csv";
export type TestimonialStatus = "pending" | "approved" | "rejected" | "archived";
export type Sentiment = "positive" | "neutral" | "negative";

export interface Testimonial {
  id: string;
  project_id: string;
  submitter_name: string;
  submitter_email: string | null;
  submitter_title: string | null;
  submitter_company: string | null;
  submitter_avatar_url: string | null;
  submitter_social_url: string | null;
  type: TestimonialType;
  content: string | null;
  rating: number | null;
  video_url: string | null;
  video_thumbnail_url: string | null;
  video_duration: number | null;
  source: TestimonialSource;
  source_url: string | null;
  source_date: string | null;
  status: TestimonialStatus;
  is_featured: boolean;
  tags: string[];
  ai_summary: string | null;
  ai_sentiment: Sentiment | null;
  ai_social_image_url: string | null;
  created_at: string;
  updated_at: string;
}

export type WidgetType = "wall" | "carousel" | "card" | "badge" | "popup";
export type WidgetTheme = "light" | "dark" | "auto";
export type WidgetLayout = "masonry" | "grid" | "list";

export interface CardStyle {
  borderRadius: string;
  shadow: string;
  padding: string;
}

export interface Widget {
  id: string;
  project_id: string;
  name: string;
  type: WidgetType;
  theme: WidgetTheme;
  layout: WidgetLayout;
  columns: number;
  max_testimonials: number;
  show_rating: boolean;
  show_date: boolean;
  show_avatar: boolean;
  show_company: boolean;
  show_video: boolean;
  card_style: CardStyle;
  custom_css: string | null;
  filter_tags: string[];
  filter_min_rating: number;
  only_featured: boolean;
  show_branding: boolean;
  created_at: string;
  updated_at: string;
}

export interface WidgetView {
  id: string;
  widget_id: string;
  project_id: string;
  page_url: string | null;
  referrer: string | null;
  country: string | null;
  created_at: string;
}

export type TeamRole = "owner" | "admin" | "member";
export type InviteStatus = "pending" | "accepted" | "rejected";

export interface TeamMember {
  id: string;
  project_id: string;
  user_id: string;
  role: TeamRole;
  invited_email: string | null;
  invite_status: InviteStatus;
  created_at: string;
}
```

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add lib/types.ts
git commit -m "feat: add TypeScript type definitions for all database tables"
```

---

### Task 1.7: Create Plan Limits Utility

**Files:**
- Create: `lib/plan-limits.ts`

**Step 1: Create `lib/plan-limits.ts`**

```typescript
import type { Profile } from "./types";

export const PLAN_LIMITS = {
  free: {
    projects: 1,
    testimonials: 25,
    widgets: 1,
    videoMinutes: 1,
    teamMembers: 0,
    removeBranding: false,
  },
  pro: {
    projects: 3,
    testimonials: 500,
    widgets: 10,
    videoMinutes: 5,
    teamMembers: 3,
    removeBranding: true,
  },
  agency: {
    projects: -1, // unlimited
    testimonials: -1,
    widgets: -1,
    videoMinutes: 15,
    teamMembers: -1,
    removeBranding: true,
  },
} as const;

type Plan = keyof typeof PLAN_LIMITS;

function isWithinLimit(limit: number, current: number): boolean {
  if (limit === -1) return true; // unlimited
  return current < limit;
}

export function canCreateProject(plan: Plan, currentCount: number): boolean {
  return isWithinLimit(PLAN_LIMITS[plan].projects, currentCount);
}

export function canSubmitTestimonial(plan: Plan, currentCount: number): boolean {
  return isWithinLimit(PLAN_LIMITS[plan].testimonials, currentCount);
}

export function canCreateWidget(plan: Plan, currentCount: number): boolean {
  return isWithinLimit(PLAN_LIMITS[plan].widgets, currentCount);
}

export function canAddTeamMember(plan: Plan, currentCount: number): boolean {
  return isWithinLimit(PLAN_LIMITS[plan].teamMembers, currentCount);
}

export function getMaxVideoDuration(plan: Plan): number {
  return PLAN_LIMITS[plan].videoMinutes * 60; // return seconds
}

export function canRemoveBranding(plan: Plan): boolean {
  return PLAN_LIMITS[plan].removeBranding;
}

export function getPlanFromProfile(profile: Profile): Plan {
  return profile.plan;
}

export function getLimitDisplay(limit: number): string {
  return limit === -1 ? "Unlimited" : String(limit);
}
```

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add lib/plan-limits.ts
git commit -m "feat: add plan limits utility with enforcement helpers"
```

---

### Task 1.8: Create Utility Functions

**Files:**
- Create: `lib/utils.ts`

**Step 1: Create `lib/utils.ts`**

```typescript
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

export function slugify(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^\w\s-]/g, "")
    .replace(/[\s_]+/g, "-")
    .replace(/^-+|-+$/g, "")
    .substring(0, 60);
}

export function formatDate(date: string | Date): string {
  return new Intl.DateTimeFormat("en-US", {
    month: "short",
    day: "numeric",
    year: "numeric",
  }).format(new Date(date));
}

export function formatRelativeDate(date: string | Date): string {
  const now = new Date();
  const d = new Date(date);
  const diffMs = now.getTime() - d.getTime();
  const diffDays = Math.floor(diffMs / (1000 * 60 * 60 * 24));

  if (diffDays === 0) return "Today";
  if (diffDays === 1) return "Yesterday";
  if (diffDays < 7) return `${diffDays} days ago`;
  if (diffDays < 30) return `${Math.floor(diffDays / 7)} weeks ago`;
  if (diffDays < 365) return `${Math.floor(diffDays / 30)} months ago`;
  return `${Math.floor(diffDays / 365)} years ago`;
}

export function truncate(str: string, length: number): string {
  if (str.length <= length) return str;
  return str.substring(0, length).trimEnd() + "...";
}

export function getInitials(name: string): string {
  return name
    .split(" ")
    .map((n) => n[0])
    .join("")
    .toUpperCase()
    .substring(0, 2);
}

export function formatDuration(seconds: number): string {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${mins}:${secs.toString().padStart(2, "0")}`;
}

export function getAppUrl(): string {
  return process.env.NEXT_PUBLIC_APP_URL || "http://localhost:3000";
}
```

Note: The `cn` function may already exist from shadcn init — if so, just add the other functions to it.

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add lib/utils.ts
git commit -m "feat: add utility functions (slugify, formatDate, truncate, etc.)"
```

---

### Task 1.9: Create Auth Middleware

**Files:**
- Create: `middleware.ts`

**Step 1: Create `middleware.ts`**

```typescript
import { createServerClient } from "@supabase/ssr";
import { NextResponse, type NextRequest } from "next/server";

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({
    request,
  });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) =>
            request.cookies.set(name, value)
          );
          supabaseResponse = NextResponse.next({
            request,
          });
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  const {
    data: { user },
  } = await supabase.auth.getUser();

  // Protected routes — redirect to login if not authenticated
  if (
    !user &&
    (request.nextUrl.pathname.startsWith("/dashboard") ||
      request.nextUrl.pathname.startsWith("/projects") ||
      request.nextUrl.pathname.startsWith("/settings") ||
      request.nextUrl.pathname.startsWith("/billing"))
  ) {
    const url = request.nextUrl.clone();
    url.pathname = "/login";
    return NextResponse.redirect(url);
  }

  // Redirect authenticated users away from auth pages
  if (
    user &&
    (request.nextUrl.pathname === "/login" ||
      request.nextUrl.pathname === "/signup")
  ) {
    const url = request.nextUrl.clone();
    url.pathname = "/dashboard";
    return NextResponse.redirect(url);
  }

  return supabaseResponse;
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};
```

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add middleware.ts
git commit -m "feat: add auth middleware protecting dashboard routes"
```

---

### Task 1.10: Create Stripe Client

**Files:**
- Create: `lib/stripe.ts`

**Step 1: Create `lib/stripe.ts`**

```typescript
import Stripe from "stripe";

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: "2024-12-18.acacia",
  typescript: true,
});
```

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add lib/stripe.ts
git commit -m "feat: add Stripe client configuration"
```

---

### Task 1.11: Run Database Migrations

**Files:** None (SQL executed in Supabase dashboard)

**Step 1: Execute Migration 001 — Core Tables**

Run the SQL from the project spec (CREATE TABLE profiles, projects, testimonials, widgets, widget_views, team_members) in Supabase SQL Editor.

**Step 2: Execute Migration 002 — RLS Policies**

Run all ALTER TABLE ENABLE RLS and CREATE POLICY statements.

**Step 3: Execute Migration 003 — Triggers & Functions**

Run handle_new_user trigger and update_updated_at triggers.

**Step 4: Execute Migration 004 — Storage Buckets**

Run INSERT INTO storage.buckets and CREATE POLICY for storage.

**Step 5: Verify** — Check Tables tab in Supabase dashboard, confirm all 6 tables exist with correct columns.

---

## PHASE 1 GATE

```bash
pnpm build  # Must pass with zero errors
pnpm lint   # Must pass
```

All files created. Supabase connected. shadcn/ui initialized. Obsidian Luxe design system configured. Middleware protecting routes.

---

## Phase 2: Authentication

### Task 2.1: Auth Callback Route

**Files:**
- Create: `app/auth/callback/route.ts`

**Step 1: Create `app/auth/callback/route.ts`**

```typescript
import { createClient } from "@/lib/supabase/server";
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url);
  const code = searchParams.get("code");
  const next = searchParams.get("next") ?? "/dashboard";

  if (code) {
    const supabase = await createClient();
    const { error } = await supabase.auth.exchangeCodeForSession(code);
    if (!error) {
      return NextResponse.redirect(`${origin}${next}`);
    }
  }

  return NextResponse.redirect(`${origin}/login?error=auth`);
}
```

**Step 2: Commit**

```bash
git add app/auth/
git commit -m "feat: add auth callback route for session exchange"
```

---

### Task 2.2: Login Page

**Files:**
- Create: `app/(auth)/login/page.tsx`
- Create: `app/(auth)/layout.tsx`

**Step 1: Create auth layout `app/(auth)/layout.tsx`**

```tsx
export default function AuthLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="min-h-screen flex items-center justify-center relative overflow-hidden"
      style={{ background: "var(--bg)" }}>
      {/* Animated gradient mesh background */}
      <div
        className="absolute inset-0 opacity-30"
        style={{
          background:
            "radial-gradient(ellipse at 20% 50%, rgba(212,168,83,0.15) 0%, transparent 50%), radial-gradient(ellipse at 80% 50%, rgba(140,100,200,0.1) 0%, transparent 50%)",
        }}
      />
      <div className="relative z-10 w-full max-w-md px-4">{children}</div>
    </div>
  );
}
```

**Step 2: Create login page `app/(auth)/login/page.tsx`**

```tsx
"use client";

import { useState } from "react";
import { createClient } from "@/lib/supabase/client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader } from "@/components/ui/card";
import { useRouter } from "next/navigation";
import Link from "next/link";

export default function LoginPage() {
  const [email, setEmail] = useState("");
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState("");
  const router = useRouter();

  async function handleMagicLink(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setMessage("");

    const supabase = createClient();
    const { error } = await supabase.auth.signInWithOtp({
      email,
      options: {
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    });

    if (error) {
      setMessage(error.message);
    } else {
      setMessage("Check your email for the login link!");
    }
    setLoading(false);
  }

  async function handleGoogleLogin() {
    const supabase = createClient();
    await supabase.auth.signInWithOAuth({
      provider: "google",
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    });
  }

  return (
    <Card className="border-[var(--border)] bg-[var(--surface-raised)]">
      <CardHeader className="text-center space-y-2 pb-2">
        <Link href="/" className="inline-block mx-auto mb-4">
          <span className="text-2xl font-bold text-[var(--text)]">
            Testimonial
          </span>
          <span className="text-2xl font-serif italic text-[var(--accent)]">
            Hub
          </span>
        </Link>
        <h1 className="text-xl font-semibold text-[var(--text)]">
          Welcome back
        </h1>
        <p className="text-sm text-[var(--text-secondary)]">
          Sign in to your account to continue
        </p>
      </CardHeader>
      <CardContent className="space-y-4">
        <Button
          variant="outline"
          className="w-full border-[var(--border)] bg-[var(--surface)] text-[var(--text)] hover:bg-[var(--surface-hover)]"
          onClick={handleGoogleLogin}
        >
          <svg className="w-4 h-4 mr-2" viewBox="0 0 24 24">
            <path
              d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5.06 5.06 0 01-2.2 3.32v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.1z"
              fill="#4285F4"
            />
            <path
              d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"
              fill="#34A853"
            />
            <path
              d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"
              fill="#FBBC05"
            />
            <path
              d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"
              fill="#EA4335"
            />
          </svg>
          Continue with Google
        </Button>

        <div className="relative">
          <div className="absolute inset-0 flex items-center">
            <span className="w-full border-t border-[var(--border)]" />
          </div>
          <div className="relative flex justify-center text-xs uppercase">
            <span className="bg-[var(--surface-raised)] px-2 text-[var(--text-tertiary)]">
              or continue with email
            </span>
          </div>
        </div>

        <form onSubmit={handleMagicLink} className="space-y-4">
          <div className="space-y-2">
            <Label htmlFor="email" className="text-[var(--text-secondary)]">
              Email address
            </Label>
            <Input
              id="email"
              type="email"
              placeholder="you@example.com"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              className="bg-[var(--surface)] border-[var(--border)] text-[var(--text)] placeholder:text-[var(--text-tertiary)] focus:border-[var(--accent)] focus:ring-[var(--accent)]"
            />
          </div>

          <Button
            type="submit"
            className="w-full bg-[var(--accent)] text-[#0A0A0B] hover:bg-[var(--accent-hover)] font-semibold"
            disabled={loading}
          >
            {loading ? "Sending link..." : "Send Magic Link"}
          </Button>
        </form>

        {message && (
          <p
            className={`text-sm text-center ${
              message.includes("Check")
                ? "text-[var(--success)]"
                : "text-[var(--error)]"
            }`}
          >
            {message}
          </p>
        )}

        <p className="text-center text-sm text-[var(--text-secondary)]">
          Don&apos;t have an account?{" "}
          <Link
            href="/signup"
            className="text-[var(--accent)] hover:text-[var(--accent-hover)]"
          >
            Sign up
          </Link>
        </p>
      </CardContent>
    </Card>
  );
}
```

**Step 3: Verify build**

```bash
pnpm build
```

**Step 4: Commit**

```bash
git add app/\(auth\)/
git commit -m "feat: add login page with magic link and Google OAuth"
```

---

### Task 2.3: Signup Page

**Files:**
- Create: `app/(auth)/signup/page.tsx`

**Step 1: Create `app/(auth)/signup/page.tsx`**

Similar to login but with an additional `full_name` field. The magic link sign-up uses `signUp` instead of `signInWithOtp`:

```tsx
"use client";

import { useState } from "react";
import { createClient } from "@/lib/supabase/client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader } from "@/components/ui/card";
import Link from "next/link";

export default function SignupPage() {
  const [fullName, setFullName] = useState("");
  const [email, setEmail] = useState("");
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState("");

  async function handleSignup(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setMessage("");

    const supabase = createClient();
    const { error } = await supabase.auth.signUp({
      email,
      password: crypto.randomUUID(), // magic link flow
      options: {
        data: { full_name: fullName },
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    });

    if (error) {
      setMessage(error.message);
    } else {
      setMessage("Check your email to confirm your account!");
    }
    setLoading(false);
  }

  async function handleGoogleSignup() {
    const supabase = createClient();
    await supabase.auth.signInWithOAuth({
      provider: "google",
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    });
  }

  return (
    <Card className="border-[var(--border)] bg-[var(--surface-raised)]">
      <CardHeader className="text-center space-y-2 pb-2">
        <Link href="/" className="inline-block mx-auto mb-4">
          <span className="text-2xl font-bold text-[var(--text)]">
            Testimonial
          </span>
          <span className="text-2xl font-serif italic text-[var(--accent)]">
            Hub
          </span>
        </Link>
        <h1 className="text-xl font-semibold text-[var(--text)]">
          Create your account
        </h1>
        <p className="text-sm text-[var(--text-secondary)]">
          Start collecting testimonials in minutes
        </p>
      </CardHeader>
      <CardContent className="space-y-4">
        <Button
          variant="outline"
          className="w-full border-[var(--border)] bg-[var(--surface)] text-[var(--text)] hover:bg-[var(--surface-hover)]"
          onClick={handleGoogleSignup}
        >
          <svg className="w-4 h-4 mr-2" viewBox="0 0 24 24">
            <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5.06 5.06 0 01-2.2 3.32v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.1z" fill="#4285F4" />
            <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853" />
            <path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" fill="#FBBC05" />
            <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335" />
          </svg>
          Continue with Google
        </Button>

        <div className="relative">
          <div className="absolute inset-0 flex items-center">
            <span className="w-full border-t border-[var(--border)]" />
          </div>
          <div className="relative flex justify-center text-xs uppercase">
            <span className="bg-[var(--surface-raised)] px-2 text-[var(--text-tertiary)]">
              or sign up with email
            </span>
          </div>
        </div>

        <form onSubmit={handleSignup} className="space-y-4">
          <div className="space-y-2">
            <Label htmlFor="name" className="text-[var(--text-secondary)]">
              Full name
            </Label>
            <Input
              id="name"
              type="text"
              placeholder="Jane Smith"
              value={fullName}
              onChange={(e) => setFullName(e.target.value)}
              required
              className="bg-[var(--surface)] border-[var(--border)] text-[var(--text)] placeholder:text-[var(--text-tertiary)]"
            />
          </div>
          <div className="space-y-2">
            <Label htmlFor="email" className="text-[var(--text-secondary)]">
              Email address
            </Label>
            <Input
              id="email"
              type="email"
              placeholder="you@example.com"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              className="bg-[var(--surface)] border-[var(--border)] text-[var(--text)] placeholder:text-[var(--text-tertiary)]"
            />
          </div>

          <Button
            type="submit"
            className="w-full bg-[var(--accent)] text-[#0A0A0B] hover:bg-[var(--accent-hover)] font-semibold"
            disabled={loading}
          >
            {loading ? "Creating account..." : "Create Account"}
          </Button>
        </form>

        {message && (
          <p className={`text-sm text-center ${message.includes("Check") ? "text-[var(--success)]" : "text-[var(--error)]"}`}>
            {message}
          </p>
        )}

        <p className="text-center text-sm text-[var(--text-secondary)]">
          Already have an account?{" "}
          <Link href="/login" className="text-[var(--accent)] hover:text-[var(--accent-hover)]">
            Sign in
          </Link>
        </p>
      </CardContent>
    </Card>
  );
}
```

**Step 2: Verify build**

```bash
pnpm build
```

**Step 3: Commit**

```bash
git add app/\(auth\)/signup/
git commit -m "feat: add signup page with name field and magic link"
```

---

## PHASE 2 GATE

```bash
pnpm build  # Must pass with zero errors
```

Auth flow complete: login, signup, callback, middleware protection.

---

## Phase 3: Dashboard Layout

### Task 3.1: Shared Components (Logo, Sidebar, Header)

**Files:**
- Create: `components/shared/Logo.tsx`
- Create: `components/layout/Sidebar.tsx`
- Create: `components/layout/Header.tsx`
- Create: `components/layout/MobileNav.tsx`

These are all client components with lucide-react icons, styled in Obsidian Luxe dark theme. The sidebar has:
- Logo at top
- Nav items: Dashboard (Home icon), Projects (FolderOpen), Settings (Settings), Billing (CreditCard)
- Active item: gold 2px left border + accent-muted background
- User avatar + name at bottom with dropdown (Settings, Billing, Sign Out)
- Collapsible to icon-only on medium screens

Header has:
- Breadcrumb trail (left)
- Search trigger ⌘K (center) — can be placeholder for now
- User avatar dropdown (right)

MobileNav:
- Hamburger trigger → Sheet component slides in from left
- Same nav items as sidebar

**Implementation:** Full component code with Obsidian Luxe styling. Use lucide-react for all icons. Use shadcn Sheet for mobile nav, DropdownMenu for user dropdown.

**Step N: Commit**

```bash
git add components/shared/ components/layout/
git commit -m "feat: add dashboard layout components (Sidebar, Header, MobileNav, Logo)"
```

---

### Task 3.2: Dashboard Layout Route Group

**Files:**
- Create: `app/(dashboard)/layout.tsx`
- Create: `app/(dashboard)/page.tsx`

**Step 1: Create dashboard layout**

Server component that fetches user profile, passes to Sidebar/Header. Wraps children in the sidebar+header chrome.

```tsx
import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";
import { Sidebar } from "@/components/layout/Sidebar";
import { Header } from "@/components/layout/Header";

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();

  if (!user) redirect("/login");

  const { data: profile } = await supabase
    .from("profiles")
    .select("*")
    .eq("id", user.id)
    .single();

  return (
    <div className="flex h-screen" style={{ background: "var(--bg)" }}>
      <Sidebar profile={profile} />
      <div className="flex-1 flex flex-col overflow-hidden">
        <Header profile={profile} />
        <main className="flex-1 overflow-y-auto p-6 lg:p-10">
          <div className="max-w-[1200px] mx-auto">{children}</div>
        </main>
      </div>
    </div>
  );
}
```

**Step 2: Create dashboard home page**

Redirect to projects for now:

```tsx
import { redirect } from "next/navigation";

export default function DashboardPage() {
  redirect("/dashboard/projects");
}
```

**Step 3: Verify build & commit**

---

## Phase 4: Projects CRUD

### Task 4.1: Projects List Page

**Files:**
- Create: `app/(dashboard)/projects/page.tsx`
- Create: `components/dashboard/ProjectCard.tsx`
- Create: `components/dashboard/EmptyState.tsx`

Projects list page: server component fetching all projects for the user. Displays as grid of ProjectCards. "New Project" gold CTA button. EmptyState when no projects exist.

### Task 4.2: New Project Page

**Files:**
- Create: `app/(dashboard)/projects/new/page.tsx`
- Create: `app/(dashboard)/projects/actions.ts` (server actions)

Form with: name (auto-generates slug preview), website URL, logo upload, primary color picker. Plan limit enforcement: check if user can create more projects, show UpgradePrompt if not.

Server action: `createProject` — validates with Zod, checks plan limits, generates unique slug (with collision handling via suffix), inserts into DB.

### Task 4.3: Project Overview Page

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/page.tsx`
- Create: `app/(dashboard)/projects/[projectId]/layout.tsx`
- Create: `components/dashboard/StatsCards.tsx`

Project sub-layout with project-specific nav tabs: Overview, Testimonials, Collect, Widgets, Import, Analytics, Settings.

Overview page: 4 stats cards (total, pending, approved, widget views), quick action links.

### Task 4.4: Project Settings Page

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/settings/page.tsx`

Edit name/slug/logo/color/website, manage questions (add/remove/reorder), edit thank-you message, danger zone (delete project).

**Commit after each task.**

---

## Phase 5: Public Collection Form

### Task 5.1: Collection Form Page

**Files:**
- Create: `app/collect/[slug]/page.tsx`
- Create: `components/forms/CollectionForm.tsx`
- Create: `components/forms/StarRating.tsx`

**CRITICAL:** This is a PUBLIC page. No auth. Uses the light theme (`data-theme="light"`).

Server component fetches project by slug. Renders CollectionForm client component.

StarRating: custom interactive component. Gold outline stars → solid gold fill on hover/click. Pulse animation on select.

CollectionForm: name, email, title, company, avatar upload, star rating, text content, video toggle.

### Task 5.2: Video Recorder

**Files:**
- Create: `components/forms/VideoRecorder.tsx`

MediaRecorder API component:
- Request camera + mic permissions
- Live preview in `<video>` element
- Record / Stop / Re-record buttons
- Timer with plan-based max duration
- On stop: generate thumbnail via canvas, create Blob
- Upload to Supabase Storage `testimonial-videos` bucket

### Task 5.3: Testimonial Submit API

**Files:**
- Create: `app/api/testimonials/submit/route.ts`

POST endpoint:
- Validate with Zod
- Check plan limits (count testimonials for project, get owner's plan)
- Upload avatar if provided
- Create testimonial with `status: 'pending'`
- Return success

### Task 5.4: Thank You + Confetti

After successful submission, show the project's custom thank-you message with gold/amber confetti burst using `canvas-confetti`.

**Commit after each task.**

---

## Phase 6: Testimonial Management

### Task 6.1: Testimonials List Page

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/testimonials/page.tsx`
- Create: `components/dashboard/TestimonialCard.tsx`
- Create: `components/dashboard/TestimonialTable.tsx`

Tabs: All | Pending (badge count) | Approved | Rejected.
View toggle: Card grid / Table view.
Search + filters (type, rating, tags, date).

TestimonialCard: Spectral italic quote, star rating, avatar, name/company, status badge, quick actions (approve/reject/feature/delete).

### Task 6.2: Testimonial Actions (Server Actions)

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/testimonials/actions.ts`

Server actions: `approveTestimonial`, `rejectTestimonial`, `deleteTestimonial`, `toggleFeatured`, `updateTags`, `bulkApprove`, `bulkReject`, `bulkDelete`.

Each validates ownership, updates DB, revalidates path.

### Task 6.3: Testimonial Detail Dialog

**Files:**
- Create: `components/dashboard/TestimonialDetail.tsx`

Dialog/drawer showing full testimonial: video player (if video), full content, edit tags, toggle featured, change status, view metadata.

**Commit after each task.**

---

## Phase 7: Widget System

### Task 7.1: Widget Components

**Files:**
- Create: `components/widgets/WallOfLove.tsx`
- Create: `components/widgets/Carousel.tsx`
- Create: `components/widgets/TestimonialCardWidget.tsx`
- Create: `components/widgets/Badge.tsx`
- Create: `components/widgets/PopupWidget.tsx`
- Create: `components/widgets/WidgetPreview.tsx`

Each supports light/dark/auto themes. All use Obsidian Luxe styling with gold accents.

### Task 7.2: Widget CRUD Pages

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/widgets/page.tsx`
- Create: `app/(dashboard)/projects/[projectId]/widgets/new/page.tsx`
- Create: `app/(dashboard)/projects/[projectId]/widgets/[widgetId]/page.tsx`

Widget list, create (step wizard: choose type → configure with live preview), edit.

### Task 7.3: Widget Embed System

**Files:**
- Create: `app/api/embed/[widgetId]/route.ts`
- Create: `app/embed/[widgetId]/page.tsx`
- Create: `app/api/widgets/[widgetId]/route.ts`

Embed JS route: serves a script that creates an iframe.
Embed page: renders widget component, sends postMessage height.
Widget API: returns widget config + approved testimonials as JSON.

**Commit after each task.**

---

## Phase 8: Public Wall of Love

### Task 8.1: Wall of Love Page

**Files:**
- Create: `app/wall/[slug]/page.tsx`

Full-page masonry testimonial showcase. Public, no auth. Project branding (logo, colors). Responsive: 3→2→1 columns. Video plays inline. Infinite scroll or load more. OG meta tags for sharing.

**Commit.**

---

## Phase 9: Stripe Billing

### Task 9.1: Stripe Webhook

**Files:**
- Create: `app/api/webhooks/stripe/route.ts`

Handle: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`. Update profiles table with plan, stripe IDs, subscription_status.

### Task 9.2: Checkout + Portal Routes

**Files:**
- Create: `app/api/stripe/checkout/route.ts`
- Create: `app/api/stripe/portal/route.ts`

Checkout: create Stripe Checkout Session for Pro/Agency.
Portal: create Customer Portal session.

### Task 9.3: Pricing Page

**Files:**
- Create: `app/(marketing)/pricing/page.tsx`
- Create: `components/landing/PricingSection.tsx`

3-column plan comparison. Dark cards, gold "Popular" badge on Pro. Feature comparison table.

### Task 9.4: Billing Dashboard Page

**Files:**
- Create: `app/(dashboard)/billing/page.tsx`

Current plan, usage stats, manage subscription button, upgrade button.

**Commit after each task.**

---

## Phase 10: Import & Analytics

### Task 10.1: Import Page

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/import/page.tsx`

Tabs: Manual | CSV | Twitter/X.
Manual: form for individual import.
CSV: upload, preview columns, map fields, bulk create.
Twitter: paste URL, extract data, preview, import.

### Task 10.2: Analytics Page

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/analytics/page.tsx`

Install recharts: `pnpm add recharts`

Line chart: widget views over last 30 days.
Top pages table. Views by widget breakdown. Total views stat.

**Commit after each task.**

---

## Phase 11: Landing Page (3D Hero)

### Task 11.1: Install 3D Dependencies

```bash
pnpm add three @react-three/fiber @react-three/drei @types/three framer-motion
```

### Task 11.2: 3D Hero Component

**Files:**
- Create: `components/landing/Hero3D.tsx`
- Create: `components/landing/FloatingTestimonials.tsx`

React Three Fiber Canvas with:
- 5-6 floating glass testimonial cards (MeshPhysicalMaterial with transmission)
- Gold-tinted rim lighting from amber point lights
- Gold dust particles
- Mouse parallax
- Float animation from drei
- AdaptiveDpr for performance
- Suspense with skeleton loading
- Mobile fallback: CSS perspective cards

Dynamic import in page:
```tsx
const Hero3D = dynamic(() => import("@/components/landing/Hero3D"), { ssr: false });
```

### Task 11.3: Landing Page Sections

**Files:**
- Create: `app/(marketing)/page.tsx`
- Create: `app/(marketing)/layout.tsx`
- Create: `components/landing/AnimatedFeatures.tsx`
- Create: `components/landing/FAQSection.tsx`
- Create: `components/landing/Footer.tsx`

Full landing page with all 10 sections. Framer-motion scroll animations. Responsive. Performance-optimized (lazy load 3D, Suspense boundaries, next/image).

### Task 11.4: Navigation Bar

**Files:**
- Create: `components/landing/Navbar.tsx`

Transparent → glassmorphism on scroll. Logo, nav links, Sign In (ghost), Get Started Free (gold CTA).

**Commit after each task.**

---

## Phase 12: Final Polish

### Task 12.1: Loading & Error States

**Files:**
- Create: `app/(dashboard)/loading.tsx`
- Create: `app/(dashboard)/error.tsx`
- Create: `app/(dashboard)/projects/[projectId]/loading.tsx`

Skeleton loaders with gold shimmer pulse on dark surface. Error boundaries with retry buttons.

### Task 12.2: Settings Page

**Files:**
- Create: `app/(dashboard)/settings/page.tsx`

Profile settings: name, avatar, email (read-only).

### Task 12.3: Collect Page Settings

**Files:**
- Create: `app/(dashboard)/projects/[projectId]/collect/page.tsx`

Show collection form URL, QR code, email template for requesting testimonials.

### Task 12.4: Final Build Verification

```bash
pnpm build   # Zero errors
pnpm lint    # Zero warnings
```

Fix any remaining issues.

**Final commit:**

```bash
git add -A
git commit -m "feat: complete TestimonialHub v1.0 — all phases implemented"
```

---

## Execution Notes

- Run `pnpm build` after EVERY phase (not just at the end)
- Use Server Components by default. Only add `'use client'` when state/effects/browser APIs are needed
- All form validation uses Zod schemas
- All API routes validate auth where needed, return proper error codes
- Public routes (`/collect/*`, `/wall/*`, `/embed/*`) require NO auth
- Use Server Actions for dashboard mutations (not API routes)
- Toast notifications for all user-facing success/error feedback
- Every component must be responsive (mobile-first)
- Reference the design doc for all visual decisions: `docs/plans/2026-02-21-testimonial-hub-design.md`
