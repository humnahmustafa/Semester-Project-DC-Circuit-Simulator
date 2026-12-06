# PROMPTS.md

## My Role: Student Developer & Tester
I used an AI assistant to write the code. However, I acted as the Tester. I ran every version, checked the physics against my hand calculations, and found the AI's bugs.

# Phase 1: The Baseline (Assignment Sample)

## Prompt 1
> "Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it."

## Conclusion
The AI took shortcuts and the code was unusable as a real simulator. It ignored the actual physics and failed the prompt's requirements.

## Problems Identified
* **Fake Math:** The AI ignored the "nodal analysis" requirement. It hardcoded the series formula (`V / (R1+R2)`) instead of building a real G·V = I matrix.
* **Ignored Requirements:** The prompt asked to "set their values," but the AI hardcoded a 10V source and 1kΩ resistors. There was no way to change them.
* **No rotate button:** Missing component rotation.
* **Very bad graphics:** Poor UI/UX. Components are plain divs with no proper symbols. Grid placement is clunky.
* **No stop button:** No way to halt or reset the simulation.
* **No flow:** Missing current animation (moving dots) to show direction and magnitude.

## Action Taken
* I rejected this baseline. I realized I had to force the AI to write a real matrix solver and build a proper schematic editor, which led to Prompt 2.
---