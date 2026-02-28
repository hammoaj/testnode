# Strapi Frontend Plan — Vanilla JS / HTML / CSS

## Overview

A single-page application (SPA) served from the existing Express static
server (`/public`) that consumes a Strapi REST API. No frameworks, no
bundlers, no transpilers — just plain browser-native code.

---

## 1. Directory Structure

```
public/
├── index.html          # Shell page — mounts every view
├── 404.html            # Already exists
├── 500.html            # Already exists
├── css/
│   ├── reset.css       # Minimal CSS reset
│   ├── variables.css   # Custom properties (colours, spacing, type)
│   ├── layout.css      # Grid/flex page skeleton
│   ├── components.css  # Buttons, cards, forms, modals, tables
│   └── utilities.css   # Helper classes (.hidden, .sr-only, …)
├── js/
│   ├── config.js       # STRAPI_BASE_URL and global constants
│   ├── api.js          # Fetch wrapper — all Strapi REST calls
│   ├── auth.js         # JWT storage, login, register, logout
│   ├── router.js       # Hash-based client-side router
│   ├── components/
│   │   ├── navbar.js   # Top navigation, auth state indicator
│   │   ├── toast.js    # Notification/flash messages
│   │   └── modal.js    # Reusable confirm / form modal
│   └── views/
│       ├── home.js     # Landing / content listing
│       ├── login.js    # Login form
│       ├── register.js # Registration form
│       ├── articles.js # List, create, edit, delete articles
│       └── profile.js  # Logged-in user profile
└── assets/
    └── logo.svg
```

---

## 2. HTML Shell (`index.html`)

One HTML file acts as the app shell:

```
<nav id="navbar"></nav>
<main id="view"></main>
<div id="toast-container"></div>
<div id="modal-container"></div>
```

All scripts are loaded as `type="module"` ES modules:

```html
<script type="module" src="/js/router.js"></script>
```

---

## 3. JavaScript Architecture

### 3.1 Config (`config.js`)

```js
export const STRAPI_URL = 'http://localhost:1337';
export const API_URL    = `${STRAPI_URL}/api`;
```

### 3.2 API Wrapper (`api.js`)

A thin `apiFetch` function handles all HTTP communication:

- Reads the JWT from `localStorage` and appends `Authorization: Bearer …`
- Sets `Content-Type: application/json` on mutation requests
- Throws structured errors so callers can react (401 → redirect to login, etc.)
- Supports `GET`, `POST`, `PUT`, `DELETE`

```js
export async function apiFetch(path, options = {}) {
  const token = auth.getToken();
  const res = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  });
  if (!res.ok) throw await res.json();
  return res.json();
}
```

### 3.3 Auth Module (`auth.js`)

Responsibilities:
- `login(identifier, password)` → POST `/api/auth/local` → store JWT + user
- `register(username, email, password)` → POST `/api/auth/local/register`
- `logout()` → clear `localStorage`
- `getToken()` / `getUser()` → read from `localStorage`
- `isAuthenticated()` → boolean helper

JWT is stored in `localStorage` under the key `strapi_jwt`.
User object is stored under `strapi_user`.

### 3.4 Router (`router.js`)

Hash-based routing (`#/path`) keeps the existing Express server simple —
no server-side route handling required.

```
Route table
───────────────────────────────────────
#/              → views/home.js
#/login         → views/login.js
#/register      → views/register.js
#/articles      → views/articles.js
#/articles/new  → views/articles.js (create mode)
#/articles/:id  → views/articles.js (edit mode)
#/profile       → views/profile.js
```

The router:
1. Listens to `window.hashchange` and `DOMContentLoaded`
2. Matches the current hash against the table
3. Calls `view.render(params)` which returns a DOM node or HTML string
4. Injects the result into `#view`
5. Applies a guard — protected routes redirect to `#/login` if no token

### 3.5 Views

Each view module exports a single `render(params)` function that:
- Builds HTML as a template literal
- Attaches event listeners after injection
- Calls `api.js` functions and updates the DOM on response

**`views/home.js`** — public landing page, lists published articles using
`GET /api/articles?populate=*`.

**`views/login.js`** — form → `auth.login()` → redirect `#/articles`.

**`views/register.js`** — form → `auth.register()` → auto-login → redirect.

**`views/articles.js`** — authenticated, full CRUD:
- List: `GET /api/articles`
- Create: `POST /api/articles` (renders inline form)
- Edit: `PUT /api/articles/:id`
- Delete: `DELETE /api/articles/:id` (confirm modal)

**`views/profile.js`** — `GET /api/users/me`, display-only.

### 3.6 Components

**`navbar.js`** — renders navigation links; swaps between
"Login / Register" and "Articles / Profile / Logout" based on
`auth.isAuthenticated()`. Re-renders on each route change.

**`toast.js`** — `showToast(message, type)` where `type` is
`'success' | 'error' | 'info'`. Auto-dismisses after 3 s.

**`modal.js`** — `showModal({ title, body, onConfirm })`. Used for delete
confirmations and any secondary forms.

---

## 4. CSS Architecture

All stylesheets are linked in `<head>` in load order:

