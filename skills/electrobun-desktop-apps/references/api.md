# Electrobun API Reference

## BrowserWindow

```typescript
import { BrowserWindow } from "electrobun/bun";

const win = new BrowserWindow({
  title: "My App",
  url: "views://mainview/index.html",   // local bundled content
  // url: "https://example.com",        // or remote URL
  frame: { width: 800, height: 600, x: 200, y: 200 },
  titleBarStyle: "default",  // "default" | "hidden" | "hiddenInset"
  styleMask: {               // macOS only
    Borderless: false, Titled: true, Closable: true,
    Miniaturizable: true, Resizable: true,
    FullSizeContentView: false,
  },
  rpc: { type: {} as MyRPCType, handlers: { requests: {}, messages: {} } },
});

win.on("close", () => Utils.quit());
const webview = win.webview;
```

### titleBarStyle
- `"default"` — Normal title bar with native controls
- `"hiddenInset"` — Transparent title bar with inset traffic lights (macOS)
- `"hidden"` — No title bar, fully custom chrome

## BrowserView

```typescript
import { BrowserView } from "electrobun/bun";
const view = BrowserView.getById(id);

view.on("will-navigate", (e) => {
  e.response = { allow: true };  // or false to block
});
```

### Webview Tag (HTML)
```html
<electrobun-webview src="https://example.com" width="100%" height="500px"></electrobun-webview>
```
Methods: `goBack()`, `goForward()`, set `src` to navigate.

## Typed RPC (IPC)

### 1. Define shared types

```typescript
// src/shared/types.ts
import type { RPCSchema } from "electrobun/bun";

export type MyRPCType = {
  bun: RPCSchema<{
    requests: {
      getData: { params: { id: string }; response: DataResult };
    };
    messages: {
      logToBun: { msg: string };
    };
  }>;
  webview: RPCSchema<{
    requests: {
      updateUI: { params: { data: any }; response: boolean };
    };
    messages: {
      showNotification: { text: string };
    };
  }>;
};
```

### 2. Browser-side handlers

```typescript
// src/mainview/index.ts
import { Electroview } from "electrobun/view";
import type { MyRPCType } from "../shared/types";

const rpc = Electroview.defineRPC<MyRPCType>({
  handlers: {
    requests: { updateUI: ({ data }) => { /* update DOM */ return true; } },
    messages: { showNotification: ({ text }) => alert(text) },
  },
});

const electroview = new Electroview({ rpc });

// Call bun-side
const result = await electroview.rpc.request.getData({ id: "123" });
electroview.rpc.send.logToBun({ msg: "hello" });
```

### 3. Bun-side handlers (in BrowserWindow)

```typescript
const win = new BrowserWindow({
  url: "views://mainview/index.html",
  rpc: {
    type: {} as MyRPCType,
    handlers: {
      requests: { getData: ({ id }) => fetchData(id) },
      messages: { logToBun: ({ msg }) => console.log(msg) },
    },
  },
});

// Call webview-side
await win.rpc.request.updateUI({ data: myData });
win.rpc.send.showNotification({ text: "Done!" });
```

### RPC patterns
- `requests` — async request/response (returns Promise)
- `messages` — fire-and-forget (no response)

## Application Menu

```typescript
import { ApplicationMenu } from "electrobun/bun";
import Electrobun from "electrobun/bun";

ApplicationMenu.setApplicationMenu([
  { submenu: [{ label: "Quit", role: "quit" }] },
  {
    label: "Edit",
    submenu: [
      { role: "undo" }, { role: "redo" }, { type: "separator" },
      { label: "Custom", action: "custom-1", tooltip: "..." },
      { type: "separator" },
      { role: "cut" }, { role: "copy" }, { role: "paste" },
      { role: "selectAll" },
    ],
  },
]);

Electrobun.events.on("application-menu-clicked", (e) => {
  console.log("Menu:", e.data.action);
});
```

## Context Menu

```typescript
import { ContextMenu } from "electrobun/bun";

ContextMenu.showContextMenu([
  { label: "Custom", action: "my-action", accelerator: "s" },
  { label: "With Data", action: "data-action", data: { key: "value" } },
  { type: "separator" },
  { role: "copy" }, { role: "paste" },
]);
```

## System Tray

```typescript
import { Tray } from "electrobun/bun";

const tray = new Tray({
  title: "My App",
  image: "views://assets/icon-32-template.png",
  template: true,   // auto dark/light mode (macOS)
  width: 32, height: 32,
});

tray.setMenu([
  { type: "normal", label: "Toggle", action: "toggle", checked: false },
  { type: "divider" },
  { type: "normal", label: "Quit", action: "quit" },
]);

tray.on("tray-clicked", (e) => console.log(e.data.action));
```

## Updater

```typescript
import { Updater } from "electrobun/bun";

const local = await Updater.getLocalInfo();    // { version, hash, baseUrl, channel }
const update = await Updater.checkForUpdate(); // { updateAvailable, version }
if (update.updateAvailable) {
  await Updater.downloadUpdate();   // BSDIFF patches, falls back to full download
  await Updater.installUpdate();    // restarts app
}
```

## Utils

```typescript
import { Utils } from "electrobun/bun";

Utils.moveToTrash(path);
Utils.showItemInFolder(path);
Utils.openExternal("https://example.com");
Utils.openPath("/path/to/file.pdf");
Utils.quit();
```

## Paths

```typescript
import { PATHS } from "electrobun/bun";

PATHS.RESOURCES_FOLDER  // read-only bundled resources
PATHS.VIEWS_FOLDER      // RESOURCES_FOLDER + '/app/views/'
```

## Events

```typescript
import Electrobun from "electrobun/bun";

// Global events
Electrobun.events.on("will-navigate", (e) => { e.response = { allow: true }; });
Electrobun.events.on("open-url", (e) => { /* deep link */ });
Electrobun.events.on("context-menu-clicked", (e) => {});
Electrobun.events.on("application-menu-clicked", (e) => {});

// Per-object events
win.on("close", () => {});
webview.on("will-navigate", (e) => {});
```

Event propagation: global handlers fire first, then per-object (except `close` — per-window first).

## Draggable Regions (custom titlebar)

```html
<div class="electrobun-webkit-app-region-drag">
  Custom Titlebar
  <button class="electrobun-webkit-app-region-no-drag">Close</button>
</div>
```
Requires `new Electroview()` to be instantiated.

## Global Browser Properties

```typescript
window.__electrobunWebviewId   // current webview ID
window.__electrobunWindowId    // current window ID
```

## views:// URL Scheme

Maps to `views/` folder in app bundle:
```typescript
new BrowserWindow({ url: "views://mainview/index.html" });
// In HTML: <img src="views://assets/logo.png" />
```
