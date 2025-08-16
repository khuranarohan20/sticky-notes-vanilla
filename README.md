
# Sticky Notes Lite — Project Specification (Vanilla HTML/CSS/JS)

**Version:** 1.0  
**Date:** August 16, 2025  
**Prepared by:** _Rohan Khurama_  
**Intended audience:** Frontend intern

---

## 1) Project Overview

Build a single‑page **Sticky Notes** board using **only vanilla HTML, CSS, and JavaScript**. Users can create, edit, color, pin, search, and delete notes. No drag‑and‑drop, no timers, no frameworks.

**Primary goals**
- Practice **DOM manipulation** (create/update/remove cards, inline editing, filtering).
- Use **`localStorage`** for persistent data (notes, theme).
- Use **`sessionStorage`** for per‑tab UI state (draft, search, filter).
- Produce a responsive, accessible UI with clean CSS.

---

## 2) Learning Outcomes

By completing this project you will be able to:
- Persist and retrieve app state using `localStorage` and `sessionStorage`.
- Implement debounced input handlers and event delegation.
- Build accessible, responsive UIs with CSS variables and grid layout.
- Organize small apps with a minimal module structure.

---

## 3) Scope

### In‑Scope
- Add, edit (inline), delete notes.
- Pin notes; sorting: **pinned first**, then by `updatedAt` (desc).
- Color presets: **yellow, blue, pink, green**.
- Live search (title/body) + color filter.
- Theme toggle (light/dark) with CSS variables.
- Persistence via `localStorage`/`sessionStorage`.
- Import/Export JSON (replace or merge on import).

### Out‑of‑Scope
- Frameworks or build tools (React, Vue, bundlers).
- Drag‑and‑drop, Kanban columns, timers, auth, or any backend.
- Browser extensions or service workers (optional stretch).

---

## 4) Functional Requirements

### 4.1 Notes CRUD
- **Create** a note with fields:
  - `title` (required), `body` (optional), `color` (one of: yellow|blue|pink|green), `pinned` (boolean).
- **Edit inline**:
  - Clicking the title/body turns it into an input/textarea.
  - **Enter** saves title edits; **Esc** cancels and restores previous text.
  - Body edits save on blur; update `updatedAt` on every save.
- **Delete**: trash button on each card (confirm with `confirm()` is OK).

### 4.2 Pinning & Sorting
- Toggle pin on each card.
- Sorting order: pinned notes first (true > false), then `updatedAt` descending.

### 4.3 Search & Filter
- Search box filters notes live by title/body (case‑insensitive).
- Color filter dropdown: **All, Yellow, Blue, Pink, Green**.
- Show active filter as a removable chip (e.g., “Color: Blue ×”).

### 4.4 Theme Toggle
- Light/Dark/System (system optional) via CSS variables.
- Persist the chosen theme.

### 4.5 Persistence Keys
- **`localStorage`**
  - `sticky.notes` → Array of note objects (schema below).
  - `sticky.theme` → `"light" | "dark"` (or `"system"` if implemented).
- **`sessionStorage`**
  - `sticky.draft` → unsaved “new note” draft (`title`, `body`, `color`, `pinned`).
  - `sticky.ui` → `{ search: string, color: "all" | "yellow" | "blue" | "pink" | "green" }`.

### 4.6 Import / Export
- **Export**: downloads `sticky-notes.json` containing `sticky.notes`.
- **Import**: uploads JSON; validate type = array; option to **Replace** or **Merge** (Replace is sufficient for MVP).

---

## 5) Non‑Functional Requirements

- **Accessibility:** Keyboard operable; visible focus outlines; semantic HTML; label controls.
- **Responsiveness:** Mobile first; grid that wraps to fit cards; no horizontal scroll.
- **Performance:** No obvious jank with 200 notes; debounce search (≈300–500ms).
- **Browser Support:** Latest Chrome/Firefox/Safari/Edge.

---

## 6) UI & Interaction Details

### 6.1 Layout (reference)
- **Header (sticky):** App title, Search input, Color filter, Theme toggle, Export, Import.
- **Composer:** New note inputs (title, body), color swatches (4), “Pin” checkbox, **Add Note** button.
- **Board (grid):** Cards with color background; Pin and Delete buttons; Title input; Body textarea.
- **Empty State:** “No notes yet. Add one!”

### 6.2 States & Micro‑interactions
- Hover states for buttons, cards lift subtly.
- Pressed/focus states are distinct and meet contrast guidelines.
- Pinned = different icon (📌 vs 📍).

---

## 7) Data Model

### 7.1 Note Object (localStorage)
```json
{
  "id": "n_172395213",
  "title": "Grocery",
  "body": "Milk, dal, rice",
  "color": "yellow",
  "pinned": true,
  "createdAt": 1723952000000,
  "updatedAt": 1723952100000
}
```

### 7.2 Session Draft (sessionStorage)
```json
{ "title": "…", "body": "…", "color": "yellow", "pinned": false }
```

### 7.3 Session UI (sessionStorage)
```json
{ "search": "milk", "color": "all" }
```

---

## 8) File & Code Structure

