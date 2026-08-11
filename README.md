# AI Frontend Capstone

A production-oriented frontend application for the Front-End AI Engineer track, built with Next.js and developed using AI-assisted workflows.

## Overview

This repository contains a capstone project that applies modern frontend engineering practices—component-driven architecture, TypeScript, responsive UI, and accessible interactions—while integrating AI tools into the development workflow.

**Current status:** Early setup. Application scaffolding and feature implementation are in progress.

## Tech Stack

| Layer | Tools |
| --- | --- |
| Framework | [Next.js](https://nextjs.org/) (App Router), [React](https://react.dev/) |
| Language | [TypeScript](https://www.typescriptlang.org/) |
| Styling | [Tailwind CSS](https://tailwindcss.com/) |
| UI & motion | [Lucide React](https://lucide.dev/), [Framer Motion](https://www.framer.com/motion/) |
| Tooling | npm, Git |

## Prerequisites

- **Node.js** 18.18 or later (LTS recommended)
- **npm** 9 or later
- **Git**

## Getting Started

```bash
git clone https://github.com/jeyks/week1-ai-frontend-assignment.git
cd week1-ai-frontend-assignment
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Environment Variables

Copy the example env file when it is added to the project:

```bash
cp .env.example .env.local
```

Configure any required values in `.env.local`. This file is gitignored and must not be committed.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```
.
├── app/              # Next.js App Router pages and layouts
├── components/       # Reusable UI components
├── public/           # Static assets
└── .cursor/rules/    # AI-assisted development conventions
```

Structure will expand as features are implemented.

## Development Conventions

- Functional React components with TypeScript
- PascalCase for components; camelCase for functions and variables
- Conventional Commits for Git history (e.g. `feat:`, `fix:`, `docs:`)
- Responsive layouts and accessible interactive elements

See [`.cursor/rules/projects.mdc`](.cursor/rules/projects.mdc) for full project guidelines.

## Goals

- Ship a production-quality frontend application
- Practice AI-assisted development workflows
- Maintain a clean, reviewable Git history

## License

[MIT](LICENSE) © Justine Kyle Resureccion
