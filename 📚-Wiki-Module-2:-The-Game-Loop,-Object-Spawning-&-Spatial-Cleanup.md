In Module 1, we set up our project configuration, booted Pixi.js v8, initialized Rapier 2D WASM, and built dynamic body helpers.

In this module, we will tie everything together inside `src/main.js`. You will learn how the continuous ticker loop works, how to sync physics to visuals, how to handle user click-spawning, and how to safely destroy objects when they fly out of bounds to keep RAM lean.

---

## 📑 Table of Contents

1. Understanding the Main Ticker Loop
2. The Physics-to-Visual Synchronization Formula
3. Dynamic Shape Spawning on Click
4. Boundary Detection & Memory Cleanup (Despawning)
5. Complete `src/main.js` Implementation

---

## 1. Understanding the Main Ticker Loop

In traditional non-interactive software, code runs linearly from top to bottom and stops. In 2D game and simulation development, software runs inside a **continuous animation loop** (often called the `ticker` or `game loop`) executing roughly 60 times per second (60 FPS).

Every single frame (~16.6 milliseconds), the ticker must perform three tasks in sequence:

1. **Step Physics:** Tell Rapier to advance its physical simulation forward by one time-step.


2. **Sync Visuals:** Read the new positions calculated by Rapier and move Pixi's visual graphics to match.


3. **Clean Up Garbage:** Detect and destroy any objects that fell off the map.



---

## 2. The Physics-to-Visual Synchronization Formula

Rapier stores position as a 2D translation vector $(x, y)$ measured in **meters**. It stores orientation as a single angle value measured in **radians**.

Pixi graphic objects expect positions in **pixels** ($x, y$) and orientation in **radians** (`graphic.rotation`).

```
  ┌─────────────────────────┐
  │  Rapier Rigid Body      │
  │                         │
  │ • position.x (meters)   │ ──( x PPM )──>  graphic.x (pixels)[cite: 5, 6]
  │ • position.y (meters)   │ ──( x PPM )──>  graphic.y (pixels)[cite: 5, 6]
  │ • rotation   (radians)  │ ─────────────>  graphic.rotation  [cite: 6]
  └─────────────────────────┘

```

Inside our frame loop, the math for every active object looks like this:

```javascript
// Query Rapier body state (meters & radians)[cite: 6]
const position = item.body.translation();[cite: 6]
const rotation = item.body.rotation();[cite: 6]

// Convert meters to screen pixels[cite: 5, 6]
const pixelX = toPixels(position.x);[cite: 5, 6]
const pixelY = toPixels(position.y);[cite: 5, 6]

// Apply pixel coordinates and rotation directly to Pixi graphic container[cite: 6]
item.graphic.x = pixelX;[cite: 6]
item.graphic.y = pixelY;[cite: 6]
item.graphic.rotation = rotation;[cite: 6]

```

---

## 3. Dynamic Shape Spawning on Click

To let users add shapes dynamically, we attach a `pointerdown` listener to Pixi's `app.stage`.

When the user clicks empty space on the canvas:

1. We read the click coordinates from `event.global.x` and `event.global.y`.


2. We generate randomized width ($30\text{px} - 80\text{px}$), height ($30\text{px} - 80\text{px}$), and hex colors (`0x000000` to `0xffffff`).


3. We instantiate both a Rapier dynamic body and a Pixi visual graphic, pairing them inside a tracking array (`physicsObjects`).



### Guard Clause Logic:

```javascript
app.stage.on('pointerdown', (event) => {
  // If the user clicked an existing shape instead of empty canvas space, stop![cite: 6]
  if (event.target !== app.stage) return;[cite: 6]
  
  // Proceed with spawning...[cite: 6]
});

```

---

## 4. Boundary Detection & Memory Cleanup (Despawning)

If a simulation allows infinite shape spawning without cleanup, system memory will eventually saturate and FPS will drop[cite: 4].

When an object falls past the platform or flies off to the side, we must perform a dual destruction routine:

1. **Remove Physics Body:** Call `world.removeRigidBody(body)` to delete the body and its attached colliders from Rapier memory[cite: 1].
2. **Destroy Graphic:** Call `graphic.destroy()` to remove the visual display object from Pixi's stage and reclaim WebGL memory.



### Spatial Boundary Rules:

* **Bottom Boundary ($Y > 700\text{px}$):** $100\text{px}$ below our $600\text{px}$ canvas height.


* **Left Boundary ($X < -100\text{px}$):** $100\text{px}$ past the left edge.


* **Right Boundary ($X > 900\text{px}$):** $100\text{px}$ past our $800\text{px}$ right edge.


