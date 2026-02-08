---
description: Repository Information Overview
alwaysApply: true
---

# React Dog Information

## Summary
A creative 3D web application built with **React**, **Vite**, and **Three.js**. The project features an interactive 3D dog model with dynamic matcap material transitions and scroll-based animations powered by **GSAP**. It serves as a showcase for integrating 3D graphics into a modern web frontend.

## Structure
The repository follows a standard Vite-React project structure:
- **`react-dog-main/`**: The core project directory.
- **`public/`**: Contains static assets including 3D models (`/models/dog.drc.glb`), matcap textures (`/matcap/`), and UI images.
- **`src/`**: Source code for the application.
  - **`components/`**: React components, notably [./src/components/Dog.jsx](./react-dog-main/src/components/Dog.jsx) which handles 3D rendering and animation.
  - **`App.jsx`**: Main layout and section structure.
  - **`main.jsx`**: Application entry point.
- **`eslint.config.js`**: Linting configuration.
- **`vite.config.js`**: Vite build tool configuration.

## Language & Runtime
**Language**: JavaScript (JSX)  
**Runtime**: Node.js  
**Build System**: Vite 7  
**Package Manager**: npm

## Dependencies
**Main Dependencies**:
- **`react`**: ^19.2.0
- **`three`**: ^0.181.2
- **`@react-three/fiber`**: ^9.4.0 (Three.js React reconciler)
- **`@react-three/drei`**: ^10.7.7 (Three.js helpers)
- **`gsap`**: ^3.13.0 (Animation library)
- **`@gsap/react`**: ^2.1.2

**Development Dependencies**:
- **`vite`**: ^7.2.2
- **`eslint`**: ^9.39.1

## Build & Installation
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Main Files & Resources
- **Entry Point**: [./src/main.jsx](./react-dog-main/src/main.jsx)
- **3D Logic**: [./src/components/Dog.jsx](./react-dog-main/src/components/Dog.jsx)
- **3D Model**: [./public/models/dog.drc.glb](./react-dog-main/public/models/dog.drc.glb)
- **Styles**: [./src/App.css](./react-dog-main/src/App.css)
