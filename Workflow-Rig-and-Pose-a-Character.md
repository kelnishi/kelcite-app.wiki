# Rig and Pose a Character

**Goal:** give a figure a skeleton, pose it, and bake the pose into a mesh you can print.

A static figure prints in one pose. Rigging it once lets you print it in any pose, or in several, without resculpting. Kelcite's Rig tool builds the skeleton and binds the mesh to it, and the Pose tool turns the bones. Bake then fixes the pose as an ordinary mesh.

## Prerequisites

- A figure mesh in the scene, or a rigged character imported from FBX or glTF. An imported rig can go straight to the Pose tool.

## Rig the figure

The Rig tool works in three stages, shown in the Tool panel: **Skeleton**, **Weights** and **Test**.

### 1. Make the skeleton

1. Select the meshes to rig and press **I**.
2. On the **Skeleton** stage, choose how to make the skeleton:

   | Method | Use it for |
   |---|---|
   | **Humanoid** | A person-shaped figure. Fits a humanoid skeleton from a few markers placed on the figure. |
   | **Generic** | A creature, a robot or any other figure. Finds its limbs automatically. |
   | **By hand** | Any figure, joint by joint. |

3. For **Humanoid**, pick each marker in the panel, then click its place on the figure. Place one side; the other mirrors until you place it too. **Guess markers** proposes the markers you have not placed, from the shape of the body, for you to confirm or drag. Then build the rig.
4. For **By hand**, click the figure to place each joint of a chain. Each joint goes midway through the body; hold **Shift** to put it on the surface. Press **Enter** or **Esc** to end the chain, and **E** to start another from the selected joint.
5. Check the chain list. Picking a chain or joint shows the edits that apply to it, such as **Re-fit**, **Add chain** and **Add fingers**.

### 2. Bind and paint weights

Weights say how strongly each bone moves each part of the mesh.

1. Switch to the **Weights** stage.
2. Click **Bind**. Each mesh is bound to the bones with automatic weights.
3. Turn on **Show weights** to see a bone's weight, from none to full.
4. To correct a weight, drag on the figure to paint. Alt-click picks the bone under the cursor, and **Shift+scroll** resizes the brush.

Clothing and rigid parts such as props, eyes or a helmet are weighted when you bind, but do not affect the skeleton fit.

### 3. Test

1. Switch to the **Test** stage and try the stock poses to judge the weights.
2. Click **Open in the Pose tool** when the rig behaves.

## Pose the figure

1. Select the rigged figure and press **E**.
2. Click the figure, a joint, or a bone row to pick a bone.
3. Turn the bone with the rings, or type its angles.
4. Drag a joint, or the arrows beside it, to pull it by IK. The bones above it bend to follow.
5. Use the pose shortcuts as needed:

   | Key | Action |
   |---|---|
   | **Alt+L** | Lock or unlock the joint, so IK leaves it in place |
   | **Alt+X** | **Pose both sides**: mirror each edit to the other side |
   | **Alt+F** | **Flip pose** left to right |
   | **Alt+R** | Clear the bone's rotation |
   | **Alt+G** | Clear the root bone's offset |

### Use presets

Presets such as **Victory** pose the figure on its own proportions. They need the rig mapped to a humanoid first: open the **Humanoid** section, check the mapping, and confirm it. Shift-click a preset to mirror it.

### Save poses and animate

- **Poses** keeps named poses with the rig.
- The **Timeline** opens with the Pose tool. It plays and scrubs the rig's clips.
- **Key pose at playhead** writes the posed bones as keys into the clip shown, and **New clip from pose** starts a clip of your own. Drag a key to move it, and Shift-click it to delete it.
- The clip menu, the **…** button beside the clip name, renames, duplicates, trims, reorders and deletes clips.

## Print the pose

1. Select the posed figure and press **B**.
2. Bake the pose. Each skinned mesh keeps the pose it stands in, as an ordinary mesh.
3. Read the overlap report. Places where the pose makes the figure pass through itself are marked in orange. Most slicers merge overlapping volumes on their own.
4. Export. See [[Workflow-Prepare-for-Printing]].

To print several poses side by side, the Array tool (**D**) can repeat a rig's figure with a different animation frame per copy.

## What to expect

- Rigs and authored clips are saved with the document and export to GLB and FBX.
- A part hung on a bone, such as the helmet in the demo's **Rig** stop, follows the pose.

## Common problems

- **"Bind the meshes on the Weights stage first."** Pose needs bound meshes. Bind on the Weights stage.
- **A preset does nothing, or says required bones are not mapped.** Map the rig in the Pose tool's **Humanoid** section.
- **"The figure is too thin for the auto-rig to find its middle."** Try the robot path the message offers, or rig by hand.
- **A tool refuses to edit a posed mesh.** It says to bake the pose first, because the tool would change the mesh the skin follows.

## Related

- [[Tool-Construction-and-Rigging]]
- [[Workflow-Bake-an-SDF-to-a-Mesh]]
