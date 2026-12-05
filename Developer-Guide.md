# SnipIt Developer Guide

How SnipIt is built, how to run it, and the rules to follow when changing it. For what the app
does from a user's point of view, see the [[User Guide]].

SnipIt is a **local-first PWA**: a React single-page app with no backend. All data lives in the
browser's IndexedDB. Phase 2 will add an API for accounts and multi-device sync.

**Contents**

1. [Quick start](#1-quick-start)
2. [Repository layout](#2-repository-layout)
3. [Tech stack](#3-tech-stack)
4. [Architecture](#4-architecture)
5. [Data model and storage](#5-data-model-and-storage)
6. [Feature notes](#6-feature-notes)
7. [Performance and bundling](#7-performance-and-bundling)
8. [PWA and offline](#8-pwa-and-offline)
9. [Security](#9-security)
10. [Conventions](#10-conventions)
11. [Deploying](#11-deploying)
12. [Troubleshooting the build](#12-troubleshooting-the-build)
13. [Roadmap](#13-roadmap)

---

## 1. Quick start

Requires **Node.js 22.12 or newer** (see `.nvmrc`).

```bash
git clone https://github.com/vivekhegde2000/SnipIt.git
cd SnipIt
npm install        # installs all workspaces
npm run dev        # http://localhost:5173
```

| Script                | What it does                                                             |
| --------------------- | ------------------------------------------------------------------------ |
| `npm run dev`       | Vite dev server with hot reload                                          |
| `npm run build`     | Type-check, then production build into `apps/web/dist`                 |
| `npm run preview`   | Serve the production build at http://localhost:4173                      |
| `npm run check`     | Type-check + oxlint + Prettier check. **Run before every commit.** |
| `npm run typecheck` | Type-check every workspace                                               |
| `npm run lint`      | oxlint on the web app                                                    |
| `npm run format`    | Format with Prettier                                                     |

The service worker (offline mode, install, update prompt) only runs in the production build. Use
`npm run build` and then `npm run preview` to test it.

## 2. Repository layout

An npm workspaces monorepo:

```
apps/web/               React PWA
  src/main.tsx          Entry point: zod config, fonts, opens IndexedDB, renders <App>
  src/app/              Shell: router, layout, theme, motion, error and 404 pages
  src/features/<name>/  Feature modules (see below)
  src/components/       Shared UI; components/ui holds the shadcn/ui primitives
  src/db/               Dexie database, repositories, maintenance jobs
  src/hooks/  src/lib/  Shared hooks and small utilities
  vite-plugins/         bundle-guard: build-time safety checks
  public/               Icons, robots.txt, theme-init.js
packages/shared/        zod schemas, types, limits, languages, tag and template logic
docs/                   Project plan (Phase 1 and 2), decisions, screenshots
netlify.toml            Build, SPA fallback, security headers, cache rules
```

Feature modules in `src/features/`: `snippets` (list, cards, editor, detail, search, templates,
bulk actions), `collections`, `selection`, `commands` (palette and shortcuts), `library`,
`backup`, `trash`, `share`, `pwa`, `settings`.

`packages/shared` is imported as `@snipit/shared`. It holds everything that must behave the same
on the client and, in Phase 2, on the API: schemas, validation limits, tag normalisation and
template parsing.

## 3. Tech stack

All dependencies are free and open source (MIT, Apache-2.0, ISC or OFL). Keep it that way.

| Area                    | Choice                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------ |
| App                     | React 19, TypeScript 6 (strict), Vite 8 (Rolldown)                                   |
| Routing                 | React Router 7 (`createBrowserRouter`, data routers without loaders)               |
| UI                      | Tailwind CSS v4, shadcn/ui (Radix UI), lucide-react, sonner (toasts), cmdk (palette) |
| Animation               | Motion, through `LazyMotion` (features loaded lazily, honours reduced motion)      |
| Data                    | Dexie 4 + `dexie-react-hooks` (`useLiveQuery`) on IndexedDB                      |
| Validation              | zod 4 schemas in `packages/shared`, react-hook-form for forms                      |
| Search                  | Fuse.js (fuzzy)                                                                      |
| Editor and highlighting | CodeMirror 6 / Lezer, lazy-loaded with per-language grammars                         |
| Share links             | lz-string (lazy-loaded)                                                              |
| Reordering              | dnd-kit (lazy-loaded with the Collections page)                                      |
| PWA                     | vite-plugin-pwa (Workbox), `@vite-pwa/assets-generator`                            |
| Fonts                   | Inter and JetBrains Mono, self-hosted via `@fontsource-variable`                   |
| Quality                 | oxlint, Prettier                                                                     |
| Hosting                 | Netlify                                                                              |

## 4. Architecture

### Startup

`src/main.tsx` runs in this order:

1. `import './zod-config'` **must stay the first import**. It sets zod to `jitless` mode before
   any schema is created, so zod never calls `new Function` (which the CSP forbids).
2. Captures the browser's install-prompt event, which fires only once and early.
3. Calls `db.open()` so IndexedDB opens while React renders the shell.
4. Renders `<App>`.

`public/theme-init.js` sets the light or dark class before the first paint, so the page never
flashes the wrong theme. It's a separate file because the CSP blocks inline scripts.

### Component tree

```
App
└ ThemeProvider → MotionProvider → TooltipProvider
  ├ RouterProvider
  │ └ AppLayout
  │   └ LibraryProvider → CollectionEditorProvider → SnippetEditorProvider
  │     → TemplateFillProvider → BackupProvider → AppCommandsProvider → SelectionProvider
  │       └ Sidebar / MobileHeader / BottomNav + <Outlet /> (the routed page)
  ├ Toaster
  └ PwaUpdater
```

Provider order matters. For example, the snippet editor can create a collection, so
`CollectionEditorProvider` wraps `SnippetEditorProvider`. Each feature exposes its API through a
context (`*-context.ts`) and a provider (`*Provider.tsx`).

### Routes

| Path                           | Page                                     | Loading |
| ------------------------------ | ---------------------------------------- | ------- |
| `/`                          | All snippets                             | eager   |
| `/favorites`                 | Favorites                                | eager   |
| `/recent`                    | Recent (top 50 by last activity)         | eager   |
| `/collections`               | Collections grid with drag-to-reorder    | lazy    |
| `/collections/:collectionId` | One collection's snippets                | eager   |
| `/trash`                     | Trash                                    | lazy    |
| `/share`                     | Opens a share link (`#v1.…` fragment) | lazy    |
| `/settings`                  | Settings                                 | lazy    |
| `*`                          | Not found                                | eager   |

Lazy routes are still precached by the service worker, so they open instantly and offline.

### State lives in the URL

List state is stored in query parameters so views can be bookmarked and the Back button works:
`q` (search), `tags` (comma-separated), `lang`, `col`, `fav=1` and `sort`. See
`features/snippets/lib/select-snippets.ts`. Updates use `replace`, so typing doesn't fill the
browser history. Other parameters: `?snippet=<id>` opens the detail panel and `?new=1` opens the
editor (used by the PWA "New snippet" shortcut).

The list pipeline is **view → filters → search → sort**, all in memory, in `selectSnippets`.

## 5. Data model and storage

### IndexedDB (Dexie)

Database `snipit`, defined in `src/db/db.ts`:

| Table           | Primary key                | Indexes                                                  |
| --------------- | -------------------------- | -------------------------------------------------------- |
| `snippets`    | `id`                     | `collectionId`, `*tags` (multi-entry), `updatedAt` |
| `collections` | `id`                     | `sortOrder`                                            |
| `settings`    | `key` (always `'app'`) |                                                          |

`deletedAt` and `isFavorite` are not indexed, because IndexedDB can't index `null` or booleans.
They are filtered in memory, which is fine because the whole library is loaded for fuzzy search
anyway.

> **Never edit an existing `this.version(n)` block.** To change the schema, add
> `this.version(n + 1).stores(...).upgrade(...)`. Editing a released version breaks the
> database for existing users.

### Records

Schemas are in `packages/shared/src/schemas.ts`. Types are inferred from them.

- **Snippet:** `id`, `title`, `content`, `description`, `language`, `tags`, `collectionId`,
  `isFavorite`, `copyCount`, `lastCopiedAt`, `createdAt`, `updatedAt`, `deletedAt`.
- **Collection:** `id`, `name`, `color`, `icon`, `sortOrder`, `createdAt`, `updatedAt`,
  `deletedAt`.
- **Settings:** `defaultLanguage`, `lastBackupAt`.

Timestamps are Unix epoch milliseconds. Limits are in `packages/shared/src/constants.ts`
(`LIMITS`): title 120, content 100,000, description 500, tag 32 characters, 20 tags per snippet,
collection name 60.

The persisted schemas are **lenient where it's safe**, so older or hand-edited backups still
load: missing fields get defaults and an unknown language falls back to plain text. The input
schemas used by forms are strict.

### Repositories

All writes go through `src/db/repositories/` (`snippetRepository`, `collectionRepository`,
`settingsRepository`). Repositories validate with the shared schemas before writing and run
multi-table changes in a Dexie transaction. **Don't write to `db` directly from components.**

Reads in the UI use `useLiveQuery` via `LibraryProvider`, so every view updates automatically
after a write.

### Deletes

- Deletes are **soft**: `deletedAt` is set. The Trash shows deleted snippets.
- `purgeExpiredTrash()` in `src/db/maintenance.ts` permanently removes records deleted more than
  30 days ago (`TRASH_RETENTION_DAYS`), including collection tombstones.
- Deleting a collection soft-deletes it and makes its active snippets unsorted. It returns their
  ids so **Undo** can move them back, skipping any the user has moved since.
- `deleteAllData()` clears all three tables in one transaction. localStorage preferences such as
  the theme are kept.

### localStorage

Accessed only through `safeStorage` (`src/lib/storage.ts`), which never throws (storage can be
unavailable in private modes). It holds UI preferences, remembered template values
(`snipit:template-values`, capped at 100 snippets), and the backup-reminder snooze time.

## 6. Feature notes

### Search

Fuse.js over title, tags, description and the start of the content, weighted in that order
(`features/snippets/lib/snippet-search.ts`). Matches are highlighted with `HighlightText`. Sort defaults to relevance while searching, `recent` on the Recent view, and
`updated` everywhere else.

### Templates

Parsing lives in `packages/shared/src/template.ts`. The variable regex is deliberately strict so
other templating syntaxes are left alone: names are `[A-Za-z_][A-Za-z0-9_]{0,39}`, dotted names
are ignored, and `${{ … }}` and `{{{ … }}}` are skipped. A default is written `{{name=value}}`.
There's a cap of 30 distinct variables. Values are looked up with `Object.hasOwn`, so names like
`constructor` never resolve to `Object.prototype` members.

### Share links

Format: `https://<site>/share#v1.<lz-string compressToEncodedURIComponent(JSON)>`. The payload
uses short keys (`t`, `c`, `d`, `l`, `g`) and carries no id, stats or collection. Reading a link
checks the version prefix, caps the fragment at 1,000,000 characters, decompresses it and
validates it with the shared schema. **If you change the payload format, bump the prefix
(`v2.`)** so older app versions show a "made by a newer version" message instead of failing.

### Backup format

```json
{ "app": "snipit", "version": 1, "exportedAt": "<ISO date>", "collections": [], "snippets": [] }
```

The envelope is validated strictly, and records are validated **one by one**, so a bad record
is skipped and reported rather than failing the import. `planImport()` in
`features/backup/lib/import-plan.ts` is a **pure function** used for both the preview and the
real import. The real import re-plans inside its transaction against fresh data, so a preview
left open can't write stale results. The merge rules are documented in that file. Files are
capped at 25 MB.

### Keyboard shortcuts

The reference list is `features/commands/shortcuts.ts`, which the `?` dialog renders. The key
handlers live in `use-global-shortcuts.ts`, `snippet-shortcuts.ts` and `features/selection`.
**Keep the list and the handlers in sync.**

## 7. Performance and bundling

Startup JavaScript is kept small by loading heavy code only when it's needed:

- **Lazy:** CodeMirror and its grammars, the Lezer highlighter, Motion features, lz-string,
  dnd-kit, and the Collections, Trash, Share and Settings pages.
- **Vendor chunks** (`vite.config.ts`): `vendor-react`, `vendor-data` (Dexie and zod, plus
  `zod-config.ts`, so `jitless` is always set before any schema is built) and `vendor-ui`. They
  change rarely, so users don't re-download them after a deploy that only changes app code.
  Motion is intentionally not grouped, because a group would load it eagerly.
- **`bundleGuard()`** (`vite-plugins/bundle-guard.ts`) fails the build if chunks import each
  other in a cycle, or if a file is bundled twice under paths that differ only in letter case.
  Either problem would ship a blank page.
- In dev, lazily imported packages are pre-bundled (`optimizeDeps.include`), so the first click
  on the editor doesn't trigger a reload.

If you add a heavy dependency, load it with `import()` where it's used, and check the build
output for which chunk it lands in.

## 8. PWA and offline

- `vite-plugin-pwa` in `generateSW` mode with `registerType: 'prompt'`. A new deploy shows an
  "Update available" toast (`features/pwa/PwaUpdater.tsx`) instead of reloading silently.
- Everything is precached, including lazy chunks and grammars, so the app works fully offline.
  The largest chunk is about 320 KB; the precache limit is 3 MB per file.
- The manifest defines app shortcuts for **New snippet** (`/?new=1`) and **Favorites**.
- On first use the app calls `navigator.storage.persist()` once (`lib/persistent-storage.ts`).
- App icons were generated once from `public/logo.svg` with `@vite-pwa/assets-generator`
  (settings in `pwa-assets.config.ts`) and are committed in `public/`. To regenerate them, run
  `npx pwa-assets-generator` in `apps/web`.

## 9. Security

There's no server, so the attack surface is untrusted input (share links, backup files) and the
page itself.

- **CSP** in `netlify.toml`: `script-src 'self'`, with no inline scripts and no `eval`. That's
  why the theme bootstrap is a separate file and zod runs `jitless`. Other headers forbid framing
  (`frame-ancestors 'none'`, `X-Frame-Options: DENY`), set `nosniff` and a strict
  `Permissions-Policy`. `style-src` allows `'unsafe-inline'` because Radix and the animations set
  inline styles.
- **No raw HTML.** Don't use `dangerouslySetInnerHTML`. Syntax highlighting returns text
  segments with class names, and React renders them.
- **Validate at the boundary.** Anything from a URL, a file or localStorage goes through a zod
  schema (or an equivalent type check) before use.
- **Dependencies:** `npm audit --omit=dev` must stay clean. That covers what ships to users.
  Findings that only appear in a full `npm audit` are build tooling and don't reach the browser.
- When adding a new external resource (font CDN, API), update the CSP in `netlify.toml` in the
  same change, or it will be blocked in production.

## 10. Conventions

- **Branches:** `main` is always deployable. Work on `feat/…`, `fix/…` or `docs/…` and open a
  pull request. Netlify builds a deploy preview for each PR.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/), for example
  `feat(snippets): add copy button` or `fix(search): ignore case in tags`.
- **Code:** strict TypeScript and no `any` without a reason. Code must pass oxlint and be
  Prettier-formatted (`npm run check`). Markdown files are hand-formatted and excluded from
  Prettier.
- **Structure:** feature code in `features/<name>/`, shared UI in `components/`, shadcn
  primitives in `components/ui/`. Validation rules and limits belong in `packages/shared`.
- **Imports:** `@/` maps to `apps/web/src`, and `@snipit/shared` is the shared package.
- **Definition of done:** works on a 360 px phone and on desktop, in light and dark themes, is
  keyboard accessible, honours reduced motion, and shows no console errors (including CSP
  violations).

## 11. Deploying

Netlify reads everything from `netlify.toml`: build command `npm run build`, publish directory
`apps/web/dist`, Node 22, the SPA fallback (`/* → /index.html`), security headers and cache
rules. Hashed assets are cached for a year. `index.html`, `sw.js`, the manifest and
`theme-init.js` are always revalidated, so new deploys are picked up.

Every push to `main` deploys to production. Pull requests get deploy previews.

Live site: [simply-snipit.netlify.app](https://simply-snipit.netlify.app/)

## 12. Troubleshooting the build

**Production build shows a blank page with "Cannot read properties of null (reading
'useCallback')".**
React was bundled twice. On Windows this happens when the drive letter's case differs between
paths (`d:\` and `D:\`). `vite.config.ts` anchors `root` to the real on-disk path, and
`bundleGuard` now fails the build in this case. If it reappears, build from the canonical path.

**CSP violation about `eval` or `new Function` in the console.**
Something created a zod schema before `zod-config.ts` ran. Keep it the first import in
`main.tsx`, and keep it in the `vendor-data` chunk group.

**Offline mode, install or the update prompt don't work locally.**
The service worker is disabled in dev. Use `npm run build && npm run preview`.

**Changes don't show up after a deploy.**
The service worker serves the cached version until you accept the update prompt. Reload once
more, or clear site data in DevTools → Application.

## 13. Roadmap

- **Phase 1** (done): local-first PWA, live on Netlify.
- **Phase 1.5** (done): Trash, templates, share links, bulk actions, grid/list view, collection
  ordering.
- **Phase 2** (planned): accounts and multi-device sync with Node.js, Express 5, Prisma and
  PostgreSQL. The API will be hosted on Render and the database on Neon, with Netlify proxying
  `/api` so the app and API share one origin. Automated tests are planned for auth and sessions,
  cross-user data isolation and the sync merge.

Detailed plans are in the repository:
[docs/phase-1-frontend.md](https://github.com/vivekhegde2000/SnipIt/blob/main/docs/phase-1-frontend.md)
and
[docs/phase-2-backend.md](https://github.com/vivekhegde2000/SnipIt/blob/main/docs/phase-2-backend.md).