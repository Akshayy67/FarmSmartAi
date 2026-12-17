<div align="center">

# FarmSmart AI

**The product website for FarmSmart AI, a concept for an app that would let farmers check crops for disease from a phone photo.**

Seven routed pages with a responsive layout and a consistent green Tailwind theme, built with React, TypeScript and Vite.

<br/>

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
<br/>
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide-icons-F56565?style=for-the-badge&logo=lucide&logoColor=white)

</div>

---

## What it does

- **Seven pages on client-side routes:** Home, Features, How It Works, About, Blog, Contact and Download, all set up in `src/App.tsx`.
- **The Home page** has a hero section with two calls to action, a grid of six feature cards and a closing banner.
- **The Features page describes six features of the app concept:**
  - AI crop-disease detection
  - GPS-based local services
  - a farming chatbot
  - predictive analytics
  - weather integration
  - offline mode
- **The How It Works page** explains the app's flow in four steps: take a photo, get the analysis, receive recommendations, take action.
- **The About page and supporting pages.** About covers the mission and the team. Blog shows article cards with a newsletter box, Contact has a contact form layout, and Download shows the app-store and system-requirements panels.
- **The navbar is responsive.** It collapses into a toggle menu on small screens.

> **Scope:** this repository is the website front end. The AI features are described on the pages, not implemented here. The forms and download buttons are UI only and are not connected to a backend.

## Built with

| Concern | Tech |
| --- | --- |
| UI | React 18 with function components and hooks |
| Language | TypeScript 5 |
| Routing | React Router 6 (`BrowserRouter`, `Routes`, `Route`, `Link`) |
| Styling | Tailwind CSS 3 with PostCSS and Autoprefixer, using Tailwind's green colour scale throughout |
| Icons | lucide-react |
| Tooling | Vite 5, ESLint 9 with `typescript-eslint` and the React Hooks plugin |

## Run it locally

Requires Node.js and npm.

```bash
git clone https://github.com/Akshayy67/FarmSmartAi.git
cd FarmSmartAi
npm install
npm run dev
```

Vite prints a local URL (usually `http://localhost:5173`). Open it in your browser.

The other scripts in `package.json` are:

| Script | Runs |
| --- | --- |
| `npm run build` | `vite build` (production bundle in `dist/`) |
| `npm run preview` | `vite preview` (serves the built bundle) |
| `npm run lint` | `eslint .` |

## How it works

- **`src/main.tsx` starts the app.** It mounts `<App />` inside `StrictMode` and loads Tailwind's base, components and utilities layers from `src/index.css`.
- **`src/App.tsx` sets up the layout and routes.** It wraps the site in `BrowserRouter`, renders a shared `Navbar` and `Footer` around a `<main>` region, and maps one `Route` to each page in `src/pages/`.
- **`src/components/Navbar.tsx` builds the navigation.** It generates the page links from a `navItems` array, adds a separate Download App button, and keeps one `isOpen` state for the mobile menu, which closes whenever a link is tapped.
- **Repeated blocks are built from components and arrays.** The Home feature grid uses a reusable `FeatureCard` component, `Blog.tsx` maps over a local `blogPosts` array, and `About.tsx` maps over its team list. The other pages are static JSX. The hero and blog images are linked from Unsplash.

## Project structure

```
src/
├── App.tsx              # router + shared layout
├── main.tsx             # React root
├── index.css            # Tailwind layers
├── components/
│   ├── Navbar.tsx       # responsive nav with mobile toggle
│   └── Footer.tsx       # links + social icons
├── images/              # team photos for the About page
└── pages/
    ├── Home.tsx
    ├── Features.tsx
    ├── HowItWorks.tsx
    ├── About.tsx
    ├── Blog.tsx
    ├── Contact.tsx
    └── Download.tsx
```

## Team

The About page credits Akshay Juluri, Ashruth P and Rohith Reddy K.
