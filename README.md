# MANUS · Studio 1.6

[Open MANUS Studio](https://federiconassi15.github.io/manus/?studio=1.6) · [Earlier controller trials](https://federiconassi15.github.io/manus/replay/)

An interactive right hand with editable proportions, motion, skin and nails. All simulation and customization run locally in the browser.

## Try it

- **Play** runs an 18-second study of spreading, tabletop flexion, hook grip, fist closure, pointing and four thumb touches. The camera moves to show contact. Orbit or zoom to take control. **Frame hand** restores automatic framing. **Camera → Follow gestures** switches it off.
- **Joints** exposes three draggable hinges on each digit. Drag down to flex, up to extend, or sideways at the base for lateral movement. **Motion** has one-degree adjustments, a zero button, and thumb-to-finger contact targets. Press **J** for handles, then **W/S** to adjust the selected joint. Hold **Shift** for smaller steps.

- **Tendons** exposes the gold flexor and extensor tendons and teal ligaments. Press Tendons again to see the skin.
- **Bend** lets you drag a finger down to curl it, up to extend it, or across to spread it. Release to hold. You can also use the per-digit slider in Motion. On a keyboard use **1–5** to select a digit and **W/S** to extend or bend.
- **Pull** lets you hold the skin to indent it or drag to pull against a spring. The pressure eases as the drag takes over.
- **Orbit** turns the hand from anywhere on the canvas. Pinch or scroll to zoom. **T** toggles the anatomy layer, **M** toggles tools and **R** resets the view.
- **Motion** switches between controllers. **Lab** has skin opacity, simulated joint displacement, limits and recovery, elastic tissue, contacts, objects and recording.
- **Lighting and camera → Phone preview** on desktop lets you rotate and try a separate 390 × 844 phone layout with the current design. Save a clean image or close the preview to resume.
- **Shape** and **Nails** edit the body. **Project** saves and restores local designs.

## What drives it

Each long finger has three flexion axes and lateral motion at the base. The thumb has a moving base and two further hinges. Grip targets use different timing at the knuckles and tips. Thumb opposition uses a small inverse kinematics solve for the chosen hand proportions. Feedback adjusts the final approach using the separation between the pads.

Bend combines two models, Flow and Phase, to distribute a requested curl across the finger joints. The latter uses five intervals of past motion. Aim estimates angles during fingertip pulls. The recorded study adds bounded prediction to reduce motor lag. The gesture presets and wrist motion are authored. Drive 2, tendon loads, joint stops and contacts contribute to the final movement. The skin uses 3,120 constrained tetrahedra across the palm and digits, plus surface corrections near folds and the thumb web. The skin texture uses an AI-generated reference.

The models use the [SHREC 2021 gesture data](https://univr-vips.github.io/Shrec21/) from [Ariel Caputo and colleagues](https://arxiv.org/abs/2106.10980). The training, validation and evaluation splits used 96, 12 and 72 complete recordings, respectively. Raw recordings are omitted.

## What was measured

On a tracking task with four recorded total curls and one thumb signal, mean absolute error across 12 retargeted flexion angles was **6.88°** over 119,558 frames. The previous Studio release scored 8.11°, Drive 2 with fixed ratios scored 9.90°, and the classical controller with fixed ratios scored 10.47°. The combined controller improved mean angle and angular velocity error on each of the 72 recordings relative to 1.5. We reused this evaluation set after earlier trials. This task measures conditional reconstruction. It cannot establish the accuracy of the thumb, skin or independent motion generation.

The gesture study had no joint-limit violations in 86,400 axis checks. All 16 thumb-contact holds across four hand variants maintained simulated contact through the final half second. A triangle test found zero proper skin crossings across 1,478 samples on each of two mesh sizes. Nails, coplanar faces and shared vertices were excluded. Different gestures, loads and custom shapes can still intersect.

Studio and the older synchronized controller comparison are self-contained in `index.html` and `replay/index.html`. The latter retains its original controllers.
