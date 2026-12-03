# Synapse: Semantic Zoom Breakpoint Specification

## 1. Overview & Cognitive Load Rationale
Traditional graph and canvas interfaces scale elements linearly—shrinking text until it becomes unreadable clutter. **Synapse** implements **Semantic Zooming**, dynamically morphing Data Nodes, relationship edges, and cluster boundaries across three discrete zoom thresholds (`Micro`, `Macro`, and `Meta`). This ensures investigators retain situational awareness without visual noise or context-switching fatigue.

---

## 2. Zoom Threshold Matrix

| Zoom State | Scale Range | Default Anchor | Primary User Intent | Node Representation | Edge Representation | Cluster Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Micro View** | `100% – 71%` | `100%` | Detailed entity inspection, metadata editing, and manual linking | Full Entity Card (`260px` width, nested Auto Layout) | Cubic bezier curves with inline text pill labels (`Initiated`, `Owns`, `Linked to`) | Hidden / transparent bounds so individual cards breathe |
| **Macro View** | `70% – 36%` | `50%` | Pattern discovery, group organization, and local path tracing | Compact Pill (`140px × 44px`, icon + entity title only) | Simplified solid/dashed curves with icon-only badges (e.g., `₹`) | Expanded dashed cluster containers (`Financial Network • 3 Entities`) with Collapse toggle |
| **Meta View** | `35% – 20%` | `20%` | Network-wide anomaly detection and cross-cluster bridge analysis | Hidden (aggregated inside cluster hubs) | Weighted inter-cluster bridge edges (`12 Bridges`, `4 Links`) | Collapsed Summary Hub cards (`8 Entities`, `Key Hub: Alex Morgan`) + 24-node Radar Mini-Map |

---

## 3. State-by-State Component & Transition Rules

### A. Micro View (`100% – 71%`)
* **Trigger Condition:** `zoomLevel >= 0.71`
* **Visible Data Elements:**
  * Entity Type Badge (`PERSON`, `TRANSACTION`, `ORGANIZATION`, `LEGAL DOCUMENT`, `COMMUNICATION`)
  * System Identifier (`ID: ENT-001`, `ID: TRX-2044`)
  * Primary Entity Name (`Alex Morgan`, `TXN-2044`)
  * Key-Value Metadata (`Location: Hyderabad • Role: Director`, `Amount: ₹4,85,000 • Status: Flagged`)
  * Connection Counter (`Connections: 3 Entities`) & interactive edge ports (`Default`, `Hover/Drag`, `Connected`)
* **Edge Rendering:** Full stroke (`1.5px`) with centered pill labels (`Linked to`, `Initiated`, `Owns`).
* **Breakpoint Exit (`71% -> 70%`):** Secondary metadata rows, System IDs, and edge text pills fade out (`opacity: 0` over `120ms`) before card containers tween from `260px` width down to `140×44px` pills.

### B. Macro View (`70% – 36%`)
* **Trigger Condition:** `0.36 <= zoomLevel <= 0.70`
* **Visible Data Elements:**
  * Compact Entity Pills (`140px × 44px`, `border-radius: 22px`) displaying only the semantic type icon and primary title (`Alex Morgan`, `Contract-08`, `Nova Org`).
  * Dashed Cluster Containers (`border: 1.5px dashed Border/Subtle`) displaying cluster title, entity count (`Financial Network • 3 Entities`), and a `Collapse` / `Expand` action button.
* **Edge Rendering:** Unlabeled direct paths or icon-only circular badges (`₹` for financial transactions) to prevent text overlap at mid-range zoom.
* **Breakpoint Exit (`36% -> 35%`):** Individual entity pills collapse inward toward each cluster's centroid (`200ms`), morphing into a single Summary Hub card.

### C. Meta View (`35% – 20%`)
* **Trigger Condition:** `zoomLevel <= 0.35` (clamped at `20%` minimum canvas zoom)
* **Visible Data Elements:**
  * **Collapsed Cluster Hubs:** Displays Cluster Name (`Financial Network`), total entity badge (`8 Entities`), and highest-centrality node (`Key Hub: Alex Morgan`).
  * **Weighted Bridge Edges:** Stroke thickness scales dynamically based on cross-cluster link density (e.g., `4px` solid black/accent stroke for `12 Bridges` high cross-activity vs. `2px` dashed stroke for `4 Links` secondary bridges).
  * **Viewport Radar Mini-Map:** Anchored bottom-right (`24 Nodes`), rendering cluster centroids and a live dashed bounding box representing the user's current viewport.

---

## 4. Motion & Transition Specs (Developer Handoff)

| Interaction / Transition | Duration | Easing Curve | CSS / Framer Equivalent |
| :--- | :--- | :--- | :--- |
| **Semantic Threshold Morph** | `300ms` | Ease-Out Expo | `cubic-bezier(0.22, 1, 0.36, 1)` |
| **Metadata Text Fade (Pre-Morph)** | `120ms` | Linear / Ease-Out | `cubic-bezier(0.0, 0.0, 0.2, 1)` |
| **Node Hover / Drag Elevation** | `150ms` | Ease-Out | `cubic-bezier(0.2, 0, 0, 1)` (`scale: 1.02`) |
| **Bezier Edge Routing Draw-In** | `250ms` | Ease-In-Out | `cubic-bezier(0.4, 0, 0.2, 1)` |

---

## 5. Edge Cases & Hysteresis Buffer
To prevent visual flickering when a user scrolls right on a boundary (`70%` or `35%`), Synapse enforces a **±2% hysteresis buffer**:
* **Zooming Out:** Triggers morph at `70%` (Micro $\rightarrow$ Macro) and `35%` (Macro $\rightarrow$ Meta).
* **Zooming In:** Triggers expansion at `37%` (Meta $\rightarrow$ Macro) and `72%` (Macro $\rightarrow$ Micro).
