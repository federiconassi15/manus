# MANUS · Studio 1.9

[Open Studio](https://federiconassi15.github.io/manus/?studio=1.9) · [Across the palm](https://federiconassi15.github.io/manus/?studio=1.9&pose=across) · [Skeleton](https://federiconassi15.github.io/manus/?studio=1.9&pose=bones) · [Anatomy](https://federiconassi15.github.io/manus/?studio=1.9&pose=anatomy) · [Moving hand](https://federiconassi15.github.io/manus/?studio=1.9&pose=study)

MANUS is an editable right hand. Motion, contact and rendering run locally in your browser. Open **Across the palm** and drag the thumb. Switch to **Lab → Bones** to see how the joints moved. Use **Lab → All** for bones, muscles, tendons and ligaments together. You can change the skin opacity and pose the same hand in each view.

## Hands-on controls

- **Grab** a fingertip or any finger segment. Move it across the screen to pose it. Press and drag the palm to move the skin. Hold two separate fingers to pose both.
- **Depth** works while you hold a finger. Scroll the mouse wheel or slide a second touch up and down on the background. Away from the hand, these gestures zoom the view.
- **Motion** has **Hold pose** and **Spring back**, presets for each thumb contact, and the recorded study. Choose **Neural** for the learned movement models.
- **Joints** lets you drag one hinge, make one-degree changes and reset a joint. Use G or J for Grab or Joints. Keys 1–5 select a finger. W and S open or curl it. In joint mode these adjust the selected hinge.
- **Pull** applies a spring at the picked point and can turn the wrist. **Orbit** turns the camera even over the model. R resets framing.
- **Play** runs the grip sequence. **Tendons** exposes the moving tendon and ligament illustration. **Lab** contains material, joint, contact, recording and playback controls.
- **Shape** lets you adjust the Natural preset or return to Tapered or Classic. **Nails** edits the nail shape, finish and artwork. **Project** saves and restores designs. Saved proportions are preserved on import.

## What changed

The thumb pivots about a moving base and rotates as it reaches across the palm. Its three rigid bones share a controller with the fingers. Closing the hand from deep opposition now leads with the thumb to clear the path for the fingers. The pads can compress on contact. We removed the old step that pulled two skin vertices to a common point.

The skeleton contains eight carpal bones, five metacarpals and fourteen phalanges. The hand uses coupled carpal motion, moving joint surfaces and an articulated palm arch. The dynamics use sampled collision shapes and reduced joint coordinates. The red shapes represent muscle groups. Gold shows tendon paths and teal marks connective bands. The optional **Lab → Overload dislocation** control adds a progressive response to sustained pulls near a limit. Use **Restore all** to reset it. These are simulation settings, with no clinical interpretation.

Neural mode uses models for finger coordination, thumb posture, trajectory and muscle recruitment. Joint limits, collision response, inverse kinematics and preset gesture timing are programmed. The recruitment targets use simulated loads. Natural motion, force and skin appearance need independent evaluation.

## Measurements

The motion models use [SHREC 2021](https://univr-vips.github.io/Shrec21/) gesture data from [Caputo and colleagues](https://arxiv.org/abs/2106.10980). The recorded test reconstructs movements from partial controls. It includes a lateral thumb observation and four finger curls. The 72 test sequences have been used for comparisons across several releases.

Measured on 119,558 frames, including a recording with an extreme scale outlier. Lower values indicate closer reconstruction.

| Mean error | Classical | Studio 1.8 | Studio 1.9 |
| --- | ---: | ---: | ---: |
| Thumb tip, mm | 30.02 | 14.50 | 12.01 |
| Thumb landmarks, mm | 20.24 | 11.11 | 10.48 |
| Thumb velocity, mm/s | 76.89 | 71.79 | 70.47 |
| Long-finger angles, degrees | 10.540 | 6.815 | 6.794 |
| Long-finger acceleration, rad/s² | 36.723 | 37.422 | 37.365 |

The held-contact test detected contact in all 1,920 sampled solver steps across four fingers and four configurations. The 18-second movement study reported no joint-limit violations in 86,400 axis checks. The mesh tests found zero proper skin triangle crossings in 5,840 sampled poses, including 252 across-palm samples per mesh. Shared edges, coplanar faces, internal geometry and nails are excluded. These checks cover selected poses. Thin creases, extreme proportions and custom nails can still clip.

The Natural preset approximates female means for dorsal finger lengths and transverse joint widths in the AIST [length](https://www.airc.aist.go.jp/dhrt/hand/data/L.pdf) and [breadth](https://www.airc.aist.go.jp/dhrt/hand/data/B.pdf) tables. These landmarks are approximate. Skin texture uses an AI-generated reference. The tissue model is an interactive approximation.

[Earlier controller comparison](https://federiconassi15.github.io/manus/replay/). The public viewer includes inference weights. The original data and private training checkpoints stay outside this site.

