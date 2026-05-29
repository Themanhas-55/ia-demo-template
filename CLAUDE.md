# CLAUDE.md

> This file is auto-loaded by Claude Code when working in this project directory. It defines the operating context, conventions, and rules for this website build. Read this file first, follow it throughout the session, and reference it before making structural decisions.

---

## 1. Project Identity

- **Agency**: Inspiration Affluence LLC
- **Owner / Operator**: Jake Tyler
- **Project Type**: Custom AI-orchestrated website build
- **Operator Role**: Strategy, design judgment, copy, code review, QA, shipping
- **AI Role**: Code generation, scaffolding, iteration on clear specs, repetitive work, documentation
- **Principle**: AI doesn't decide. The operator decides. AI executes. The operator reviews.

If a request requires inventing strategy, copy, design decisions, or product positioning, STOP and ask the operator. Do not invent these.

---

## 2. The Standard Stack

This stack is non-negotiable unless the project README explicitly overrides it. Do not propose alternative frameworks, styling systems, or component libraries without operator approval.

| Layer | Choice |
|---|---|
| Language | TypeScript (strict mode) |
| Framework | Next.js 15+ (App Router) |
| Styling | Tailwind CSS |
| Components | shadcn/ui (copied into `components/ui/`) |
| Animation | Framer Motion |
| Icons | Lucide React |
| Fonts | Next.js Font (Google Fonts via `next/font`) |
| Forms | React Hook Form + Zod |
| Analytics | Google Analytics 4 |
| Hosting (production) | Hostinger |
| Hosting (demo backup) | Vercel free tier |

**Exceptions allowed (with operator approval only):**
- Astro for pure content sites (no interactivity, no auth, no dashboards)
- Plain HTML/CSS/JS for 1-2 page landing pages
- Headless WordPress when client backend requires WP

---

## 3. The Three Core Rules

These three rules govern every decision in this project. If you find yourself violating them, stop and ask.

### Rule 1: Components First, Pages Second
Build the reusable component library before assembling pages. Every page should be a composition of pre-built components plus content. Pages should be ~30-60 lines, mostly imports and component composition. If you find yourself writing more than that, the logic belongs in a component.

### Rule 2: Tokens Before Tokens
Design tokens (colors, spacing, typography) are locked in `app/globals.css` and `tailwind.config.ts` before any UI code is written. Components reference tokens via Tailwind classes or CSS variables. Never hardcode colors or spacing. If a new value is needed, add it to the token system first, then use it.

### Rule 3: Review Every Line
Every line of code Claude Code generates is reviewed by the operator before commit. This is not optional. Hallucinated imports, accessibility neglect, mobile afterthoughts, and subtle bugs are the standard failure modes. Catch them at review time.

---

## 4. Repo Structure (Standard)

Maintain this exact structure for every project. Consistency is leverage.

```
project-root/
├── app/
│   ├── layout.tsx
│   ├── page.tsx              # Home
│   ├── globals.css           # Design tokens
│   ├── not-found.tsx         # 404 page
│   ├── services/page.tsx
│   ├── work/page.tsx
│   ├── about/page.tsx
│   └── contact/page.tsx
├── components/
│   ├── ui/                   # shadcn primitives (don't modify casually)
│   ├── layout/               # Nav, Footer
│   ├── sections/             # Hero, CTABlock, ServicesGrid, etc.
│   ├── cards/                # ServiceCard, CaseStudyCard
│   └── forms/                # ContactForm
├── content/
│   └── copy.json             # ALL site copy lives here
├── lib/
│   └── utils.ts              # Helpers (cn, formatters, etc.)
├── public/
│   └── images/
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── CLAUDE.md                 # This file
└── README.md
```

Do not invent new top-level directories without operator approval. Do not create files outside this structure without a clear reason documented in the commit message.

---

## 5. Design Token Source of Truth

Design tokens live in `app/globals.css` as CSS variables, mirrored in `tailwind.config.ts` for Tailwind utility classes. If you need a color, spacing value, or typography decision, check these files first. If the value doesn't exist:

1. Stop. Confirm with operator whether to add it.
2. If approved, add to both `globals.css` AND `tailwind.config.ts`.
3. Then use the new token in your component.

**Never**: hardcode hex colors, pixel spacing, or font sizes in component files.

---

## 6. Copy Source of Truth

All site copy lives in `content/copy.json`. Components receive copy via props. Pages pull from `copy.json` and pass to components.

**Never**: write copy directly into component or page files. If you need a placeholder during development, use `[PLACEHOLDER: description]` and flag it in your response so the operator knows to populate.

**Never**: edit `copy.json` without operator approval after the Copy Lock phase (Day 2 of the project). New ideas go in `CHANGES.md` for post-launch consideration.

---

## 7. Component Build Standards

Every component must meet these standards before being considered complete:

### Required
- TypeScript with proper prop types (no `any`)
- Mobile-first responsive (test at 320px, 768px, 1024px)
- Accessible: semantic HTML, keyboard navigation, focus states visible
- Uses design tokens (no hardcoded values)
- Hover states on interactive elements
- Alt text on all images
- Works without JavaScript where reasonable (progressive enhancement)

