# Modern Angular Developer Portfolio: Server-Side Rendered Architecture

Developer portfolio built with Angular standalone components, Tailwind CSS, strict TypeScript and Node.js server-side rendering (SSR).

```mermaid
graph TD
    Browser[Client Browser] --> Ingress[Node.js SSR Server: server.ts]
    Ingress --> Engine[Angular Universal Engine]
    Engine --> PreRender[Pre-Rendered HTML + Tailwind CSS]
    PreRender --> Hydration[Client Hydration]
    Hydration --> Router[Angular Router]
    Router --> HomeView[Hero & Professional Summary]
    Router --> ProjectView[Interactive Project Showcase]
    Router --> ContactView[Contact & Inquiries Section]
```

## Features

- **Angular Modern Architecture**: Component-driven design utilizing Angular's latest control flow and standalone components.
- **Tailwind CSS Styling**: Responsive layout tokens, custom utility classes, and dark-mode compatible palettes.
- **Server-Side Rendering (SSR)**: Pre-rendered HTML generated via `server.ts`.
- **Full TypeScript Type Safety**: Typed models for project metadata, experience timelines and the tech stack.

## Technology Stack

- **Framework**: Angular 17+
- **Styling**: Tailwind CSS, PostCSS
- **Language**: TypeScript 5+
- **SSR**: Angular Universal / Express server

## Local Setup

```bash
# Install dependencies
npm install

# Start local dev server
npm start

# Build production bundle with SSR
npm run build
```
