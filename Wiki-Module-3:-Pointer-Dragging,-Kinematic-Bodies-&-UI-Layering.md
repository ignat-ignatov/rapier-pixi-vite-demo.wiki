In Modules 1 & 2, we built the physics world, configured meter-to-pixel scaling, set up rendering, built the game loop, and handled off-screen despawning.

In this final module, you will learn how to grab dynamic physics objects with a cursor, how **Kinematic Rigid Bodies** prevent physics engines from fighting mouse movements, and how to build a depth-sorted Pixi UI overlay[cite: 1, 4].

---

## 📑 Table of Contents

1. The Challenge of Dragging Physics Objects
2. Dynamic vs. Kinematic Rigid Bodies
3. Implementing Object Dragging (`src/core/input.js`)
4. Building the HUD & UI Layering (`src/core/ui.js`)
5. Stage Depth Sorting & Z-Index Management

---

## 1. The Challenge of Dragging Physics Objects

If you attempt to move a dynamic rigid body by simply overwriting its pixel position directly (e.g., `graphic.x = mouseX`), the physics engine and your mouse will enter a constant struggle[cite: 1, 6]:

* Gravity is pulling the body down[cite: 1, 2].
* Rapier is trying to calculate velocity based on real-world physics[cite: 1, 2].
* Your code is forcing the body to tele-port to cursor coordinates.



This causes violent flickering, broken collision detection, and unnatural behavior. To drag an object smoothly, we must temporarily change how Rapier treats that specific body while it is held.

---

## 2. Dynamic vs. Kinematic Rigid Bodies

Rapier supports three primary body types[cite: 1, 2]:

| Body Type | Gravity | Forces & Velocity | User Position Overrides | Typical Use Case |
| --- | --- | --- | --- | --- |
| **Fixed**[cite: 2] | ❌ No[cite: 2] | ❌ Ignored[cite: 2] | ❌ Immovable[cite: 2] | Floors, platforms, walls[cite: 2, 6] |
| **Dynamic**[cite: 1, 2] | ✅ Yes[cite: 1, 2] | ✅ Fully calculated[cite: 1, 2] | ❌ Fighting engine

 | Falling boxes, tumbling shapes[cite: 1, 2, 6] |
| **KinematicPositionBased**

 | ❌ Suspended

 | ❌ Suspended

 | ✅ Follows cursor smoothly

 | Dragged items, moving platforms

 |

### The Dragging Lifecycle Strategy:

1. **`pointerdown` on shape:** Flip body type from `Dynamic` to `KinematicPositionBased`. Gravity stops pulling on it.


2. **`globalpointermove`:** Call `setNextKinematicTranslation({ x, y })` to tell Rapier where to move the body in physics meters.


3. **`pointerup` anywhere:** Flip body type back to `Dynamic`. Gravity resumes and the shape falls naturally from its new location.



---

## 3. Implementing Object Dragging (`src/core/input.js`)

Create or update `src/core/input.js`:

```javascript
// src/core/input.js
import RAPIER from '@dimforge/rapier2d-compat';[cite: 1]
import { toMeters } from '../config.js';[cite: 1]

// Internal module state tracking current drag operation[cite: 1]
let draggedBody = null;[cite: 1]
let isDragging = false;[cite: 1]

export function setupDragInteraction(app, world) {
  // Make stage interactive over full screen[cite: 1]
  app.stage.eventMode = 'static';[cite: 1]
  app.stage.hitArea = app.screen;[cite: 1]

  // Track global mouse moves across canvas[cite: 1]
  app.stage.on('globalpointermove', (event) => {
    if (!isDragging || !draggedBody) return;[cite: 1]

    // Convert screen pixels to physics meters[cite: 1]
    const mouseX = toMeters(event.global.x);[cite: 1]
    const mouseY = toMeters(event.global.y);[cite: 1]

    // Instruct Rapier to move kinematic body to cursor coordinates[cite: 1]
    draggedBody.setNextKinematicTranslation({ x: mouseX, y: mouseY });[cite: 1]
  });

  // Global window pointerup handles releasing shape even outside canvas boundaries[cite: 1]
  window.addEventListener('pointerup', () => {
    if (isDragging && draggedBody) {
      // Revert body back to Dynamic so gravity takes over[cite: 1]
      draggedBody.setBodyType(RAPIER.RigidBodyType.Dynamic);[cite: 1]

      draggedBody = null;[cite: 1]
      isDragging = false;[cite: 1]
    }
  });
}

export function makeDraggable(graphic, body) {
  graphic.eventMode = 'static';[cite: 1]
  graphic.cursor = 'pointer';[cite: 1]

  graphic.on('pointerdown', (event) => {
    isDragging = true;[cite: 1]
    draggedBody = body;[cite: 1]

    // Switch body to Kinematic while held[cite: 1]
    draggedBody.setBodyType(RAPIER.RigidBodyType.KinematicPositionBased);[cite: 1]
  });
}

```

---

## 4. Building the HUD & UI Layering (`src/core/ui.js`)

Create or update `src/core/ui.js`:

```javascript
// src/core/ui.js
import { Text, TextStyle, Container, Graphics } from 'pixi.js';[cite: 4]
import { CONFIG } from '../config.js';[cite: 4]

export function setupUI(app) {
  // Enable z-index depth sorting on stage[cite: 4]
  app.stage.sortableChildren = true;[cite: 4]

  const textStyle = new TextStyle({
    fontFamily: 'sans-serif',
    fontSize: 14,
    fill: '#ffffff',
    fontWeight: 'bold',
  });[cite: 4]

  // 1. Help Button (?) — Top-Left[cite: 4]
  const infoButton = new Container();[cite: 4]
  infoButton.x = 15;[cite: 4]
  infoButton.y = 15;[cite: 4]
  infoButton.eventMode = 'static';[cite: 4]
  infoButton.cursor = 'pointer';[cite: 4]
  infoButton.zIndex = 100; // Render above shapes[cite: 4]

  const buttonBg = new Graphics();[cite: 4]
  buttonBg.circle(12, 12, 16);[cite: 4]
  buttonBg.fill({ color: 0xffffff, alpha: 0.2 });[cite: 4]

  const btnStyle = new TextStyle({
    fontFamily: 'sans-serif',
    fontSize: 18,
    fill: '#ffffff',
    fontWeight: 'bold',
  });[cite: 4]
  const buttonText = new Text({ text: '?', style: btnStyle });[cite: 4]
  buttonText.x = 7;[cite: 4]
  buttonText.y = 1;[cite: 4]

  infoButton.addChild(buttonBg, buttonText);[cite: 4]
  app.stage.addChild(infoButton);[cite: 4]

  // 2. Stats Counter — Top-Right[cite: 4]
  const statsText = new Text({ text: 'FPS: 60 | Shapes: 0', style: textStyle });[cite: 4]
  statsText.anchor.set(1, 0);[cite: 4]
  statsText.x = CONFIG.width - 15;[cite: 4]
  statsText.y = 15;[cite: 4]
  statsText.zIndex = 100;[cite: 4]
  app.stage.addChild(statsText);[cite: 4]

  // 3. Modal Container Overlay[cite: 4]
  const modalContainer = new Container();[cite: 4]
  modalContainer.visible = false;[cite: 4]
  modalContainer.zIndex = 1000; // Render above EVERYTHING[cite: 4]

  const backdrop = new Graphics();[cite: 4]
  backdrop.rect(0, 0, CONFIG.width, CONFIG.height);[cite: 4]
  backdrop.fill({ color: 0x000000, alpha: 0.5 });[cite: 4]
  backdrop.eventMode = 'static';[cite: 4]

  const cardWidth = 320;[cite: 4]
  const cardHeight = 170;[cite: 4]
  const cardContainer = new Container();[cite: 4]
  cardContainer.x = (CONFIG.width - cardWidth) / 2;[cite: 4]
  cardContainer.y = (CONFIG.height - cardHeight) / 2;[cite: 4]
  cardContainer.eventMode = 'static';[cite: 4]

  const cardBg = new Graphics();[cite: 4]
  cardBg.roundRect(0, 0, cardWidth, cardHeight, 12);[cite: 4]
  cardBg.fill({ color: 0x111827, alpha: 0.98 });[cite: 4]
  cardBg.stroke({ width: 2, color: 0x3b82f6 });[cite: 4]

  const title = new Text({ 
    text: '🎮 How to Interact', 
    style: new TextStyle({ fontFamily: 'sans-serif', fontSize: 16, fill: '#60a5fa', fontWeight: 'bold' }) 
  });[cite: 4]
  title.x = 20; title.y = 16;[cite: 4]

  const instructions = new Text({
    text: '• Click empty space to spawn shapes\n• Click & drag shapes to move them\n• Release shapes to let gravity act\n• Stack shapes as high as you can!',
    style: new TextStyle({ fontFamily: 'sans-serif', fontSize: 13, fill: '#e5e7eb', lineHeight: 20 })
  });[cite: 4]
  instructions.x = 20; instructions.y = 48;[cite: 4]

  const closeButton = new Container();[cite: 4]
  closeButton.x = cardWidth - 30; closeButton.y = 12;[cite: 4]
  closeButton.eventMode = 'static'; closeButton.cursor = 'pointer';[cite: 4]
  const closeText = new Text({ text: '✕', style: new TextStyle({ fontFamily: 'sans-serif', fontSize: 14, fill: '#ef4444', fontWeight: 'bold' }) });[cite: 4]
  closeButton.addChild(closeText);[cite: 4]

  cardContainer.addChild(cardBg, title, instructions, closeButton);[cite: 4]
  modalContainer.addChild(backdrop, cardContainer);[cite: 4]
  app.stage.addChild(modalContainer);[cite: 4]

  // Handlers[cite: 4]
  infoButton.on('pointerdown', (e) => { e.stopPropagation(); modalContainer.visible = true; });[cite: 4]
  closeButton.on('pointerdown', (e) => { e.stopPropagation(); modalContainer.visible = false; });[cite: 4]
  backdrop.on('pointerdown', (e) => { e.stopPropagation(); modalContainer.visible = false; });[cite: 4]
  cardContainer.on('pointerdown', (e) => { e.stopPropagation(); });[cite: 4]

  function updateStats(fps, shapeCount) {
    statsText.text = `FPS: ${Math.round(fps)} | Shapes: ${shapeCount}`;[cite: 4]
  }

  return { updateStats };[cite: 4]
}

```

---

## 5. Stage Depth Sorting & Z-Index Management

By default, Pixi renders display objects in the exact order they were added (`addChild`)[cite: 3, 4].

If a user spawns a box *after* UI elements are created, the box would draw over the HUD. Setting `app.stage.sortableChildren = true` enables explicit layer ordering:

```
  Layer 3: modalContainer  ( zIndex = 1000 ) ──► Draws over everything[cite: 4]
  Layer 2: HUD & Buttons   ( zIndex = 100  ) ──► Fixed screen counters[cite: 4]
  Layer 1: Physics Shapes  ( zIndex = 1    ) ──► Interactive boxes[cite: 3, 4]

```