```
/sticky-notes
  index.html
  /css
    styles.css
  /js
    storage.js   // safe JSON get/set for LS/SS
    app.js       // state, render, events
  /assets
    (optional icons)
```

**Constraints**
- Only vanilla HTML/CSS/JS (ES modules allowed).
- No external libraries except a local icon font or SVGs.
- Keep functions small; use event delegation for board actions.

---

## 9) Element IDs & Event Map (reference)

- `#search` — `input` → update `sticky.ui.search` (debounced) → `render()`.
- `#colorFilter` — `change` → update `sticky.ui.color` → `render()`.
- `#themeBtn` — `click` → toggle theme → persist `sticky.theme`.
- `#newTitle`, `#newBody` — `input` → update `sticky.draft` in sessionStorage.
- `.swatch[data-color]` — `click` → set draft color.
- `#newPin` — `change` → set draft pinned.
- `#addBtn` — `click` → validate & push new note; persist; clear draft; `render()`.
- `#board` (event delegation):
  - `.pin` — toggle pin; update `updatedAt`; persist; `render()`.
  - `.del` — confirm & delete; persist; `render()`.
  - `.t` `.b` — `input/blur/keydown(Enter|Esc)` to save/cancel inline edits.

---

## 10) Acceptance Criteria (Demo Checklist)

- [ ] Refreshing the page restores notes and theme from **localStorage**.  
- [ ] Refreshing mid‑compose restores draft (title/body/color/pin) from **sessionStorage**.  
- [ ] Search and color filter update the view live without reload.  
- [ ] Pinned notes appear before unpinned; more recently edited notes appear first.  
- [ ] Importing a valid JSON replaces the board; exporting downloads the same schema.  
- [ ] No console errors or unhandled rejections.

---

## 11) Manual Test Plan (Happy Path & Edge Cases)

1. **Create note** with title only → card appears with correct color and timestamps.  
2. **Edit title/body** → `updatedAt` increases; order updates accordingly.  
3. **Pin toggle** moves card into the pinned group.  
4. **Search** for a word in body → only matching cards remain.  
5. **Filter** to “Blue” → only blue cards display; chip shows “Color: Blue ×”.  
6. **Delete** a note → confirmation shown; note removed; not present after reload.  
7. **Draft**: type in composer, reload → fields and selections are restored for this tab only.  
8. **Import/Export**: export JSON; clear all; import the same file → notes restored.

Edge cases:
- Empty title → prevent add; show inline error.
- Large body text → textarea scrolls; layout remains stable.
- XSS: Ensure text is escaped when rendering to HTML.

---

## 12) Accessibility Requirements

- Use semantic HTML (`<header>`, `<main>`, `<section>`, `<button>`, `<label>`).  
- Labels for inputs; use `aria-label` for icon buttons (Pin/Delete/Theme).  
- Keyboard support:
  - Tab order follows visual order.
  - Enter saves inline title edits; Esc cancels.
- Color contrast meets WCAG AA; do not rely only on color to convey pin state.

---

## 13) Deliverables

1. Source folder `/sticky-notes` with the structure above.  
2. **README.md** with:
   - Project overview, how to run (open `index.html` via Live Server or simple HTTP server).
   - Features implemented, known issues, stretch goals attempted.
3. A short **demo video** (≤2 minutes) or animated GIF showing core flows.

---

## 14) Evaluation Rubric (100 pts)

- **Functionality** (30) – CRUD, pin/sort, search/filter, import/export work.  
- **Code quality** (20) – clear structure, naming, comments, no dead code.  
- **UX & Accessibility** (20) – responsive, keyboard friendly, ARIA/labels present.  
- **Data integrity** (15) – correct storage keys and schema; safe JSON handling.  
- **Polish** (15) – empty states, hover/focus, basic animations, error handling.

---

## 15) Milestones (suggested)

- **Day 1:** Layout + storage helpers + basic create/delete.  
- **Day 2:** Inline edit + pin/sort + search/filter.  
- **Day 3:** Theme toggle + import/export + QA + README + polish.

---

## 16) Stretch Goals (Optional)

- Undo last action (simple in‑memory stack).  
- Tag chips per note + filter by tag.  
- “Archive” instead of permanent delete.  
- Service worker for offline caching.

---

## 17) Starter Snippets (Optional Reference)

> You may provide these to interns, or ask them to implement from scratch.

**`storage.js` (safe wrappers)**
```js
export const store = {
  getLS(k, fb) { try { return JSON.parse(localStorage.getItem(k)) ?? fb; } catch { return fb; } },
  setLS(k, v)  { localStorage.setItem(k, JSON.stringify(v)); },
  getSS(k, fb) { try { return JSON.parse(sessionStorage.getItem(k)) ?? fb; } catch { return fb; } },
  setSS(k, v)  { sessionStorage.setItem(k, JSON.stringify(v)); },
};
```

**Keys (must match)**
- `sticky.notes`, `sticky.theme`, `sticky.draft`, `sticky.ui`

---

## 18) Submission Instructions

- Push to a public Git repository (GitHub/GitLab/Bitbucket).  
- Share the repo link + demo video/GIF.  
- Include your name in README and list which requirements and stretch goals you completed.

---

**End of Specification**
