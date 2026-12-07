# Phase 4: Heuristic Evaluation & Peer Usability Testing Log

## 1. Jakob Nielsen’s 10 Usability Heuristics Audit
* **Visibility of System Status:** Active zoom level (`100%`, `50%`, `20%`) and active interaction mode (`Select`, `Connect`, `Group`) remain persistently visible in the bottom floating toolbar, supported by a 24-node radar mini-map in Meta view.
* **Match Between System & Real World:** Entities and relationships use standard investigative terminology (`Person`, `Organization`, `Transaction`, `Initiated`, `Owns`) rather than raw database keys.
* **User Control & Freedom:** Modal dialogs (`+ Add Entity`, `Create Relationship`) support `Cancel`, close (`X`), and click-outside dismissal, while the Context Inspector provides `Fit to Screen` and `Reset View` recovery controls.
* **Consistency & Standards:** Standardized semantic badge colors (Blue for Person, Emerald for Transaction, Purple for Organization, Cyan for Communication, Rose for Legal Document) persist across Micro cards, Macro pills, and Meta clusters.
* **Aesthetic & Minimalist Design:** Progressive semantic zoom strips secondary metadata at `50%` and `20%` zoom levels, preventing canvas clutter during multi-entity analysis.

## 2. Task-Based Peer Usability Testing (3 Participants)
* **Test Scenario:** Locate `Alex Morgan (ENT-001)`, inspect his flagged transaction `TXN-2044 (TRX-2044)` and linked contract `Contract-08 (DOC-008)`, and switch to Macro cluster grouping.
* **Completion Rate:** 100% (3/3 participants completed all tasks without guidance).
* **Key Observations & Planned Refinements:**
  1. *Zoom Affordance:* Two participants initially looked at the top-right header for zoom controls before spotting the bottom floating toolbar—will add a crisp active zoom indicator badge in the top-right header alongside the bottom bar.
  2. *Dimmed Edge Contrast:* One participant noted that dimmed background edges (`45%` opacity) were slightly faint on a bright display—will adjust dimmed opacity to `55%` for clearer spatial context.
  3. *Cluster Expansion:* All three participants praised the `12 Bridges` weighted indicator in Meta view for immediately highlighting where to investigate next.
