# Custom blocks (TypeScript)

Custom Gutenberg blocks are authored in **TypeScript** and compiled with
[`@wordpress/scripts`](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/).
They live inside the theme:

```
wp-content/themes/devoted/
├── package.json         # block build tooling & scripts
├── tsconfig.json        # TypeScript config (used by `npm run typecheck`)
├── src/                 # block source (TypeScript / SCSS) — edit here
│   └── example/         # sample block; copy this folder to make a new one
└── build/               # compiled output (git-ignored, generated)
```

Each block is a folder under `src/` containing a `block.json` plus its
`index.ts`, `edit.tsx`, `save.tsx`, and styles. Every compiled block is
registered automatically by `devoted_register_blocks()` in `functions.php`, so
**adding a block only requires creating a new folder under `src/`** — no PHP
changes needed.

Block development runs on your host machine (requires [Node.js](https://nodejs.org/)
20+). From `wp-content/themes/devoted/`:

```sh
npm install          # first time only
npm run start        # watch mode — recompiles src/ → build/ on save
```

With the Docker stack running, compiled blocks appear in the editor at
[http://localhost:8000](http://localhost:8000) (the theme is bind-mounted).

Other scripts:

| Command | What it does |
|---|---|
| `npm run build` | One-off production build of `src/` → `build/`. |
| `npm run typecheck` | Type-check with `tsc` (the build itself does **not** fail on type errors, so run this — ideally in CI). |
| `npm run lint:js` | Lint block source. |
| `npm run format` | Auto-format block source. |

> **Note:** the build tool (`@wordpress/scripts`) *transpiles* TypeScript but
> does not *type-check* it — that's why `npm run typecheck` is a separate step.

On deploy, blocks are compiled inside the container (the WordPress image now
includes Node.js): the workflow rebuilds the image and runs
`npm ci && npm run build` against the theme. Because `build/` is git-ignored,
committing a change to a block means committing the `src/` change only.
