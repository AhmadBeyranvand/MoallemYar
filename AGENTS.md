# AGENTS.md

This file describes the **moallemyar** project and provides guidance for AI agents working on the codebase.

---

## Project Overview

**moallemyar** (معلّم‌یار, "teacher's companion") is a Persian-language (Farsi) online exam/quiz platform built with Next.js. It lets users view exams, take tests (multiple choice, short answer, sortable answers), and manage questions through a teacher user panel.

- **Repo:** https://github.com/AhmadBeyranvand/moallemyar
- **Framework:** Next.js 13.5.2 (App Router)
- **UI library:** React 18.2 + Tailwind CSS 3.3.3 + Ant Design (antd) 5.10
- **Carousel:** react-slick / slick-carousel
- **Font:** Vazirmatn (Persian)
- **Language/direction:** Persian (Farsi), RTL (`<html lang="fa">`)
- **Package manager:** Yarn (`.yarnrc.yml`, `yarn.lock`, `.pnp.cjs`) — also has `bun.lock` and `package-lock.json` present but Yarn PnP is the configured setup.

---

## Tech Stack & Dependencies

| Dependency | Purpose |
|---|---|
| `next` 13.5.2 | App Router framework |
| `react` 18.2 / `react-dom` 18.2 | UI |
| `tailwindcss` 3.3.3 | Styling |
| `antd` 5.10 | UI components (Input, Tag, Space, etc.) |
| `react-slick` / `slick-carousel` | Exam carousel slider |
| `vazirmatn` | Persian web font |

Scripts (in `package.json`):
- `dev` — `next dev`
- `build` — `next build`
- `start` — `next start`
- `lint` — `next lint`

---

## Project Structure

```
src/
├── app/
│   ├── layout.js            # Root layout, <html lang="fa">, metadata
│   ├── globals.css          # Global styles
│   ├── favicon.ico
│   ├── page.js              # Home page -> renders <Examarea />
│   └── UserPanel/
│       ├── layout.js
│       ├── page.js          # Teacher dashboard (StatBox + Examarea)
│       ├── Sidebar.js       # Sidebar navigation
│       ├── MenuMobile.js    # Mobile menu
│       ├── NewQuestion/     # Question creation flow
│       ├── StyleSidbar.module.css
│       └── userpanel_globals.css
├── components/
│   ├── Examarea.js          # Latest exams section (uses SlickSlider)
│   ├── Exambox.js           # Individual exam card
│   ├── PreviewExam.js       # Exam preview
│   ├── Slick.js             # Slick slider wrapper
│   ├── TestAnswer.js        # Short-answer input -> Persian comma-separated tags
│   ├── TestAnswerArea.js    # Test answer area
│   ├── SortableTestAnswer/  # Sortable answer component
│   ├── Box.js / box.module.css
│   ├── StatBox.js           # Dashboard stat card
│   └── Topbar.js
├── assets/
│   └── logo/
public/                      # Static assets
```

Styling conventions: Tailwind utility classes + CSS Modules (`*.module.css`) for component-scoped styles. Persian color tokens in `tailwind.config.js` (`textColor`, `dateColor`, `linkHoerColor`, `bermuda`, etc.).

---

## Key Behavioral Details

- **RTL/Persian:** The site is right-to-left. When adding UI, respect RTL (e.g., `lang="fa"`, Persian punctuation like `،` used in `TestAnswer.js`). `TestAnswer.js` converts spaces to Persian commas (`،`) for tag separation.
- **Client components:** Interactive components (e.g., `TestAnswer.js`) use `"use client"`.
- **Ant Design:** Prefer `antd` components (`Input.TextArea`, `Tag.CheckableTag`, `Space`) for form/UI elements.
- **No backend/API yet:** Currently a frontend-only Next.js app; data is static/mocked inside components.

---

## Conventions for AI Agents

1. **Language:** UI text is Persian (Farsi). Keep copy in Persian; comments in code may be English or Persian.
2. **Styling:** Use Tailwind classes primarily; use CSS Modules only when component-scoped styles are needed. Follow existing color tokens from `tailwind.config.js`.
3. **Font:** Vazirmatn is the project font — do not introduce other fonts without reason.
4. **Components:** Keep components small and functional; place new UI under `src/components/`, new routes under `src/app/`.
5. **Next.js version:** This is Next.js 13.5 (App Router, `app/` directory). Use `next/link` for navigation, `next/image` for images, and `"use client"` where hooks/browser APIs are needed.
6. **Package manager:** Use `yarn` (PnP) for installs: `yarn add <pkg>`. Avoid `npm` unless necessary.
7. **Commit style:** History shows concise imperative messages (e.g., "Add input to SortableTestAnswerArea and set styles"). Match that tone.

---

## Getting Started

```bash
# Install dependencies (Yarn PnP)
yarn install

# Run dev server
yarn dev

# Open http://localhost:3000

# Build
yarn build

# Lint
yarn lint
```

---

## Notes

- The `README.md` contains generic create-next-app boilerplate and references `app/page.js` — the actual home page is `src/app/page.js` rendering `<Examarea />`.
- `next.config.js` is minimal (empty config object).
- `jsconfig.json` exists for path aliases (`@/` maps to `src/`).
