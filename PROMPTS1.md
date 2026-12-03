# Prompt Log — DC Circuit Simulator
Project: Semester Project 
Student: 2026ee148-engineer

## Prompt 1
**Date:** Nov 28, 2026
**Prompt:**
> Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.

**Result:** ✅ Worked. 
The AI generated a working single-file simulator using Modified Nodal Analysis (MNA). The test case (12V source, two 1kΩ resistors in series) correctly outputted 0.006 A (6 mA) on both branches.

---

## Prompt 2
**Date:** Dec 3, 2026
**Prompt:**
> I don't want a pre-loaded example. I want a plain blank screen to add components by hand. I am also unable to remove any component by my choice. Fix the code so the object is to add components by hand on a new blank screen and add a way to delete components.

**Result:** ✅ Worked.
The AI removed the auto-generated test circuit (initExample function) so the canvas starts blank. It also added a "Delete" tool to the toolbar and added a right-click event listener to delete components and wires.

---

## Prompt 3
**Date:** Dec 3, 2026
**Prompt:**
> (Asked for step-by-step instructions on how to upload the updated code to GitHub without using the command line).

**Result:** ✅ Worked.
Learned how to use the "Add file -> Upload files" button on GitHub to overwrite the old index.html with the new one and commit the changes.