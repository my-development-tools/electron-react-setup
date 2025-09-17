# 🚀 Electron + React + TypeScript + Vite Boilerplate

This project sets up a modern **Electron + React + TypeScript + Vite** workflow, with:
- ✅ Hot reload for both frontend (React) and backend (Electron)
- ✅ Clean separation of `dist-react` and `dist-electron` outputs
- ✅ Cross-platform builds using `electron-builder`
- ✅ Single `npm run dev` command to launch everything

---

## 1️⃣ Create the Project

```bash
# Open VS Code in your desired folder
mkdir my-app && cd my-app

# Create Vite project (React + TypeScript)
npm create vite@latest .
# Choose: React + TypeScript template

# Install dependencies
npm install
```

---

## 2️⃣ Initialize Git

- Init git repository

    ```bash
    git init
    ```
- Add your working directory as a safe one.

    - Windows

        ```bash
        git config --global --add safe.directory "%cd%"
        ```

    - macOS/Linux

        ```bash
        git config --global --add safe.directory "$(pwd)"
        ```

- Add remote repository and create branches

    ```bash
    git remote add origin <your-repo-url>
    git pull origin main
    git checkout -b develop
    git checkout -b chore/project-setup
    ```
---

## 3️⃣ Clean & Restructure Vite Project
- Remove unnecessary files:
    - Delete the public folder and remove any image references in src/App.tsx.

- Restructure for clarity:
    - Move everything from src into src/ui, then update index.html to point to the new entry point:

```html
<script type="module" src="/src/ui/main.tsx"></script>
```

---

## 4️⃣ Configure Vite for Electron

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: './', // ✅ ensures correct asset paths inside Electron
  build: {
    outDir: 'dist-react'
  },
  server: {
    host: 'localhost',
    port: 5123,
    strictPort: true
  }
})
```

Why:
- base: './' ensures the built HTML uses relative paths (works inside Electron).
- strictPort: true avoids random ports and keeps Electron always pointing to the same URL in dev mode.

---

## 5️⃣ Add Electron Entry Point
Install Electron and create the folder structure:

```bash
npm install --save-dev electron
mkdir src/electron
```
Create src/electron/main.ts:

```ts
import { app, BrowserWindow } from 'electron'
import path from 'path'

function createWindow() {
  const mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js')
    }
  })

  mainWindow.loadFile(path.join(app.getAppPath(), 'dist-react/index.html'))
}

app.whenReady().then(createWindow)
```

---

## 6️⃣ Configure TypeScript for Electron

```jsonc
{
  "exclude": ["src/electron"]
}
```

Create src/electron/tsconfig.json:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ESNext",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "../../dist-electron",
    "skipLibCheck": true
  },
  "include": ["main.ts", "util.ts", "preload.ts"]
}
```
Why:
- module and moduleResolution set to NodeNext allow ESM-style imports (import { x } from './file.js').
- Separate outDir keeps Electron code separate from React build output.

---

## 7️⃣ Configure NPM Scripts
In package.json:

```jsonc
{
  "type": "module",
  "main": "dist-electron/main.js",
  "scripts": {
    "dev:react": "vite",
    "transpile:electron": "tsc --project src/electron/tsconfig.json",
    "transpile:electron:watch": "tsc --project src/electron/tsconfig.json --watch",
    "start:electron": "cross-env NODE_ENV=development electronmon .",
    "dev:electron": "npm-run-all --parallel transpile:electron:watch start:electron",
    "dev": "npm-run-all --parallel dev:react dev:electron",
    "build": "tsc -b && vite build",
    "dist:mac": "npm run transpile:electron && npm run build && electron-builder --mac --arm64",
    "dist:linux": "npm run transpile:electron && npm run build && electron-builder --linux --x64",
    "dist:win": "npm run transpile:electron && npm run build && electron-builder --win --x64"
  }
}
```

Install dev dependencies:

```bash
npm install --save-dev npm-run-all cross-env electronmon electron-builder
```

Add dist-electron to .gitignore.

---

## 8️⃣ Detect Dev vs Production Mode
Create src/electron/util.ts:

```ts
export function isDev(): boolean {
  return process.env.NODE_ENV === 'development'
}
```

Update src/electron/main.ts:

```ts
import { isDev } from './util.js'

function createWindow() {
  const mainWindow = new BrowserWindow({ /* ... */ })

  if (isDev()) {
    mainWindow.loadURL('http://localhost:5123') // Vite dev server
  } else {
    mainWindow.loadFile(path.join(app.getAppPath(), 'dist-react/index.html'))
  }
}
```

Why: This allows the app to load Vite's dev server in development, and static files in production builds.

---

## 9️⃣ Add Electron Builder
Create electron-builder.json:

```jsonc
{
  "appId": "com.your_name_or_companny.your_app_name",
  "files": ["dist-electron", "dist-react"],
  "icon": "./desktopIcon.png",
  "mac": { "target": "dmg" },
  "linux": { "target": ["AppImage", "deb"], "category": "Utility" },
  "win": { "target": ["portable", "msi"] }
}
```

Why: This file defines how your Electron app will be packaged for distribution.

Add && electron-builder to your build commands in package.json
```jsonc
"build": "tsc -b && vite build && electron-builder",
```
---

##  🔟 Add preload for security
The preload script runs before your React code and safely exposes selected APIs to the renderer process.

### 1-Preload Script Setup

We use a **TypeScript preload script** (`preload.cts`) that is transpiled to CommonJS (`preload.cjs`) during build.  
This file is loaded before the renderer starts and safely exposes APIs to `window`.

**File:** `src/electron/preload.cts`


