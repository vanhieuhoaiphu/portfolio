# Portfolio website: design

Date: 2026-12-11
Owner: vanhieuhoaiphu
Status: approved by the user in chat (2026-12-11)

## Goal

A personal portfolio site used for job hunting as a **Fullstack Developer**.
Recruiters get one link that shows who the owner is, what they build and how to contact them.
The repo itself is public, so its code is also part of the pitch.

## Decisions

| Topic | Decision |
| --- | --- |
| Format | Website (not only a GitHub profile README) |
| Repo | `vanhieuhoaiphu/portfolio`, public, local path `C:\Users\VANHI\hieu\portfolio` |
| Stack | Next.js (App Router) + TypeScript + Tailwind CSS, `output: "export"` (static HTML) |
| Languages | English and Vietnamese, routes `/en` and `/vi`; `/` redirects to `/en` |
| i18n | No i18n library: two dictionaries for UI strings + bilingual content files |
| Content | Edited in `content/`, never inside components |
| Deploy | Out of scope now; the static `out/` folder must work on Vercel or GitHub Pages later |
| 3D | Three.js only as a Hero accent (low-poly desk scene), via `@react-three/fiber` + `@react-three/drei`; the rest of the site stays plain HTML |

## Out of scope

Deployment, blog, CMS, contact form with a backend (contact uses `mailto:`), analytics.

## Structure

```
app/
  layout.tsx            root html shell, fonts, theme script
  page.tsx              redirects / to /en
  [lang]/layout.tsx     sets <html lang>, metadata per language, header/footer
  [lang]/page.tsx       the one-page site, sections in order
components/
  Header.tsx            name, section nav, language switch, theme toggle
  sections/Hero.tsx
  sections/About.tsx
  sections/Skills.tsx
  sections/Projects.tsx
  sections/Experience.tsx
  sections/Contact.tsx
  ProjectCard.tsx
  hero3d/
    HeroScene.tsx       <Canvas>, camera, lights, pointer parallax (client only)
    DeskModel.tsx       desk, laptop, mug, plant, lamp built from primitives
    CodeScreen.ts       canvas texture with typing code lines for the laptop screen
    HeroVisual.tsx      decides 3D vs static fallback, lazy-loads HeroScene
lib/
  i18n.ts               Lang type ("en" | "vi"), list of langs, t(text, lang) helper
content/
  profile.ts            name, title, summary, about, email, links, cv path
  skills.ts             groups: Frontend, Backend, Database, DevOps & tools
  projects.ts           list of projects (sample entries to replace)
  experience.ts         list of jobs (sample entries to replace)
  ui.ts                 UI strings (section titles, buttons) in en + vi
public/
  cv/                   CV PDF(s) placed here by the owner
  projects/             project screenshots
```

## Content model

Every text a visitor reads is a `Localized` value: `{ en: string; vi: string }`.
A helper `t(value, lang)` returns the right string.
TypeScript makes a missing translation a type error.

- **Project**: `slug`, `name`, `summary: Localized`, `highlights: Localized[]`, `stack: string[]`, `image?`, `liveUrl?`, `sourceUrl?`, `private: boolean`.
  Private projects show a "Private source" badge and only the live link.
- **Experience**: `company`, `role: Localized`, `start`, `end?` (missing end = "Present"), `points: Localized[]`, `stack: string[]`.
- **Skills**: groups with a `title: Localized` and `items: string[]`.
- **Profile**: `name`, `title: Localized`, `summary: Localized`, `about: Localized[]`, `location: Localized`, `email`, `github`, `linkedin?`, `cv: { en?: string; vi?: string }`.

Sample content uses the owner's public facts only (name, GitHub, real stack).
Every placeholder the owner must fill in is marked with `TODO(owner)` so `grep TODO` finds them all.

## Page

One scrolling page per language, sections in this order, each with an `id` for the header nav:

1. **Hero**: name, title, short summary, buttons "Download CV" and "Contact".
2. **About**: 2–3 short paragraphs.
3. **Skills**: grouped chips.
4. **Projects**: responsive grid of cards (image, name, summary, highlights, stack, links).
5. **Experience**: vertical timeline.
6. **Contact**: email (`mailto:`), GitHub, LinkedIn.

Header: section links (collapse to a menu on mobile), language switch that keeps the current section hash, theme toggle.

## Hero 3D scene

- **Scene**: a low-poly work desk: desk, laptop whose screen shows code lines being typed, coffee mug with a little steam, potted plant, desk lamp. Flat-shaded, soft colours that match the site theme (separate palette for dark and light).
- **Models**: built in code from Three.js primitives, no downloaded `.glb` files, so there are no asset licences and the bundle stays small.
- **Motion**: slow idle float, the camera eases a few degrees toward the pointer (parallax); on touch devices it reacts to scroll instead. No orbit controls, no zoom, so it never traps the page scroll.
- **Layout**: desktop = text left, scene right; mobile = scene above the text with a smaller height.
- **Loading**: `HeroScene` is loaded with `next/dynamic` and `ssr: false` after the page is interactive; the Hero text renders first and never waits for WebGL.
- **Fallback**: a static image of the scene (`public/hero-desk.png`) is shown when WebGL is unavailable, when `prefers-reduced-motion: reduce` is set, or while the scene loads.
- **Performance**: `dpr` capped at 1.5, `frameloop` paused when the Hero is off screen (IntersectionObserver), target 60 fps on a mid-range laptop.
- **Accessibility**: the canvas is decorative (`aria-hidden`), all information stays in HTML text.

## Behaviour

- Dark/light theme: follows the OS by default, the toggle saves the choice in `localStorage`; an inline script sets the class before paint to avoid a flash.
- `generateStaticParams` builds `/en` and `/vi`; any other lang returns `notFound()`.
- `/` → `/en` with a client-side redirect plus `<meta http-equiv="refresh">`, because static export has no server redirects.
- Metadata per language: title, description, Open Graph, `alternates.languages` for en/vi.
- Images use `unoptimized` (required by static export).
- Download CV hides itself when no CV file is configured for that language.

## Quality gates

- `npm run lint` exits 0.
- `npm run typecheck` (`tsc --noEmit`) exits 0.
- `npm run build` exits 0 and produces `out/en/index.html` and `out/vi/index.html`.
- The 3D chunk is not part of the first-load JS of `/en` (checked in the build output).
- Browser checks (layout at mobile/desktop, language switch, theme toggle, 3D canvas renders, static fallback with reduced motion) go to the QA bot as a Playwright flow, per the team rules.

## README

Explains: what the site is, how to run it, where to edit content (`content/`), how to add a CV and screenshots, how to deploy to Vercel or GitHub Pages later.
