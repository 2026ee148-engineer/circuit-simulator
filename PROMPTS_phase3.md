# Prompt Log — DC Circuit Simulator (Phase 3: Editor)
Project: Semester Project
Student: 2026ee148-engineer

(Continues from PROMPTS1.md, Prompts 1–4. Numbering starts at Prompt 5.)

---

## Prompt 5
**Date:** Dec 12, 2026
**Prompt:**
> I am trying to make the Phase 3 editor, and I want my work to look like my friend's (screenshot attached). I want to get the results for Phase 3. I also want to rotate components and change their values whenever I want: clicking a component should show a popup where I can change the value, the rotation and more. My code file is attached.

**Result:** ✅ Worked (with one problem, see Prompt 6).
The AI edited my existing index.html instead of rewriting it. It added a click popup (value with k/M suffixes, rotation dropdown, Apply, Delete), Undo (Ctrl+Z), Save/Load of circuits as a JSON file, voltage and current labels on the schematic after Run, 3-decimal results, and an error when there is no Ground. It also fixed two bugs: Backspace in the value box deleted the component, and the ground pin floated away from its symbol. It reported that the Total Power calculation was wrong (the source power had the wrong sign).

---

## Prompt 6
**Date:** Dec 12, 2026
**Prompt:**
> Things have improved a lot, but everything labelled on the circuit is creating a mess. Make it easy to read. Only show node names on the diagram, and whenever I click a component, give its calculation in the popup: voltage across the selected component, current through it and power. On the diagram, just label components like R1 = 1 kΩ and nodes like A, B and so on.

**Result:** ✅ Worked (with one problem, see Prompt 7).
Components now get automatic names (R1, R2, V1) shown with their values. After Run, each node gets one small badge (A, B, C...). The popup shows voltage across, current and power (absorbed or delivered). The results panel uses the same names. The AI also fixed the source power sign, so for the 12 V / 1 kΩ / 2 kΩ test Total Power is 48 mW instead of 96 mW.

---

## Prompt 7
**Date:** Dec 12, 2026
**Prompt:**
> Things have improved a lot, but all I can do in the circuit is connect wires directly between pins. I am unable to connect wires the way shown in the screenshot (a rectangular loop with components inline).

**Result:** ⏳ To be filled in after testing.
The AI changed the editor to a finer grid (30 px) so pins sit exactly on grid dots, and made wires free-form: click grid points to draw orthogonal (L-shaped) wire paths that chain until Esc, right-click, clicking the same point twice, or clicking a pin. Wires that meet, cross or end on pins are connected, and junction dots are drawn. The solver was changed so every grid point on a wire is part of the same node. Delete now removes single wire segments. Circuits saved before this change can no longer be loaded.
