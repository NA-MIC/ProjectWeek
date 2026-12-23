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

Warmer colours along the aortic arch show faster simulated blood flow over one heartbeat. As the Franka probe turns, follow the gold beam and compare the CT slice with the synthetic ultrasound.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/franka-aortic-pulse.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/franka-aortic-pulse.png"><img src="media/franka-aortic-pulse.gif" alt="One simulated heartbeat. Warmer colours show faster flow around the aortic arch." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/franka-probe-turn.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/franka-probe-turn.png"><img src="media/franka-probe-turn.gif" alt="The probe rotates over the heart. The CT plane and synthetic ultrasound change on the right." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

[Watch the full Franka scan · 44 s](media/franka-physio-44s.mp4) · [Compare the flow models](media/heart-and-flow-comparison.mp4) · [Open PNGs](#ultrasound-and-flow)

## Catheter navigation

Compare the simulated contrast in the coronary arteries with its X-ray projection. In the second loop, the valve frame expands as the balloon inflates.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-contrast.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/catheter-contrast.png"><img src="media/catheter-contrast.gif" alt="Simulated contrast fills coronary branches in gold and appears dark on the synthetic X-ray." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/catheter-valve.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/catheter-valve.png"><img src="media/catheter-valve.gif" alt="A balloon expands the replacement aortic valve frame, seen in 3D and on simulated fluoroscopy." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

[Watch the six studies · V11 · 60 s](media/catheter-v11.mp4) · [Open PNGs](#catheter-studies)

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

## What do I need for a new scan?

**Project 3C pairs robotic ultrasound with left ventriculography.** Both can use one de-identified 3D CT in Hounsfield units. Include the chest surface, ribs, lungs, whole heart and aortic arch. For the catheter, continue through the abdomen to the right common iliac artery in the pelvis. MRI is optional and cannot replace CT here.

1. **Prepare the case.** Export the CT as compressed NIfTI. Generate or convert five [CADS label maps (551–555)](https://github.com/murong-xu/CADS/blob/120d6789d5960a05c25e7fb58e41436364e25804/resources/info/labelmap.md) on the same grid and in the same format. Check the four chambers, heart muscle, ribs and arteries against the CT. A developer currently registers each case with the scripts.
2. **The scripts automate both replays.** They estimate heartbeat and aortic flow, position the probe, deform the chest, generate ultrasound and plan a catheter path with synthetic X-rays.
3. **Review in Slicer.** Check probe contact, visible chambers and the catheter path. Correct masks where the CT shows a clear boundary, then rerun. Flag uncertain anatomy.

Across six selected CTs, **four simulated paths briefly left the artery labels**. We continued the paths across those gaps for display. All six valve crossings were estimated. One flow simulation needed a different aortic mesh.

**Feedback for [MONAI Physio](https://github.com/Project-MONAI/monai-physio)** · Our integration is a work in progress. Could we flag missing labels, vessel gaps and mesh problems before solving, then highlight inferred connections in Slicer?

## Technologies used

- **Heart and aortic flow** — Stephen Aylward proposed linking these steps. We adapted [Tutorial 13](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_13_combine_heart_and_lung_motion_chest_3d_ct.py) and [Tutorial 20](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_20_simulate_aorta_flow_3d_ns_chest_3d_ct.py) by Stephen and the [MONAI Physio team](https://github.com/Project-MONAI/monai-physio). [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) predicts heart motion. In the Franka film, the ventricular volume change drives [NVIDIA Warp](https://github.com/NVIDIA/warp) flow in a rigid thoracic aorta.
- **Probe and tissue** — SciPy solves the Franka poses. [Newton](https://github.com/newton-physics/newton) precomputes chest displacement with its Vertex Block Descent solver. PyTorch moves the CT and acoustic surfaces together. [RaySim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/ultrasound-simulator) generates the ultrasound.
- **Catheter and X-ray** — Blender renders the lab. [NVIDIA FluoroSim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/fluoro-simulator) projects the moving CT. We project devices and contrast separately using the same geometry. Catheter contact uses a separate bending and wall model.
- **Playback** — [3D Slicer](https://www.slicer.org/) and VTK synchronize precomputed motion, anatomy and imaging. Probe pressure and catheter contact do not feed back into the flow calculation.

# Illustrations

Select any still to open its full-resolution PNG (1920 × 1080).

## Ultrasound and flow

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/franka-thorax.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/franka-thorax.png" alt="Torso CT with the Franka probe above the chest and simulated flow through the aorta." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
  <a href="media/franka-beam.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/franka-beam.png" alt="The probe in contact at 15.3 seconds, with its beam on CT and the matching synthetic ultrasound." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
</div>

At **5.2 s**, the CT shows how the heart sits inside the rib cage. At **15.3 s**, the gold sector marks the tissue sampled by the probe.

## Catheter studies

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-room.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-room.png" alt="Simulated catheter lab with a clinician, draped patient, X-ray system and monitor." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
  <a href="media/catheter-arch.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-arch.png" alt="The catheter curves along the aortic arch alongside a synthetic X-ray and modeled displacement trace." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
</div>

The film moves from the **catheter lab** to the **aortic arch**. At 26 s, compare the tip against the vessel wall with its projection on X-ray.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-ventriculography.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-ventriculography.png" alt="Left ventriculography with modeled contrast in the ventricular cavity and projected X-ray." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
  <a href="media/catheter-pressures.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-pressures.png" alt="Gold and teal catheters in the left and right ventricles with their simulated pressure traces." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
</div>

**Left ventriculography** shows contrast filling the chamber. **Biventricular pressure measurement** pairs the two tips with their pressure traces.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-stenosis.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-stenosis.png" alt="Narrowed aortic valve with irregular leaflets and the modeled pressure difference across the valve." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
  <a href="media/catheter-coronaries.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-coronaries.png" alt="Coronary angiography with the simulated contrast-filled tree in 3D and overlapping branches on X-ray." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
</div>

**Aortic stenosis** shows the narrowed valve opening. **Coronary angiography** shows how branches overlap in projection.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-stent.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-stent.png" alt="Inflated balloon inside a wire stent at a modeled coronary narrowing." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
  <a href="media/catheter-implant.png" style="flex:1 1 275px;min-width:0"><img src="media/previews/catheter-implant.png" alt="The deployed transcatheter valve seen from above, with its frame visible on X-ray." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></a>
</div>

During **angioplasty**, the balloon expands the **stent**. After **transcatheter aortic valve replacement**, the new leaflets sit inside the deployed frame.

## Full demonstrations

### Robotic cardiac ultrasound · 44 s

<video controls muted playsinline preload="none" aria-label="Franka probe, deforming CT, synthetic ultrasound and simulated aortic flow in Slicer" poster="media/franka-physio-44s.jpg" src="media/franka-physio-44s.mp4" style="max-width:100%;width:800px"></video>

[Open the Franka film](media/franka-physio-44s.mp4) · Watch the skin move under the probe at 28.5 s.

### Catheter navigation · 60 s

<video controls muted playsinline preload="none" aria-label="Catheter lab, synthetic fluoroscopy and six intervention simulations in Slicer" poster="media/catheter-v11.jpg" src="media/catheter-v11.mp4" style="max-width:100%;width:800px"></video>

[Open the catheter film](media/catheter-v11.mp4) · Follow the contrast into the coronary branches at 43 s.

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
