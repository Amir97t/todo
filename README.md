# TaskNote — Full-Stack Task Management

TaskNote is a responsive task-management application maintained as two separate repositories: a React/Vite frontend and a NestJS API backed by PostgreSQL.

The project demonstrates frontend application design, API integration, authenticated sessions, per-user data isolation, accessible interactions, and automated testing.

- **Frontend:** https://github.com/Amir97t/todo
- **Backend API:** https://github.com/Amir97t/todo-api

## Features

- **Tasks:** Create, edit, complete, reopen, and delete tasks.
- **Lists:** Organize tasks into custom lists, with a protected Inbox for each account.
- **Checklists:** Add, edit, complete, delete, and reorder checklist items.
- **Search:** Debounced search across task titles and descriptions.
- **Filtering and sorting:** Filter by list and completion state; sort by newest, oldest, title A–Z, or title Z–A.
- **Completed view:** Review completed tasks across the user's lists.
- **Authentication:** Register, sign in, restore a session, and sign out.
- **Per-user data isolation:** Authenticated users only access their own lists and tasks.
- **Responsive interface:** Desktop sidebar, tablet layout, and mobile navigation drawer.
- **Themes:** Persistent light and dark appearance preferences.
- **Legacy-data migration:** Migrate supported task and list data from the earlier localStorage-based version to the API, with conflict handling.
- **Accessible interactions:** Dialog and drawer focus management, keyboard dismissal, focus restoration, and readable mutation-error feedback.
- **Mutation safeguards:** Prevent duplicate in-flight submissions for the same resource.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7 |
| Styling and UI | Tailwind CSS 4, Base UI, Lucide React |
| Client state | React Context for authentication; prop-driven application data flow |
| API integration | Fetch API, REST, AbortController, normalized API errors |
| Testing | Vitest 5, Testing Library, jsdom |
| Backend | NestJS 12, TypeScript |
| Database | PostgreSQL, Prisma 7 |
| Authentication and security | JWT access tokens, HttpOnly refresh-token cookies, CSRF protection, configurable rate limiting |

## Architecture

The browser application communicates with the API through the /api/v1 REST contract.

```text
React 19 + Vite
      │
      │ same-origin /api/v1 requests (deployed)
      │ or direct API URL (local development)
      ▼
NestJS REST API
      │
      ▼
Prisma 7
      │
      ▼
PostgreSQL
```

The two codebases are maintained independently:

- The frontend repository contains the React application, API client, authentication context, tests, and Vercel API proxy.
- The backend repository contains the NestJS modules, DTO validation, authentication and resource-scope guards, Prisma schema, migrations, and API tests.

### Authentication flow

- Registration and login obtain an access token from the API.
- The access token is held in browser memory; it is not written to localStorage.
- The refresh token is stored by the API in an HttpOnly cookie.
- On application startup, the frontend attempts to restore the session through the refresh endpoint.
- When an authenticated resource request returns 401, the API client attempts one session refresh and retries the original request once.
- State-changing requests send the CSRF token in a request header; the backend validates the allowed Origin and double-submit cookie/header pair when authentication enforcement is enabled.

The backend scopes lists, tasks, and checklist operations to the authenticated user. See the backend repository for the enforcement modes and security configuration.

## Getting Started

### Prerequisites

- Node.js compatible with the versions required by Vite 8.
- npm.
- A running local instance of the TaskNote API and PostgreSQL for full application functionality.

### 1. Clone the frontend

```bash
git clone https://github.com/Amir97t/todo.git
cd todo
npm install
```

### 2. Configure the API URL

Copy the example environment file:

```bash
cp .env.example .env
```

For local development, set:

```env
VITE_API_URL=http://localhost:3000
```

### 3. Start the frontend

```bash
npm run dev
```

Vite starts the frontend at its local development URL, usually http://localhost:5173.

### 4. Start the backend separately

Follow the setup instructions in the TaskNote API README. The API normally listens on http://localhost:3000; configure its CORS_ORIGIN to include the exact frontend origin used by your local Vite server.

## Available Scripts

| Command | Purpose |
| --- | --- |
| npm run dev | Start the Vite development server |
| npm run build | Create the production frontend build |
| npm run preview | Preview the production build locally |
| npm run lint | Run ESLint |
| npm test | Run the Vitest suite |
| npm run test:unit | Run the unit-test configuration |

## Deployment Notes

The frontend repository includes a Vercel rewrite for /api/v1/* requests and a server-side API proxy. In a deployment that uses this same-origin proxy, set:

```env
VITE_API_URL=same-origin
```

Configure the Vercel API proxy's server-side environment variables in the Vercel project settings. Do not put proxy bypass secrets or backend credentials in frontend-exposed variables such as VITE_*.

The API's CORS_ORIGIN must contain the exact browser origin(s) that are allowed to call it. Do not use wildcard origins with credentialed authentication cookies.

## Scope and Boundaries

- Each account has its own lists, tasks, and Inbox. The application does not currently provide shared lists, team workspaces, or collaboration between accounts.
- Refresh-token and CSRF cookies are managed by the backend; the frontend does not persist access tokens in localStorage.
- Local storage is used for UI preferences and for reading supported data from the legacy pre-API version during migration.
- Authentication and data isolation depend on the backend being configured with REQUIRE_AUTH=enforce. See the backend README before changing this setting.

## Project Structure

```text
src/
├── components/
│   ├── auth/       # Login and registration UI
│   ├── common/     # Shared UI components
│   ├── layout/     # Sidebar, navigation, mobile drawer
│   ├── list/       # List-related components
│   ├── task/       # Task and checklist components
│   └── ui/         # Reusable UI primitives
├── context/        # Authentication context and provider
├── hooks/          # Application data and reusable hooks
├── lib/            # API client, auth session, migration, utilities
├── pages/          # Inbox, completed, and route-level views
├── routes/         # React Router configuration
└── test/           # Vitest and Testing Library tests
```

## Author

**Amir Taghizadeh**

- Portfolio: https://amirdev97.vercel.app/en
- GitHub: https://github.com/Amir97t
