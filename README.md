# MANUS · Studio 1.5

[Open MANUS Studio](https://federiconassi15.github.io/manus/?studio=1.5) · [Earlier controller trials](https://federiconassi15.github.io/manus/replay/)

An interactive right hand with editable proportions, motion, skin and nails. All simulation and customization run locally in the browser.

## Try it

- **Tendons** exposes the gold flexor and extensor tendons and teal ligaments. Press **Play** to watch them glide during the gesture study. Press Tendons again to see the skin.
- **Bend** lets you drag a finger down to curl it, up to extend it, or across to spread it. Release to hold. You can also use the per-digit slider in Motion. On a keyboard use **1–5** to select a digit and **W/S** to extend or bend.
- **Pull** lets you hold the skin to indent it or drag to pull against a spring. The pressure eases as the drag takes over.
- **Orbit** turns the hand from anywhere on the canvas. Pinch or scroll to zoom. **T** toggles the anatomy layer, **M** toggles tools and **R** resets the view.
- **Motion** switches between controllers. **Lab** has skin opacity, simulated joint displacement, limits and recovery, elastic tissue, contacts, objects and recording.
- **Lighting and camera → Phone preview** on desktop lets you rotate and try a separate 390 × 844 phone layout with the current design. Save a clean image or close the preview to resume.
- **Shape** and **Nails** edit the body. **Project** saves and restores local designs.

## What drives it

Flow predicts how a requested curl divides across the three joints of each long finger. Aim estimates angles from a fingertip target. These two models learned from optical hand tracking. The existing Drive 2 feedback policy, thumb reach, joint stops and contacts still participate. Play follows averaged gesture timing with authored transitions, wrist motion, thumb actuation and splay. The skin uses 3,120 constrained tetrahedra across the palm and five digits, driven by motion and contact, plus shape corrections around the joints. The appearance uses a synthetic texture built from an AI-generated reference. WebGL 2 provides fine surface detail. A software canvas path is available.

The models use the [SHREC 2021 gesture data](https://univr-vips.github.io/Shrec21/) from [Ariel Caputo and colleagues](https://arxiv.org/abs/2106.10980). The training, validation and evaluation splits used 96, 12 and 72 complete recordings, respectively. Raw recordings are omitted.

## What was measured

Given four recorded total curls and a thumb signal, tracking error averaged **8.11°** across 12 retargeted flexion channels and 119,558 frames. Drive 2 with fixed ratios scored 9.90° and classical control with the same ratios scored 10.47°. A timing issue observed in a first evaluation led to a validation-only response sweep and re-evaluation on the same recordings. This measures a constrained tracking task. Optical joint estimates and a simulated tissue response cannot establish anatomical accuracy.

Neither skin mesh produced a detected crossing in 722 sampled cases per mesh. This check covers non-neighboring skin triangles in specific poses. Extreme custom shapes and interactions can still intersect.

Studio and the older synchronized controller comparison are self-contained in `index.html` and `replay/index.html`. The latter retains its original controllers.
