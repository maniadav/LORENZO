# LORENZO FRONTEND

Next.js (App Router) frontend for the **Lorenzo** experience: a highly-animated marketing site with 3D elements.

![Home](./home.png)

## Tech stack

- **Next.js** (App Router)
- **React 19**
- **Tailwind CSS**
- **Framer Motion**
- **Three.js** via `@react-three/fiber` + `@react-three/drei`

## Getting started

### Prerequisites

- **Node.js**: 18+ recommended
- **pnpm**: installed globally (`corepack enable` or `npm i -g pnpm`)

### Install

```bash
pnpm install
```

### Run locally

```bash
pnpm dev
```

Then open `http://localhost:3000`.

## Build

```bash
pnpm build
pnpm start
```

## Project structure (high-level)

- `app/`: Next.js routes, layout, global styles
- `components/`: UI/sections (including 3D components)
- `public/`: static assets (images + `3d/helmet-lorenzo.glb`)
