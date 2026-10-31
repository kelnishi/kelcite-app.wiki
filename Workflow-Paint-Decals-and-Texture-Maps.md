# Paint, Decals and Texture Maps

**Goal:** color a model for multi-material printing, put a logo or label on its surface, and raise relief from an image.

Kelcite colors a mesh by **face groups** — sets of triangles that each carry one material. A face group is what a multi-material printer assigns a filament to, and what other Kelcite tools read: Hair grows from one, and Extrude, Decal and Texture Map can be limited to one. Decals and texture maps add pictures and relief without changing the mesh until you bake.

## Prerequisites

- A manifold mesh. Paint refuses a mesh that is not manifold; see [[Workflow-Repair-a-Scan-for-Printing]].
- For decals and texture maps, an SVG or image file.

**Alt+F** shows or hides face group coloring in the view.

## Paint face groups

1. Select the mesh and press **P**.
2. Choose a color from the **Face Group Palette**. **Tab** cycles the palette, **Shift+Tab** cycles it backward, and **Shift** with the **+** key adds a color.
3. Choose a mode. Pressing **P** again switches between them.
   - **Fill** floods a region bounded by traces and existing face-group borders. Click the region.
   - **Brush** paints the triangles under a sphere. **Shift+scroll** resizes the brush.
4. Click **Dismiss** when you are done.

Paint works triangle by triangle, so a brushed border follows the triangle edges. For a smooth border, draw it with Trace first, then fill the region it bounds; see [[Tool-Construction-and-Rigging]].

### Let Kelcite find the regions (Scribe)

Scribe divides a surface into regions from its shape alone.

1. Select the mesh and press **G**. Wait for the shape analysis.
2. Press **G** again to add a seed automatically, or **Tab** to place one by clicking.
3. **Shift+scroll** over a region adjusts its bias.
4. Press `\` to choose whether Scribe writes face groups or boundary traces.
5. Press **Space** to apply.

## Add a decal

A decal projects the picture of an SVG, an image or a BitCanvas onto a surface as color.

1. Import the SVG by dragging it onto the model. It becomes a Decal modifier on that surface.
2. Select the model and adjust the decal in the Info panel's Modifiers section.

To add a decal to an existing model instead, open search with **Ctrl+K** and choose **Add Decal modifier**, or use **Add Modifier** in the Modifiers section. To limit a decal to one face group, right-click the face group on the mesh or in the Materials list.

On clay, a decal projects planar, spherical or cylindrical. Baking an SVG decal turns it into face groups by the SVG's shapes, so it prints in its own materials. See [[Workflow-Trace-an-SVG-to-a-Mesh]].

### Add text

1. Place a pin on the mesh where the text goes: press **N**, then click the surface.
2. With the pin selected, press **X** to open Text.
3. Type the text. The panel sets the font, size, alignment and spacing, and Markdown sets bold and italic.
4. Press **Space**, or click **Create**.

The text becomes a Decal modifier on that surface, and the pin is used up. Without a pin selected, the text is an outline standing on the ground.

## Raise relief from an image (Texture Map)

A texture map reads an image's brightness as height. Light parts rise.

1. Select the mesh. Paint the area that should take the relief, if only part of it should.
2. In the Info panel's Modifiers section, use **Add Modifier** to add a **Texture Map**.
3. Choose the image under **Image Source**.
4. Set **Mode** to **Displacement** and set **Scale**, the most the light parts rise above the **Bias**.
5. Under **Face Groups**, switch on only the painted group, to keep the relief to that area.
6. Bake before exporting for print. See [[Workflow-Bake-an-SDF-to-a-Mesh]].

On clay, dropping an image onto it adds the image and a displacing texture map in one step. The demo's **Texture map** and **Displacement** stops show both.

A displacement moves the mesh's own vertices, so a mesh needs enough vertices across the area to hold the relief. Clay has no such limit; its resolution is set when it is baked.

## Paint pixels (BitCanvas)

A BitCanvas is an image you paint pixel by pixel, for example to mask where another image shows.

1. Right-click an image in the Objects panel and choose **Convert to BitCanvas**.
2. Select it and press **P**.
3. Click to paint, Shift-click to erase, and Alt-click to pick a color.

With **Unproject** on, Paint paints the canvas where it is projected onto a mesh or clay. Bake turns a BitCanvas back into an ordinary image.

## What to expect

- Each face group becomes a material of the mesh. 3MF export carries the materials, ready to map to filaments. See [[Workflow-Prepare-for-Printing]].
- Decals and texture maps stay live and editable until baked.

## Common problems

- **"Mesh is not manifold."** Repair the mesh before painting.
- **The relief looks faceted on a mesh.** The mesh has too few vertices for the image. Use clay (right-click the mesh, **Convert to Clay**), or start from a denser mesh.
- **The export is refused because of a texture map or decal.** Displacing texture maps, and SVG decals in 3MF and OBJ, must be baked first.
- **Painting an image does nothing.** Convert it to a BitCanvas, or turn on **Paint images through a mask** in Preferences.

## Related

- [[Tool-Surface-and-Refine]]
- [[Tool-Modifiers]]
