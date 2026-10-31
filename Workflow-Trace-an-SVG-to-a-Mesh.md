# Trace an SVG to a Mesh

**Goal:** turn a vector drawing, such as a logo, into raised or recessed geometry on a printable model, or into its own print colors.

An SVG is flat outlines with no thickness. Kelcite brings it onto a model in three stages: project it onto the surface as a decal, bake the decal into face groups shaped like the drawing, then raise or sink those face groups with an Extrude modifier. Each stage is useful on its own: the face groups alone give a multi-color print, and the extrusion gives relief.

Kelcite's **Trace** tool is a different thing: it draws paths on a mesh surface. See [[Tool-Construction-and-Rigging]].

## Prerequisites

- A manifold mesh to put the drawing on.
- An SVG file. Shapes work best; strokes need converting (step 2).

## Steps

### 1. Put the SVG on the model

1. Drag the SVG file onto the model in the scene. It becomes a Decal modifier on that surface.
2. Select the model and adjust the decal's placement in the Info panel's Modifiers section.

Dropped anywhere other than a model, the SVG stands on the ground as its own node. To add a decal to a model afterward, use **Add Modifier** in its Modifiers section, or search **Add Decal modifier** with **Ctrl+K**.

### 2. Convert strokes to shapes

A decal draws an SVG from its shapes when it can, and from pixels when the SVG uses features its shapes cannot express, such as strokes. The decal's card says when it draws from pixels and why. If the reason is strokes, select the SVG and turn on **Outline Strokes** in its Info panel to turn them into shapes.

### 3. Bake the decal into face groups

1. Select the model and press **B**.
2. Bake. The SVG decal becomes face groups shaped like the drawing.

A decal drawn from an image, or from a masked SVG, stays a decal and does not become face groups.

The face groups are materials of the mesh. For a multi-color print, you can stop here and map each one to a filament; see [[Workflow-Prepare-for-Printing]].

### 4. Raise or sink the drawing

1. Right-click one of the new face groups, on the mesh or in the Materials list, and choose **Extrude**. This adds an Extrude modifier limited to that group.
2. Set **Depth**. A positive depth raises the group; a negative depth sinks it.
3. Set **Inset** and **Direction** if the walls should taper or the extrusion should run along a particular axis. **Along Average Normal** raises the patch straight off its surface.
4. Repeat for each group that should change height.

### 5. Bake the relief

An Extrude is live until baked, and STL, 3MF and OBJ exports refuse it. Bake the model once more to write the relief into the mesh.

## What to expect

- The extrusion's side walls get a face group of their own, which baking turns into a material named after the top's.
- Each step stays undoable, and the decal and Extrude stay editable until their bake.

## Other routes

- **Text:** for lettering, the Text tool makes the decal for you. See [[Workflow-Paint-Decals-and-Texture-Maps]].
- **Split & Paint from SVG:** an SVG that sits under a mesh in the Objects panel has this item in its right-click menu. It splits the mesh along the SVG's outlines and paints the regions in one step.

## Common problems

- **The decal does not become face groups.** A decal drawn from pixels stays a decal. Read the reason on its card; for strokes, turn on **Outline Strokes**.
- **"This decal draws the SVG from pixels."** The SVG uses gradients, filters or other effects, or has more detail than its shapes can be drawn with. Such a decal is drawn from pixels, and its edges are only as sharp as the SVG's **Texture Resolution**. Simplify the SVG in a vector editor for clean face groups.
- **The export is refused.** The Extrude or the SVG decal is still live. Bake it.

## Related

- [[Tool-Modifiers]]
- [[Workflow-Bake-an-SDF-to-a-Mesh]]
