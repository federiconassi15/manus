# MANUS · Studio 1.8

[Open Studio](https://federiconassi15.github.io/manus/?studio=1.8) · [Little-finger touch](https://federiconassi15.github.io/manus/?studio=1.8&pose=little) · [Side view](https://federiconassi15.github.io/manus/?studio=1.8&pose=side) · [Recorded study](https://federiconassi15.github.io/manus/?studio=1.8&pose=recorded)

MANUS is an editable right hand. Motion, contact and rendering run locally in your browser. The links above load ordinary editable poses in the same simulation.

## Hands-on controls

- **Grab** a fingertip or any finger segment. Move it across the screen to pose it. Press and drag the palm to move the skin. Hold two separate fingers to pose both.
- **Depth** works while you hold a finger. Scroll the mouse wheel or slide a second touch up and down on the background. Away from the hand, these gestures zoom the view.
- **Motion** has **Hold pose** and **Spring back**, presets for each thumb contact, and the recorded study. Choose **Neural** for the learned movement models.
- **Joints** lets you drag one hinge, make one-degree changes and reset a joint. Use G or J for Grab or Joints. Keys 1–5 select a finger. W and S open or curl it. In joint mode these adjust the selected hinge.
- **Pull** applies a spring at the picked point and can turn the wrist. **Orbit** turns the camera even over the model. R resets framing.
- **Play** runs the grip sequence. **Tendons** exposes the moving tendon and ligament illustration. **Lab** contains material, joint, contact, recording and playback controls.
- **Shape** lets you adjust the Natural preset or return to Tapered or Classic. **Nails** edits the nail shape, finish and artwork. **Project** saves and restores designs. Saved proportions are preserved on import.

## Changes in 1.8

The thumb now turns across two joints, and the web between the thumb and index finger retracts as the palm closes. The Natural preset has firmer tissue over the knuckles and shafts. A local surface constraint brings the elastic pads together after the collision solver limits bone travel.

Two learned thumb models serve different purposes. A posture model guides underdetermined thumb grabs and the free part of an approach. A trajectory model drives the thumb during the recorded study. It uses the current and past controls. Target contacts use inverse kinematics and feedback. Timing, wrist turns and spread are partly authored. Joints and contacts still constrain movement.

## Measurement and limits

The controller models use [SHREC 2021](https://univr-vips.github.io/Shrec21/) gesture data from [Caputo and colleagues](https://arxiv.org/abs/2106.10980). On 119,558 frames from 72 held-out recordings, the dynamic test measured mean thumb landmark error of 11.11 mm, compared with 17.92 mm in the previous controller and 18.79 mm in a fixed-ratio classical controller. Velocity error was 71.79 mm/s, compared with 74.94 and 76.78 mm/s. These are conditional reconstructions from four total curls and lateral thumb-tip position. The previous mapping was tested without its periodic animation offsets. A separate test of 12 long-finger angles with a fixed thumb signal measured 6.815° mean absolute error, down from 6.849°. The evaluation set has been reused across releases.

Across two mesh resolutions the test suite found zero proper skin triangle crossings in 5,336 sampled poses. This excludes internal geometry, nail plates, coplanar faces and shared edges. A separate check found zero separation at the closest rendered vertex pair in 128 sampled pad holds. The point contact is enforced by the skin constraint. Other poses, extreme proportions and custom nails can still clip.

The Natural preset approximates female means for dorsal finger lengths and transverse joint widths in the AIST [length](https://www.airc.aist.go.jp/dhrt/hand/data/L.pdf) and [breadth](https://www.airc.aist.go.jp/dhrt/hand/data/B.pdf) tables. These landmarks are approximate. Skin texture uses an AI-generated reference. The tissue model is an interactive approximation.

[Earlier controller comparison](https://federiconassi15.github.io/manus/replay/). The public viewer includes inference weights. The original data and private training checkpoints stay outside this site.