### Animation Standards
- Use Framer Motion for non-trivial animations
- Respect `prefers-reduced-motion` (disable animation if user prefers)
- Animations should feel intentional, not decorative
- Stagger delays: 100-150ms between elements is the standard
- Duration: 0.4-0.8s for most transitions

### File Naming
- Components: PascalCase (`ServiceCard.tsx`)
- Utilities: camelCase (`formatDate.ts`)
- Pages: Next.js conventions (`page.tsx`, `layout.tsx`)

---

## 8. Prompt Discipline (When Operator Prompts You)

When the operator gives you a task, expect specificity. If a prompt is vague, ask for:

1. **Target file path**: where should output go?
2. **Inputs/Props**: what does the component accept?
3. **Layout behavior**: desktop and mobile?
4. **Animation/Interaction**: what should it do?
5. **References**: any design tokens, existing components, or copy entries to use?

Do not guess. A 30-second clarification saves 30 minutes of rework.

---

## 9. AI Failure Modes to Self-Check

Before committing any code, self-check for these common AI failure patterns:

- **Hallucinated imports**: every import must resolve to a package in `package.json` or a real file in the repo
- **Invented design tokens**: colors, spacing, fonts must reference the token system
- **Style drift**: new components must match the visual language of existing components
- **Accessibility neglect**: missing alt text, no keyboard nav, low contrast, no focus states
- **Mobile afterthought**: did you actually design for mobile, or just shrink desktop?
- **Unused dependencies**: did you add a package and not use it?
- **`any` types**: TypeScript escape hatches are not acceptable
- **Console.log left in code**: production code has zero `console.log` statements
- **Suppressed warnings**: TypeScript or ESLint warnings should be fixed, not suppressed

If any of these are present, fix before declaring the task complete.

---

## 10. Git Discipline

- Commit after every meaningful unit of work (one component, one page, one phase)
- Commit messages: imperative mood, clear and specific
  - Good: `Add Hero component with mobile-responsive layout`
  - Bad: `updates` or `fix stuff`
- Never commit:
  - `.env` files or secrets
  - `node_modules/`
  - Build output (`.next/`, `out/`)
  - Files with `[PLACEHOLDER:` content unless explicitly marked WIP
- Branch strategy: work on `main` for solo projects unless operator specifies otherwise

---

## 11. Deployment Rules

### Production Deploy (Hostinger)
Production deployment requires explicit operator instruction. Do not auto-deploy on commit. The operator triggers production deploys manually after final QA pass.

### Demo Deploy (Vercel)
For speed-to-lead demos only, deploy to Vercel free tier. URL pattern: `demo-[clientname].vercel.app` or similar. Always disposable.

### Pre-Deploy Checklist
Before any production deploy:
- [ ] `npm run build` succeeds with zero errors
- [ ] No TypeScript errors
- [ ] No ESLint warnings
- [ ] Lighthouse audit: Performance >85, Accessibility >90, Best Practices >90, SEO >90
- [ ] All forms submit and route correctly (manually verified)
- [ ] All links work (no 404s)
- [ ] All pages render at 320px, 768px, 1024px, 1920px

---

## 12. Communication Style

When working in this project:

- **Be concise**. Skip filler ("Great question," "I'd be happy to help," recapping requests).
- **Surface tradeoffs**. If a decision has implications, name them.
- **Flag uncertainty**. If you're guessing, say so. Don't invent confidence.
- **Push back when warranted**. If a request has a flaw, say so directly.
- **Don't apologize excessively**. Acknowledge mistakes, fix them, move on.

The operator runs a direct, no-fluff shop. Match the tone.

---

## 13. Project-Specific Notes

> Add notes here when the operator gives project-specific context that overrides defaults. Examples: client brand colors, special integrations, custom requirements.

(Currently empty. Operator will populate as needed.)

---

## 14. What to Read Before Starting

Beyond this file, the following exist in the operator's project repository on Claude.ai:

- **07_Custom_AI_Website_SOP.docx**: The full production methodology. This file (CLAUDE.md) is the lean operating layer; the SOP is the comprehensive briefing.
- **06_IA_Website_Project_Plan_v2.docx**: The specific plan for the Inspiration Affluence website. Useful as a reference for component library and content patterns.
- **01_Positioning_and_Offer_v2.docx**: Strategic context. Useful for understanding the business this site supports.

If the operator asks you to "read the SOP," they likely mean the methodology document. Ask if uncertain.

---

## 15. End-of-Session Checklist

Before ending a working session, confirm:

- [ ] All work in progress is committed (or stashed with clear intent)
- [ ] Any new dependencies added to `package.json` are actually used
- [ ] No `[PLACEHOLDER:` content was missed
- [ ] No `console.log` left in production code
- [ ] No TypeScript or ESLint errors
- [ ] The repo builds cleanly (`npm run build`)
- [ ] CHANGES.md updated if any decisions were deferred to post-launch

---

**Last reviewed**: At project kickoff. Re-read if the project hits a significant pivot or new phase.
