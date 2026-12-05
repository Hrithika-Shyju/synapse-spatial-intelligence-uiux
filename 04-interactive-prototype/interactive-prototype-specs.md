# Synapse: Interactive Spatial Prototype & Physics Architecture

## 1. Overview & Prototyping Stack
To demonstrate infinite panning, semantic zooming physics, drag-and-drop node ingestion, and dynamic bezier edge routing without context-switching fatigue, Synapse's interactive prototype is built using **Figma Advanced Prototyping (Variables + Conditional Logic + Smart Animate)** and mirrored in **Framer / ProtoPie** for continuous pinch-to-zoom and inertia panning physics.

---

## 2. Core Interactive Flows & State Machine Wiring

### Flow 1: Drag-and-Drop Ingestion (Left Ingest Tray $\rightarrow$ Infinite Canvas)
**User Goal:** Drag a raw record (e.g., `Phone Record 01`, `Contract-08`, or a new entity) from the Left Ingest Tray onto the spatial workspace and instantiate it as a live Z-1 Data Node.

| Interaction Step | Trigger | System & State Response | Transition & Physics Spec |
| :--- | :--- | :--- | :--- |
| **1. Grab Item** | `On Drag` / `Touch Down` on tray item | Item detaches from Left Ingest Tray, elevates to **Z-3** (`scale: 1.03`), and displays drop-zone bounding guides on the canvas. | `150ms` `cubic-bezier(0.2, 0, 0, 1)` |
| **2. Canvas Hover** | `While Dragging` over Infinite Canvas | Dot-grid subtly highlights (`opacity: 60% -> 85%`) to confirm valid spatial coordinates `(x, y)`. | Real-time pointer tracking (`0ms` latency) |
| **3. Drop & Instantiate** | `On Drop` / `Touch Up` | Ghost pill morphs into a full `260px` Micro Entity Card (`Surface/Card`), increments `Total Entities` variable (`24 -> 25`), and settles to **Z-1** elevation. | `250ms` `cubic-bezier(0.22, 1, 0.36, 1)` (Spring settle) |

**Figma Prototyping Setup:**
* **Variables Required:** `isDraggingNode` (Boolean), `totalEntities` (Number, default `24`), `canvasDropState` (String: `"empty"` | `"populated"`).
* **Wiring:** Connect Tray Item (`On Drag`) $\rightarrow$ `State: Dragging Overlay` $\rightarrow$ (`Mouse Up`) $\rightarrow$ `State: Canvas Node Instantiated` via **Smart Animate** (`250ms`, Ease Out).

---

### Flow 2: Dynamic Edge Routing & `Create Relationship` Modal
**User Goal:** Connect two Data Nodes on the canvas (e.g., `Alex Morgan` $\rightarrow$ `Nova Enterprises`) by dragging from a node's connection port and defining a semantic relationship label.

| Interaction Step | Trigger | System & State Response | Transition & Physics Spec |
| :--- | :--- | :--- | :--- |
| **1. Port Activation** | `While Hovering` on `Alex Morgan` card | Right-side anchor port transitions from `Default` to `Hover / Drag` (glowing `Accent/Person` ring `#60A5FA`). | `120ms` Ease-Out |
| **2. Elastic Tether Drag** | `On Drag` from anchor port | Live cubic bezier guide curve stretches dynamically from source port `(x1, y1)` to cursor `(x2, y2)`. Target node (`Nova Enterprises`) highlights its input port. | `60fps` real-time path interpolation |
| **3. Modal Trigger** | `On Drop` onto `Nova Enterprises` port | Opens `Create Relationship` modal at **Z-3** (`Surface/Overlay` + backdrop dim) pre-filled with `Source: Alex Morgan` and `Target: Nova Enterprises`. | `200ms` Dissolve + Scale (`0.96 -> 1.0`) |
| **4. Commit & Route** | `On Click` (`Connect Entities` CTA) | Modal closes; permanent cubic bezier curve renders between nodes with centered inline pill label (`Owns` / `Financial Connection`), updating `Connections` count (`2 -> 3`). | `250ms` `cubic-bezier(0.4, 0, 0.2, 1)` stroke draw-in |

**Figma Prototyping Setup:**
* **Variables Required:** `relationshipType` (String: `"Owns"` | `"Initiated"` | `"Linked to"`), `alexConnections` (Number, default `2`).
* **Wiring:** Port Hover Variant (`While Hovering`) $\rightarrow$ Dragging Tether Frame (`On Drag`) $\rightarrow$ `Open Overlay: Create Relationship Modal` (Centered, Background Dim `40%`) $\rightarrow$ `Connect Entities` Button (`Close Overlay` + `Set Variable: alexConnections = 3` + `Navigate to: Connected Canvas State`).

