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

Create src/electron/preload.ts:

```ts
import { contextBridge, ipcRenderer } from 'electron'

contextBridge.exposeInMainWorld('electronAPI', {
  send: (channel: string, ...args: any[]) => ipcRenderer.send(channel, ...args),
  on: (channel: string, listener: (...args: any[]) => void) => {
    ipcRenderer.on(channel, (_, ...args) => listener(...args))
  },
  invoke: (channel: string, ...args: any[]) => ipcRenderer.invoke(channel, ...args)
})
```

Why:
- Keeps contextIsolation: true (safe by default)
- Prevents direct Node.js access from React
- Allows secure IPC communication with main process

Now in React, you can use:

```ts
window.electronAPI.send('my-channel', 'some-data')
```

In your main.ts you can add this code in order to access exposed functions from preload.

```ts
const preloadPath = path.resolve(__dirname, 'preload.js');

    const mainWindow = new BrowserWindow({
        width: 800,
        height: 600,
        webPreferences: {
        contextIsolation: true,
        preload: preloadPath, // Use the correct path to preload.js
        },
    });
```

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