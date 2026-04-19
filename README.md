# Blender FPV Build Notes

Reusable between chats for the Rocket Drone-inspired FPV shell, camera, stack, motor, VTX, and fiber-reel work.

## Project Goal

- Build a Rocket Drone-style shell and related FPV parts in Blender.
- Fit the design to my **5-inch carbon-fiber frame** instead of the original Rocket Drone 3-inch layout.
- Export clean STL files for 3D printing.
- Later, create a **fiber-optic reel / spool** accessory in Blender if needed.

## Current Session State

- Blender MCP is connected.
- The Rocket Drone STL pack is imported into the scene as 5 mesh objects.
- Current integration status:
  - **PolyHaven:** enabled
  - **Sketchfab:** disabled
  - **Hyper3D Rodin:** enabled (free_trial, MAIN_SITE)
  - **Hunyuan3D:** disabled
- The next modeling pass should fit the Rocket Drone shell to the 5-inch frame, 30.5 x 30.5 stack, 19 mm camera, RS2205 motors, and AKK FX2 VTX.

## Redesign Progress Checkpoint

- Completed a first redesign pass in Blender:
  - Created `Rocket_Original_Backup` collection and preserved original imported STLs.
  - Created working copies in `Rocket_Redesign_v1` with `_R1` suffix.
  - Applied non-uniform scaling for a first 5-inch fit approximation:
    - `02_Main_Body_R1`
    - `01_Bottom_Part_R1`
    - `Nose_V2.0_R1`
    - `05_Motor_Covers_R1`
  - Moved legacy camera-mount copy `Cam_Mount_V_1.0_R1` out of the main work area for reference.
- Added hardware fit guides in `FitGuides_5inch`:
  - frame diagonal guide for 250 mm class layout
  - 42 x 42 x 20 stack envelope
  - 36 x 36 x 8 VTX envelope
  - 19 x 20 x 19 camera envelope
  - four motor envelope guides (RS2205 class approximation)
- Added first custom-fit helper parts:
  - `Cam_Mount_19mm_R1` (new 19 mm camera mount concept)
  - `Stack_Mount_30p5_R1` (new 30.5 x 30.5 stack mount plate concept)
- Completed redesign pass `R2`:
  - created `Rocket_Redesign_v2` working copies from the `R1` shell parts
  - hollowed the main body for electronics clearance
  - added diagonal arm-clearance tunnels in the main body
  - hollowed the rear/bottom shell and added a service slot
  - cut a nose camera cavity and forward lens opening for the 19 mm camera
- Exported the current interim STL set to:
  - `The Rocket Drone/redesign-r2/`
  - `02_Main_Body_R2.stl`
  - `01_Bottom_Part_R2.stl`
  - `Nose_V2.0_R2.stl`
  - `05_Motor_Covers_R2.stl`
  - `Cam_Mount_19mm_R1.stl`
  - `Stack_Mount_30p5_R1.stl`
- This is an **interim test-fit set**, not a final production-ready fit. The next pass should refine mount alignment, shell thickness, arm clearance accuracy, and motor-cover geometry.

## Precision R3 Sizing Checkpoint

- Completed a precision `R3` pass focused on dimension correctness and fit validation.
- Corrected custom-part sizing errors from earlier pass (the earlier mounts were half-size):
  - `Cam_Mount_19mm_R2` final bounding size: **28 x 4 x 28 mm**
  - `Stack_Mount_30p5_R2` final bounding size: **52 x 52 x 3 mm**
- Refined shell clearances further and ran BVH overlap checks against hardware guides.
- Final overlap-check results after refinement:
  - `Guide_Stack_42x42x20` vs `02_Main_Body_R3`: **0 overlaps**
  - `Guide_VTX_36x36x8` vs `02_Main_Body_R3`: **0 overlaps**
  - `Guide_Camera_19x20x19` vs `Nose_V2.0_R3`: **0 overlaps**
