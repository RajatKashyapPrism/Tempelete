# Project Setup & Installation Guide

This document outlines the installation steps and dependencies for this Astro project with React integration.

## Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn package manager

## Installation Steps

### 1. Initialize Astro Project

```sh
npm create astro@latest
```

### 2. Add React Integration

Add Astro's React integration (automatically installs React, React DOM, and type definitions):

```sh
npx astro add react
```

### 3. Install Prism Design System

Install the Prism Design Global components:

```sh
npm install @prism-design-global/components
```

### 4. Install React Aria Components

Install Adobe's React Aria Components for accessible UI components:

```sh
npm install react-aria-components
```

## Quick Setup

If you're cloning this project, simply run:

```sh
npm install
```

This will install all dependencies listed in `package.json`:
- `@astrojs/react` - Astro React integration
- `@prism-design-global/components` - Prism Design System components
- `@types/react` - React TypeScript definitions
- `@types/react-dom` - React DOM TypeScript definitions
- `react` - React library
- `react-aria-components` - Accessible React components
- `react-dom` - React DOM library

## Project Structure

```
/
├── Landing page/
│   ├── public/
│   ├── src/
│   │   └── pages/
│   │       └── index.astro
│   ├── astro.config.mjs
│   ├── package.json
│   └── tsconfig.json
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Available Commands

Run these commands from the project root:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## Resources

- [Astro Documentation](https://docs.astro.build)
- [React Aria Components](https://react-spectrum.adobe.com/react-aria/components.html)
- [Astro Discord](https://astro.build/chat)
