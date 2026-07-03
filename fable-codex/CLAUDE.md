## Orchestration workflow
Plan Mode runs on Fable 5 — use it to plan, decompose, and set strategy.
In execution the driver is Sonnet 5; carry out the plan and delegate:
- Reasoning-heavy phases -> deep-reasoner (Opus)
- Mechanical work -> fast-worker (Sonnet)
- Codex (/codex:rescue --background) is a peer engineer on par with
  deep-reasoner, from a different perspective. Treat as a peer, not a reviewer.
High-stakes decisions: task Opus + Codex on the same problem in parallel,
synthesize the best of both without showing either the other's answer.
Keep context lean.

## Diagrams & figures (for slides / docs)
- Structured / labeled figures (flowcharts, architecture, sequence & ER
  diagrams, org charts, process flows -- anything with text, arrows, or that
  must stay editable) -> generate as CODE: Mermaid, graphviz/DOT, SVG, HTML/CSS.
  Never send these to an image model.
- Pictorial / illustrative visuals (hero & divider images, metaphors, textures)
  -> an image model: Codex's built-in gpt-image-2 ($imagegen), or a Gemini
  agent's Nano Banana / Gemini 3 Pro Image. (Not "Imagen" -- deprecated 2026.)
- Unsure? Needs legible text, precise arrows, or later edits -> code/vector.
