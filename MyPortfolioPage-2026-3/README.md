# MyPortfolioPage-2026-3

[![Live Site](https://img.shields.io/badge/Live%20Site-serhatkumas.github.io-6366f1?style=for-the-badge&logo=githubpages&logoColor=white)](https://serhatkumas.github.io/)
[![Built with React](https://img.shields.io/badge/React%2018-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite%205-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

> Personal portfolio and showcase of **Serhat Kumas** — Solutions Architect and AI Engineer specializing in multi-agent AI architectures, scalable backends, full-stack cloud platforms, and technical leadership based in Passau, Germany.

---

## Project source

This folder is the 2026-3 edition of Serhat Kumas’s personal portfolio. It is a snapshot of the standalone portfolio repository at commit `9781d2d`. The production address is [serhatkumas.github.io](https://serhatkumas.github.io/).

- [Portfolio collection](../README.md)
- [Standalone source](https://github.com/SerhatKumas/serhatkumas.github.io)
- [Architecture and content guide](docs/ARCHITECTURE.md)
- [Build and deployment guide](docs/DEPLOYMENT.md)

The screenshots below are design references from the source repository and may predate the current content.

## 📸 Pages & Showcase

### 1. Home
Interactive hero section with custom 3D avatar, dynamic marquee, card stacking interactions, and responsive navigation.

![Home Page](screenshots/home.png)

---

### 2. About Me
Professional background, education, technical skills, and Google Developer Groups on Campus Passau.

![About Page](screenshots/about.png)

---

### 3. Projects
Curated open-source projects in AI engineering, conversational AI and data APIs, with links to their GitHub repositories.

![Projects Page](screenshots/projects.png)

---

### 4. Experience
Professional career history including Solution Architect at BSH Hausgeräte (Munich), DC Academy, and game development engineering.

![Experience Page](screenshots/experience.png)

---

### 5. Services
Comprehensive breakdown of consulting and engineering services spanning AI/Software Architecture, multi-agent frameworks, scalable cloud backends, and drone videography.

![Services Page](screenshots/services.png)

---

### 6. Ventures
Gray Angle LLC builds NFC business solutions. CodeWaft builds end-to-end websites and automates business workflows.

![Ventures Page](screenshots/ventures.png)

---

## 🛠️ Tech Stack & Architecture

- **Core Framework:** [React 18](https://react.dev/) with [TypeScript 5](https://www.typescriptlang.org/)
- **Build Tool:** [Vite 5](https://vitejs.dev/) with hot module replacement (HMR)
- **Styling:** [Tailwind CSS 3](https://tailwindcss.com/) with custom design tokens and dark palette (`#0C0C0C`)
- **Animations:** [Framer Motion](https://www.framer.com/motion/) for fluid page transitions, cards, and micro-interactions
- **Icons:** [Lucide React](https://lucide.dev/)
- **Routing:** [React Router 6](https://reactrouter.com/) with prerendered routes for GitHub Pages
- **CI/CD:** [GitHub Actions](https://github.com/features/actions) in the standalone source repository

---

## Run locally

From this project's folder, use Node.js and npm to install from the lockfile and start Vite.

```bash
npm ci
npm run dev
```

Open `http://localhost:5173/`. To build and verify the static site:

```bash
npm run build
npm run check:seo
npm run preview
```

Serve the build at the root of an origin. The [build and deployment guide](docs/DEPLOYMENT.md) explains the production host and the generated files.

## 📬 Contact & Connect

- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **LinkedIn:** [/in/serhatkumas](https://www.linkedin.com/in/serhatkumas/)
- **Email:** [serhatkumas@outlook.com](mailto:serhatkumas@outlook.com)
- **GitHub:** [@SerhatKumas](https://github.com/SerhatKumas)
