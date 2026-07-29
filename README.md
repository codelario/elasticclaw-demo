# elasticclaw-demo

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Tests](https://img.shields.io/badge/tests-1%20passing-brightgreen)
![Node](https://img.shields.io/badge/node-%3E%3D18-blue)
![React](https://img.shields.io/badge/react-18-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/typescript-5-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/vite-5-646CFF?logo=vite)

Hello World demo app built with React, TypeScript, and Vite. Minimal, clean, and ready to extend.

---

## Preview

> _Add a screenshot here after running `npm run dev`_
>
> ![Preview](https://placehold.co/800x400/667eea/white?text=Hello+World+!)

---

## Stack

| Tool | Version | Purpose |
|------|---------|---------|
| React | 18 | UI framework |
| TypeScript | 5 | Type safety |
| Vite | 5 | Bundler + dev server |
| Vitest | 2 | Unit testing |
| React Testing Library | 16 | Component testing |
| CSS Modules | — | Scoped styles |

---

## Prerequisites

- **Node.js** `>= 18`
- **npm** `>= 9`

Verify:
```bash
node -v
npm -v
```

---

## Installation

```bash
git clone https://github.com/codelario/elasticclaw-demo.git
cd elasticclaw-demo
npm install
```

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server at `http://localhost:5173` |
| `npm test` | Run unit tests with Vitest |
| `npm run build` | Type-check + production build → `dist/` |
| `npm run preview` | Preview production build locally |

---

## Project Structure

```
elasticclaw-demo/
├── index.html              # HTML entry point
├── package.json
├── tsconfig.json           # TypeScript config
├── vite.config.ts          # Vite + Vitest config
└── src/
    ├── main.tsx            # React root mount
    ├── App.tsx             # Main component
    ├── App.module.css      # Scoped styles (CSS Modules)
    ├── App.test.tsx        # Unit test
    └── setupTests.ts       # Testing Library setup
```

---

## Testing

Tests use **Vitest** + **React Testing Library**.

```bash
npm test
```

Current coverage:

```
✓ App > renders Hello World !
```

Tests verify the component mounts and renders the expected text in the DOM. To run once (CI mode):

```bash
npm test -- --run
```

---

## Contributing

1. Fork the repo
2. Create branch: `git checkout -b feat/your-feature`
3. Commit: `git commit -m "feat: add your feature"`
4. Push: `git push origin feat/your-feature`
5. Open Pull Request against `main`

Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages (`feat:`, `fix:`, `chore:`, etc.).
// Append the content below to README.md file

"# ElasticClaw - 

Copyright (c) 2026 Nimble"
