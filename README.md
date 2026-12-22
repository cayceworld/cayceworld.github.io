# Portfolio of Vladyslav Sydorenko

My personal frontend developer portfolio, with my work experience, client projects and skills.

**Live site:** https://cayceworld.github.io

## Tech stack

- **React 18** and **TypeScript**
- **Vite**
- **Tailwind CSS**
- **Lucide** icons

The first layout was generated with Builder.io from its Fusion Starter template. I wrote the content and organized the projects.

## Run locally

You need Node.js 20.19 or newer and [pnpm](https://pnpm.io).

```bash
git clone https://github.com/cayceworld/cayceworld.github.io.git
cd cayceworld.github.io
pnpm install
pnpm dev
```

Then open http://localhost:8080.

## Deploy

GitHub Pages serves the `docs/` folder. Build it and commit the result:

```bash
pnpm build:client
```

## Project structure

```
client/pages/Index.tsx   all page content: about, projects, skills
client/components/       project cards and footer
public/                  project screenshots
docs/                    production build
```
