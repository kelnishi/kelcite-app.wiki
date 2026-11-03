# Architecture: Rendering

The 3D view is where you judge a model before it prints, so it gets the largest share of the window. Its colors and outlines report state — what is selected, hovered, referenced or weighted.

## The viewport

The 3D view is drawn with Three.js on WebGL. The interface around it is a set of docked panels. Panels can be docked, floated over the view, or collapsed.

Drawing runs on the main thread and the GPU. Geometry work runs elsewhere, in the [[Architecture-Geometry-Engine|geometry engine]]'s workers, so a long computation does not stop you orbiting the view.

## How each kind of body is drawn

| Body | How the view draws it |
|---|---|
| Mesh | Its triangles, with materials, vertex colors and textures. Decals on a mesh draw as an overlay on its surface |
| Clay | Ray marched: a shader steps along each pixel's view ray until it reaches the clay's surface. No triangles exist until Bake |
| Mesh turned into clay | Ray marched through a distance field built from the mesh |
| Hair, lattice | Previews of the generated bodies, updated as you change the modifier |
| SVG, image | Flat shapes and pictures placed in the scene |

Ray marching is why clay looks perfectly smooth at any zoom: the view reads the shape function directly. It is also why a clay body can look finished in the view and still need [[Workflow-Bake-an-SDF-to-a-Mesh|Bake]] before a slicer can read it.

![A mesh is rasterized; clay, and a mesh turned into clay through its distance field, are ray marched; both reach the 3D view, and Bake turns clay into a mesh](images/arch-rendering.svg)

## Why objects appear in stages on open

The browser has to compile a shader program for each kind of material before it can draw it. A document with many materials, such as the demo, would freeze the app while that happened. Kelcite instead compiles them in the background where the browser supports it, and leaves each object out of the view until its shaders are ready. The Object Browser shows a spinner beside a [[Architecture-Scene-Model|node]] that is still preparing. A load screen covers the view until the document is ready to use.

## What the colors mean

Color in the view communicates state. Each meaning has its own color family, and colors are paired with shape (dashed outlines, boxes, markers) so color is never the only signal.

### Selection and hover

| What you see | Meaning |
|---|---|
| Dashed box with dimension labels, dark blue | One object is selected |
| Dashed box with dimension labels, dark green | A group, or several objects, are selected |
| A box per object, cyan | Objects under a band (drag) selection while you drag |
| Orange box | The object you are hovering in a panel, such as an Object Browser row or a node reference in the inspector |
| Yellow glow on part of a surface | The face group under the pointer, in tools that pick face groups |
| Magenta or thicker line | A selected trace or wire, which mark their own selection instead of a box |

The dimension labels on the selection box use the [[Architecture-Units-and-Files|display unit]] from Preferences.

### Axes and construction

| What you see | Meaning |
|---|---|
| Red, green, blue lines | The X, Y and Z axes |
| Violet diamond | The origin |
| Diamond with a blue outline | The point the view orbits and zooms about, shown while the view moves and fading once it rests |
| Tinted planes and axis lines | Reference axes, planes or the origin that a tool or panel currently points to, shown while you pick or edit that reference |

Preferences sets which axis points up, Y or Z. It also turns the pivot diamond off, makes a drag orbit about the surface under the cursor instead of the orbit target, and controls whether the first orbit after a pan turns about the body at the center of the screen.

### Weights

The Rig tool's weight view colors each vertex by how strongly a [[Architecture-Rigging-and-Pose|bone]] moves it, on a ramp from dark (none) to light (full). The ramp is data: its purples, magentas and oranges mean an amount, never a selection or a warning. Preferences can change the ramp's colors for each theme.

## Display aids

| Aid | What it does |
|---|---|
| Grid and shadows | A ground grid and soft shadows, to read height and contact |
| Wireframe | Draws triangle edges over the surface |
| Zebra stripes | Reflective stripes that show breaks in surface smoothness |
| Face groups | Colors each face group, to check how a surface is divided |
| Labels | The selection box's dimension labels |
| X-ray | Draws a mesh transparent, so geometry inside it is visible |
| Note flags | Shows a node's notes as a flag above it |
| Light and dark themes | Chosen in Preferences; the view's overlays follow the theme |
