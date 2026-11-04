# Modifiers

A modifier changes an object without changing its underlying data, so it can be adjusted, turned off or removed at any time. Many Kelcite tools are [wizards that set up a modifier](Architecture-Tools-and-Modifiers) for you, and the Info panel's **Modifiers** section is where you adjust it afterward. [Bake](Workflow-Bake-an-SDF-to-a-Mesh) makes the result permanent.

## Working with modifiers

An object's modifiers apply in the order listed, from top to bottom.

- **See them:** select an object. Its modifiers are listed in the Info panel's **Modifiers** section.
- **Add one:** use **Add Modifier** in the Modifiers section, or search with **Ctrl+K** (Cmd+K on a Mac) for **Add Extrude modifier**, **Add Boolean modifier**, **Add Decal modifier**, **Add Texture Map modifier**, **Add Hair modifier** or **Add Lattice modifier**.
- **Limit one to a face group:** right-click a face group on the mesh, or in the Materials list, and choose **Extrude**, **Decal** or **Texture Map**.
- **Reorder:** drag a modifier's grip, or focus the grip and press **↑** or **↓**.
- **Turn one off:** uncheck it. It stays in the list.
- **Read what it does:** hover the modifier's title.
- **Undo a change:** **Ctrl+Z**. Each change on a card is one step, and a slider drag undoes as a whole.
- **Make it permanent:** Bake (**B**).

## Modifier types

Each modifier is usually made by a tool — [Combine](Tool-Cut-and-Join), [Clay](Tool-Create-and-Bake), [Jig](Tool-Construction-and-Rigging) and others — and its card in the Modifiers section keeps the tool's settings editable.

| Modifier | What it does | Usually made by |
|---|---|---|
| **Boolean** (Union, Difference, Intersect) | Joins tool shapes to this shape, cuts them out of it, or keeps only the volume they share. **Smooth** rounds the seam. | Combine |
| **Round** | Rounds this clay's edges and corners to the radius set. The clay keeps its size. | Clay |
| **Threshold** | Moves this clay's surface outward by the distance set; a negative distance moves it inward. | Clay |
| **Split Plane** | Cuts this clay at the plane through its pin, keeping the side the pin's up axis points to. | Split on clay |
| **Extrude** | Raises this mesh's face groups by the depth set; a negative depth sinks them. | Right-click a face group |
| **Decal** | Projects the picture of an SVG, image or canvas onto this surface as color. | Dropping an SVG on a model, Text |
| **Texture Map** | Projects an image onto this surface and reads it as displacement, normals, density or color. | Dropping an image on clay |
| **Mask** | Clips this image to an SVG or image projected onto it; elsewhere the image is transparent. | An image's Info panel |
| **Hair** | Grows printable hair from the faces of one of this mesh's materials. Baking makes the hair separate bodies. | Hair |
| **Lattice** | Turns this mesh into a strut lattice, after its other modifiers. Baking replaces the mesh with the lattice. | Skeletonize |
| **Array** | Repeats this mesh, clay or rig's posed figure in a line, a ring or a grid, each copy changed by its variations. | Array |
| **Constraint** | Holds this node to a rule the solver keeps while things move. | Jig |

Decals, texture maps and masks are how Kelcite [puts images on a model](Workflow-Paint-Decals-and-Texture-Maps). A decal baked into face groups, then raised by an Extrude, turns a drawing [into relief](Workflow-Trace-an-SVG-to-a-Mesh).

### Booleans

A mesh's Difference, Intersect and Union show the result Bake will write, face for face. The faces a Difference cuts, a Union adds or an Intersect keeps from a tool take the tool's material, and Bake and export keep it there as one of the mesh's materials. On clay, a body cut, joined or intersected by a tool shows the tool's color where the tool shapes it. A boolean on a mesh that is not a closed solid is left out: the mesh shows without it, with a message saying why, as Bake would leave it. [Repair](Tool-Surface-and-Refine#repair) can close such a mesh. While you move a tool on a large mesh, the previous cut stays drawn until the new one is ready.

### Extrude

While you drag **Depth** or **Inset**, the view follows the drag, and letting go builds the final mesh. The **Wall Groups** rows on the card, in the Info panel and in the Hair panel update when you let go. Bake gives the result the preview shows, on a mesh with seams and on an STL alike.

### Decals and texture maps

Hovering a Decal card outlines its projection on the surface. A **Wrap (LSCM)** projection, on a Decal or a Texture Map, is solved again after any edit to its mesh or face groups, such as Orient turning a few faces. Where a decal's wrap cuts a seam through the mesh's own seam or an STL's triangles, each side of the cut stays with the faces it belongs to.

A Texture Map's displacement and normal maps keep the mesh closed along its seams and its hard edges, as [Paint, Decals and Texture Maps](Workflow-Paint-Decals-and-Texture-Maps) describes. A decal or texture map whose preview cannot be made shows the reason on its card. A texture map or color map whose image holds no pixels fails Bake with that reason in an alert, and export with the reason in the Export dialog. A Mask whose chosen target image cannot be read still takes the target, and warns, with a link to the image, why it kept its source.

### Array

An Array stands in the scene's own frame, where up is Y, whatever **Up Axis** is set in [Preferences](Workflow-Keyboard-Shortcuts-and-Preferences); that setting says only how STL files are read and written. An array made in an older document while Up Axis was Z can open with its copies tipped a quarter turn onto their side, and an **Upright** one stands along the vertical. **Flip** and **Turn**, under **Orientation** on the Array card, stand the copies back.

## Constraints

Constraints keep parts in relation while you move them. Jig sets most of them up; **Add Constraint** in the Modifiers section adds one by hand.

| Constraint | Rule |
|---|---|
| **Position** | Holds this node at a target point, axis or plane. |
| **Orientation** | Holds this pin's orientation to a target direction, a wire's end or another pin. |
| **Distance** | Holds this pin at the distance set from a target. |
| **Surface** | Moves this pin to the nearest point of a surface, at the offset set. |
| **Centroid** | Holds this node's centroid at a target point. |
| **Wire Length** | Holds this wire at the length set. |
| **Wire Orient** | Keeps this wire collinear with, parallel to or perpendicular to a reference. |
| **Wire Lerp** | Places this pin at a fraction of the way along a wire. |
| **Pin Joint** | Lets this pin turn only around an axis. |
| **Ball Joint** | Holds this pin at a point and leaves it free to turn. |
| **Bracket Pos**, **Bracket Rot**, **Bracket Scale** | Keep this node's position, rotation or scale between the minimum and maximum set. |
| **AABB Align** (bounding-box alignment) | Lines up this node's bounding box with a target's, axis by axis. |
| **Collision** | Moves this node so its bounding box overlaps the targets', or stays clear of them. |
