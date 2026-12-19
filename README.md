# manus

[Open MANUS Studio](https://federiconassi15.github.io/manus/) · [Compare controllers](https://federiconassi15.github.io/manus/replay/)

An interactive right-hand simulation with editable anatomy, hand-painted nails and two learned controllers. Both pages run in your browser. The simulation also works offline if you download the HTML files.

## Studio 1.3

The hand uses a continuous sculpted surface with separate dorsal and palm texture coordinates. The skin texture was built from an AI-generated reference. The nail beds, finger pads and webbing move with the rig. The five nail plates remain independently editable. The model is synthetic.

Use **Lighting and camera → Palm** to turn the hand over, or **Nails** to inspect one fingertip. The full skin has 108,000 triangles. The lighter skin has 48,000. The CPU renderer also uses the skin texture. WebGL 2 adds fine relief and reflections.

## Try it

- Drag a fingertip toward the wrist to curl it. Drag the palm to move the hand.
- Drag empty space to orbit and pinch or scroll to zoom.
- Tap the black background or press **M** to show the tools.
- Choose **Motion → Neural → Drive 2 → Run sequence** to try the latest controller.
- Open **Lab** to explore contact with objects. **Project → Export project** saves a local design.

The replay shows matched simulated trials. Training used synthetic data. Motion and tissue response are approximations.

## Site files

The interactive Studio is served from `index.html`. The synchronized comparison is served from `replay/index.html`. Both files include their runtime data. No build step or external service is required.
