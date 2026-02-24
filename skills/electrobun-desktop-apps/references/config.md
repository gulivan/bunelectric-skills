# Electrobun Configuration

## electrobun.config.ts

```typescript
import type { ElectrobunConfig } from "electrobun";

export default {
  app: {
    name: "MyApp",
    identifier: "com.example.myapp",   // reverse domain notation
    version: "1.0.0",
  },

  runtime: {
    exitOnLastWindowClosed: true,
  },

  build: {
    bun: {
      entrypoint: "src/bun/index.ts",
      // Bun.build() pass-through: plugins, external, sourcemap, minify, splitting, define, loader, format
    },

    views: {
      mainview: { entrypoint: "src/mainview/index.ts" },
      // each key becomes views://<key>/
    },

    copy: {
      "src/mainview/index.html": "views/mainview/index.html",
      "src/mainview/index.css": "views/mainview/index.css",
      "src/assets": "views/assets",
    },

    mac: { bundleCEF: false },
    win: { bundleCEF: false, icon: "assets/icon.ico" },
    linux: { bundleCEF: true, icon: "assets/icon.png" },  // CEF recommended for Linux
  },

  release: {
    baseUrl: "https://storage.googleapis.com/mybucket/myapp/",
  },
} satisfies ElectrobunConfig;
```

## Bun.build() Pass-Through Options

Both `build.bun` and each `build.views` entry accept:

| Option | Type | Description |
|--------|------|-------------|
| `plugins` | `BunPlugin[]` | Bundler plugins |
| `external` | `string[]` | Modules excluded from bundle |
| `sourcemap` | `"none" \| "linked" \| "inline" \| "external"` | Source maps |
| `minify` | `boolean \| { whitespace, identifiers, syntax }` | Minification |
| `splitting` | `boolean` | Code splitting |
| `define` | `Record<string, string>` | Global identifier replacements |
| `loader` | `Record<string, string>` | Custom file loaders |
| `format` | `"esm" \| "cjs" \| "iife"` | Output format |

Electrobun controls `entrypoints`, `outdir`, and `target` automatically.

## Build Lifecycle Hooks

Available: `preBuild`, `postBuild`, `postWrap`, `postPackage`.

## Build Environments

| Environment | Artifacts | Code Signing | Command |
|-------------|-----------|-------------|---------|
| `dev` | No | No | `electrobun build` |
| `canary` | Yes | Yes (if configured) | `electrobun build --env=canary` |
| `stable` | Yes | Yes (if configured) | `electrobun build --env=stable` |

## package.json Scripts

```json
{
  "scripts": {
    "start": "bun run build:dev && electrobun dev",
    "build:dev": "bun install && electrobun build",
    "build:canary": "electrobun build --env=canary",
    "build:stable": "electrobun build --env=stable"
  }
}
```

**Important**: Remove `"type": "module"` and `"module": "index.ts"` from package.json.

## macOS Code Signing

Environment variables:
```bash
export ELECTROBUN_DEVELOPER_ID="My Corp Inc."
export ELECTROBUN_TEAMID="BGU899NB8T"
export ELECTROBUN_APPLEID="you@example.com"
export ELECTROBUN_APPLEIDPASS="xxxx-xxxx-xxxx-xxxx"
```

## Application Icons

### macOS — `icon.iconset/` directory
```
icon_16x16.png, icon_16x16@2x.png, icon_32x32.png, icon_32x32@2x.png,
icon_128x128.png, icon_128x128@2x.png, icon_256x256.png, icon_256x256@2x.png,
icon_512x512.png, icon_512x512@2x.png
```

### Windows
```typescript
build: { win: { icon: "assets/icon.ico" } }  // or .png (auto-converted)
```

### Linux
```typescript
build: { linux: { icon: "assets/icon.png" } }  // at least 256x256
```
