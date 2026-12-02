<div align="center">
  <img src="src/assets/images/logo.png" alt="React JobListing logo" width="88" />
  <h1>React JobListing</h1>
  <p><strong>Discover opportunities. Manage listings. Build with React.</strong></p>
  <p>A responsive job board powered by React, Vite, Tailwind CSS and a lightweight REST API.</p>
  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/JSON_Server-REST_API-4F46E5?style=for-the-badge" alt="JSON Server" />
  </p>
  <p><a href="#-getting-started">Getting started</a> · <a href="#-features">Features</a> · <a href="#-architecture">Architecture</a> · <a href="#-api-reference">API reference</a></p>
</div>

---

## ✨ Overview

React JobListing is a portfolio project for browsing and managing developer job opportunities. It demonstrates component-based UI development, client-side routing, controlled forms, asynchronous API requests and a frontend/backend deployment workflow.

## 🚀 Features

- Browse all jobs or view recent opportunities on the home page.
- Expand and collapse job descriptions in reusable job cards.
- Open a dedicated job details page with location and company contact information.
- Create new job listings through a controlled form.
- Edit and delete listings through management controls (see known limitations below).
- Responsive layouts, loading indicators, toast notifications and a custom 404 page.

## 🛠 Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React, JavaScript, Vite |
| Styling | Tailwind CSS |
| Routing | React Router DOM |
| Mock backend | JSON Server |
| Data storage | `src/jobs.json` |
| UI utilities | React Icons, React Spinners, React Toastify |
| Deployment configuration | Vercel frontend, Render API |

## 📐 Architecture

```mermaid
flowchart LR
    A[Browser] --> B[React UI]
    B --> C[React Router]
    C --> D[Pages and components]
    D -->|Fetch /api/jobs| E[Proxy or rewrite]
    E --> F[JSON Server]
    F <--> G[(jobs.json)]
```

Vite proxies `/api` to the local API in development. The Vercel configuration rewrites `/api` requests to the Render service in deployment and routes frontend URLs back to the single-page application.

## ⚡ Getting started

**Prerequisites:** Git, npm and a Node.js version compatible with the installed Vite release (Node.js 22.12+ or a newer supported LTS release is recommended).

```bash
git clone https://github.com/naveed24/react-joblisting.git
cd react-joblisting
npm ci
```

Open two terminals in the project directory:

**Terminal 1 — API server**

```bash
npm run server
```

**Terminal 2 — frontend**

```bash
npm run dev
```

| Service | Local URL |
| --- | --- |
| React application | http://localhost:3000 |
| JSON Server API | http://localhost:8000/jobs |

### Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run server` | Start the local JSON Server API on port 8000 |
| `npm run build` | Generate production frontend assets in `dist/` |
| `npm run preview` | Preview the production frontend build |
| `npm run lint` | Run ESLint |
| `npm run start:server` | Start the API on port 10000 for hosting |

## 📂 Project structure

```text
react-joblisting/
├── public/                 # Static assets
├── src/
│   ├── assets/images/      # Application logo
│   ├── components/         # Navbar, Hero, JobListing, Spinner, etc.
│   ├── layouts/            # Shared page layout
│   ├── pages/              # Home, jobs, details, add, edit and 404
│   ├── App.jsx             # Routes and API mutations
│   ├── index.css           # Global styling
│   ├── jobs.json           # Mock API data
│   └── main.jsx            # React entry point
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vercel.json             # Production rewrites
└── vite.config.js          # Development proxy and plugins
```

## 🧭 Application routes

| Route | Purpose |
| --- | --- |
| `/` | Home and recent jobs |
| `/jobs` | Browse jobs |
| `/jobs/:id` | Job details |
| `/add-job` | Create a listing |
| `/edit-job/:id` | Edit a listing |
| `*` | Not found page |

## 🔌 API reference

The frontend accesses the API through `/api`; JSON Server itself exposes `/jobs`.

| Method | Frontend endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/jobs` | Retrieve all listings |
| GET | `/api/jobs?_page=1&_per_page=3` | Retrieve recent listings |
| GET | `/api/jobs/:id` | Retrieve one listing |
| POST | `/api/jobs` | Create a listing |
| PUT | `/api/jobs/:id` | Update a listing (intended) |
| DELETE | `/api/jobs/:id` | Delete a listing |

## ☁️ Deployment

- **Frontend (Vercel):** Build with `npm run build`; output directory: `dist`.
- **API (Render):** Start with `npm run start:server` after installing dependencies.
- The existing `vercel.json` points to [the Render API](https://react-joblisting-api.onrender.com). Update the rewrite destination if you deploy a new API service.

## 🧩 Known limitations & roadmap

- The current edit request in `src/App.jsx` uses a single-quoted string instead of a template literal, preventing correct ID interpolation.
- The job details page contains some hard-coded description and salary text; replace these with the corresponding job fields.
- Await API mutations and check response status before showing success notifications.
- Add automated tests, authentication, authorization and persistent database storage before using this as a production job board. JSON Server is a mock backend and its hosted filesystem may not preserve changes across redeployments.

## 👨‍💻 Author

**Naveed Shareef** · [GitHub](https://github.com/naveed24) · [Original GitLab repository](https://gitlab.com/naveed.shareef/react-joblisting)

---

<div align="center">
  <strong>Built with React and a passion for learning web development.</strong>
  <br />
  If you find this project useful, consider giving it a star.
</div>