* **Top Boundary ($Y < 0\text{px}$):** Left unbounded so high-velocity upward bounces can arc back down naturally[cite: 1].

---

## 5. Complete `src/main.js` Implementation

Create or update `src/main.js`:

```javascript
// src/main.js
import { initRenderer, createBoxGraphic } from "./core/renderer.js";[cite: 3, 6]
import { initPhysics, createGround, createDynamicBox } from "./core/physics.js";[cite: 2, 6]
import { setupDragInteraction, makeDraggable } from "./core/input.js";[cite: 1, 6]
import { setupUI } from "./core/ui.js";[cite: 4, 6]
import { toPixels } from "./config.js";[cite: 5, 6]

async function bootstrap() {
  // 1. Initialize Pixi Renderer & Rapier WASM Physics World[cite: 2, 3, 6]
  const app = await initRenderer();[cite: 3, 6]
  const world = await initPhysics();[cite: 2, 6]

  // 2. Setup HUD counters and interactive Help Modal[cite: 4, 6]
  const ui = setupUI(app);[cite: 4, 6]

  // Array storing { body, graphic } entity pairs[cite: 6]
  let physicsObjects = [];[cite: 6]

  /**
   * Helper function to instantiate physical body and visual graphic as a pair[cite: 6]
   */
  function spawnBox(x, y, width, height, color) {
    const body = createDynamicBox(world, x, y, width, height);[cite: 2, 6]
    const graphic = createBoxGraphic(app, width, height, color);[cite: 3, 6]

    // Attach drag event handlers[cite: 1, 6]
    makeDraggable(graphic, body);[cite: 1, 6]

    graphic.x = x;[cite: 6]
    graphic.y = y;[cite: 6]

    physicsObjects.push({ body, graphic });[cite: 6]
  }

  // 3. Register global drag handlers[cite: 1, 6]
  setupDragInteraction(app, world);[cite: 1, 6]

  // 4. Create Static Ground Platform (Centered near canvas bottom)[cite: 6]
  const groundX = 400;[cite: 6]
  const groundY = 550;[cite: 6]
  const groundW = 700;[cite: 6]
  const groundH = 40;[cite: 6]

  createGround(world, groundX, groundY, groundW, groundH);[cite: 2, 6]
  const groundGraphic = createBoxGraphic(app, groundW, groundH, 0x27ae60);[cite: 3, 6]
  groundGraphic.x = groundX;[cite: 6]
  groundGraphic.y = groundY;[cite: 6]

  // 5. Spawn starting box[cite: 6]
  spawnBox(400, 100, 60, 60, 0xe74c3c);[cite: 6]

  // 6. Click empty canvas space to spawn randomized dynamic boxes[cite: 6]
  app.stage.on('pointerdown', (event) => {
    if (event.target !== app.stage) return;[cite: 6]

    const spawnX = event.global.x;[cite: 6]
    const spawnY = event.global.y;[cite: 6]

    const w = 30 + Math.random() * 50;[cite: 6]
    const h = 30 + Math.random() * 50;[cite: 6]
    const color = Math.floor(Math.random() * 0xffffff);[cite: 6]

    spawnBox(spawnX, spawnY, w, h, color);[cite: 6]
  });

  // 7. Master Game Loop (~60 FPS)[cite: 6]
  app.ticker.add((ticker) => {
    // Step Rapier physics world forward by 1 frame[cite: 6]
    world.step();[cite: 6]

    // Update HUD counters[cite: 4, 6]
    ui.updateStats(ticker.FPS, physicsObjects.length);[cite: 4, 6]

    const aliveObjects = [];[cite: 6]

    for (const item of physicsObjects) {
      const position = item.body.translation();[cite: 6]
      const rotation = item.body.rotation();[cite: 6]

      const pixelX = toPixels(position.x);[cite: 5, 6]
      const pixelY = toPixels(position.y);[cite: 5, 6]

      // Boundary Check[cite: 6]
      const isOutOfBounds = pixelY > 700 || pixelX < -100 || pixelX > 900;[cite: 6]

      if (isOutOfBounds) {
        world.removeRigidBody(item.body); // Destroy Rapier body[cite: 1, 6]
        item.graphic.destroy();           // Destroy Pixi graphic[cite: 1, 4, 6]
      } else {
        item.graphic.x = pixelX;[cite: 6]
        item.graphic.y = pixelY;[cite: 6]
        item.graphic.rotation = rotation;[cite: 6]
        aliveObjects.push(item);[cite: 6]
      }
    }

    // Retain only surviving objects[cite: 6]
    physicsObjects = aliveObjects;[cite: 6]
  });
}

bootstrap();[cite: 6]

```