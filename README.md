<div align="center">

<img src="./docs/assets/banner.svg" alt="React JobListing — Find your next opportunity" width="100%" />

<br />

<a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white"></a>
<a href="https://vite.dev/"><img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white"></a>
<a href="https://tailwindcss.com/"><img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-0891B2?style=flat-square&logo=tailwindcss&logoColor=white"></a>
<a href="https://reactrouter.com/"><img alt="React Router" src="https://img.shields.io/badge/React_Router-7-CA4245?style=flat-square&logo=reactrouter&logoColor=white"></a>
<img alt="JSON Server" src="https://img.shields.io/badge/JSON_Server-REST_API-6366F1?style=flat-square&logo=json&logoColor=white">

<br />

[**Explore features**](#features) &nbsp;·&nbsp; [**Quick start**](#quick-start) &nbsp;·&nbsp; [**Architecture**](#architecture) &nbsp;·&nbsp; [**API**](#api) &nbsp;·&nbsp; [**Deployment**](#deployment)

</div>

<br />

## Built for the job hunt.

**React JobListing** is a responsive developer job board that brings browsing, job details and listing management into one interface. The project connects a component-driven React frontend to a lightweight JSON Server REST API, with separate frontend and backend deployment configurations.

<div align="center">

<table>
<tr>
<td align="center" width="33%"><h2>05</h2><sub>Application routes</sub></td>
<td align="center" width="33%"><h2>08</h2><sub>Reusable UI components</sub></td>
<td align="center" width="33%"><h2>04</h2><sub>REST operations designed</sub></td>
</tr>
</table>

</div>

## Features

<table>
<tr>
<td width="50%" valign="top">

### 🔎 Discover opportunities
Browse all job listings or explore a curated set of three recent jobs on the homepage. Expand descriptions and navigate to individual roles.

</td>
<td width="50%" valign="top">

### 📄 Explore job details
Dedicated pages show job information, location, company description and contact details.

</td>
</tr>
<tr>
<td valign="top">

### ✍️ Manage listings
Controlled forms support creating listings and provide an editing interface. Delete controls include confirmation.

</td>
<td valign="top">

### ⚡ Responsive experience
Tailwind CSS layouts, reusable components, loading spinners, toast notifications and client-side navigation.

</td>
</tr>
</table>

## Quick start

> **Requirements:** Git, npm and a supported Node.js LTS release (Node 22.12+ recommended). 

```bash
git clone https://github.com/naveed24/react-joblisting.git
cd react-joblisting
npm ci
```

<table>
<tr>
<th width="50%">Terminal 01 · API</th>
<th width="50%">Terminal 02 · Frontend</th>
</tr>
<tr>
<td>

```bash
npm run server
```

[localhost:8000/jobs](http://localhost:8000/jobs)

</td>
<td>

```bash
npm run dev
```

[localhost:3000](http://localhost:3000)

</td>
</tr>
</table>

Keep both terminals running, then open the frontend in your browser.

<details>
<summary><b>All npm commands</b></summary>

| Command | Description |
| :--- | :--- |
| `npm run dev` | Vite development server |
| `npm run server` | Local JSON Server API |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Preview production assets |
| `npm run lint` | ESLint checks |
| `npm run start:server` | Hosted API on port 10000 |

</details>

## Architecture

```mermaid
flowchart LR
    A["Browser"] --> B["React UI"]
    B --> C["Router + Pages"]
    C -->|"/api/jobs"| D["Vite proxy / Vercel rewrites"]
    D --> E["JSON Server"]
    E <--> F[("jobs.json")]

    classDef frontend fill:#312e81,stroke:#818cf8,color:#ffffff
    classDef backend fill:#164e63,stroke:#22d3ee,color:#ffffff
    class B,C frontend
    class D,E,F backend
```

The frontend uses relative API paths. Vite forwards requests to port `8000` in development, while Vercel rewrites route production API requests to Render.

<details>
<summary><b>Explore the project structure</b></summary>

```text
react-joblisting/
├── docs/assets/           # README artwork
├── public/                # Static assets
├── src/
│   ├── assets/images/     # Application logo
│   ├── components/        # Reusable UI
│   ├── layouts/           # Shared layout
│   ├── pages/             # Route-level views
│   ├── App.jsx            # Routing & API operations
│   ├── index.css          # Tailwind & global styling
│   ├── jobs.json          # Mock data
│   └── main.jsx           # Application entry point
├── package.json
├── package-lock.json
├── vercel.json            # Production rewrites
├── vite.config.js         # Local API proxy
└── eslint.config.js
```

</details>

<details>
<summary><b>Application routes</b></summary>

| Path | View |
| :--- | :--- |
| `/` | Home & recent jobs |
| `/jobs` | Browse all jobs |
| `/jobs/:id` | Job details |
| `/add-job` | Add a listing |
| `/edit-job/:id` | Edit a listing |
| `*` | Custom 404 fallback |

</details>

## API

| Method | Endpoint | Action |
| :--- | :--- | :--- |
| ![GET](https://img.shields.io/badge/GET-0D9488?style=flat-square) | `/api/jobs` | List jobs |
| ![GET](https://img.shields.io/badge/GET-0D9488?style=flat-square) | `/api/jobs/:id` | Fetch one job |
| ![POST](https://img.shields.io/badge/POST-2563EB?style=flat-square) | `/api/jobs` | Create a job |
| ![PUT](https://img.shields.io/badge/PUT-D97706?style=flat-square) | `/api/jobs/:id` | Update a job (intended) |
| ![DELETE](https://img.shields.io/badge/DELETE-DC2626?style=flat-square) | `/api/jobs/:id` | Delete a job |

The local JSON Server exposes these resources without the `/api` prefix. Recent jobs use `?_page=1&_per_page=3`.

## Deployment

<table>
<tr>
<td width="50%" valign="top">

<img src="https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">

**Frontend**

Build: `npm run build`

Output: `dist`

</td>
<td width="50%" valign="top">

<img src="https://img.shields.io/badge/RENDER-615CF6?style=for-the-badge&logo=render&logoColor=white" alt="Render">

**Mock REST API**

Start: `npm run start:server`

Port: `10000`

</td>
</tr>
</table>

[Configured API service ↗](https://react-joblisting-api.onrender.com)

The existing `vercel.json` handles both API forwarding and single-page application routing. Update the destination if you deploy a different backend.

<details>
<summary><b>Development notes & roadmap</b></summary>

This is a portfolio project using a mock backend, not an authenticated production service.

- Correct the PUT request URL in `App.jsx` to interpolate the job ID with a template literal.
- Replace hard-coded description and salary text on the job details page.
- Await mutations and validate HTTP responses before showing success notifications.
- Add automated tests, authentication, authorization and persistent storage. The JSON Server hosted filesystem may reset on redeployment.

</details>

<br />

---

<div align="center">

<img src="https://github.com/naveed24.png?size=100" width="64" alt="Naveed Shareef's GitHub avatar" />

### Naveed Shareef

Developer · Building practical web applications

<a href="https://github.com/naveed24"><img src="https://img.shields.io/badge/GitHub-View_Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile"></a>
<a href="https://gitlab.com/naveed.shareef/react-joblisting"><img src="https://img.shields.io/badge/GitLab-Original_Source-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="Original GitLab source"></a>

<sub>Made with React. Built to learn, explore and grow.</sub>

</div>
