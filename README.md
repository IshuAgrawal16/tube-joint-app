3D Tube Joint Visualizer
This is an interactive desktop application that enables users to create, visualize, and manipulate joints between hollow rectangular metal tubes in a 3D workspace. The application is built using HTML/CSS/JavaScript (Three.js) for the visualization and packaged as a standalone executable using Electron.
App Description (Less than 350 characters)
This interactive desktop app visualizes tube joints in 3D. Users can create, drag, and rotate hollow rectangular tubes, preview miter cuts in real-time, and apply precise joints (0°-180° snapping). It supports multi-tube assemblies and saves states persistently.
Features
Hollow Tube Geometry: Tubes are rendered as visually accurate hollow structures (using THREE.ExtrudeGeometry).
Interactive Controls: Use mouse/trackpad to Zoom, Pan, and Rotate the camera (Orbit Controls). Use the Transform Controls (Move/Rotate) to position the selected tube.
Real-time Joint Preview: A semi-transparent red plane shows the potential miter cut when dragging a tube near the fixed Base Tube.
Miter Joint Application: Calculates and applies the permanent miter cut using Three.js Clipping Planes.
Angle Snapping: Snap the selected tube to common joint angles: 0°, 45°, 90°, 135°, and 180°.
Persistence: Assembly structure (tubes, position, cuts) can be saved and loaded using Firebase Firestore (requires environment setup for full functionality).
Setup and Running (Web/Development Mode)
If you only wish to test the web application locally without packaging:
Ensure all project files (index.html, main.js, package.json, etc.) are in the same folder.
Open index.html directly in any modern web browser (Chrome, Firefox, etc.).
Packaging Steps (Creating the Desktop Executable)
To bundle the application into a standalone executable (e.g., .exe for Windows), follow these steps:
Prerequisites
You must have Node.js (v14 or higher) and npm installed on your system.

Step 1: Initialize and Install Dependencies
Open your terminal and navigate to the project directory:
   cd tube-joint-app


Ensure your package.json is set up (it should be, as we've modified it).
Install the necessary Electron and builder packages:
   npm install electron --save-dev
   npm install electron-builder --save-dev


Step 2: Test in Development Mode
Run the application as an Electron window before building the final installer:
   npm start


Step 3: Run the Distribution Build
Execute the build script to generate the final installer or executable package:
   npm run dist


Step 4: Locate the Final Executable
The electron-builder tool places all final installers into a new directory named dist in your project root.
Windows: Look for the installer file named TubeJointVisualizer Setup X.X.X.exe inside the dist folder.
macOS / Linux: Look for the respective installer files (.dmg, .AppImage) in the dist folder.
