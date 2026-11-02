# Construction and Rigging Tools

The first group in the tool palette places things and relates them to each other: it moves objects, marks points on surfaces, measures between them, and holds parts in position. Pins are the common thread. A **pin** is an oriented attachment point on a surface, and wires, traces, constraints, text and arrays all attach to pins. **Alt+N** hides or shows every pin, wire and trace at once.

| Tool | Key | What it does |
|---|---|---|
| [Move](#move) | **V** | Positions, rotates and scales the selection |
| [Pin](#pin) | **N** | Places oriented attachment points on surfaces |
| [Wire](#wire) | **W** | Connects pins with a straight or curved line |
| [Trace](#trace) | **Z** | Draws paths on a mesh surface |
| [Jig](#jig) | **J** | Sets up structural constraints |
| [Rig](#rig) | **I** | Builds a figure's skeleton and binds its meshes |
| [Pose](#pose) | **E** | Poses a rigged figure |

## Move

Move places the selection about a pivot, by gizmo or by typed values in the Tool panel.

- **V** cycles translate, rotate and scale.
- **Tab** cycles the pivot, which is listed under **Transform Origin**.
- While translating, hold **Shift** to snap to surfaces or **Alt** to snap to pins. A pin dragged with surface snap stands out of the surface along its normal.
- **W** toggles world and local space, and **U** toggles uniform scale.
- **S** toggles **Auto-solve constraints**, so constrained parts follow as you move.

Move has nothing to apply; you click **Dismiss** or press **Space** when done.

## Pin

Pins mark where things attach. Some tools use a pin up: Text, for example, removes the pin it places its decal at. A pin's axes show which way it faces.

1. Select one or more meshes and press **N**.
2. Click a surface to place a pin. **Alt**+click snaps to a vertex, and **Shift+scroll** rotates the pin.
3. Press **N** again for **Loop** mode, which pins the center of a hole or a boss. Hover to highlight loops, then click.

**Alt+A** places a pin on every free face (**Pin Free Faces**).

## Wire

A wire measures the distance between pins and is a target for [[Tool-Modifiers|constraints]].

1. Press **W** and click two pins to create a wire.
2. Click more pins to extend it.
3. Use the **Tangent In** and **Tangent Out** sliders to curve each point.

The panel lists each segment's length and the **Total Length**.

## Trace

Trace draws paths on a mesh surface and can cut the surface along them into new face groups. Traces give [[Tool-Surface-and-Refine|Paint]] a smooth border to fill up to. Trace does not turn an SVG into geometry; that runs through a decal and a bake, as in [[Workflow-Trace-an-SVG-to-a-Mesh|tracing an SVG to a mesh]].

1. Select a mesh and press **Z**.
2. Make a path in one of three ways:
   - Click a face group to trace its border.
   - Click a wire to lay it onto the surface.
   - Select pins before opening Trace to make a path through them.
3. Press **Z** again to cycle the snap mode.
4. Turn on **Split mesh on apply** to re-cut the faces along each path, and **Re-paint face groups** to recolor the regions it makes.
5. Click **Create Trace**, or press **Space**.

The demo's **Trace** stop shows a path through four pins that splits a ball into two face groups.

## Jig

Jig is a wizard for constraints. Each item places the pins, wires and constraint modifiers for one task: a wire's length or direction, a pin's position, orientation or distance, or a bounding-box alignment.

1. Select a wire or pin and press **J**. Pressing **J** again adds an item from the selection.
2. Set up each item in the Tool panel.
3. Preview to run the solver, then apply.

In the demo's **Jig** stop, a bounding-box alignment holds a block on one end of a base, and moving the base moves the block with it.

## Rig

Rig and Pose let one figure print in many poses without resculpting. Rig builds a [[Architecture-Rigging-and-Pose|skeleton]] in three stages (**Skeleton**, **Weights**, **Test**) so the Pose tool can pose a figure. The skeleton comes from the **Humanoid** auto-rig, the **Generic** auto-rig, or joints placed by hand.

## Pose

Pose turns a rig's bones with rings or typed angles, pulls joints by IK, mirrors edits to the other side, and keys poses into animation clips on the Timeline. A posed figure becomes a printable mesh once [[Workflow-Rig-and-Pose-a-Character|its pose is baked]].
