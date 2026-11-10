Welcome to the official Wiki documentation for the **Pixi.js v8 + Rapier 2D (WASM)** physics stacking demo!

This guide was built from the ground up to serve as an approachable, beginner-friendly learning resource for developers interested in combining high-performance WebGL/WebGPU rendering with WebAssembly-powered rigid body physics.

---

## 🗺️ Documentation Modules

We've split the technical deep-dive into three structured, step-by-step learning modules:

### ⚙️ [Module 1: Architecture, Setup & World Initialization](./Module-1:-Project-Setup,-Architecture-&-World-Initialization)
* Understanding the separation between Physics (Meters) and Renderers (Pixels)
* Project setup with Vite, Pixi.js v8, and `@dimforge/rapier2d-compat`
* Setting up the Pixels-Per-Meter scale ratio (`config.js`)
* Initializing the Rapier WASM World and Pixi Stage

### 🔄 [Module 2: The Game Loop, Object Spawning & Spatial Cleanup](./Module-2:-The-Game-Loop,-Object-Spawning-&-Spatial-Cleanup)
* How the continuous ticker frame loop operates (~60 FPS)
* Synchronizing physics translation/rotation to visual graphics
* Dynamic body spawning on user click events
* Spatial boundary detection and dual-cleanup memory management (Despawning)

### 🖱️ [Module 3: Pointer Dragging, Kinematic Bodies & UI Layering](./Module-3:-Pointer-Dragging,-Kinematic-Bodies-&-UI-Layering)
* Interactive pointer grabbing without fighting physics engines
* Switching rigid bodies between `Dynamic` and `KinematicPositionBased`
* Building a HUD stats overlay and modal window in Pixi
* Managing rendering depth with stage `zIndex` sorting

---

## 🛠️ Quick Tech Specs

* **Build Tool:** Vite
* **Renderer:** Pixi.js v8
* **Physics Engine:** Rapier.js 2D (WASM)
* **Deployment:** GitHub Actions $\rightarrow$ GitHub Pages

---

## 💡 Acknowledgements & Experiment Notes

This codebase and 3-module guide were developed as a hands-on learning experiment to document the nuances of browser-based WebAssembly physics integration. The project architecture, step-by-step breakdown, and documentation were created through collaborative pair-programming with **Gemini 3.6 Flash**.