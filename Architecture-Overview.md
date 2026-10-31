# Architecture Overview

This page answers how Kelcite is put together, and why it runs entirely in your browser. The other architecture pages each take one part of the picture in more depth.

## Why client-side

Kelcite edits files that people often do not want to upload: unreleased products, scans of their own bodies, client work. Keeping every step on your machine removes the question of where a model went. It also means the app keeps working with the network off once it has loaded, so a laptop in a workshop without Wi-Fi is a supported setup.

The cost is that your computer does all the work. A boolean on a dense scan or a high-resolution Bake takes as long as your CPU and GPU need, with no server to hand it to. Much of the architecture exists to keep the interface responsive while that work runs.

## How it is delivered

Kelcite is a progressive web app (PWA). The first visit downloads the app and stores it in the browser's cache; later visits start from that cache. A newer version installs in the background and takes effect on the next load, or immediately when you accept the update prompt (the open document is saved first).

There is no account, no login and no server-side copy of your work. See [[Architecture-Storage-and-Privacy]] for what does and does not leave the browser.

## Layers

The app has four layers. Each one hands work to the next one down and gets results back.

| Layer | What it holds | Where it runs |
|---|---|---|
| Interface | Docked panels, the tool palette, the inspector, dialogs | Main thread (React) |
| Scene state | The document: nodes, modifiers, geometry, materials, layers, undo history | Main thread (in-memory store) |
| Viewport | The 3D view, gizmos, selection and hover overlays | Main thread and GPU (Three.js, WebGL, WebGPU where available) |
| Geometry engine | Booleans, meshing clay, repair, segmentation, rigging solves, file parsing | Web workers, mostly WebAssembly |

The interface and viewport read the scene state; tools change it. Anything slow goes to a worker, and its result comes back as a scene edit. [[Architecture-Geometry-Engine]] explains that split.

## The editing model

A document is a tree of nodes. A mesh, a clay body, a pin, a wire, an image and a bone are all nodes. Many changes are stored as **modifiers** on a node rather than written into its geometry, so you can adjust or remove them later. **Bake** turns a node and its modifiers into plain mesh geometry, which is what printers and most other software need. [[Architecture-Scene-Model]] covers the tree and the modifier stack.

Tools are the way you change the scene. Most show a preview while you adjust them and apply the change when you commit (Space, or the accept button). Every committed change is an undo step. [[Architecture-Tools-and-Modifiers]] describes the tool families.

## Open source components

Kelcite builds on open source libraries for the heavy lifting. The ones a user is most likely to meet by name:

| Library | Used for |
|---|---|
| Three.js | Drawing the 3D view |
| Manifold | Booleans and solid-mesh operations |
| Assimp | Importing the long tail of mesh formats |
| Open CASCADE (via an optional download) | Importing STEP files |
| ONNX Runtime with SlimSAM (via an optional download) | The Rig tool's Refine with vision |

## Architecture pages

| Page | Question it answers |
|---|---|
| [[Architecture-Scene-Model]] | What is in a document, and how non-destructive edits work |
| [[Architecture-Geometry-Engine]] | Why some operations take time, and what Bake does |
| [[Architecture-Tools-and-Modifiers]] | What each tool family is for, and how wizards differ from modifiers |
| [[Architecture-Units-and-Files]] | What a number means, and which file formats carry units |
| [[Architecture-Rigging-and-Pose]] | How rigs, weights, poses and clips fit together |
| [[Architecture-Storage-and-Privacy]] | Where documents live, and what leaves the browser |
| [[Architecture-Rendering]] | How the 3D view draws the scene, and what its colors mean |