- Exported precision-corrected STL set to:
  - `The Rocket Drone/redesign-r3/`
  - `02_Main_Body_R3.stl`
  - `01_Bottom_Part_R3.stl`
  - `Nose_V2.0_R3.stl`
  - `05_Motor_Covers_R3.stl`
  - `Cam_Mount_19mm_R2.stl`
  - `Stack_Mount_30p5_R2.stl`

### Remaining Real-World Validation

- Even with clean geometric checks, this still needs **physical test fit** on the exact frame stack-up (standoffs, strap placement, wire routing, and motor wire exits).
- Treat `redesign-r3` as the current best-precision CAD candidate before print iteration.

## Complete All-Parts R4 Package

- A full `R4` package was created to ensure every legacy Thingiverse STL slot has an updated equivalent:
  - `02_Main_Body_R4.stl`
  - `01_Bottom_Part_R4.stl`
  - `Nose_V2.0_R4.stl`
  - `05_Motor_Covers_R4.stl` (new RS2205-oriented motor-cover design set)
  - `Cam_Mount_V2.0_R4.stl` (replacement for the old camera-mount file)
- Also exported practical add-on part for this hardware stack:
  - `Stack_Mount_30p5_R2.stl`
- Export location:
  - `The Rocket Drone/redesign-r4/`

### Geometry Quality Snapshot (R4)

- `02_Main_Body_R4` non-manifold edges: **0**
- `01_Bottom_Part_R4` non-manifold edges: **0**
- `Nose_V2.0_R4` non-manifold edges: **0**
- `Cam_Mount_V2.0_R4` non-manifold edges: **0**
- `05_Motor_Covers_R4` non-manifold edges: **0**

## Scene View Sanity Rules (Important)

- This Blender file contains multiple generations (`_R1`, `_R2`, `_R3`, `_R4`) plus print-layout objects and fit guides.
- If everything is visible at once, the view looks incorrect (duplicates, floating parts, mixed flat plates and shell pieces).
- Use the clean assembly setup:
  - Show: `02_Main_Body_R4`, `01_Bottom_Part_R4`, `Nose_V2.0_R4`, `Cam_Mount_V2.0_R4`, `Stack_Mount_30p5_R2`
  - Show assembly motor covers: `Motor_Cover_RS2205_ASM_1..4`
  - Hide print-layout set object `05_Motor_Covers_R4` while reviewing assembled fit
  - Hide guides and older revisions unless doing diagnostics

### About "Flat" Parts

- The stack mount is intentionally a flat plate by design (52 x 52 x 3 mm) because it is a mounting plate.
- For assembly visualization, standoffs were added as `Stack_Standoffs_R4_ASM`.

## Targeted R5 Repair (camera / nose / bottom / main)

- Per latest fit feedback, a focused `R5` repair set was created for only these four parts:
  - `02_Main_Body_R5`
  - `01_Bottom_Part_R5`
  - `Nose_V2.0_R5`
  - `Cam_Mount_V3_R5`
- The repair pass removed interpenetration at split joints by trimming each part to controlled Y-ranges with a small separation gap.
- Final Y ranges now:
  - bottom: `[-216.88, -48.20]`
  - main: `[-47.80, 112.80]`
  - nose: `[113.20, 220.27]`
- This creates non-overlapping part boundaries for cleaner fit testing.
- Camera mount was replaced with a non-flat 3D U-bracket style part (`Cam_Mount_V3_R5`) instead of a simple plate.

### Targeted Export Path

- `The Rocket Drone/redesign-r5-targeted/`
  - `02_Main_Body_R5.stl`
  - `01_Bottom_Part_R5.stl`
  - `Nose_V2.0_R5.stl`
  - `Cam_Mount_V3_R5.stl`

## Optimized Stability Pass (R6)

