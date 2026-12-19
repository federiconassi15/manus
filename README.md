# manus

[Open MANUS Studio](https://federiconassi15.github.io/manus/) · [Compare controllers](https://federiconassi15.github.io/manus/replay/)

An interactive right-hand simulation with editable anatomy, hand-painted nails and two learned controllers. Both pages run in your browser. The simulation also works offline if you download the HTML files.

## Try it

- Drag a fingertip toward the wrist to curl it. Drag the palm to move the hand.
- Drag empty space to orbit and pinch or scroll to zoom.
- Tap the black background or press **M** to show the tools.
- Choose **Motion → Neural → Drive 2 → Run sequence** to try the latest controller.
- Open **Lab** to explore contact with objects. **Project → Export project** saves a local design.

The replay shows matched simulated trials. Training used synthetic data. Motion and tissue response are approximations.

## Site files

The interactive Studio is served from `index.html`. The synchronized comparison is served from `replay/index.html`. Both files include their runtime data. No build step or external service is required.
