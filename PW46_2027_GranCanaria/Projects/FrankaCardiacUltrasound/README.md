---
layout: pw46-project
permalink: /:path/
project_title: Robotic cardiac ultrasound and catheter navigation in 3D Slicer
category: IGT and Training
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
  - name: Stephen Aylward
    affiliation: NVIDIA
    country: USA
---

# Project Description

Where is the probe or catheter relative to the moving heart? We pair 3D anatomy with a simulated image from the probe or X-ray detector. Both experiments use the same CT-derived torso in 3D Slicer.

## Robotic cardiac ultrasound

A Franka arm presses the chest. At **13 s**, compare the gold beam on CT with the synthetic ultrasound below it. At **28 s**, watch how the skin and CT move together under the probe.

<video controls muted playsinline preload="none" aria-label="Franka probe, deforming CT, synthetic ultrasound and simulated aortic flow in Slicer" poster="media/franka-physio-44s.jpg" src="media/franka-physio-44s.mp4" style="max-width:100%;width:800px"></video>

[Watch the Franka scan · 44 s](media/franka-physio-44s.mp4) · [Watch the flow comparison · 44 s](media/heart-and-flow-comparison.mp4)

## Catheter navigation

Follow the catheter from the draped hip into the beating heart. At **26 s**, watch the tip bend against the aortic arch in 3D and compare it with the synthetic X-ray. At **43 s**, look for overlapping coronary branches in the projection.

<video controls muted playsinline preload="none" aria-label="Catheter lab, synthetic fluoroscopy and six intervention simulations in Slicer" poster="media/catheter-v11.jpg" src="media/catheter-v11.mp4" style="max-width:100%;width:800px"></video>

[Watch the six studies · V11 · 60 s](media/catheter-v11.mp4)

The film shows excerpts from left ventriculography, biventricular pressure measurement, aortic stenosis assessment, coronary angiography, angioplasty with stenting, and transcatheter aortic valve replacement.

## Objective

Can we recover a cardiac view after moving the probe? Can a second 3D angle reveal where a catheter touches the wall when structures overlap on fluoroscopy?

## Approach and Plan

1. Match heart phase and indentation at two probe positions. Return to the first and compare the skin edge, visible chambers and rib shadow.
2. Pause the catheter at the same instant from two viewpoints. Keep the X-ray fixed and check the apparent contact against the modeled wall displacement.
3. Ask imaging and intervention specialists to flag misleading views and identify which measurements need independent validation.

## Progress and Next Steps

- **Ultrasound** — The probe face stayed within 1.3 mm of the CT skin edge along the beam in 275 contact frames. This checks geometric alignment. The next test is repeatability at a second location.
- **Flow** — Including the outer heart wall during fitting increased the simulated left ventricular volume change from 8.6 to 40.0 mL per beat. Peak aortic speed rose from 0.19 to 0.53 m/s under the same assumptions of 60 beats/min and 120/80 mmHg.
- **Catheter** — Six replays pair a 3D device path with synthetic fluoroscopy. Steering is prescribed and local wall motion is modeled. Small gaps in the arterial route were bridged for continuity. The next check is whether apparent contact agrees with the 3D geometry at each bend.

These research visualizations combine public datasets and simulated signals. We lack measured contact forces, gated cardiac images and flow measurements for validation on this scan.

## Technologies used

