# Sculpt with Clay

A shape built from triangles loses its history: once an edge is rounded or a hole is cut, the triangles are all that remain. **Clay** keeps the history instead. It is a signed-distance (SDF) shape, which Kelcite [[Architecture-Geometry-Engine|computes from a primitive and its modifiers]] rather than storing triangles, so a rounded edge or a cut stays editable after you make it. The price is that clay has no triangles until it is [[Workflow-Bake-an-SDF-to-a-Mesh|baked]], and an STL, 3MF or OBJ export refuses it until then.

## Placing a primitive

Every clay shape starts from a primitive, which the [[Tool-Create-and-Bake|Clay tool]] places.

1. Press **A**, or click Clay in the tool palette.
2. Pick a **Primitive Type**: **Sphere**, **Platonic**, **Cylinder** or **Polygon**. Pressing **A** again cycles through them. **Platonic** offers a tetrahedron, octahedron, cube, dodecahedron and icosahedron; **Polygon** sets its number of **Sides** and can be a star.
3. Click in the scene to place the clay, then drag the gizmo to position it. Holding **Shift** snaps to surfaces, and **Alt** snaps to pins.
4. Press **Space**, or click **Create**.

While Clay is open, **T** cycles the gizmo between translate, rotate and scale, and **U** toggles uniform scale.

![The Clay tool placing a star polygon beside the demo's clay shapes, with the Primitive Type, Sides, Shape, Draft, Round and Threshold controls in its panel](images/Workflow-Sculpt-with-Clay-1-clay-tool.png)

## Shaping it

Each primitive takes its own shape controls. **Round** and **Threshold** apply to every primitive, **Tension** to Platonic and Cylinder, and **Draft** to Cylinder and Polygon. The Clay tool's panel shows the ones that apply to the primitive being placed. On a selected clay shape, the Info panel shows Tension and Draft with the primitive's other parameters, while Round and Threshold are modifiers in its Modifiers section, which **Add Modifier** can add later.

| Control | Effect |
|---|---|
| **Round** | Softens edges and corners with a fillet radius. The clay keeps its size. |
| **Tension** | Morphs between sharp facets and a smooth sphere: −1 is spiky, 0 is flat, +1 is round. |
| **Draft** | Tapers the shape from bottom to top: 0 is straight sides, 1 is a pointed tip. |
| **Threshold** | Grows or shrinks the surface evenly. A negative value moves it inward. |

![A selected clay star with its Info panel, showing the Polygon parameters Sides, Shape and Draft](images/Workflow-Sculpt-with-Clay-2-polygon-info.png)

## Joining and cutting clay

[[Tool-Cut-and-Join|Combine]] sets up a live Boolean, so the tool shapes stay movable after the cut. Combine reads the selection order: the first object selected is the target, and the rest are the tools.

1. Select the target clay first.
2. Ctrl-click (Cmd-click on a Mac) the clay pieces that act as tools.
3. Press **C** to open Combine.
4. Choose **Union**, **Difference** or **Intersect**. Pressing **C** again cycles them.
5. Apply. The tools move under the target and drive a Boolean modifier on it.

When Combine says the target has no meshes, or asks for tools, the selection order was wrong. A Boolean modifier's **Smooth** control blends the seam over a distance, for a filleted join instead of a sharp crease. To slice clay with a plane, [[Workflow-Split-and-Cut-a-Model|Split]] adds a **Split Plane** modifier to it.

## The modifier stack

Every [[Tool-Modifiers|modifier]] on the clay is listed in the Info panel's Modifiers section, and they [[Architecture-Scene-Model|apply from top to bottom]]. Their order therefore changes the result. Dragging a modifier's grip reorders it, and so does focusing the grip and pressing ↑ or ↓. Unchecking a modifier turns it off without removing it.

## Turning a mesh into clay

An existing mesh becomes clay through **Convert to Clay** in its right-click menu in the Objects panel. You can then round, offset, cut, join and blend it like any other clay. **Exact edges**, in the Info panel, keeps the mesh's sharp edges sharp.

## Surface detail

Dropping a file onto clay adds surface detail. An image dropped onto clay raises its surface by the image's brightness — a [[Workflow-Paint-Decals-and-Texture-Maps|Texture Map]] in displacement mode. An SVG dropped onto clay projects onto it as a decal.

## Baking

When the shape is final, Bake (**B**) turns it into a mesh for printing. Some clay saved by earlier versions of Kelcite reads differently after updates, so clay from an older document is worth checking before you bake it again.
