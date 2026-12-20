# MANUS · Studio 1.7.1

[Open MANUS Studio](https://federiconassi15.github.io/manus/?studio=1.7.1) · [Earlier controller trials](https://federiconassi15.github.io/manus/replay/)

An editable right hand. Motion, contact and rendering run locally in the browser.

## Direct manipulation

**Grab** is selected at launch. Touch a fingertip, the middle of a finger, or the base. Drag that spot to pose it. Dragging on the palm compresses and shifts the skin. Joints and collisions can limit the reach. Two separate fingers can be held simultaneously.

- **Depth** works while you hold a finger. Scroll a mouse wheel or slide a second touch up and down on the background. The same gestures away from the hand zoom the camera.
- **Motion** has **Hold pose** and **Spring back**. Select a finger to see its joint angles. Use the four thumb contact buttons or try the grip presets.
- **Joints** lets you drag one hinge, make one-degree changes and reset a joint. Use G or J for Grab or Joints. Keys 1–5 select a finger. W/S open or curl it. In joint mode these adjust the selected hinge.
- **Pull** applies a spring at the picked point and can turn the wrist. **Orbit** turns the camera even over the model. R resets framing.
- **Play** runs a short sequence showing the different grips. **Tendons** exposes the moving tendon and ligament illustration. **Lab** contains material, joint, contact, recording and playback controls.
- **Shape** lets you adjust the new Natural proportions or return to Tapered or Classic. **Nails** edits the nail shape, finish and artwork. **Project** saves and restores designs. Saved proportions are preserved on import.

## Method and limitations

A bounded inverse kinematics solver projects the grabbed segment through the current camera and uses the selected point as the target. For a fingertip grab on a long finger, the neural mode uses the Flow network as a pose preference. Contacts, joint limits and motors still constrain the result. Single-view depth is ambiguous. In angled views a pull toward the knuckle can look like backward extension. Grab now prefers a forward curl when this happens. Use Joints or set depth to guide an unusual pose. The skin uses a 3,120-tetrahedron lattice with fast and slow relaxation and additional surface corrections around the joints, thumb and palm. Skin texture uses an AI-generated reference.

The Natural preset approximates female means for dorsal finger lengths and transverse joint widths in the AIST [length](https://www.airc.aist.go.jp/dhrt/hand/data/L.pdf) and [breadth](https://www.airc.aist.go.jp/dhrt/hand/data/B.pdf) tables. The mesh and rig landmarks only approximate those of a real hand. This is one editable profile.

Coordination models use [SHREC 2021](https://univr-vips.github.io/Shrec21/) gesture data from [Caputo and colleagues](https://arxiv.org/abs/2106.10980). On the reused 72-recording task, tracking 12 retargeted long-finger angles given total curls and a thumb signal, mean absolute error was 6.85° across 119,558 frames. Studio 1.6 measured 6.88° and the current fixed-ratio classical controller 10.33°. These measure conditional angle reconstruction. They do not measure drag accuracy, skin realism or physical forces.

The deployment includes the self-contained studio and the earlier synchronized controller comparison. Raw recordings and private training checkpoints remain outside the public site.
