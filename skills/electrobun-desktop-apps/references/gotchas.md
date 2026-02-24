# Electrobun Gotchas & Platform Notes

## Project Setup

- **Remove `"type": "module"` and `"module"` from package.json** — bun init adds these, they break Electrobun
- If you remove `"type": "module"` and use ESLint flat config, rename to `eslint.config.mjs` (avoids Node reparsing/warning noise)
- Electrobun installs its own Bun version in `node_modules` (may differ from global)
- Use `--console` flag on `electrobun dev` to stream webview console.log to terminal

## Migrations (Electron -> Electrobun)

- **TS path aliases are not always picked up by Bun build in Electrobun** (`@main/*`, `@shared/*`, etc.)
- Add a Bun plugin in `electrobun.config.ts` (`build.bun.plugins`) to resolve aliases to real files
- Resolve extensions/index files explicitly in alias plugins (`.ts`, `.tsx`, `index.ts`) to avoid `File not found` / `EISDIR` bundle errors
- If `electrobun build` only shows `Bundle failed`, run `electrobun dev --watch` to get the full, actionable error output
- In strict TypeScript setups, consider local `d.ts` shims for `electrobun`, `electrobun/bun`, and `electrobun/view` if upstream package typing/source layout causes compiler issues
- Prefer plain scripts first (`electrobun dev --console`, `electrobun build --env=...`) and avoid custom wrapper/postbuild scripts unless there is a hard, reproducible gap

## Runtime

- **Never write to `PATHS.RESOURCES_FOLDER`** — it's code-signed and read-only at runtime
- `Utils.moveToTrash()` on macOS moves to Trash but doesn't enable "Restore" button
- `exitOnLastWindowClosed: true` is usually what you want unless building a tray-only app

## Debugging "Process Running, No Window"

- Check for stale background watchers: `ps aux | rg 'electrobun dev --watch'` and stop old processes before retesting
- Inspect app bundle payload:
  - `.../Contents/Resources/app/bun/index.js`
  - `.../Contents/Resources/app/views/mainview/index.html`
  - `.../Contents/Resources/app/views/mainview/assets/*`
- If those files are missing, window creation may succeed but view loading fails silently

## App Icons

- On macOS, set `build.mac.icons` to an `.iconset` folder; Electrobun converts it to `AppIcon.icns`
- Keep `linux.icon`/`win.icon` configured separately (`.png`/`.ico` as appropriate)

## Native Webview Styling (macOS)

- Unstyled `<select>` elements can render with glossy/system "glass" chrome in WebKit-based native views
- For flat, app-owned styling, set:
  - `appearance: none;`
  - `-webkit-appearance: none;`
  - explicit `background`, `border`, and `box-shadow: none`
  - custom dropdown arrow (background-image or adjacent icon)
- Apply this at the shared control class level (not one-off components) to prevent style drift during Electron -> Electrobun migrations

## Linux

- **WebKitGTK has severe limitations** — cannot handle OOPIF webview layering
- **Strongly recommend `bundleCEF: true`** for Linux builds
- Some distros don't have GTK3/WebKitGTK installed — end users may need to install deps
- Use `renderer="cef"` on BrowserWindow and webview tags for Linux

## Cross-Platform Differences

- **Webview hiding**: Windows/Linux auto-enables click passthrough; macOS treats hiding and passthrough separately
- **`styleMask`**: macOS only. Use `titleBarStyle` for cross-platform title bar control
- **Frameless windows**: Behavior varies across OSes

## Build System

- Builds are **host-platform only** — cannot cross-compile
- Windows builds target x64 only (ARM runs via emulation)
- Use CI runners (GitHub Actions) for multi-platform builds

## CEF Impact

- Without CEF: ~14MB bundle
- With CEF: ~100MB bundle
- Incremental updates remain small (14KB BSDIFF patches) regardless

## Vite Integration

- When using Vite, don't define `build.views` — use `build.copy` to map Vite's `dist/` output
- HMR requires detecting if Vite dev server is running and falling back to bundled views
- Use `concurrently` to run Vite and Electrobun dev mode simultaneously

## Update System

- Requires `release.baseUrl` in config
- BSDIFF patches are sequential (v1→v2→v3) — keep old patches on your host
- Falls back to full download if patch trail is broken
- Upload flat `artifacts/` folder to any static host (S3, R2, GitHub Releases)