- Built `R6` from the targeted `R5` four-part set to improve outer-surface quality and bottom stability.
- Applied conservative shell cleanup on main/bottom/nose:
  - voxel remesh cleanup
  - light smoothing
  - post-clean dimensional correction to keep fit close to `R5`
- Added internal reinforcement ribs to the bottom shell for better stability.
- Kept non-manifold edge checks clean on optimized parts.

### R6 Export Path (Recommended for next test)

- `The Rocket Drone/redesign-r6-stable/`
  - `02_Main_Body_R6.stl`
  - `01_Bottom_Part_R6.stl`
  - `Nose_V2.0_R6.stl`
  - `Cam_Mount_V3_R6.stl`

## Aerodynamic + Connection Improvements (extras-v1)

### Research-backed shaping guidance used

- Streamlined shapes strongly reduce drag compared with blunt/flat shapes; avoid abrupt cross-section changes at body joints.
- Keep transitions smooth at body-bottom seam (fairing/fillet style transitions reduce separation).
- Favor pointed forebody and smooth boattail-like rear transitions (avoid sudden tail truncation where possible).
- Keep control surfaces (fins) slender, symmetric, and hinge-aligned with clean leading/trailing edges.
- Practical target for subsonic fuselage shaping is a smooth, low-curvature profile; abrupt steps near joints generally increase drag.

### Implemented model improvements

1. **Motor-mount connection reinforcement**
   - New `Main_Body_SECTION_FINAL_v3` adds load-path reinforcement struts from central frame zone toward arm/motor regions.

2. **Body-bottom connection optimization**
   - Added serviceable seam clips as separate printable parts:
     - `BodyBottom_Clip_Left_v1`
     - `BodyBottom_Clip_Right_v1`

3. **Servo-adjustable bottom fin concept (two separate fin pieces)**
   - Added separate printable fins with hinge barrel/pin hole + linkage hole:
     - `Servo_Fin_Left_v1`
     - `Servo_Fin_Right_v1`

### Export folder for new parts

- `The Rocket Drone/FINAL-BODY-SECTION/extras-v1/`
  - `RocketBody_Main_ReinforcedFrameMount_v1.stl`
  - `RocketBody_SeamClip_Left_v1.stl`
  - `RocketBody_SeamClip_Right_v1.stl`
  - `RocketBody_ControlFin_Left_v1.stl`
  - `RocketBody_ControlFin_Right_v1.stl`

### Base final body naming

- Canonical base body export folder: `The Rocket Drone/FINAL-BODY-SECTION/`
  - `Main_Body_SECTION_FINAL.stl` (legacy canonical name)
  - `RocketBody_Main_Base_v2.stl` (clear alias; same geometry)

## Current Target Hardware

### Frame

- **Readytosky 250mm FPV Racing Drone Frame**
- 5-inch carbon fiber quadcopter frame kit
- **Arm thickness:** 4 mm
- **Diagonal length:** 250 mm
- **Flight controller mounting:** 30.5 x 30.5 mm
- **Recommended props:** 5 x 3
- **Recommended motors:** 1804–2204
- **Recommended battery:** 3S 1300–1800 mAh

### Flight Stack

- **SoloGood F722 Flight Controller + 4in1 60A ESC**
- **Mounting:** 30.5 x 30.5 mm, M3 pattern
- **FC board area:** about 41.5 x 42 mm on live listings
- **Input:** 3–6S
- **Power:** 5V / 10V dual BEC
- Treat the stack as a structural fit target, not just an electronics detail.

### Motors

- **Readytosky RS2205 2300KV Brushless Motors**
- **3–4S**
- **Weight:** 30 g
- **Shaft diameter:** 2 mm
- Use these as the motor-size reference when checking arm clearance and motor cover geometry.

### Camera

- **YoungRC 1800TVL FPV Camera**
- **Lens:** 2.1 mm
- **Camera size:** 19 x 19 x 20 mm
- **Video output:** CVBS
- **Voltage:** 5–40V
- **Weight:** 5.9 g
- This means the original 14 mm nano-camera mount is too small and must be rebuilt for a 19 mm micro camera footprint.

