# Angular portfolio

A personal portfolio site in Angular 17 with server-side rendering and Tailwind CSS.

## What is in here

- `src/app/` - one folder per section: `hero`, `about`, `portofolio`, `contact`, `navbar`, `header`, `footer`, and a `notfound` page.
- `src/app/app.routes.ts` - the routes between those sections.
- `server.ts` - the SSR entry point.
- `tailwind.config.js`, `postcss.config.js` - the styling setup.

## What it does

Serves a single-page portfolio: the sections are routed rather than scrolled, and the page is rendered on the server as well as in the browser.

## What it is not

- The contact form has no backend behind it: nothing sends or stores a message.
- The project cards are written into the components, not loaded from a CMS or an API.

## Running it

`npm install`, then `npm start` for the SSR server, or `npm run build` for the browser build.
