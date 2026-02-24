# React + Tailwind + Vite with Electrobun

## Setup Pattern

When using Vite for the frontend, Electrobun's `build.views` is replaced by Vite's build output. The `copy` config maps Vite's `dist/` to the views directory.

## electrobun.config.ts (Vite mode)

```typescript
import type { ElectrobunConfig } from "electrobun";

export default {
  app: {
    name: "my-react-app",
    identifier: "com.example.myreactapp",
    version: "0.0.1",
  },
  build: {
    copy: {
      "dist/index.html": "views/mainview/index.html",
      "dist/assets": "views/mainview/assets",
    },
    mac: { bundleCEF: false },
    linux: { bundleCEF: false },
    win: { bundleCEF: false },
  },
} satisfies ElectrobunConfig;
```

Note: No `build.views` — Vite handles bundling.

## vite.config.ts

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  root: "src/mainview",
  build: {
    outDir: "../../dist",
    emptyOutDir: true,
  },
  server: {
    port: 5173,
    strictPort: true,
  },
});
```

## Main Process with HMR Detection

```typescript
// src/bun/index.ts
import { BrowserWindow, Updater, Utils } from "electrobun/bun";

const DEV_SERVER_PORT = 5173;
const DEV_SERVER_URL = `http://localhost:${DEV_SERVER_PORT}`;

async function getMainViewUrl(): Promise<string> {
  const channel = await Updater.localInfo.channel();
  if (channel === "dev") {
    try {
      await fetch(DEV_SERVER_URL, { method: "HEAD" });
      console.log(`HMR enabled: ${DEV_SERVER_URL}`);
      return DEV_SERVER_URL;
    } catch {
      console.log("Vite not running. Run 'bun run dev:hmr' for HMR.");
    }
  }
  return "views://mainview/index.html";
}

const url = await getMainViewUrl();

const mainWindow = new BrowserWindow({
  title: "My App",
  url,
  frame: { width: 900, height: 700, x: 200, y: 200 },
});

mainWindow.on("close", () => Utils.quit());
```

## package.json Scripts

```json
{
  "scripts": {
    "dev": "bun run build && electrobun dev",
    "dev:hmr": "concurrently \"bun run hmr\" \"bun run dev\"",
    "hmr": "vite --port 5173",
    "build": "vite build && electrobun build",
    "build:prod": "vite build && electrobun build --channel prod",
    "start": "bun run dev"
  }
}
```

## Dependencies

```bash
bun add electrobun
bun add -d vite @vitejs/plugin-react react react-dom @types/react @types/react-dom
bun add -d tailwindcss @tailwindcss/vite
bun add -d concurrently   # for dev:hmr script
```

## Tailwind v4 Setup

```css
/* src/mainview/index.css */
@import "tailwindcss";
```

```typescript
// vite.config.ts — add Tailwind plugin
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  // ...
});
```
