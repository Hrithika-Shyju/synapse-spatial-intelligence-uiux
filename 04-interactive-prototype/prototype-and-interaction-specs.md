# Phase 3: Interactive Prototyping & Spatial Physics Specifications

## 1. Semantic Zoom Transitions (`Smart Animate`)
* **Micro (`100%`) $\leftrightarrow$ Macro (`50%`):** Triggered via the bottom floating toolbar (`-` / `+` or `Group`) using `Smart Animate` (`250 ms`, Ease Out). Full `260 px` entity cards smoothly morph into `140 × 44 px` compact pills grouped inside dashed cluster containers (`Financial Network`, `Communication Network`, `Key Individuals`).
* **Macro (`50%`) $\leftrightarrow$ Meta (`20%`):** Triggered via `Meta Zoom` (`300 ms`, Ease In And Out), collapsing 24 entities into 3 weighted cluster hubs (`12 Bridges`) with an active radar mini-map.

## 2. Node Focus & Path-Highlighting States
* Selecting **`Alex Morgan (ENT-001)`** on the canvas or in the left Investigation Sidebar activates an indigo glow border, highlights direct edges (`Initiated` `TXN-2044`, `Owns` `Nova Enterprises`, `Linked to` `Phone Record 01`), dims unrelated background nodes to `45%` opacity, and populates the right **Context Inspector**.

## 3. Modal & Context Menu Overlays
* **`+ Add Entity` & `Create Relationship`:** Centered overlays (`45%` backdrop dim, `150 ms` Dissolve) with outside-click dismissal.
* **Meta Context Menu:** Anchored right-click menu offering `View Details`, `Expand Connections`, `Add to Group`, and `Remove`.
