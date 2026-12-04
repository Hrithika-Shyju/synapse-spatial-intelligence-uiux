# Synapse: High-Fidelity Design System & Z-Axis Elevation Architecture

## 1. Color Theory & Dual-Mode Token System
Synapse uses a two-tier semantic token architecture bound via **Figma Local Variables**, supporting both **Dark Mode** (primary investigative workspace) and **Light Mode** (high-ambient review mode). Neutral surfaces are desaturated cool slates (`#0B0E14` / `#151A23` in Dark Mode; `#F4F4F5` / `#FFFFFF` in Light Mode) so high-chroma semantic entity accents and anomaly heatmaps command immediate pre-attentive focus.

### A. Surface, Border & Typography Tokens

| Token Name | Dark Mode (Primary) | Light Mode | Spatial Role & Usage |
| :--- | :--- | :--- | :--- |
| `Surface/Canvas` | `#0B0E14` | `#F4F4F5` | Base infinite dot-grid workspace (`24px` dot matrix) |
| `Surface/Card` | `#151A23` | `#FFFFFF` | Resting entity nodes (`260px` Micro cards & `140×44px` Macro pills) |
| `Surface/Elevated` | `#1E2532` (85% alpha) | `#F8FAFC` (85% alpha) | Floating chrome (Top Bar, Left Ingest Tray, Right Inspector, Bottom Dock) |
| `Surface/Overlay` | `#252D3D` | `#FFFFFF` | Modals (`Add Entity`, `Create Relationship`) and right-click context menus |
| `Border/Subtle` | `#2A3241` | `#D4D4D8` | `1px` structural stroke on cards, docks, and dashed cluster containers |
| `Text/Primary` | `#F8FAFC` | `#0F172A` | Entity names (`Alex Morgan`), cluster headers, primary actions |
| `Text/Secondary` | `#94A3B8` | `#64748B` | System IDs (`ID: ENT-001`), metadata (`Location: Hyderabad`), edge labels |

### B. Semantic Entity & Anomaly Accent Tokens

| Entity / State Category | Dark Mode Hex | Light Mode Hex | Tinted Badge Fill (12% Alpha) | Target Components |
| :--- | :--- | :--- | :--- | :--- |
| `Accent/Person` | `#60A5FA` | `#3B82F6` | `rgba(96, 165, 250, 0.12)` | Person badges, avatar icons, active hover ports (`Alex Morgan`) |
| `Accent/Transaction` | `#34D399` | `#10B981` | `rgba(52, 211, 153, 0.12)` | Financial nodes (`TXN-2044`), `₹` Macro edge icons |
| `Accent/Organization` | `#A78BFA` | `#8B5CF6` | `rgba(167, 139, 250, 0.12)` | Corporate entity cards & pills (`Nova Enterprises`) |
| `Accent/Legal` | `#FBBF24` | `#F59E0B` | `rgba(251, 191, 36, 0.12)` | Legal document nodes & pills (`Contract-08`) |
| `Accent/Communication` | `#38BDF8` | `#0284C7` | `rgba(56, 189, 248, 0.12)` | Call/message nodes (`Phone Record 01`) & Communication Network |
| `Status/Flagged` | `#F87171` | `#EF4444` | `rgba(248, 113, 113, 0.15)` | Flagged transactions (`₹4,85,000 • Flagged`), Meta heatmap glow |

---

## 2. Z-Axis Depth & Spatial Elevation Hierarchy
To prevent flat visual clutter on an infinite canvas, Synapse separates workspace layers across **four distinct Z-index planes** using layered shadows, subtle `1px` borders, and glassmorphism (`backdrop-filter: blur(16px)`):

| Z-Tier | Layer Name | UI Elements | Elevation & Blur Treatment | CSS / Figma Effect Spec |
| :--- | :--- | :--- | :--- | :--- |
| **Z-0** | **Spatial Ground** | Infinite Canvas + Dot Grid | Flat base layer (`24px` grid dots at `60%` opacity) | `background: var(--surface-canvas);` |
| **Z-1** | **Resting Nodes** | Unselected Micro Cards, Macro Pills, Cluster Frames | Subtle ambient shadow lifting cards off the grid | `box-shadow: 0 4px 12px -2px rgba(0, 0, 0, 0.35);` |
| **Z-2** | **Floating Chrome** | Bottom Floating Dock, Left Ingest Tray, Right Inspector | Translucent glass (`85%` opacity) + `16px` background blur | `backdrop-filter: blur(16px); box-shadow: 0 12px 28px -4px rgba(0, 0, 0, 0.45);` |
| **Z-3** | **Active / Dragged** | Selected/Dragged Nodes, Context Menu, Modals | Deep elevation shadow + `2px` semantic accent focus ring | `transform: scale(1.02); box-shadow: 0 20px 40px -6px rgba(0, 0, 0, 0.60), 0 0 0 2px var(--accent-person);` |

---

## 3. Meta View (`20%` Zoom) Heatmap & Anomaly Highlighting
At **Meta Zoom (`35% – 20%`)**, individual text cards collapse into network hubs. To allow investigators to detect suspicious patterns without reading text, Synapse applies **pre-attentive heat intensity** across three visual channels:

1. **Cluster Thermal Glow (`Financial Network`):**
   * Clusters containing flagged entities (`Status/Flagged`) emit a radial thermal aura behind the hub card (`radial-gradient(circle, rgba(239, 68, 68, 0.28) 0%, rgba(239, 68, 68, 0) 70%)`, `blur: 48px`) paired with a `1.5px` `#F87171` border.
   * Normal baseline clusters (`Key Individuals`) remain cool slate (`Border/Subtle`) with zero thermal glow.
2. **Weighted Bridge Stroke & Heat Encoding:**
   * **High Cross-Activity (`12 Bridges` between Financial & Communication Networks):** Rendered at `4px` stroke width with a warm amber-to-crimson gradient (`#F59E0B` $\rightarrow$ `#EF4444`) and subtle outer glow (`0 0 12px rgba(239, 68, 68, 0.45)`).
   * **Secondary Bridges (`4 Links`, `5 Links`):** Rendered as `2px` dashed neutral strokes (`Border/Subtle`) so high-density anomalies dominate visual hierarchy.
3. **24-Node Radar Mini-Map:**
   * Bottom-right navigation widget renders live cluster centroids with matching thermal indicator dots and a high-contrast viewport frame (`1.5px solid #38BDF8`).

---

## 4. Typography Scale

| Role | Font Family | Weight | Size / Line Height | Tracking | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Workspace Header** | Inter | SemiBold (`600`) | `16px / 22px` | `-0.01em` | `Synapse Interrogation Workspace` |
| **Entity Node Title** | Inter | SemiBold (`600`) | `15px / 20px` | `-0.01em` | `Alex Morgan`, `TXN-2044` |
| **Metadata Body** | Inter | Regular (`400`) | `12px / 18px` | `0em` | `Location: Hyderabad • Role: Director` |
| **Entity Type Badge** | Inter | Bold (`700`) | `10px / 14px` | `+0.06em` | `PERSON`, `TRANSACTION`, `LEGAL DOCUMENT` |
| **System IDs & Telemetry** | JetBrains Mono | Medium (`500`) | `11px / 16px` | `+0.02em` | `ID: ENT-001`, `₹4,85,000`, `100%` |
