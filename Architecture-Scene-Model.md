# Architecture: Scene Model

This page answers what a Kelcite document contains, and how an edit can stay adjustable after you make it. It explains the Object Browser's tree, the Modifiers panel, and why some operations ask you to Bake first.

## Nodes

A document is a tree of **nodes**. The tree is what the Object Browser shows. In a large scene, Ctrl+F opens a search field that filters the tree by name as you type. A node has a name, a transform (position, rotation and scale relative to its parent), a visibility flag and, depending on its kind, some data of its own. Moving a parent moves its children with it.

| Kind | What it is |
|---|---|
| Group | A container with no geometry of its own |
| Mesh | Triangles, with materials, face groups, and optional colors and texture coordinates |
| Clay | A body defined by a shape function rather than triangles; see [[Architecture-Geometry-Engine]] |
| Pin | A point with an orientation, placed on or near a surface |
| Wire | A connection between pins |
| Trace | A line drawn along a mesh's surface |
| SVG | A vector drawing, used for decals and text |
| Image | A picture, used for decals, displacement and BitCanvas painting |
| Hair field / wall | A field bends the direction hair grows in; a wall is a shape the strands end on |
| Bone | One joint of a rig; see [[Architecture-Rigging-and-Pose]] |
| Demo | An ordered tour of the scene |

Any node can carry notes, written in Markdown, which can also show as a flag above the node in the 3D view.

## Geometry is shared, not copied

A mesh node refers to its geometry rather than holding it. The document keeps geometry, images and clay volumes in their own collections, and nodes point into them. Several pieces of the app depend on that split: undo can keep many steps without duplicating unchanged meshes, and autosave writes only what changed.

## Modifiers: the non-destructive stack

A **modifier** is an edit stored on a node rather than applied to its geometry. The node keeps its original shape, and the modifier is evaluated on top of it every time the result is needed. You can disable, reorder, adjust or delete a modifier at any point, and the original comes back.

Modifiers run in the order the Modifiers panel lists them. Each one takes the result of the one before.

| Modifier | Applies to | What it does |
|---|---|---|
| Union, Difference, Intersect | Mesh, clay | Booleans against other nodes, or against every node on chosen layers |
| Round, Threshold | Clay | Grow, shrink or round off a clay body |
| Split Plane | Clay | Cut away one side of a plane defined by a pin |
| Constraint | Nodes | Keep a position, orientation, distance or joint relationship; see [[Architecture-Tools-and-Modifiers]] |
| Decal | Mesh, clay | Project an SVG, image or BitCanvas onto the surface |
| Texture Map | Mesh, clay | Use an image to displace the surface, or, on clay, to color it |
| Mask | Image | Clip an image to a shape before other modifiers read it |
| Extrude | Mesh | Push chosen face groups outward or inward |
| Hair | Mesh | Grow printable hair from one material's faces |
| Lattice | Mesh, clay | Turn the body into a strut lattice |
| Array | Mesh, clay, rig | Repeat the body, or a rig's posed figure, in a line, a ring or a grid |

A boolean's other bodies stay in the scene as ordinary nodes. Moving one of them updates the result.

### Array

An **Array** draws copies of its node without adding nodes to the scene. A pin, a wire, another node or one of the scene's construction planes locates the layout, and the layout can also stand on a mesh's surface. Each copy can differ from the last by **variations**: a turn, a scale, a random offset, or, for a rig, a different frame of an animation clip. Changing the original changes every copy. Baking an Array makes each copy a node of its own. Clay copies are separate bodies, so where two touch they meet with a crease rather than a blend.

## Bake: when the stack becomes geometry

Most of the outside world understands only triangles. A slicer cannot read a clay body or a pending boolean. **Bake** evaluates a node's modifiers and writes the result into plain mesh geometry, after which the modifiers are gone.

Some tools need baked geometry to work. Tools that edit triangles directly (Part, Repair, Refine, and Split on meshes) ask to bake first when the selection holds modifiers or clay. A rotation or scale alone is baked into the vertices without asking. Export to STL, 3MF or OBJ reports unbaked bodies instead of writing a shape the file cannot represent. Kelcite's own GLB format keeps the modifiers, so a saved document stays editable.

[[Architecture-Geometry-Engine]] explains why baking takes time.

## Layers

A **layer** is a named collection of nodes with its own visibility switch. A node belongs to at most one layer. Layers have two uses: showing and hiding sets of nodes together, and acting as a boolean's tool list. A boolean that targets a layer uses every mesh on that layer, including ones added later.

## Setup table

The setup table holds named parameters and measured features, such as a wire's length or the distance between two nodes. Constraint values can be expressions that refer to these names. Changing one parameter then updates every constraint that uses it.

## Undo

Every edit, from a panel slider to a node move, writes an undo step. The history is saved with the document in the browser, so it survives a reload. Some tools also keep a short history of their own while they are active, which the same undo buttons and keys step through.

## See also

- [[Architecture-Overview]]
- [[Architecture-Units-and-Files]] for what a node's numbers mean
- [[Architecture-Storage-and-Privacy]] for where the document is kept
