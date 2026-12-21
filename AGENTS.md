# Joanium Classic — Agent Context

This is the shared guide for coding agents. Update project instructions here.
Keep tool-specific files limited to imports, links, and settings for that tool.

Joanium Classic is a **local-first AI desktop assistant** built on Electron (Node.js ≥ 24).
It supports multi-model chat, automations, scheduled agents, MCP, personas, skills,
and integrations with Gmail and GitHub. Model providers include Anthropic,
OpenAI, Gemini, Ollama, and other OpenAI-compatible APIs.

## Tooling

Check the root `package.json` for current versions and workspace definitions.

- ESLint with `eslint-plugin-unused-imports`, Prettier, Husky, and lint-staged handle code quality.
- Jest runs tests. electron-builder packages releases and electron-updater handles updates.
- xterm.js powers the terminal. Document and archive libraries include ExcelJS,
  JSZip, Mammoth, and pdf-parse.

---

## Project Layout

```text
App.js                  Electron main-process entry point and lifecycle
Core/Electron/          Preload bridge (Bridge/Preload.js)
Packages/
  Capabilities/         Low-level capability modules (tools, integrations)
  Features/             High-level feature modules (chat, agents, automations)
  Main/                 Main-process boot, window management, IPC, and services
  Modals/               Modal UI components
  Pages/                Renderer pages
  Renderer/             Renderer-side shared utilities
  System/               System-level helpers
Config/                 User-facing configuration files
Data/                   Persistent local data (SQLite, JSON stores)
Skills/                 Packaged skill definitions
Personas/               Persona definitions and prompts
SystemInstructions/     System prompt templates
Instructions/           Runtime instruction sets (gitignored)
Memories/               Memory store for agents (gitignored)
Assets/                 Icons, images, static assets
Scripts/                Build, version, audit scripts
Docs/                   Developer documentation
dist/                   Generated build output (gitignored, do not edit)
```

## Path Aliases (package.json `imports`)

| Alias             | Resolves to                 |
| ----------------- | --------------------------- |
| `#capabilities/*` | `./Packages/Capabilities/*` |
| `#core/*`         | `./Core/*`                  |
| `#features/*`     | `./Packages/Features/*`     |
| `#main/*`         | `./Packages/Main/*`         |
| `#modals/*`       | `./Packages/Modals/*`       |
| `#pages/*`        | `./Packages/Pages/*`        |
| `#renderer/*`     | `./Packages/Renderer/*`     |
| `#system/*`       | `./Packages/System/*`       |

---

## Key Conventions

- **Pure ESM** (`"type": "module"` in package.json). Use `import`/`export`. Keep `require()` confined to explicitly documented legacy CommonJS contexts.
- **Vanilla JavaScript** — do not add TypeScript files or `tsconfig.json`.
- **Node.js ≥ 24** — prefer native APIs such as `fetch`, `node:crypto`, and `node:fs/promises` over polyfills. Top-level await is available.
- **npm workspaces** — run `npm install` from the root only. Keep npm as the package manager and avoid introducing pnpm or Yarn.
- Define IPC channels in the capability or feature that owns them. Keep renderer code under `Packages/` and expose IPC through `Core/Electron/Bridge/Preload.js`.
- Keep user data local. Do not introduce telemetry or cloud sync.
- Use `Packages/Main/Core/Paths.js` for state paths. Development uses the repository root and packaged builds use Electron's `userData` directory.

## Common Commands

```bash
npm start              # Launch in production mode
npm run dev            # Launch with --dev flag (DevTools enabled)
npm run build          # Full production build via electron-builder
npm run format         # Prettier format all files
npm run lint           # ESLint check
npx jest               # Run Jest (reports no tests found until tests are added)
npm run packages:audit # Audit workspace package dependencies
npm run version:date   # Bump the version using the date
```

## Coding Guidelines for Agents

1. **Respect the alias structure** — import from `#capabilities/…` not relative paths across package boundaries.
2. **IPC is the bridge** — main ↔ renderer communication must go through IPC; no direct `require` of main-process modules in the renderer.
3. **Minimal surface** — each Capability/Feature should export only what it declares in its own `package.json` `exports` field.
4. **No bundler** — the project uses raw Electron loading, not webpack/vite. Keep files loadable as-is.
5. **Formatting** — run `npm run format` before committing. The Husky hook runs lint-staged on matching staged files.
6. **Tests** — place new Jest tests alongside the code they test as `*.test.js`.
