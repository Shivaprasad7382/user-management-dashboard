# User Management Dashboard

A fully-featured, responsive user management web application using vanilla JavaScript and the JSONPlaceholder API.

---

## Features

| Feature | Detail |
|---|---|
| **View** | Paginated table of all users with ID, First Name, Last Name, Email, Department |
| **Add** | Modal form with client-side validation; POST to `/users` |
| **Edit** | Pre-filled modal; PUT to `/users/:id` |
| **Delete** | Confirmation modal; DELETE to `/users/:id` |
| **Search** | Real-time debounced cross-field search |
| **Sort** | Sort by any column, asc/desc toggle |
| **Filter** | Slide-in filter panel for First Name, Last Name, Email, Department — with removable chips |
| **Pagination** | 10 / 25 / 50 / 100 rows per page with smart page number display |
| **Validation** | Required fields, email format, phone format, min/max length |
| **Error handling** | API errors shown in error banner; form errors shown inline |
| **Toast notifications** | Success / error / info toasts on all CRUD operations |
| **Responsive** | Sidebar collapses on mobile, table adapts, modals stack correctly |

---

## Tech Stack

- **Vanilla JavaScript** (ES6+, no frameworks)
- **Fetch API** for HTTP requests
- **JSONPlaceholder** (`https://jsonplaceholder.typicode.com/users`) as mock backend
- **Google Fonts** — Inter + JetBrains Mono
- **Pure CSS** custom design system with CSS variables

---

## Project Structure

```
user-dashboard/
├── index.html
├── README.md
└── src/
    ├── styles/
    │   └── main.css          # Full design system (tokens, layout, components)
    ├── services/
    │   └── api.js            # ApiService — all HTTP calls
    ├── utils/
    │   ├── helpers.js        # Helpers — normalizeUser, toast, debounce, etc.
    │   └── validator.js      # Validator — validateForm, showFieldErrors
    └── components/
        ├── table.js          # Table — render, showLoading, highlightRow
        ├── modal.js          # Modal — open/close add/edit user
        ├── filter.js         # Filter — slide-in panel, chip display, filterUsers
        ├── pagination.js     # Pagination — page controls, slice logic
        └── app.js            # App — orchestrates all components, state management
```

---

## Setup & Run

No build step needed. This is a plain HTML/CSS/JS app.

### Option 1 — Open directly (simplest)

```bash
open index.html
# or double-click index.html in your file manager
```

> **Note:** The app fetches from JSONPlaceholder over HTTPS, so no CORS issues on `file://`. Works in all modern browsers.

### Option 2 — Local dev server (recommended for clean URLs)

Using Python (built-in):
```bash
cd user-dashboard
python3 -m http.server 3000
# Open: http://localhost:3000
```

Using Node.js + `serve`:
```bash
npx serve user-dashboard
# Follow the URL printed in terminal
```

Using VS Code Live Server:
- Open the folder in VS Code
- Right-click `index.html` → **Open with Live Server**

---

## Assumptions

1. **JSONPlaceholder is read-only.** API calls for POST, PUT, DELETE are made and return simulated success responses, but the data isn't persisted server-side. The UI reflects changes in memory for the session.

2. **User IDs for adds.** JSONPlaceholder always returns `id: 11` for POST. Locally-added users get sequential IDs starting at 11 to avoid collisions.

3. **Department field.** JSONPlaceholder's `/users` endpoint has no department field. Departments are derived deterministically from each user's ID and a fixed pool: `Engineering, Marketing, Sales, HR, Finance, Operations, Design, Product`.

4. **Name splitting.** JSONPlaceholder returns a single `name` string (e.g. "Leanne Graham"). The app splits on the first space: `firstName = "Leanne"`, `lastName = "Graham"`.

5. **Phone validation.** Accepts common formats (7–20 chars, digits/spaces/dashes/parens/+). Not required.

---

## Challenges & Improvements

### Challenges

- **JSONPlaceholder limitations** — No real persistence; POST always returns `id=11`. Worked around with in-memory ID sequencing.
- **No department in API** — Had to synthesize departments from available fields deterministically so they appear consistent on page reload.
- **Pagination + filter + sort** — Keeping all three in sync required a clean single `getProcessedUsers()` pipeline that all render calls go through.

### Improvements (given more time)

- **Backend** — Replace JSONPlaceholder with a real REST API (e.g. Express + PostgreSQL) or Firebase for genuine persistence.
- **React / Vue** — Refactor to a component framework for cleaner state management (Zustand, Pinia) and component isolation.
- **Unit tests** — Add Jest tests for `validator.js`, `helpers.js`, and the `getProcessedUsers` pipeline.
- **Infinite scroll** — Offer as an alternative to page buttons for large datasets.
- **Column sort from headers** — Clickable `<th>` elements as an additional sort trigger.
- **Export** — CSV / Excel export of filtered results.
- **Bulk actions** — Checkboxes for bulk delete.
- **Avatar / initials** — Show user initials in a colored avatar column.
- **Dark/light mode toggle** — CSS variables already support theming; a toggle is easy to add.
