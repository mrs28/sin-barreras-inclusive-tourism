# AGENTS.md — Accessible Museum Audio Guide · Sin Barreras

> Conventions file that AI coding agents (v0, Cursor, Claude Code) read automatically. It lives at the
> project root.
>
> **Priority order:** accessibility and security first, performance second.
>
> **Language:** developer-facing content (this file, commits, code, comments) in **English**; product/UI
> copy shown to users stays in **Spanish** (e.g. "Reproducir narración", "Sala 2").

---

## 1. Project context

A **mobile-first** web app that opens in the phone browser. It is an **accessible museum audio guide**
for blind and low-vision visitors. Target: **WCAG 2.2 level AA**. UI language: Spanish.

The primary user navigates with a **screen reader** (VoiceOver / TalkBack), so **focus order, semantic
HTML, and voice announcements** matter more than visuals. It is **one universal interface** — no
separate "colorblind" vs "sighted" mode.

---

## 2. Stack

**Next.js (App Router)** + **React** + **TypeScript** + **Tailwind CSS**.

---

## 3. Architecture and separation of concerns

**Server Components by default.** Use `"use client"` only for components with interaction or browser
state (the audio player, prev/next navigation).

**Frontend / backend boundary — do not cross it:**

| Frontend (this app) | Backend (Java, team) |
|---|---|
| UI, state, rendering, focus, accessibility | Stores the TTS API key as an env var |
| Plays the `audioUrl` it receives | Generates audio once and caches it |
| Handles loading / error / empty states | Queries the DB and exposes the endpoints |

The frontend **never** calls the voice provider directly — that would expose the key.

```
src/
  app/            # routes (App Router): room, painting
  components/     # reusable UI (Button, StatusChip, ArtworkCard...)
  lib/            # API fetching, types, helpers
```

*Source: `docs/contrato-endpoints-museo.md`.*

---

## 4. Security — non-negotiable

1. **No API keys in the client.** Everything in the browser is public and inspectable.
2. **Nothing sensitive in `NEXT_PUBLIC_*`.** Secrets are server-side env vars (Vercel dashboard, not
   the code or the repo).
3. The frontend **only plays `audioUrl`**; it never calls the TTS provider.
4. `audioUrl` must be a **signed URL with expiration** or public-read, never an internal path.
5. **Handle every state, not just the happy path:** loading, empty (`paintingsCount: 0`), network /
   5xx error (text + retry, not color only), 404 (invalid id), audio unavailable (`audioUrl: null`
   or `202`).

*Source: `docs/contrato-endpoints-museo.md`.*

---

## 5. Accessibility — the priority (WCAG 2.2 AA)

### The 7 design-system rules
1. **Color never alone** — info uses ≥ 2 channels (color + icon + text).
2. **Survives grayscale** — if desaturating loses a distinction, it is wrong.
3. **High contrast always** — 4.5:1 normal text, 3:1 large text.
4. **Large, scalable text in `rem`** — never fixed `px` for text; respect OS zoom.
5. **Single centered column**, large elements; nothing critical in edges/corners.
6. **Redundancy** — every state/action is communicated in several ways at once.
7. **Universal semantic layer** — semantic HTML + ARIA on every component.

### In the code
- `<main>`, headings in order (h1 → h2), **real `<button>`** elements (not clickable `div`s), real
  labels (`aria-label` or visible text, never placeholder only).
- **`aria-live` regions:** orientation = `polite` (receives focus on load); audio end = `assertive`.
- **No autoplay** — narration starts only on explicit user action.
- **The player is a real state machine**, one state at a time (Idle → Playing → Paused → Finished).
  The primary button always shows an **action** ("Reproducir" → "Pausar" → "Reanudar"), never a state.
- Respect `prefers-color-scheme`, `prefers-contrast`, `prefers-reduced-motion`. No flashing > 3/sec.

### Design tokens
**Colors** — neutrals carry the contrast; Okabe-Ito accents are reinforcement only, always paired with
icon + text. Semantic text always uses ink/paper to guarantee contrast.
```css
/* Dark theme — default (reduces glare / photophobia) */
--bg: #0B0B0C;  --surface: #1A1A1C;  --text: #F2F2F0;  --border: #E6E6E6;

/* Light theme */
--paper: #FAFAF8;  --surface-light: #FFFFFF;  --ink-900: #0D0D0D;  --ink-700: #2B2B2B;  --border-strong: #1A1A1A;

/* Okabe-Ito accents (colorblind-safe) — reinforcement only, never the sole indicator */
--info: #0072B2;  --success: #009E73;  --warning: #E69F00;  --error: #D55E00;
```
**Type:** Atkinson Hyperlegible; base `1.125rem` (18px min); body weight 500, strong 700 (≤ 300 forbidden).
**Spacing / targets:** touch target min 44px (48px recommended); ≥ 8px between buttons.
**Focus / layout:** focus ring 3px visible, 2px offset; content `max-width: 480px`, single column.

### Pre-delivery checklist
- [ ] Readable in black and white? (grayscale test)
- [ ] Every state has icon + text, not color only?
- [ ] Contrast ≥ 4.5:1? (WebAIM Contrast Checker)
- [ ] Text scales with the phone's font size?
- [ ] Targets ≥ 44px and ≥ 8px apart?
- [ ] Screen reader announces every control with a clear label?

*Source: `docs/design-system-museo.md` and `docs/prompt-v0-FINAL-con-design-system.md` (vs. II).*

---

## 6. Performance — curated subset

> Subset relevant to a small app; the rest of Vercel's rules is premature optimization for this MVP.

- **Fetch in Server Components** when the data does not depend on interaction.
- **`Promise.all()` for independent fetches** — avoid waterfalls.
- **Suspense boundaries** to stream loading states.
- **Direct imports, avoid barrel files** — import from the real path.
- **`next/image` and `next/font`** for images and fonts.
- **Do not define components inside other components.**

*Source: [Vercel React Best Practices](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices).*

---

## 7. Out of scope (frontend)

**Voice/TTS** is handled by the backend. The frontend only renders the UI and plays the `audioUrl`.

---

## 8. Commit convention

**Conventional Commits:** `type: short description in present tense`.

`feat:` new functionality · `fix:` bug fix · `docs:` documentation · `refactor:` restructure without
behavior change · `style:` formatting only · `test:` tests · `chore:` maintenance.

Examples: `feat: painting screen with accessible audio player` · `fix: announce audio-end via aria-live`.