---

### Flow 3: Semantic Zooming Physics (`100%` $\leftrightarrow$ `50%` $\leftrightarrow$ `20%`)
**User Goal:** Seamlessly zoom out from detailed card inspection (`Micro`) to cluster organization (`Macro`) and network-wide anomaly heatmaps (`Meta`).

| Trigger Control | Zoom Transition | Visual Morph Sequence | Motion Curve |
| :--- | :--- | :--- | :--- |
| **Dock `-` Button** or `Scroll Out` | `100% Micro` $\rightarrow$ `50% Macro` | Metadata & IDs fade (`120ms`) $\rightarrow$ `260px` cards morph into `140×44px` pills inside dashed `Financial Network` container (`300ms`) $\rightarrow$ Edge pills swap to `₹` icon badges. | `300ms` `cubic-bezier(0.22, 1, 0.36, 1)` |
| **Dock `-` Button** or `Scroll Out` | `50% Macro` $\rightarrow$ `20% Meta` | Individual pills collapse into cluster centroid $\rightarrow$ `Financial Network (8 Entities)` & `Communication Network (9 Entities)` hubs appear with `12 Bridges` thermal glow + 24-node Radar Mini-Map. | `300ms` `cubic-bezier(0.22, 1, 0.36, 1)` |
| **Dock `+` / `Fit to Screen`** | `20% Meta` $\rightarrow$ `100% Micro` | Reverses morph sequence and centers viewport on the active `Key Hub` (`Alex Morgan`). | `300ms` `cubic-bezier(0.22, 1, 0.36, 1)` |

---

### Flow 4: Contextual Selection & Right Context Inspector Sync
**User Goal:** Inspect properties, metadata, and connection counts without opening new browser tabs.

* **Trigger (`On Click` on `Alex Morgan` node):**
  * Node elevates from **Z-1** to **Z-3** with `2px` `#60A5FA` focus ring.
  * Right Context Inspector switches from `Empty State ("No entity selected")` to `Entity Details: Alex Morgan` (`ID: ENT-001`, `Location: Hyderabad`, `Relationships: 3 connections`).
* **Trigger (`On Click` on `Financial Network` cluster header in Macro View):**
  * Right Context Inspector switches to `Group Details: Financial Network (3 Entities)` with `Expand` / `Edit` quick actions.
* **Trigger (`On Click` on empty canvas background):**
  * Deselects active node, resets elevation to **Z-1**, and returns Right Context Inspector to `Empty State`.

---

## 3. Infinite Panning & Viewport Physics Rules
* **Panning Gesture:** `Spacebar + Drag`, `Middle-Mouse Drag`, or `Hand Tool` in the Bottom Floating Dock translates the canvas container `(translateX, translateY)` while keeping all five workspace chrome zones (`Top Bar`, `Left Ingest Tray`, `Right Context Inspector`, `Bottom Floating Dock`, and `Radar Mini-Map`) locked to viewport coordinates (`position: fixed`).
* **Panning Inertia (Framer / ProtoPie):** Deceleration friction coefficient `0.92` on pointer release so large investigation maps glide smoothly rather than stopping abruptly.
* **Viewport Sync:** Panning or zooming dynamically updates the bounding rectangle inside the bottom-right **24-Node Radar Mini-Map** and the live percentage readout (`100%`, `50%`, `20%`) in the Bottom Floating Dock.

---

## 4. Prototype Demo Script (For Final Review Presentation)
1. **Start at `100% Micro View`:** Show infinite panning across `Alex Morgan`, `TXN-2044`, and `Nova Enterprises` while the floating glassmorphic UI remains anchored.
2. **Demonstrate Drag-and-Drop:** Drag `Phone Record 01` from the Left Ingest Tray onto the canvas and click it to populate the Right Context Inspector.
3. **Demonstrate Edge Routing:** Hover over `Alex Morgan`'s right port, drag an elastic bezier edge to `Nova Enterprises`, select `Owns` in the `Create Relationship` modal, and render the live curve.
4. **Demonstrate Semantic Zoom:** Click `-` on the Bottom Floating Dock to morph smoothly into `50% Macro View` (compact pills + dashed clusters) and `-` again into `20% Meta View` (highlighting the `12 Bridges` thermal anomaly without reading text).
