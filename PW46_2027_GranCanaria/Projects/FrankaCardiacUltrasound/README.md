---
layout: pw46-project
permalink: /:path/
project_title: Franka cardiac ultrasound with tissue deformation and aortic flow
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

Can a virtual ultrasound probe return to the same cardiac view after moving across the chest? In 3D Slicer, a Franka arm presses a chest reconstructed from CT. Watch the skin indent, the CT slice move with the probe and the synthetic ultrasound change as the heart contracts.

**From heartbeat to aortic flow.** Stephen Aylward (NVIDIA) proposed linking the heartbeat predicted from this CT to the aortic flow calculation. We adapted the work of Stephen and the [MONAI Physio team](https://github.com/Project-MONAI/monai-physio) in [Tutorial 13](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_13_combine_heart_and_lung_motion_chest_3d_ct.py) and [Tutorial 20](https://github.com/Project-MONAI/monai-physio/blob/e9ac83f1edbec787b2f6f242f2feade7cbc45e33/tutorials/tutorial_20_simulate_aorta_flow_3d_ns_chest_3d_ct.py). [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) predicts heart motion. The predicted change in left-ventricular volume drives a 3D flow simulation in [NVIDIA Warp](https://github.com/NVIDIA/warp).

<video controls muted playsinline preload="none" aria-label="Franka probe, deforming CT, synthetic ultrasound and simulated aortic flow in Slicer" poster="media/franka-physio-44s.jpg" src="media/franka-physio-44s.mp4" style="max-width:100%;width:800px"></video>

[Open video · 44 s](media/franka-physio-44s.mp4) · [Compare with the original film](#compare-the-two-films)

At **5 seconds**, follow the pulse down the aorta. Warmer colours indicate faster flow. At **13 seconds**, the probe touches the skin. The gold sector on the CT at upper right marks the beam. Below it, RaySim shows the synthetic ultrasound from that pose. Watch the heart contract around **19 seconds** and check the skin indentation at **28.5 seconds**.

## Objective

Test whether a second probe position changes the acoustic window and whether returning to the first position restores the view at the same heartbeat phase.

## Approach and Plan

1. Replay the reference press. Measure the distance from the probe face to the skin edge on CT and record the ultrasound at a fixed heartbeat phase.
2. Use Newton to compute a second press at a nearby location. Apply the displacement to the CT and the acoustic surfaces together.
3. Return to the first pose. Compare the CT skin edge, visible chambers and rib shadow across all three positions. Report the prescribed depth and assumed stiffness.

## Progress and Next Steps

- **Heartbeat.** The first PhysicsNeMo fit produced little visible contraction. Restoring the outer tissue around the chambers during model fitting increased the simulated change in left-ventricular volume from **8.6 to 40.0 mL per beat** on the same CT. We kept the trained weights and the original left-ventricular mask fixed.
- **Flow.** We used the revised heartbeat to calculate the inlet waveform without scaling its amplitude. With the same aortic geometry, peak simulated speed rose from **0.19 to 0.53 m/s**. Both fits assume 60 beats per minute and 120/80 mmHg. These are simulation results from one static CT. There are no measured velocities or gated cardiac images for validation in this case.
- **Contact.** Across 275 contact frames, the probe face stayed within **1.3 mm** of the CT skin edge along the beam axis. At 24 mm of prescribed indentation the gap was 0.45 mm. This checks alignment in the replay. Probe force and tissue stiffness would need independent measurements.

# Illustrations

## Compare the two films

**Left** shows the original donor heartbeat and separate svMultiPhysics flow calculation. **Right** shows the CT-fitted PhysicsNeMo heartbeat driving Warp flow. The camera, Franka trajectory and Newton press match. The original includes illustrative paths inside the chambers. The new film displays only the computed aortic flow. The numbers above compare the two PhysicsNeMo fits shown in the next clip.

<video controls muted playsinline preload="none" aria-label="Original donor motion on the left and CT-fitted cardiac motion on the right" poster="media/heart-and-flow-comparison.jpg" src="media/heart-and-flow-comparison.mp4" style="max-width:100%;width:1024px"></video>

[Open video · 44 s](media/heart-and-flow-comparison.mp4)

## What changed in the heartbeat

Both sides show the left ventricular cavity. The pale outline marks its starting shape. The **left** uses the first PhysicsNeMo fit. The **right** uses the revised wall preparation in the new film. Each beat plays at half speed.

<video controls muted playsinline preload="none" aria-label="First and revised PhysicsNeMo fits at the same scale and phase" poster="media/ventricular-motion.jpg" src="media/ventricular-motion.mp4" style="max-width:100%;width:800px"></video>

[Open video · 6 s](media/ventricular-motion.mp4)

## Check the probe view at 15.3 seconds

![Probe-aligned CT sector and corresponding synthetic ultrasound from the revised heartbeat at contact.](media/four-chamber.png)

The CT on the left shows where the beam intersects the moving heart. The synthetic echo on the right shows what the probe receives. The following two experiments isolate contact and rib shadow using the earlier reference setup.

## Repeat the press at the same heartbeat phase

The dotted outline marks the resting skin. Follow the lens as the CT indents and rebounds, then compare the echo at the peak of each press.

<video controls muted playsinline preload="none" aria-label="Repeat the press at the same heartbeat phase" poster="media/slicer-window.png" src="media/repeat-press.mp4" style="max-width:100%;width:800px"></video>

[Open video · 18 s](media/repeat-press.mp4) · [Open the full Slicer scene screenshot](media/slicer-window.png)

## Lose the acoustic window behind a rib and recover it

At constant contact depth, an 18 mm slide brings a rib into the beam. Watch the synthetic echo darken, then recover when the arm returns to its starting pose.

<video controls muted playsinline preload="none" aria-label="Lose the acoustic window behind a rib and recover it" poster="media/rib-shadow-and-return.jpg" src="media/rib-shadow-and-return.mp4" style="max-width:100%;width:800px"></video>

[Open video · 10 s](media/rib-shadow-and-return.mp4) · [Watch as a looping GIF](media/rib-shadow-and-return.gif)

## Technologies used

- **Heart motion.** MONAI Physio prepares the CADS chamber labels for the Duke heart model. The released PhysicsNeMo MeshGraphNet predicts motion over one beat. We extend that motion smoothly into the CT and use the moving chamber surfaces for ultrasound. Breathing follows a separate donor cycle.
- **Aortic flow.** Warp solves the 3D Navier–Stokes equations in the rigid thoracic aorta from the root through the arch to a single descending outlet. Colour shows changing speed along paths traced at peak flow. The calculation excludes the arch branches and heart chambers. Probe pressure deforms the chest and CT independently of this flow calculation.
- **Robot model and motion.** The demo reads the Franka Panda joint definitions, limits and link meshes from the ROS package `franka_description`, supplied with the Isaac Sim URDF importer. SciPy solves joint-limited inverse kinematics for each prescribed probe pose. Slicer replays the joint transforms directly, without starting a ROS controller. [Franka ROS package](https://github.com/frankarobotics/franka_ros) · [SciPy solver](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html)
- **Tissue contact and CT.** Newton’s Vertex Block Descent solver uses NVIDIA Warp to precompute displacement of a tetrahedral chest-wall mesh. PyTorch on CUDA applies that displacement to the CT voxels. The same field moves the tissue surfaces used for ultrasound. [Newton](https://github.com/newton-physics/newton) · [Warp](https://github.com/NVIDIA/warp)
- **Synthetic ultrasound.** RaySim from Isaac for Healthcare uses CUDA and OptiX to trace the probe beam through the deformed tissue, bone and blood interfaces and generate the grayscale B-mode frames. [RaySim ultrasound simulator](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/ultrasound-simulator)
- **Slicer playback.** Python, Qt and VTK synchronize the precomputed motion, volume rendering, flow, probe-aligned CT and echo.

# Background and References

- [CT-ORG (Rister, Shivakumar, Nobashi and Rubin, TCIA, 2019)](https://doi.org/10.7937/tcia.2019.tt7f4v7o)
- [Xu et al., CADS anatomy and segmentation](https://doi.org/10.1038/s41467-026-78732-1)
- [Newton](https://github.com/newton-physics/newton) and [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics)
- [MONAI Physio donor motion data](https://github.com/Project-MONAI/monai-physio/tree/main/data) and [TCIA 4D-Lung](https://doi.org/10.7937/K9/TCIA.2016.ELN8YGLE)
- [Malin et al., library of 4D beating heart models](https://doi.org/10.1002/mp.17945)
- [Franka Emika Panda model](https://github.com/frankaemika/franka_ros)

The renderings adapt CADS CT-ORG 108 ([CT-ORG licence](https://creativecommons.org/licenses/by/3.0/)). The Duke Heart 4D labelmaps are credited to W. Paul Segars, Center for Virtual Imaging Trials, Duke University. Respiratory motion statistics derive from Hugo et al., TCIA 4D-Lung. This is a research demonstration.
