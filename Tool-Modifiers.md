# Modifiers

A modifier changes an object without changing its underlying data, so it can be adjusted, turned off or removed at any time. Many Kelcite tools are [[Architecture-Tools-and-Modifiers|wizards that set up a modifier]] for you, and the Info panel's **Modifiers** section is where you adjust it afterward. [[Workflow-Bake-an-SDF-to-a-Mesh|Bake]] makes the result permanent.

## Working with modifiers

An object's modifiers apply in the order listed, from top to bottom.

- **See them:** select an object. Its modifiers are listed in the Info panel's **Modifiers** section.
- **Add one:** use **Add Modifier** in the Modifiers section, or search with **Ctrl+K** (Cmd+K on a Mac) for **Add Extrude modifier**, **Add Boolean modifier**, **Add Decal modifier**, **Add Texture Map modifier**, **Add Hair modifier** or **Add Lattice modifier**.
- **Limit one to a face group:** right-click a face group on the mesh, or in the Materials list, and choose **Extrude**, **Decal** or **Texture Map**.
- **Reorder:** drag a modifier's grip, or focus the grip and press **↑** or **↓**.
- **Turn one off:** uncheck it. It stays in the list.
- **Read what it does:** hover the modifier's title.
- **Make it permanent:** Bake (**B**).

## Modifier types

Each modifier is usually made by a tool — [[Tool-Cut-and-Join|Combine]], [[Tool-Create-and-Bake|Clay]], [[Tool-Construction-and-Rigging|Jig]] and others — and its card in the Modifiers section keeps the tool's settings editable.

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

Decals, texture maps and masks are how Kelcite [[Workflow-Paint-Decals-and-Texture-Maps|puts images on a model]]. A decal baked into face groups, then raised by an Extrude, turns a drawing [[Workflow-Trace-an-SVG-to-a-Mesh|into relief]].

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
