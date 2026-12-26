---
trigger: always_on
description: Frontend context (Angular 22+, Tailwind CSS 4, PWA, Storybook, Vitest, commands, and structure)
---

# Frontend Context (`frontend/`)

A Progressive Web App (PWA) built with Angular 22+, following a Clean Architecture pattern for scalability and maintainability.

## Main Technologies

- **Angular 22 (next/pre-release)**: Signals, Standalone Components, and Functional Interceptors.
- **Angular Material**: UI components.
- **Tailwind CSS 4**: Utility-first styling.
- **Icons (`@ng-icons/core` + `@ng-icons/phosphor-icons`)**: Tree-shakeable Phosphor SVG icons.
- **PWA / Service Workers**: Offline support and caching.
- **IndexedDB**: Local data persistence.
- **Storybook**: Component documentation and isolated development.
- **Vitest**: Testing framework.

## Key Commands (run inside `frontend/`)

- **Start Development**: `npm start` (starts at `http://localhost:4200`)
- **Storybook**: `npm run storybook`
- **Build for Production**: `npm run build`
- **Run Tests**: `npm test` or `vitest`

## Architecture

- `src/app/core`: Global singletons, HTTP services (Signals-based), interceptors, and guards.
- `src/app/shared`: Reusable components (Buttons, Inputs, etc.) and layouts.
- `src/app/features`: Business feature modules (e.g., `auth`).
- `src/app/models`: TypeScript interfaces and types.

## Conventions

- **Signals-First**: Use Angular Signals for state management and reactive updates.
- **PWA Standards**: Ensure all features are mobile-first and function offline where applicable.
- **Component Documentation**: Create Storybook stories for all new shared UI components.
- **Visual Design System**: Follow [design-system.md](design-system.md) for Finanzas colors, typography, dark mode, and Tailwind CSS 4 utilities.
- **Detailed Angular 22 Guidelines**: Follow [AGENTS.md](../../AGENTS.md) for Angular 22 and TypeScript coding standards.
