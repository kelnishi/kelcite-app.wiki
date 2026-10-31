# Hair and Strands

**Goal:** grow printable hair, fur or bristles from part of a model.

Hair in Kelcite is built for a printer, not a renderer. Each strand runs from a colored region of the model out to a **wall**, a surface that holds the strand tips so the printer can bridge them. Strand spacing, width and the places where strands cross are all checked against what a slicer can print, and problem strands are flagged.

## Prerequisites

- A mesh with the region the hair grows from painted as its own face group. See [[Workflow-Paint-Decals-and-Texture-Maps]].

## Steps

### 1. Add hair to a region

1. Select the mesh and press **Y**.
2. Click the color region the hair should grow from. A Hair modifier is added, with strands from the region out to a wall.
3. If the mesh has several Hair modifiers, press **Y** again to cycle through them. **M** cycles the surface preview.

### 2. Choose how strands are placed

Pick a strategy under **Placement**. Hover each tab for a picture of its layout.

| Strategy | Layout | Suits |
|---|---|---|
| **Grid** | Rows at fixed heights, columns a pitch apart. No seed: the same settings always give the same layout. | Bristles, pile, repeating textures |
| **Poisson** | Random, but no two strands closer than **Minimum spacing**. At high density it places fewer strands than the others. | Natural-looking hair that prints without fusing |
| **Stratified** | Blocks of about **Stratum size** slots, each filled at random. | Fur that looks random without bare patches |
| **Cellular** | Clumps with bare gaps. **Iterations** sets clump size, and **Clumping** sets edge sharpness from 0 (scattered) to 1 (hard-edged). | Tufts, patchy fur, moss, grass |

**Density** sets how many strands grow. **Seed** picks a different random layout for the strategies that use one.

### 3. Set up the wall

The wall holds the strand tips. Without one, no strands are built.

1. Open the **Walls** section.
2. Use **Add wall** to create a new wall, or to use an existing one:
   - A new **Hull** wall stands a set distance outside the whole body, seen from above. It is the default, and new hull walls start split, leaving a gap so the wall does not close into a ring around the part.
   - **Existing wall…** reuses a wall another hair already has.
   - **Surface…** uses a mesh in the scene as the wall. Click one of its faces to start on that face's group. **Target faces** limits it to some groups, and **Share** weights how much of the hair it takes.
3. Read the count on each wall's row: how many strands landed on it.

The demo's **Hair** and **Hair surface wall** stops show a dome with a hull wall and a cube of hair parted between two smaller cubes.

### 4. Shape the strands for printing

| Setting | What it is for |
|---|---|
| **Strand width** | Each strand's cross-section. |
| **2-lane strands** | Prints each strand as two side-by-side lanes, twice the width, so the slicer bridges it in both directions. On for new hair. |
| **Strain relief** | A cone where the strand leaves the surface. **Strain relief buried depth** sinks it into the model to anchor the strand. |
| **Wall cone** | A cone where the strand meets the wall. |
| **Minimum gap** | Strands in one layer closer than this are flagged, since they would likely fuse in the slicer. |

Each section of the hair settings has an info button that explains it.

### 5. Remove unwanted strands

Click a strand in the scene to turn it off.

### 6. Apply and bake

1. Press **Space** to apply the hair setup.
2. Bake the mesh to turn the hair into printable meshes. See [[Workflow-Bake-an-SDF-to-a-Mesh]].

Each hair becomes its own mesh of strands, and the surface it grows from is unchanged. A wall is baked once every hair that uses it is baked.

## What to expect

- Flagged strands show where printing will fail: strands too close together, crossings without enough clearance, or strands that reach no wall.
- Hair settings are remembered, so the next hair starts from your last choices.

## Common problems

- **No strands appear.** The hair has no wall, or no strand reaches it. Add a wall, or move it closer.
- **A strand shows a red follicle.** It reaches no wall. It is counted under **Reaching no surface wall**.
- **Strands fuse in the slicer.** Lower **Density**, switch to **Poisson**, or raise **Minimum gap** to find the problem strands.
- **A surface wall gets no strands.** Its row says why: it is behind the hair, hidden by another mesh, farther than the maximum length, at no height the hair reaches, or seen from behind.
- **Bake leaves a hair in place.** A hair that produces no strands is not baked. Fix its wall first.

## Related

- [[Tool-Create-and-Bake]]
