Welcome to the beginner-friendly guide on building a 2D interactive physics sandbox using **Vite**, **Pixi.js v8**, and **Rapier.js (WASM)**.

This guide assumes **zero prior experience** with WebAssembly physics engines. By the end of this module, you will understand how to construct the project from scratch, install dependencies, configure Vite, and initialize a 2D physics simulation world alongside a high-performance WebGL/WebGPU canvas.

---

## 📑 Table of Contents

1. [[Prerequisites & Initializing the Project](https://www.google.com/search?q=%231-prerequisites--initializing-the-project)](https://www.google.com/search?q=%231-prerequisites--initializing-the-project)
2. [[Installing Dependencies](https://www.google.com/search?q=%232-installing-dependencies)](https://www.google.com/search?q=%232-installing-dependencies)
3. [[Understanding the Physics vs. Graphics Architecture](https://www.google.com/search?q=%233-understanding-the-physics-vs-graphics-architecture)](https://www.google.com/search?q=%233-understanding-the-physics-vs-graphics-architecture)
4. [Creating the Configuration (`src/config.js`)](https://www.google.com/search?q=%234-creating-the-configuration-srcconfigjs)
5. [Initializing the Pixi.js Renderer (`src/core/renderer.js`)](https://www.google.com/search?q=%235-initializing-the-pixijs-renderer-srccorerendererjs)
6. [Initializing Rapier WASM Physics (`src/core/physics.js`)](https://www.google.com/search?q=%236-initializing-rapier-wasm-physics-srccorephysicsjs)

---

## 1. Prerequisites & Initializing the Project

Before starting, ensure you have **Node.js** (v18 or higher) installed on your system.

Open your terminal, navigate to your work directory, and initialize a fresh Vite JavaScript project:

```bash
npm create vite@latest shape-stacker-v1 -- --template vanilla
cd shape-stacker-v1

```

### Clean up default Vite boilerplate:

Delete unnecessary starter assets so your project directory looks clean:

* Delete `counter.js` and `javascript.svg` (if present).
* Clear out `style.css` so we can apply full-screen reset styles.

Open `src/style.css`[cite: 7] and add the following CSS to center the canvas cleanly on screen:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  overflow: hidden;
  background-color: #1a1a1a;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

```

---

## 2. Installing Dependencies

We need two core runtime libraries:

1. **`pixi.js`**: A high-performance 2D rendering engine that handles graphics, display objects, z-index sorting, and mouse events[cite: 3, 4].
2. **`@dimforge/rapier2d-compat`**: The WebAssembly (WASM) distribution of Rapier 2D, a lightning-fast physics engine written in Rust[cite: 2].

Run the following command in your terminal:

```bash
npm install pixi.js @dimforge/rapier2d-compat

```

---

## 3. Understanding the Physics vs. Graphics Architecture

A common trap for beginners building physics games is mixing rendering logic with physical calculations. In modern game engines, these two systems are strictly decoupled:

```
 ┌────────────────────────┐      Coordinate Translation       ┌────────────────────────┐
 │   Rapier 2D Physics    │ ────────────────────────────────> │   Pixi.js 2D Render    │
 │                        │    (Meters * 30 -> Pixels)        │                        │
 │ • RigidBody Positions  │                                   │ • Display Objects      │
 │ • Colliders / Gravity  │                                   │ • Canvas Drawing       │
 │ • Calculated in METERS │                                   │ • Calculated in PIXELS │
 └────────────────────────┘                                   └────────────────────────┘

```

* **Rapier Physics World:** Runs purely in mathematical space using **real-world metric units** (Meters, Kilograms, Seconds)[cite: 5]. It has zero knowledge of screen resolution, pixels, colors, or CSS[cite: 2].
* **Pixi Rendering Engine:** Displays pixels on your screen ($800 \times 600\text{ px}$)[cite: 3, 5]. It does not know how gravity, mass, velocity, or momentum work—it simply draws shapes where we tell it to[cite: 3].
* **The Bridge (`main.js`):** Every frame, we read where Rapier calculated the object to be in *meters*, multiply that by our Pixels-Per-Meter ratio, and update Pixi's visual position in *pixels*[cite: 5, 6].

---

## 4. Creating the Configuration (`src/config.js`)

Create a file at `src/config.js`[cite: 5]. This file manages our scale ratio and conversion helper functions[cite: 5].

```javascript
// src/config.js

export const CONFIG = {
  width: 800,  // Canvas viewport width in pixels
  height: 600, // Canvas viewport height in pixels
  ppm: 30      // Pixels-Per-Meter ratio (30 screen pixels = 1 physics meter)
};

/**
 * Converts screen pixels to physics meters.
 * Example: 60px / 30 = 2 meters
 */
export function toMeters(pixels) {
  return pixels / CONFIG.ppm;
}

/**
 * Converts physics meters to screen pixels.
 * Example: 2 meters * 30 = 60px
 */
export function toPixels(meters) {
  return meters * CONFIG.ppm;
}

```

### Parameter Breakdown:

* **`CONFIG.ppm`**: Setting this to `30` means an object $60\text{px}$ wide on screen is represented as a $2.0\text{m}$ box in Rapier[cite: 5]. Keeping physics values near natural human scale ($0.1\text{m} - 10\text{m}$) ensures numerical stability in collision solvers[cite: 2].

---

## 5. Initializing the Pixi.js Renderer (`src/core/renderer.js`)

Create a folder named `src/core/` and add `renderer.js` inside it[cite: 3].

```javascript
// src/core/renderer.js
import { Application, Graphics } from "pixi.js";
import { CONFIG } from '../config.js';

export async function initRenderer() {
  // Create an uninitialized Pixi Application instance
  const app = new Application();

  // Initialize WebGL/WebGPU context with canvas dimensions and dark blue background
  await app.init({
    width: CONFIG.width,
    height: CONFIG.height,
    backgroundColor: 0x2c3e50
  });

  // Attach Pixi's auto-generated HTML <canvas> element to the web page body
  document.body.appendChild(app.canvas);

  return app;
}

export function createBoxGraphic(app, width, height, color = 0x3498db) {
  const graphic = new Graphics();

  // Draw rectangle centered around local origin (0, 0)
  graphic.rect(-width / 2, -height / 2, width, height);
  graphic.fill(color);

  // Set default zIndex so boxes draw beneath UI elements
  graphic.zIndex = 1;

  // Add visual shape to Pixi's active rendering stage
  app.stage.addChild(graphic);

  return graphic;
}

```

### Parameter & Line Breakdown:

* **`await app.init(...)`**: Asynchronously sets up the WebGL graphics context[cite: 3].
* `width: 800` & `height: 600`: Establishes the pixel resolution of the canvas[cite: 3, 5].
* `backgroundColor: 0x2c3e50`: A hexadecimal color value formatted in standard Node/JS notation (`0x` replaces `#`)[cite: 3].


* **`graphic.rect(-width / 2, -height / 2, width, height)`**: **Crucial Beginner Tip!** Drawing shapes centered around local `(0, 0)` ensures that when Rapier rotates a body, Pixi rotates the shape around its center point instead of its top-left corner[cite: 3].

---

## 6. Initializing Rapier WASM Physics (`src/core/physics.js`)

Create `src/core/physics.js` to manage the physical simulation[cite: 2].

```javascript
// src/core/physics.js
import RAPIER from '@dimforge/rapier2d-compat';
import { toMeters } from '../config.js';

export async function initPhysics() {
  // Wait for WebAssembly binary module to compile in browser memory
  await RAPIER.init();

  // Define Earth-like gravity vector pulling down along Y-axis (meters/sec²)
  const gravity = { x: 0.0, y: 9.81 };

  // Create the physics world instance using gravity
  const world = new RAPIER.World(gravity);
  return world;
}

export function createGround(world, x, y, width, height) {
  // Fixed bodies are static and unaffected by gravity or forces
  const bodyDesc = RAPIER.RigidBodyDesc.fixed().setTranslation(
    toMeters(x),
    toMeters(y)
  );
  const body = world.createRigidBody(bodyDesc);

  // Rapier cuboid colliders require HALF-width and HALF-height extents!
  const colliderDesc = RAPIER.ColliderDesc.cuboid(
    toMeters(width / 2),
    toMeters(height / 2)
  );
  world.createCollider(colliderDesc, body);

  return body;
}

export function createDynamicBox(world, x, y, width, height) {
  // Dynamic bodies fall under gravity and bounce on collision
  const bodyDesc = RAPIER.RigidBodyDesc.dynamic().setTranslation(
    toMeters(x),
    toMeters(y)
  );
  const body = world.createRigidBody(bodyDesc);

  const colliderDesc = RAPIER.ColliderDesc.cuboid(
    toMeters(width / 2),
    toMeters(height / 2)
  );
  world.createCollider(colliderDesc, body);

  return body;
}

```

### Parameter & API Line Breakdown:

* **`await RAPIER.init()`**: Because Rapier is written in Rust and compiled to WebAssembly (WASM), it must asynchronously load its `.wasm` binary into browser memory before any physics methods can be called[cite: 2].
* **`RAPIER.RigidBodyDesc.fixed()`**: Defines a non-moving object (like floor platforms or walls)[cite: 2].
* **`RAPIER.RigidBodyDesc.dynamic()`**: Defines a moving object that responds to forces, mass, and velocity[cite: 2].
* **`ColliderDesc.cuboid(halfWidth, halfHeight)`**: **Crucial Parameter Warning!** Rapier expects *extent values* (distance from center to edge), meaning you must supply `width / 2` and `height / 2` converted into meters[cite: 2].