```ts
const { contextBridge, ipcRenderer } = require("electron");

contextBridge.exposeInMainWorld("ipcRenderer", {
  on(channel: string, listener: (...args: any[]) => void) {
    ipcRenderer.on(channel, (event, ...args) => listener(event, ...args));
  },
  off(channel: string, listener: (...args: any[]) => void) {
    ipcRenderer.off(channel, listener);
  },
  send(channel: string, ...args: any[]) {
    ipcRenderer.send(channel, ...args);
  },
  invoke(channel: string, ...args: any[]) {
    return ipcRenderer.invoke(channel, ...args);
  },
  focusWindow() {
    ipcRenderer.send("focus-window");
  },
});

// Example additional API exposed to the renderer
contextBridge.exposeInMainWorld("electronAPI", {
  getBackendPort: () => ipcRenderer.invoke("get-backend-port"),
});
```

Why:
- Keeps contextIsolation: true (safe by default)
- Prevents direct Node.js access from React
- Allows secure IPC communication with main process

### 2 - Path Resolver for Preload

To ensure the preload script works both in development and production builds,
we resolve its path dynamically based on isDev().

**File:** `src/electron/pathResolver.ts`

```ts
import path from "path";
import { app } from "electron";
import { isDev } from "./util.js";

export function getPreloadPath() {
  return path.join(
    app.getAppPath(),
    isDev() ? "." : "..", // Adjust path depending on environment
    "dist-electron/preload.cjs"
  );
}
```

In main.ts, use it like this in order to access exposed functions from preload.:

```ts
import { getPreloadPath } from "./pathResolver.js";

const mainWindow = new BrowserWindow({
  width: 800,
  height: 600,
  webPreferences: {
    contextIsolation: true,
    preload: getPreloadPath(),
  },
});
```
### 3 - Global Type Declarations

To make TypeScript aware of the window.ipcRenderer and window.electronAPI objects exposed by the preload script,
we add a global type declaration file.

**File:** `src/types/global.d.ts`

```ts
export {};

declare global {
  interface Window {
    ipcRenderer: {
      on: (channel: string, listener: (...args: any[]) => void) => void;
      off: (channel: string, listener: (...args: any[]) => void) => void;
      send: (channel: string, ...args: any[]) => void;
      invoke: (channel: string, ...args: any[]) => Promise<any>;
      focusWindow: () => void;
    };
    electronAPI: {
      getBackendPort: () => Promise<number>;
    };
  }
}
```
This prevents TypeScript errors when using:

```ts
const port = await window.electronAPI.getBackendPort();
```

### 4 - Transpilation Configuration
We ensure that preload.cts is transpiled to CommonJS and output into dist-electron:

**File:** `src/electron/tsconfig.json`

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ESNext",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "../../dist-electron",
    "skipLibCheck": true
  },
  "include": [
    "main.ts",
    "util.ts",
    "preload.cts"
  ]
}
```

And we have a dedicated transpile command in package.json:

```jsonc
"scripts": {
  "transpile:preload": "tsc --project src/electron/tsconfig.preload.json"
}
```

Where tsconfig.preload.json is:

```jsonc
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "../../dist-electron"
  },
  "include": ["preload.cts"]
}
```

### 5 -Renderer Usage Example

Inside a React component (e.g., App.tsx), you can now safely use the exposed APIs:

```tsx
import { useEffect, useState } from "react";

function App() {
  const [port, setPort] = useState<number | null>(null);

  useEffect(() => {
    window.electronAPI.getBackendPort().then(setPort);
  }, []);

  return (
    <div>
      <h1>Backend running on port: {port ?? "loading..."}</h1>
    </div>
  );
}

export default App;
```

### 6 - Why This Matters
- Security: Keeps Node.js APIs out of the renderer process.
- Type Safety: No more any errors — TypeScript knows what’s on window.
- Portability: Works in both development (npm run dev) and production builds.
- Maintainability: Centralizes IPC definitions in preload, making future changes easier

---

## 🖌️ Setup Sass & Component Structure

1. **Install Sass**
   ```bash
   npm install --save-dev sass
   ```

Vite will automatically compile .scss files to CSS — no extra config needed.

2. **Create a styles/ folder for global styles**
  
    Inside src/ui/, create:

    ```bash
    styles/
      ├─ _variables.scss    # Colors, spacing, mixins
      ├─ _reset.scss        # CSS reset
      ├─ _typography.scss   # Fonts and text styles
      └─ app.scss           # Imports the files above
    ```
    Example app.scss:

   ```scss
    @use 'variables';
    @use 'typography';
    @use 'reset';
   ```

    Then import it once in src/ui/App.tsx:

    ```bash
    import './styles/app.scss'
    ```

3. **Organize components by folder**

    Each component gets its own folder:

    ```css
      components/
      └─ Button/
        ├─ Button.tsx
        └─ Button.module.scss
    ```

4. **Import styles inside each component**

    ```tsx
    import styles from './Button.module.scss'

    export function Button({ children }) {
      return <button className={styles.button}>{children}</button>
    }
    ```

This ensures styles are scoped, avoids naming collisions, and makes it easy to scale as your app grows.

---

## 🔧 Development Workflow
Start Dev Mode (Single Console)

```bash
npm run dev
```

This will:
- Run Vite dev server (localhost:5123)
- Watch & transpile Electron code on every save (tsc --watch)
- Launch Electron with NODE_ENV=development
- Automatically restart Electron when main.ts or other files in src/electron change

---

## 🏗 Build for Distribution

```bash
npm run dist:win
# or dist:mac / dist:linux
```

This will:
- Transpile Electron code
- Build React frontend to dist-react
- Package the application into platform-specific distributables