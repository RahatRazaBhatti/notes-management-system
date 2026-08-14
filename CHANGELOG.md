# Notes Management System — Fixes & Improvements

Everything below was found by actually reading through your code (not
assumed or templated), and every backend change was verified by running
`manage.py check`, generating and applying migrations against a throwaway
database. Every frontend change was verified with a real `npm run build`
and lint pass.

## 🚨 Do this regardless of everything else

Your uploaded zip contained `backend/.env` with a **live Neon PostgreSQL
password**. It was correctly `.gitignore`'d and never committed to git, so
it isn't publicly exposed — but since the file left your machine as part of
this upload, rotate that database password when you get a chance. This
rebuilt project does not include your `.env` file at all; use the new
`.env.example` files as templates instead.

---

## App-breaking bugs (the app would not run as uploaded)

1. **`frontend/src/main.jsx` had no React entry point at all.**
   It contained a duplicate copy of `Navbar.jsx`'s code instead of the
   `ReactDOM.createRoot(...).render(...)` call. Nothing mounted to `#root`,
   so the app was blank no matter what. Rewritten as a proper entry point
   that also wires up `BrowserRouter`, `AuthProvider`, and a `Toaster`.

2. **`backend/requirements.txt` was saved as UTF-16.**
   `pip install -r requirements.txt` fails or misbehaves on most systems
   with this encoding. Converted to plain UTF-8.

3. **CSS import casing didn't match the files on disk**
   (`Navbar.css` vs `navbar.css`, `NoteCard.css` vs `notecard.css`,
   `Sidebar.css` vs `sidebar.css`, `FloatingButton.css` vs
   `Floatingbutton.css`). This works by accident on Windows/Mac
   (case-insensitive filesystems) but fails the build on Linux — which is
   what most CI pipelines and hosting platforms use. Confirmed by running
   `vite build`, which failed with "Could not resolve" errors until the
   files were renamed to match.

4. **`ALLOWED_HOSTS = []`.** Once `DEBUG=False`, Django rejects every
   request with a 400 error when this is empty. Now reads from an
   `ALLOWED_HOSTS` env var with a sane localhost default.

5. **Missing `DEFAULT_AUTO_FIELD`.** Your existing migrations use
   `BigAutoField`, but `settings.py` never declared this project-wide.
   Confirmed this by running `makemigrations`, which tried to generate a
   migration silently downgrading every model's primary key to a plain
   `AutoField`. Added the setting and regenerated a clean migration.

---

## Real functional bugs

6. **Trash/Restore didn't work at all.** `Dashboard.jsx` sends
   `PATCH { is_deleted: true }` to move a note to trash, but `is_deleted`
   was missing from `NoteSerializer`'s `fields` list — so DRF silently
   dropped it from every request. Added the field.

7. **`Category.__str__` had a typo** (`self.names` instead of `self.name`),
   which would raise `AttributeError` the moment Django admin tried to
   display a category.

8. **Notes always showed "Personal" as their category**, even when one was
   set. `NoteCard.jsx` read `note.category?.name`, but the API returns
   `category` as a plain ID and the name separately as `category_name`.
   Fixed to read `note.category_name`.

9. **No route protection.** `/dashboard` and `/settings` had zero auth
   guard — anyone could open them directly by URL, logged in or not. Added
   a `ProtectedRoute` component and wired it into both routes.

10. **Refresh tokens were stored but never used.** The backend issues a
    7-day refresh token on login, but the frontend's axios client had no
    401-handling at all — users were silently logged out the moment their
    1-hour access token expired. Added a proper refresh-and-retry
    interceptor.

11. **Settings page showed a hardcoded `"Username: rahat"`** for every
    user, regardless of who was actually logged in. Now pulls the real
    username from `AuthContext`.

12. **No way to register from the UI.** The backend already had a working
    `POST /api/register/`, but there was no Register page or route. Added
    one, linked from the Login page.

13. **A user could attach another user's category or tag to their note**
    (the note serializer never checked ownership of the `category`/`tags`
    IDs being submitted). Added ownership validation.

14. **Weak registration validation.** The registration serializer accepted
    any password (including empty-ish ones) and didn't enforce unique
    emails. Now runs Django's built-in password validators and rejects
    duplicate usernames/emails.

---

## Cleanup / polish

- Removed a JWT access token being printed to the browser console on every
  API request.
- Replaced `alert()`/inline error text with `react-hot-toast` notifications
  in Login, Register, Settings, Modal, and Dashboard — `react-hot-toast`
  was already a dependency but was never actually used anywhere.
- `global.css` and `theme.css` existed but were never imported anywhere, so
  none of the base reset/typography/background styling was ever applied.
  Now imported in `main.jsx`.
- Removed genuinely dead code: an empty `Cards.jsx`, empty `button.css` and
  `card.css`, a non-functional filter button in `SearchBar` with no
  handler, and a stale duplicate of `Dashboard.css` sitting in `/styles`
  (verified by diffing the two before deleting — the one still in use in
  `pages/` is the more complete, current version).
