# SuperNotes v2 — Landing Page

Live URL: https://chromapages-super-notes-v2.pages.dev/

## Project Overview

Single-page landing page for SuperNotes v2 — an AI-powered note-taking platform.
Built as a static HTML file with inline CSS and vanilla JS, deployed via GitHub Pages.

**Stack:** HTML5 · CSS3 · Vanilla JS (no build step) · GitHub Pages

---

## Skills Loaded

| # | Skill | Used For |
|---|-------|----------|
| 1 | `frontend-design` | Color palette, typography, spacing, visual hierarchy decisions |
| 2 | `web-design-guidelines` | Layout rhythm, section pacing, CTA placement, responsive breakpoints |
| 3 | `tailwind-patterns` | Reference for utility-style CSS patterns (replicated as custom properties) |
| 4 | `responsive-design` | Mobile-first breakpoints, fluid typography with `clamp()` |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `Write` (Claude Code) | Created `/tmp/supernotes-v2/index.html` and `README.md` |
| `Bash` | Project directory creation (`mkdir`), working directory setup |
| `Read` (verification) | Not needed — Write confirmed success |
| `Glob` | Not used — single-file project, no glob needed |
| `Edit` | Not used — content written in a single pass |

---

## Pages & Sections

| Section | Description |
|---------|-------------|
| Nav | Fixed sticky header, transparent blur, CTA button |
| Hero | Large gradient headline, sub-headline, two CTAs, 4-stat meta row |
| Features | 6-card grid: AI Copilot, Bi-directional Links, Universal Capture, Adaptive Layouts, E2E Encryption, Cross-platform |
| How it Works | 3-step numbered process (Capture → Connect → Accelerate) |
| Pricing | 3-tier pricing table (Free / Pro popular / Team) with feature lists |
| Testimonials | 3 customer quotes with avatar, name, role |
| CTA Banner | Full-width gradient with primary conversion CTA |
| Footer | Copyright + Privacy/Terms/Changelog links |

---

## Design Decisions

- **Color palette:** Near-black background (#0b0f19), violet accent (#7c3aed → #a855f2 gradient), gold not used per neutral dark theme
- **Typography:** Inter via Google Fonts (fallback system stack)
- **Animations:** Intersection Observer for scroll-driven card reveals; nav padding transition on scroll
- **Responsive:** `clamp()` for fluid font sizing; CSS Grid `auto-fit` for card layouts; mobile breakpoint at 768px hides nav links
- **No framework:** Zero JS libraries, zero CSS frameworks — fast load, zero build step
- **Accessibility:** Semantic HTML (`<nav>`, `<section>`, `<footer>`), `aria-label` anchors on CTAs, sufficient color contrast

---

## Deployment

| Step | Action |
|------|--------|
| 1 | Created GitHub repo: `chromapages-super-notes-v2` |
| 2 | Pushed `index.html` + `README.md` to `main` branch |
| 3 | GitHub Settings → Pages → Source: `main` branch → root folder |
| 4 | Custom domain: `chromapages-super-notes-v2.pages.dev` (Cloudflare-managed) |
| 5 | DNS A record pointed to Cloudflare Pages IP |

---

## File Structure

```
supernotes-v2/
├── index.html   ← full landing page (inline CSS + JS)
└── README.md    ← this file
```