### VTX

- **AKK FX2 Ultimate 5.8GHz VTX**
- **Size:** 36 x 36 mm
- **Mounting:** 30.5 x 30.5 mm hole pattern
- **Weight:** 9.6 g excluding antenna
- **Connector:** MMCX
- Leave room for the VTX body, antenna lead, and airflow.

## Rocket Drone Reference

- The Thingiverse reference **The Rocket Drone** is a **3-inch FPV rocket-style shell**, not a drop-in match for my current build.
- It is useful as a **shape and aesthetic reference**, but the internal fit must be redesigned for the 5-inch frame.
- The STL pack includes:
  - `01_Bottom_Part.stl`
  - `02_Main_Body.stl`
  - `05_Motor_Covers.stl`
  - `Cam_Mount_V_1.0.stl`
  - `Nose_V2.0.stl`
- Important conclusion: **do not uniformly scale the Rocket Drone**. Rebuild the fit around the frame, stack, camera, motors, and VTX.

## Blender / MCP Workflow

### Before Anything

1. Call **`get_scene_info()`** first.
2. Use **`get_viewport_screenshot()`** before making changes.
3. Verify the available integrations before relying on external assets.

### Integration Checks

Check these first:

- **PolyHaven**
  - `get_polyhaven_status()`
  - Use for HDRIs, textures, and generic models when enabled.
- **Sketchfab**
  - `get_sketchfab_status()`
  - Search first, then download only downloadable models if enabled.
- **Hyper3D Rodin**
  - `get_hyper3d_status()`
  - Best for a single custom object when library assets are not suitable.
- **Hunyuan3D**
  - `get_hunyuan3d_status()`
  - Also best for single custom objects when library assets are not suitable.

### Asset Source Priority

- **Specific objects/models:** Sketchfab first, then PolyHaven
- **Generic objects/materials/HDRIs:** PolyHaven first, then Sketchfab
- **Custom unique items:** Hyper3D Rodin or Hunyuan3D
- **Materials/textures:** PolyHaven textures
- **Environment lighting:** PolyHaven HDRIs

### After Importing or Editing

- Always check the **world bounding box** for each item.
- Make sure nothing clips.
- Confirm the spatial relationship between:
  - frame
  - stack
  - camera
  - motors
  - VTX
  - battery path
- Take another **viewport screenshot** after changes.
- Call **`get_scene_info()`** again after the task to verify the result.

## Modeling Notes

- Keep the **carbon-fiber frame structural**.
- Treat the rocket body as a **shell / fairing**, not a load-bearing frame.
- Rebuild the camera mount for the **19 x 19 mm** YoungRC camera.
- Rebuild the stack bay for the **30.5 x 30.5 mm** SoloGood F722 stack.
- Leave room for the ESC, capacitor, USB access, VTX, motor wires, and battery strap.
- Check prop clearance carefully for the **5-inch** frame.
- The Rocket Drone shell should be adapted to the frame layout, not copied as-is.

## 3D Printing / Export Best Practices

- Use **metric units**.
- Keep the mesh clean and manifold.
- Validate the model with **3D Print Toolbox**:
  - Solid / non-manifold edges
  - Intersections
  - Degenerate geometry
  - Distorted faces
  - Thickness
  - Overhangs
  - Make Manifold / Clean Up when needed
- For STL export:
  - **Selection Only**
  - **Apply Modifiers**
  - **Scene Unit**
- Prefer **PETG, ASA, or ABS** for final printed parts.
- Use PLA / PLA+ only for quick prototypes when heat resistance is not important.

## Between-Chat Reminder

- If the hardware changes, update this file first.
- If a Blender connection fails, check that the Blender app is open and the MCP addon is running.
- Use this note as the baseline before starting any new Rocket Drone / FPV shell work.