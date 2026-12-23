# electron-template

Electron desktop template: Electron Forge, Vite and reusable local packages. `docs/architecture.md` holds the layering rule and when to extract a package.

## Boundaries

- `packages/*` holds code that several Electron apps can use. It knows no routes, copy or storage schema of this app.
- `src/platform/main` owns files, dialogs, persistence and Electron APIs. `src/platform/preload` exposes the smallest typed bridge on `window.desktop`. `src/renderer.ts` presents state and never gets privileged access.
- State that survives a restart lives in the main process in a typed store under `userData`, not in browser storage.
- `app.manifest.ts` is the template contract. `SCAFFOLD_ALIGNMENT.md` says how it relates to the other templates.
- The upload queue is an example in the app layer. Build app-specific first, extract later.

## Checks

`bun run lint`, `bun run build`, `bun run test:unit`, `bun run test:integration`, `bun run test:package`. `bun run test:e2e` builds first and needs a display. `bun run ci` runs all of them.
