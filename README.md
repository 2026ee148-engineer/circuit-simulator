# DC Circuit Simulator (CircuitSim Pro)

A browser-based DC circuit schematic editor and Modified Nodal Analysis (MNA) solver built with plain HTML, CSS, and JavaScript.

## Features (Phase 3)
- **Schematic Editor:** Place DC voltage sources, resistors, ground, and free-form orthogonal (L-shaped) wires on a 30px grid.
- **Interactive Editing:** Click any component with Select/Edit to open a popup for rotating (`R` or dropdown), changing values with SI suffixes (`4.7k`, `2M`, `500m`), or deleting.
- **Undo / Save / Load:** Undo with `Ctrl+Z`, save circuits as `.json` files, and load them back.
- **Nodal Analysis Solver:** Solves node voltages (`V(A)`, `V(B)`, `V(GND)`), branch currents, power dissipation, and total power.
- **Visual Clarity:** Automatic component names (`R1`, `R2`, `V1`), node badges on the schematic after Run, and per-component results (voltage, current, power) in the edit popup.
- **Error Handling:** Clear message if ground is missing or the matrix is singular.

## Live Demo
https://2026ee148-engineer.github.io/circuit-simulator/

## Prompt Log
See `PROMPTS.md` for all prompts used and their outcomes.