- Axios base URL was hardcoded to `http://127.0.0.1:8000` — now reads from
  `VITE_API_URL` with that same value as a local-dev fallback, so a
  production build can actually point at a real backend.
- Added DB indexes on `Note` for `(user, is_deleted)`, `(user, is_archived)`,
  `(user, is_favorite)` — these are exactly the fields the dashboard filters
  by on every load.
- Added `select_related("category")` / `prefetch_related("tags")` to the
  notes queryset to cut down on N+1 queries.
- Added API throttling (50/hour anonymous, 2000/hour authenticated) and
  production-only security headers (SSL redirect, secure cookies, XSS
  protection) that only kick in when `DEBUG=False`, so local dev is
  unaffected.
- `settings.py` no longer hard-crashes if `.env` is missing — falls back to
  sensible dev defaults instead, while still requiring you to set a real
  `SECRET_KEY`/`DATABASE_URL` for anything beyond local use.

---

## What I deliberately left alone

- **No pagination was added** to the notes/categories list endpoints. DRF's
  default pagination changes the response shape from a plain array to
  `{count, next, previous, results}`, which would silently break every
  frontend service that does `response.data` expecting an array. If your
  note count grows large enough to need paging, that's a coordinated
  frontend+backend change, not a drop-in setting.
- **Dependency versions were not changed** (React, Django, etc.) — I can't
  reliably verify what's current for this project's timeframe, and
  changing versions on faith risks breaking things I can't test here.
- **`window.confirm()` for delete/logout confirmations was kept as-is** —
  it's a working, if basic, confirmation pattern. A custom modal would be
  a nice upgrade but isn't a bug.

---

## Setup

**Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate      # venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env          # then fill in SECRET_KEY / DATABASE_URL
python manage.py migrate
python manage.py createsuperuser   # optional
python manage.py runserver
```

**Frontend**
```bash
cd frontend
npm install
cp .env.example .env          # defaults already match the backend above
npm run dev
```

Both were tested from a clean install in this environment: `manage.py
migrate` applies cleanly end-to-end, and `npm run build` produces a working
production bundle with no errors.

---

## Visual redesign (v2)

A full frontend visual redesign on top of everything above. No backend
logic, API contracts, state management, or data flow were touched — this
is styling and presentation only, verified with a real build and
screenshot pass (login, register, dashboard, note menu, modal, settings,
mobile, and empty states) using a locally seeded account.

**Direction:** 45% professional / 30% modern & colorful / 25% soft
feminine accents.

- **Palette** — deep aubergine ink (`#241627`) on a blush-white base, with
  a violet→rose brand gradient (`#8B5CF6 → #EC4899`) as the modern/colorful
  thread, plus gold/mint/sky used sparingly as accents. Tokens live in
  `src/styles/theme.css`.
- **Type** — Fraunces (soft serif) for headings, Plus Jakarta Sans for body
  and UI, loaded via Google Fonts in `index.html`.
- **Signature element** — note cards got a paper-note treatment: a small
  gradient corner-fold and a washi-tape strip that cycle through five
  accent colors by position, with a gentle lift-and-tilt on hover, done
  entirely with CSS (`:nth-child` + pseudo-elements), no JSX changes
  needed for the color cycling.
- **Motion** — staggered fade-ups on page load, hover lifts/glows on cards
  and buttons, a pop animation when favoriting, a pulsing floating action
  button, scale-in modals and dropdown menus. All motion respects
  `prefers-reduced-motion`.

**Every CSS file in the project was rewritten**: `theme.css`, `global.css`,
and the styles for Sidebar, Layout, Navbar, StatsCard, SearchBar, NoteCard,
FloatingButton, Modal, Login/Register, Settings, and Dashboard.

**Small presentational-only JSX changes** (no logic changed):
- `NoteCard.jsx` — the star icon is now directly clickable to toggle
  favorite (previously only reachable via the dropdown menu). It calls the
  same `onFavorite` prop that already existed.
- `StatsCard.jsx` — the color prop now applies to the icon badge instead
  of the whole card background; a white card with a colored icon badge
  reads more premium than a fully-gradient-filled card.
- `Dashboard.jsx` — the plain "Loading..." text became a proper spinner;
  "No Notes Found" became a context-aware empty state (different icon/copy
  for notes vs. favorites vs. archive vs. trash, and for an empty search).
- `Settings.jsx` — added a "back to notes" link. This wasn't optional
  polish: the Settings page had no navigation back to the dashboard at
  all, on the original design or this repo's version — it was a dead end
  reachable only by the browser's back button.

**A real conflict caught during this pass:** `pages/Dashboard.css` still
had its own `.stats-grid` / `.notes-grid` / `.note-card` rules left over
from before, which would have fought with the same-named selectors now
properly owned by `StatsCard.css` and `NoteCard.css` (same-specificity
cascade order would have made the load order matter, silently breaking
layout). Consolidated so each grid's container and items each have exactly
one owning file.

Fonts are loaded from Google Fonts over the network — if you're running
somewhere offline, either self-host the two font files or the app will
fall back to system serif/sans-serif gracefully (fonts are declared with
generic fallbacks in `theme.css`).

