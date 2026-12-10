# Agent Instructions: Visual Mockup Only

This project is a standalone design visualization mimicking an interactive book page. It is used exclusively for prototyping user experience, aesthetics, and layout motion. Do not write backend logic or production infrastructure.

## 🖼️ Visual Hierarchy & Layout Rules
* **The Illusion:** The interface must look like a physical book. Never break the viewport layout framing that supports the page background image.
* **Aesthetic Anchors:** Do not alter or strip out the CSS processing the sand-grain edge shaders, the hand-drawn sketched logo filter, or the handwriting typography.
* **Asset Handling:** Use static or placeholder references for illustrations, audios, and textures. Do not implement dynamic media servers.

## ⚡ Mock Interactions & Animation
* **Simulated Behaviors:** Keep interactions frontend-only. Windows should pop up, and arrows should loop through static mock view states using basic toggles.
* **Audio Reactive Simulation:** Since this is a visual mockup, the reactive pulsing dots can be simulated using continuous CSS keyframe loops or basic toggle state intervals rather than fully parsing real live media stream buffers.
* **Coordination:** Ensure absolute positioning coordinates for hot-spots (zoom targets and pulsing dots) align precisely relative to the book background layout grid.

## 🚨 Non-Negotiable Rules
* Do not introduce frameworks, build pipelines, node modules, or npm setups. The visualization must run immediately in a standard browser environment.
* Prioritize visual fidelity, styling consistency, and smooth UI transitions over code scalability or architectural optimizations.
* Do not remove inline notes, comments, or documentation explaining the layout boundaries.