```html
<link rel="stylesheet" href="/css/reset.css">
<link rel="stylesheet" href="/css/variables.css">
<link rel="stylesheet" href="/css/layout.css">
<link rel="stylesheet" href="/css/components.css">
<link rel="stylesheet" href="/css/utilities.css">
```

### 4.1 Custom Properties (`variables.css`)

```css
:root {
  --color-primary:   #4945FF;
  --color-danger:    #EE5E52;
  --color-success:   #5CB176;
  --color-bg:        #F6F6F9;
  --color-surface:   #FFFFFF;
  --color-text:      #32324D;
  --color-muted:     #666687;
  --radius:          4px;
  --shadow-sm:       0 1px 4px rgba(33,33,52,.1);
  --font:            'Inter', system-ui, sans-serif;
  --spacing-1: 4px; --spacing-2: 8px; --spacing-3: 12px;
  --spacing-4: 16px; --spacing-6: 24px; --spacing-8: 32px;
}
```

### 4.2 Layout (`layout.css`)

- `body` uses a centered column (max-width 1200 px, padding 0 var(--spacing-6))
- `#navbar` is a sticky top bar
- `#view` has top padding to clear the navbar
- A `.container` class for centred content areas
- A simple 12-column CSS Grid helper `.grid-cols-{n}` for responsive lists

### 4.3 Components (`components.css`)

| Selector           | Purpose                                 |
|--------------------|------------------------------------------|
| `.btn`, `.btn--primary`, `.btn--danger` | Button variants |
| `.card`            | White surface card with shadow           |
| `.form-group`      | Label + input stacked pair               |
| `.input`           | Text / email / password inputs           |
| `.table`           | Full-width data table                    |
| `.badge`           | Status chips (Published / Draft)         |
| `.modal-overlay`   | Full-screen overlay for modals           |
| `.toast`           | Slide-in notification strip              |
| `.spinner`         | CSS-only loading indicator               |

### 4.4 Utilities (`utilities.css`)

`.hidden`, `.sr-only`, `.text-center`, `.text-right`, `.mt-*`, `.mb-*`,
`.flex`, `.flex-between`, `.gap-*`, `.truncate`.

---

## 5. Strapi API Endpoints Used

| Method | Endpoint                        | Auth required | Purpose               |
|--------|---------------------------------|---------------|-----------------------|
| POST   | `/api/auth/local`               | No            | Login                 |
| POST   | `/api/auth/local/register`      | No            | Register              |
| GET    | `/api/users/me`                 | Yes           | Current user profile  |
| GET    | `/api/articles`                 | No            | List articles         |
| GET    | `/api/articles/:id`             | No            | Single article        |
| POST   | `/api/articles`                 | Yes           | Create article        |
| PUT    | `/api/articles/:id`             | Yes           | Update article        |
| DELETE | `/api/articles/:id`             | Yes           | Delete article        |

Strapi's REST response format wraps data in `{ data: [...], meta: {...} }`.
The API wrapper unwraps this so view code always works with plain arrays/objects.

---

## 6. Authentication Flow

```
User fills login form
        │
        ▼
auth.login() → POST /api/auth/local
        │
  ┌─────┴──────┐
  │ 200 OK     │ Error (400/401)
  │            │
  ▼            ▼
Store JWT     showToast('Invalid credentials', 'error')
in localStorage
  │
  ▼
router.navigate('#/articles')
navbar.render()  ← updates nav links
```

On every page load, `router.js` checks `auth.isAuthenticated()`. For
protected routes, if no token is present, redirect to `#/login` with the
intended path saved so the user returns there after login.

---

## 7. Express Server Changes

Minimal — only one addition to `server/server.js`:

```js
// Proxy requests to Strapi to avoid CORS issues in development
const { createProxyMiddleware } = require('http-proxy-middleware');
app.use('/api', createProxyMiddleware({
  target: process.env.STRAPI_URL || 'http://localhost:1337',
  changeOrigin: true,
}));
```

This means the browser always talks to the same origin. In production, a
reverse proxy (nginx, IBM Cloud routing rules) handles this instead.

---

## 8. Implementation Order

1. **Scaffolding** — create all empty files/folders, link CSS in `index.html`
2. **Config + API wrapper** — `config.js`, `api.js` with error handling
3. **Auth module** — `auth.js`, login/register views, navbar auth state
4. **Router** — hash router with guard middleware
5. **Home view** — public article listing (read-only)
6. **Articles CRUD view** — protected, full create/edit/delete
7. **Profile view** — display current user info
8. **Components polish** — toast, modal, spinner
9. **CSS** — all stylesheet files filled in
10. **Proxy middleware** — add to `server.js`, add `http-proxy-middleware` dep
11. **Manual smoke test** — verify each route and CRUD operation against a
    local Strapi instance

---

## 9. Assumptions & Constraints

- Strapi version **4.x** (REST API v4 response envelope `{ data, meta }`)
- A single content type **Article** with fields: `title` (string),
  `content` (rich text / text), `publishedAt` (datetime managed by Strapi)
- No build step — files are served as-is; ES module `import/export` syntax
  is used and supported by all modern browsers
- Authentication uses Strapi's built-in local provider (username + password)
- No image/media upload in scope for the initial plan
