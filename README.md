# MANUS · Studio 1.4

[Open MANUS Studio](https://federiconassi15.github.io/manus/) · [Compare controllers](https://federiconassi15.github.io/manus/replay/)

An interactive right hand with editable proportions, skin, nail plates and movement. Drag the pad of a finger toward the wrist to curl it, or across the hand to spread it. Drag the palm to move the hand. Drag empty space to orbit and pinch or scroll to zoom. Tap the background or press **M** to reveal the tools.

## Try it

- **Motion → Run sequence** plays a series of gestures. Select **Neural** or **Classical** to compare the controllers. Try **Pinch** and orbit around the pads.
- **Lab → Both** shows the moving tendons in gold and ligaments in teal. Adjust skin opacity, then run a sequence or move a finger yourself.
- **Lab → Joint limits & dislocation** lets you select a digit and joint, check its range and simulate a displacement. **Restore joint** or **Restore all** returns the model to normal travel.
- **Shape** lets you adjust the default Tapered proportions or switch to Classic. You can sculpt each digit and paint skin and nails. **Project → Export project** saves a local design. Studio can still import 1.3 projects.

## What's moving

Studio 1.4 reshapes the finger pads and nail margins, changes how the skin folds during flexion, and samples the pad contours for thumb contact. The full and light skin meshes have 108,000 and 48,000 triangles, respectively. Both renderers use a synthetic skin texture built from an AI-generated reference. WebGL 2 adds fine relief and reflections.

In Neural mode, Reach estimates three flexion angles from a fingertip target. Drive 2 computes motor commands from the target and simulated state. Timed gesture targets, joint limits, tendon coupling and contact correction work alongside the networks. Both networks trained on simulated data. The separate replay shows earlier matched controller trials. The movements, tissue paths, loads and dislocations are approximations for animation. They have not been validated against human motion capture.

## Site files

The interactive Studio is served from `index.html`. The synchronized comparison is served from `replay/index.html`. Each file contains its runtime data and can be opened offline.
