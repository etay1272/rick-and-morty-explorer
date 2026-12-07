# Rick & Morty Explorer

A front-end app for searching characters and episodes from Rick and Morty. Open a character's profile, save favorites, and return to them after refreshing the browser.

## Features

- Search characters by name, filter by status, and browse paginated results.
- View a character's profile and the episodes they appear in.
- Add or remove favorites from a character card or profile. Favorites are saved in `localStorage`.
- Search episodes by name and browse paginated results.
- Loading, error, and empty states, with a responsive layout.

## Pages and routes

| Route | Description |
| --- | --- |
| `/` | Redirects to the character directory |
| `/characters` | Character list with search, filtering, and pagination |
| `/characters/:id` | Character profile and episode appearances |
| `/favorites` | Saved favorite characters |
| `/episodes` | Episode list with search and pagination |

## Technology and data

- React, TypeScript, and Vite.
- React Router for page and route navigation.
- Vitest for testing.
- Data comes from the [Rick and Morty API](https://rickandmortyapi.com/api), a public API that does not require an API key.
- The app runs in the browser and does not include a server or database.

## Run locally

Node.js and npm are required.

```bash
npm install
npm run dev
```

Vite prints the local app address in the terminal.

## Tests and production build

```bash
npm test
npm run test:ui
npm run lint
npm run build
```

`npm test` runs the Vitest tests once in the terminal. `npm run test:ui` opens the interactive Vitest UI in a browser; the address appears in the terminal, and the process must stay running while you use it. `npm run lint` checks the code, and `npm run build` type-checks the project and creates a production build.

## Project documentation

- [`PRD.md`](./PRD.md) — product requirements and project scope.
- [`tasks.md`](./tasks.md) — project tasks and acceptance criteria.
- [`PROMPTS.md`](./PROMPTS.md) — prompts and work notes for each development stage.
