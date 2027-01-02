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

**Can one CT support two cardiac simulations in 3D Slicer?** In Cardiac Rehearsal, a Franka robot scans the chest while a separate replay follows a catheter into the left ventricle. Both views use the same anatomy, heartbeat and simulated aortic flow. Watch the CT sector follow the probe on the left and the catheter tip enter the beating ventricle on the right.

We tested **Stephen Aylward’s [MONAI Physio Slicer extension](https://github.com/Project-MONAI/monai-physio-slicer)** with his experimental [Aortic Flow module (PR #5)](https://github.com/Project-MONAI/monai-physio-slicer/pull/5). The paired clips immediately below use one public CT, S1088. Select a loop to open the full-size PNG.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/s1088-probe.png" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/s1088-probe.png"><img src="media/s1088-probe.gif" alt="The Franka probe moves over the chest. The CT beam and synthetic echo follow its pose." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/s1088-catheter.png" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/s1088-catheter.png"><img src="media/s1088-catheter.gif" alt="The curved catheter tip reaches the left ventricle. Simulated contrast appears on fluoroscopy." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

[Both views in Slicer · 8 s](media/s1088-slicer.mp4) · [Franka comparison · 16 s](media/s1088-probe.mp4) · [Catheter comparison · 22 s](media/s1088-catheter.mp4)

## How much does the heart fit matter?

Watch the red left ventricle. Its simulated volume changed by **30.7 mL** in our original S1088 workflow, **6.4 mL** with the extension’s automatic fit and **29.4 mL** when we supplied our original fit to the extension. The two extension runs differ only in how the heart model was fitted to the CT.

<a href="media/s1088-fit.png" style="display:block;max-width:960px"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/s1088-fit.png"><img src="media/s1088-fit.gif" alt="Left to right, original workflow, automatic fit and original fit with MONAI Physio Slicer. The middle ventricle contracts less." width="100%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>

[Watch the three fits · 6 s](media/s1088-fit.mp4) · [Latest experiments](#experiments-in-slicer) · [Scan requirements](#what-do-i-need-for-a-new-scan)

## Objective

Can a Slicer user spot a poor heart fit, a gap in the artery or a misplaced flow sample before accepting a simulation? We want to make those checks repeatable on a new CT.

## Approach and Plan

1. Compare the fitted heart with all four chamber boundaries. Flag missing labels and regions where the predicted motion folds tissue onto itself.
2. Repeat a probe position at the same heartbeat phase and indentation. Compare the CT sector, chamber outlines and rib shadow.
3. Inspect each bend in the catheter route from two angles alongside a fixed X-ray view. Ask specialists which apparent contacts are misleading.
4. Save the ultrasound beam angle, sample location, pressure sites and cardiac phase. Repeat the measurements after a small change in probe position.

## Progress and Next Steps

### Completed cardiac replays

- **The fit changed the flow.** On the same aortic mesh, peak simulated speeds were **0.40, 0.07 and 0.42 m/s** in the order shown above. The three-way clip uses the same flow drawing method throughout. Volume change refers to the displayed cavity. The solver separately estimates inflow from a moving mask.
- **The extension needed help.** On S1088 and the public chest CT example, the default [NV-Segment-CTMR](https://huggingface.co/nvidia/NV-Segment-CTMR) request missed the left ventricle. Explicit chamber requests recovered the labels. The public example also needed an adapted heart fit. On S1088 we kept the CADS anatomy and original aortic mesh for the matched comparison.
- **What remains uncertain.** The inflow calculation reported local folding. All 600 flow steps converged in each matched run, but we lack measured flow and cine images for this case. We want to compare the predicted volume curve with a measured heartbeat before judging accuracy.

### What the virtual instruments revealed

In a separate S1088 experiment, a virtual Doppler sample and catheter read the same precomputed flow. With an artificial aortic narrowing, moving the sample just **8 mm upstream** changed peak velocity along the beam from **42.9 to 32.7 cm/s**. The flow field stayed fixed. The narrowing appears only in the simulation and colour overlay.

We also compared predictions with catheter pressure and MRI velocity in eight conditions on two [Stanford printed aortas](https://doi.org/10.25740/ms528wr9373). Elastic walls reduced the mean absolute error in peak pressure drop from **11.8 to 8.2 mmHg**. One prediction still reached 53.9 mmHg against 24.9 measured. We have no measured pressures for S1088.

### Autonomous liver palpation

Can Franka find a simulated stiff spot with fewer presses? We tested stronger confirmation on 36 previously studied CTs and locked the rule before testing 36 new CTs. Comparing Lab XII with Lab XIII on the **new scans**, localization within 10 mm changed from **96.72%** to **96.88%** across 8,748 target trials. Average presses changed from **6.62 to 6.22**. False alarms changed from **2 to 1** in 324 control trials. Each CT contributed nine repeats per condition. The targets, forces and ultrasound are simulated. The heartbeat and breathing shown in seven interactive cases are modelled separately from the respiratory disturbance at the probe.

**Project Week test.** Ask a second user to review a new CT, flag a questionable connection and repeat a Doppler measurement at a saved location. Record the correction and how much the reading changes.

## What do I need for a new scan?

Our local **Cardiac Rehearsal** module takes one de-identified 3D CT in Hounsfield units. Include the chest surface, ribs, lungs, whole heart and arch. For the catheter, extend coverage through the abdomen to the right common iliac artery. MRI alone is unsupported.

1. **Generate segmentations.** Select a CT in Slicer or open a NIfTI file. The module runs [CADS open models](https://github.com/murong-xu/CADS/releases/tag/cads-model-open_v1.0.0) for [label sets 551–555](https://github.com/murong-xu/CADS/blob/120d6789d5960a05c25e7fb58e41436364e25804/resources/info/labelmap.md).
2. **Review anatomy.** Check the chambers, muscle, ribs, arterial gaps and estimated valve crossing against the CT. Correct visible errors in Segment Editor and recheck the route.
3. **Run both simulations.** Confirm the estimated path, generate the replays, then play, scrub or rotate the views. The extension comparison uses a separate research setup with precomputed results.

In an earlier six-scan test, **four catheter paths briefly left the artery labels**. We bridged those gaps for display and estimated all six valve crossings. S1088 is a separate case. Its route still includes a modelled connection of about 5 mm into the ventricle.

## Technologies used

- **Heartbeat and flow.** We adapted [Tutorial 13](https://github.com/Project-MONAI/monai-physio/blob/2026.12.0/tutorials/tutorial_13_combine_heart_and_lung_motion_chest_3d_ct.py) and [Tutorial 20](https://github.com/Project-MONAI/monai-physio/blob/2026.12.0/tutorials/tutorial_20_simulate_aorta_flow_3d_ns_chest_3d_ct.py) by Stephen Aylward and the [MONAI Physio team](https://github.com/Project-MONAI/monai-physio). Both S1088 heart-fit workflows use [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) for motion and [Warp](https://github.com/NVIDIA/warp) for 3D flow in a rigid aorta. We assumed 60 beats/min and 120/80 mmHg.
- **Probe and tissue.** SciPy solves the robot poses. [Newton](https://github.com/newton-physics/newton) precomputes chest deformation. PyTorch resamples the CT and [RaySim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/ultrasound-simulator) generates the synthetic echo.
- **Catheter and X-ray.** [FluoroSim](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/945948d79b54919ee1d5218f89362cbd501547a9/fluoro-simulator) projects the moving CT. We add the catheter and contrast in the same projection. The S1088 route is prescribed. The earlier lab film uses Blender and a separate wall model.
- **Liver palpation.** Newton and Warp precompute tissue response. The controller uses force and synthetic ultrasound. Stephen Aylward and the [MONAI Physio team](https://github.com/Project-MONAI/monai-physio) provided the heart and lung models used with NVIDIA PhysicsNeMo.
- **Playback.** [3D Slicer](https://www.slicer.org/) and [VTK](https://vtk.org/) synchronize the views. We ran the extension’s workers outside Slicer and loaded the sequences in Slicer 5.12.4 on Linux. The displayed procedures replay precomputed results. Neither instrument changes the flow. Clinical accuracy remains untested.

# Illustrations

## Experiments in Slicer

Open any loop for a full-resolution PNG. The first two pairs use the same CT anatomy with different simulation settings.

### Measuring the same aorta

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/experiments/doppler.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/doppler.png"><img src="media/experiments/doppler.gif" alt="The moving Franka probe samples simulated velocity along the ultrasound beam." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/experiments/pressure.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/pressure.png"><img src="media/experiments/pressure.gif" alt="A virtual catheter records local pressure and compares two aortic sites." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

**Probe** · The angle changes the Doppler reading. **Catheter** · The pressure difference depends on where the two measurements are taken.

### From the ventricle to the aorta

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/experiments/ventricle.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/ventricle.png"><img src="media/experiments/ventricle.gif" alt="Ventricular contraction alongside modelled wall stress, cavity volume and inflow." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/experiments/stent.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/stent.png"><img src="media/experiments/stent.gif" alt="Illustrative stent expansion between separately simulated vessel states." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

**Heartbeat** · This experiment derives inflow from the change in ventricular volume. Wall stress is illustrative because parts of the fitted mesh fold. **Reopening** · Peak mean speed fell from 96.0 to 30.7 cm/s between the narrowed and reopened models. The stent deployment is animated. We solved flow separately for each geometry.

### Checking flow against measurements

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/experiments/benchmark.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/benchmark.png"><img src="media/experiments/benchmark.gif" alt="Mean absolute errors against catheter pressure and MRI velocity in two Stanford printed aortas." width="49%" loading="lazy" style="display:block;max-width:680px;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

Elastic walls reduced both average errors on the [Stanford bench tests](https://doi.org/10.25740/ms528wr9373). Individual pressure predictions still varied widely.

### When should Franka press again?

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/experiments/palpation.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/palpation.png"><img src="media/experiments/palpation.gif" alt="Franka checks a simulated liver target while 3D Slicer displays heart motion, breathing and synthetic ultrasound." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/experiments/recheck.png" style="flex:1 1 300px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/experiments/recheck.png"><img src="media/experiments/recheck.gif" alt="The force trace and ultrasound strain change as the probe presses once more." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

**Search** · The robot samples the liver as the simulated chest moves. **Recheck** · Press eight confirms the same location as press seven. [Reveal the target](media/experiments/reveal.png) to see the 3.6 mm gap between the estimate in gold and the target in cyan.

On the fresh scans, adding this check prevented one alarm but cost 30 net hits. Targets with an 8 mm radius accounted for 28 of those losses.

## One CT in two views

<video controls muted playsinline preload="none" aria-label="the paired Slicer playback" poster="media/previews/s1088-slicer.png" src="media/s1088-slicer.mp4" style="max-width:100%;width:960px"></video>

[Watch the paired Slicer playback · 8 s](media/s1088-slicer.mp4) · [Full-size PNG](media/s1088-slicer.png)

## Comparing the workflows

**Left** shows the original S1088 simulation. **Right** uses the extension with our original anatomy fit. The cameras and device paths match. The extension retraces flow lines each frame, so line length alone cannot tell you how fast the blood moves.

<video controls muted playsinline preload="none" aria-label="the Franka ultrasound comparison" poster="media/previews/s1088-probe-pair.jpg" src="media/s1088-probe.mp4" style="max-width:100%;width:960px"></video>

[Watch the Franka ultrasound comparison · 16 s](media/s1088-probe.mp4) · [Full-size PNG](media/s1088-probe.png)

<video controls muted playsinline preload="none" aria-label="the catheter comparison" poster="media/previews/s1088-catheter-pair.jpg" src="media/s1088-catheter.mp4" style="max-width:100%;width:960px"></video>

[Watch the catheter comparison · 22 s](media/s1088-catheter.mp4) · [Full-size PNG](media/s1088-catheter.png)

<video controls muted playsinline preload="none" aria-label="the heart fit comparison" poster="media/previews/s1088-fit.png" src="media/s1088-fit.mp4" style="max-width:100%;width:960px"></video>

[Watch the heart fit comparison · 6 s](media/s1088-fit.mp4) · [Full-size PNG](media/s1088-fit.png)

## Earlier demonstrations

<details markdown="1">
<summary>Probe motion, coronary contrast and valve deployment</summary>

### Robotic cardiac ultrasound

Warmer colours along the aortic arch show faster simulated blood flow over one heartbeat. As the Franka probe turns, follow the gold beam and compare the CT slice with the synthetic ultrasound.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/franka-aortic-pulse.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/franka-aortic-pulse.png"><img src="media/franka-aortic-pulse.gif" alt="One simulated heartbeat. Warmer colours show faster flow around the aortic arch." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/franka-probe-turn.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/franka-probe-turn.png"><img src="media/franka-probe-turn.gif" alt="The probe rotates over the heart. The CT plane and synthetic ultrasound change on the right." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

[Watch the full Franka scan · 44 s](media/franka-physio-44s.mp4) · [Compare the flow models](media/heart-and-flow-comparison.mp4) · [Open PNGs](#ultrasound-and-flow)

### Catheter navigation

Compare the simulated contrast in the coronary arteries with its X-ray projection. In the second loop, the valve frame expands as the balloon inflates.

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px">
  <a href="media/catheter-contrast.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/catheter-contrast.png"><img src="media/catheter-contrast.gif" alt="Simulated contrast fills coronary branches in gold and appears dark on the synthetic X-ray." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
  <a href="media/catheter-valve.gif" style="flex:1 1 275px;min-width:0"><picture><source media="(prefers-reduced-motion: reduce)" srcset="media/previews/catheter-valve.png"><img src="media/catheter-valve.gif" alt="A balloon expands the replacement aortic valve frame, seen in 3D and on simulated fluoroscopy." width="49%" loading="lazy" style="display:block;width:100%;height:auto;border-radius:5px"></picture></a>
</div>

[Watch the six studies · V11 · 60 s](media/catheter-v11.mp4) · [Open PNGs](#catheter-studies)

</details>

In the earlier CT-ORG 108 Franka experiment, the probe face stayed within 1.3 mm of the CT skin edge along the beam over 275 contact frames. Including the outer heart wall during fitting increased the simulated ventricular volume change from 8.6 to 40.0 mL. This was a different case and experiment from S1088.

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

- [Nair et al., Stanford Cardiac MRI Research Group, 4D-FlowP MRI — Aortic Coarctation Phantom](https://doi.org/10.25740/ms528wr9373), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). We compared simulated pressures and velocities with measurements from the bench dataset.

- **New comparison.** We adapted the CT of case S1088 from [Wasserthal et al., TotalSegmentator](https://doi.org/10.1148/ryai.230024), [CT dataset](https://doi.org/10.5281/zenodo.10047292), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), accessed through [CADS collection 0037](https://huggingface.co/datasets/mrmrx/CADS-dataset/tree/main/0037_totalsegmentator). We generated new masks, motion, flow and synthetic images. The palpation illustration adapts another CT and organ masks from the same collection with simulated motion, contact and ultrasound.
- **Extension.** Stephen Aylward and contributors, [MONAI Physio for 3D Slicer](https://github.com/Project-MONAI/monai-physio-slicer), [tested revision e89a6a7](https://github.com/Project-MONAI/monai-physio-slicer/tree/e89a6a71791dfbde94155efdc4d1aeae833c13b8) and [MONAI Physio 2026.12.0](https://github.com/Project-MONAI/monai-physio/releases/tag/2026.12.0).

- [CT-ORG (Rister, Shivakumar, Nobashi and Rubin, TCIA, 2019)](https://doi.org/10.7937/tcia.2019.tt7f4v7o)
- [Xu et al., CADS anatomy and segmentation](https://doi.org/10.1038/s41467-026-78732-1)
- [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics) for the earlier aortic flow comparison
- [MONAI Physio donor motion data](https://github.com/Project-MONAI/monai-physio/tree/main/data) and [TCIA 4D-Lung](https://doi.org/10.7937/K9/TCIA.2016.ELN8YGLE)
- [Malin et al., library of 4D beating heart models](https://doi.org/10.1002/mp.17945)
- [Franka Emika Panda model](https://github.com/frankarobotics/franka_ros)

The earlier renderings adapt CADS CT-ORG 108 ([CT-ORG licence](https://creativecommons.org/licenses/by/3.0/)). The Duke Heart 4D labelmaps are credited to W. Paul Segars, Center for Virtual Imaging Trials, Duke University. Respiratory motion statistics derive from Hugo et al., TCIA 4D-Lung. This is a research demonstration.

Coronary views adapt [Vascular Model Repository case 0066](https://doi.org/10.25740/dh173bw0673) with [ACDC](https://www.creatis.insa-lyon.fr/Challenge/acdc/) cine motion and simulated distal extensions. See [Wilson, Ortiz and Johnson](https://doi.org/10.1115/1.4025983) and the [data notice](media/README-COPYRIGHT).
