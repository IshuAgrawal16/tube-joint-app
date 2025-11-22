Electron Packaging StepsThis guide explains how to package the index.html file into a standalone, executable desktop application using Electron.PrerequisitesNode.js: Ensure you have Node.js (v14+) installed.npm (or yarn): Package manager installed with Node.js.Step 1: Project Setup and DependenciesCreate a new directory for your project and initialize Node.js, then install the required Electron dependencies.
Create Project Folder and Initialize:mkdir tube-joint-app

    cd tube-joint-app
    npm init -y


Install Electron and Electron-Builder:electron is the core framework.electron-builder is the recommended tool for creating cross-platform executables (Windows, macOS, Linux).


    npm install electron --save-dev
    npm install electron-builder --save-dev


Create main.js (The Electron Entry Point):
Create a new file named main.js in your project root. This script handles the window creation.
// main.js
const { app, BrowserWindow } = require('electron');
const path = require('path');

function createWindow() {
  // Create the browser window.
  const mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    minWidth: 900,
    minHeight: 600,
    icon: path.join(__dirname, 'icon.png'), // Optional: Add a custom icon.png
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      nodeIntegration: false,
      contextIsolation: true,
    },
  });

  // Load the index.html from the current directory.
  mainWindow.loadFile('index.html');

  // Optional: Open the DevTools.
  // mainWindow.webContents.openDevTools();
}

// This method will be called when Electron has finished initialization.
app.whenReady().then(createWindow);

// Quit when all windows are closed, except on macOS.
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

app.on('activate', () => {
  // On macOS it's common to re-create a window in the app when the dock icon is clicked.
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});
Step 2: Configure package.jsonModify your package.json to include the build scripts and configuration for electron-builder.Set Main Script and Add Build Scripts:In your package.json, ensure the main field points to main.js and add the following scripts:"main": "main.js",
"scripts": {
  "start": "electron .",
  "build:electron": "electron-builder --dir",
  "dist": "electron-builder"
},
Add electron-builder Configuration:Add the build object to your package.json to configure the application packaging."build": {
  "appId": "com.yourcompany.tubejointvisualizer",
  "productName": "TubeJointVisualizer",
  "win": {
    "target": "nsis"
  },
  "mac": {
    "category": "public.app-category.developer-tools"
  },
  "directories": {
    "output": "dist"
  }
}
Step 3: Place index.htmlCopy the generated index.html file into the root of your tube-joint-app folder.
Step 4: Build the AppUse the defined scripts to build the application.Run Development Mode (to test):
          npm start
Run Build Script (to create the executable):This will create a distributable file for your current operating system (Windows .exe, macOS .dmg or .app, Linux .AppImage).
npm run dist

Step 5: Locate the Final ExecutableOutput Directory: The electron-builder will create a new folder named dist in your project root.Locate Executable: The final executable file (installer or direct application bundle) will be located within the dist folder.Windows: dist/TubeJointVisualizer Setup X.X.X.exemacOS: dist/TubeJointVisualizer-X.X.X.dmg or dist/TubeJointVisualizer-X.X.X.zipLinux: dist/TubeJointVisualizer-X.X.X.AppImageThe application is now bundled and can run without a separate local server.