- **Heart and aortic flow** — Stephen Aylward proposed linking these steps. We adapted [Tutorial 13](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_13_combine_heart_and_lung_motion_chest_3d_ct.py) and [Tutorial 20](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_20_simulate_aorta_flow_3d_ns_chest_3d_ct.py) by Stephen and the [MONAI Physio team](https://github.com/Project-MONAI/monai-physio). [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) predicts heart motion. In the Franka film, the ventricular volume change drives [NVIDIA Warp](https://github.com/NVIDIA/warp) flow in a rigid thoracic aorta.
- **Probe and tissue** — SciPy solves the Franka poses. [Newton](https://github.com/newton-physics/newton) precomputes chest displacement with its Vertex Block Descent solver. PyTorch moves the CT and acoustic surfaces together. [RaySim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/ultrasound-simulator) generates the ultrasound.
- **Catheter and X-ray** — Blender renders the lab. [NVIDIA FluoroSim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/fluoro-simulator) projects the moving CT. We project devices and contrast separately using the same geometry. Catheter contact uses a separate bending and wall model.
- **Playback** — [3D Slicer](https://www.slicer.org/) and VTK synchronize precomputed motion, anatomy and imaging. Probe pressure and catheter contact do not feed back into the flow calculation.

# Illustrations

<details markdown="1">
<summary>Compare the Franka experiments and inspect the acoustic window</summary>

### Compare the two films

**Left** shows the original donor heartbeat and separate svMultiPhysics flow calculation. **Right** shows the CT-fitted PhysicsNeMo heartbeat driving Warp flow. The camera, Franka trajectory and Newton press match. The original includes illustrative paths inside the chambers. The new film displays only the computed aortic flow.

<video controls muted playsinline preload="none" aria-label="Original donor motion on the left and CT-fitted cardiac motion on the right" poster="media/heart-and-flow-comparison.jpg" src="media/heart-and-flow-comparison.mp4" style="max-width:100%;width:1024px"></video>

[Open video · 44 s](media/heart-and-flow-comparison.mp4)

### What changed in the heartbeat

Both sides show the left ventricular cavity. The pale outline marks its starting shape. The **left** uses the first PhysicsNeMo fit. The **right** uses the revised wall preparation in the new film. Each beat plays at half speed.

<video controls muted playsinline preload="none" aria-label="First and revised PhysicsNeMo fits at the same scale and phase" poster="media/ventricular-motion.jpg" src="media/ventricular-motion.mp4" style="max-width:100%;width:800px"></video>

[Open video · 6 s](media/ventricular-motion.mp4)

### Check the probe view at 15.3 seconds

![Probe-aligned CT sector and corresponding synthetic ultrasound from the revised heartbeat at contact.](media/four-chamber.png)

The CT on the left shows where the beam intersects the moving heart. The synthetic echo on the right shows what the probe receives. The following two experiments isolate contact and rib shadow using the earlier reference setup.

### Repeat the press at the same heartbeat phase

The dotted outline marks the resting skin. Follow the lens as the CT indents and rebounds, then compare the echo at the peak of each press.

<video controls muted playsinline preload="none" aria-label="Repeat the press at the same heartbeat phase" poster="media/slicer-window.png" src="media/repeat-press.mp4" style="max-width:100%;width:800px"></video>

[Open video · 18 s](media/repeat-press.mp4) · [Open the full Slicer scene screenshot](media/slicer-window.png)

### Lose the acoustic window behind a rib and recover it

At constant contact depth, an 18 mm slide brings a rib into the beam. Watch the synthetic echo darken, then recover when the arm returns to its starting pose.

<video controls muted playsinline preload="none" aria-label="Lose the acoustic window behind a rib and recover it" poster="media/rib-shadow-and-return.jpg" src="media/rib-shadow-and-return.mp4" style="max-width:100%;width:800px"></video>

[Open video · 10 s](media/rib-shadow-and-return.mp4) · [Watch as a looping GIF](media/rib-shadow-and-return.gif)

</details>

# Background and References

- [CT-ORG (Rister, Shivakumar, Nobashi and Rubin, TCIA, 2019)](https://doi.org/10.7937/tcia.2019.tt7f4v7o)
- [Xu et al., CADS anatomy and segmentation](https://doi.org/10.1038/s41467-026-78732-1)
- [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics) for the earlier aortic flow comparison
- [MONAI Physio donor motion data](https://github.com/Project-MONAI/monai-physio/tree/main/data) and [TCIA 4D-Lung](https://doi.org/10.7937/K9/TCIA.2016.ELN8YGLE)
- [Malin et al., library of 4D beating heart models](https://doi.org/10.1002/mp.17945)
- [Franka Emika Panda model](https://github.com/frankaemika/franka_ros)

The renderings adapt CADS CT-ORG 108 ([CT-ORG licence](https://creativecommons.org/licenses/by/3.0/)). The Duke Heart 4D labelmaps are credited to W. Paul Segars, Center for Virtual Imaging Trials, Duke University. Respiratory motion statistics derive from Hugo et al., TCIA 4D-Lung. This is a research demonstration.

Coronary views adapt [Vascular Model Repository case 0066](https://doi.org/10.25740/dh173bw0673) with [ACDC](https://www.creatis.insa-lyon.fr/Challenge/acdc/) cine motion and simulated distal extensions. See [Wilson, Ortiz and Johnson](https://doi.org/10.1115/1.4025983) and the [data notice](media/README-COPYRIGHT).
