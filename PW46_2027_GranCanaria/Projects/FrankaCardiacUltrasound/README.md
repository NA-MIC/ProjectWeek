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
---

# Project Description

If a virtual ultrasound probe presses the chest twice at the same angle and heartbeat phase, does it recover the same cardiac view? In this Slicer scene, a simulated Franka arm presses a CT-derived chest. A common displacement field moves both the CT and the surfaces used to synthesize the echo. A separate aortic flow calculation provides cardiovascular context.

## Objective

Move from a repeatable press at one recorded location to a second probe location. Use the CT skin edge and the image from the moving probe to check that contact, anatomy and ultrasound remain aligned.

## Approach and Plan

1. Replay the reference press, release and repeat at a matched cardiac phase. Measure the distance between the simulated lens and the deformed CT skin edge.
2. Prescribe a second contact location and compute its deformation with Newton. Move the virtual probe and resample the CT and acoustic anatomy with the same displacement.
3. Compare the echo at the two locations and after return to the reference pose. Record the imposed depth, assumed stiffness and model inputs so another group can reproduce the test.

## Progress and Next Steps

The existing replay uses precomputed Newton deformation, a Franka motion path and RaySim ultrasound. At the repeated peak of a prescribed 24 mm press, the same pose and heartbeat phase produced identical CT sections and echoes. Cardiac and respiratory motion come from separate donor data. Aortic flow is simulated with svMultiPhysics under assumed boundary conditions. Agreement on repeat tests the mechanics of the replay. Tissue stiffness and probe force would need independent measurements.

## Technologies used

- **Robot model and motion.** The demo reads the Franka Panda joint definitions, limits and link meshes from the ROS package `franka_description`, supplied with the Isaac Sim URDF importer. SciPy solves joint-limited inverse kinematics for each prescribed probe pose. Slicer replays the joint transforms directly, without starting a ROS controller. [Franka ROS package](https://github.com/frankarobotics/franka_ros) · [SciPy solver](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html)
- **Tissue contact and CT.** Newton’s Vertex Block Descent solver uses NVIDIA Warp to precompute displacement of a tetrahedral chest-wall mesh. PyTorch on CUDA applies that displacement to the CT voxels. The same field moves the tissue surfaces used for ultrasound. [Newton](https://github.com/newton-physics/newton) · [Warp](https://github.com/NVIDIA/warp)
- **Synthetic ultrasound.** RaySim from Isaac for Healthcare uses CUDA and OptiX to trace the probe beam through the deformed tissue, bone and blood interfaces and generate the grayscale B-mode frames. [RaySim ultrasound simulator](https://github.com/isaac-for-healthcare/i4h-sensor-simulation/tree/main/ultrasound-simulator)
- **Heart motion and aortic flow.** Gated heart and breathing data distributed through MONAI Physio supply donor motion. svMultiPhysics computes aortic velocity and pressure at prescribed vessel shapes. PyVista and VTK turn the results into streamlines for the integrated replay. [MONAI Physio](https://github.com/Project-MONAI/monai-physio) · [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics)
- **Slicer playback.** Python and Qt synchronize the robot transforms, volume rendering, beating surfaces, probe-aligned CT and precomputed echo. The repeat-press clip uses matching heartbeat phases so the two indentations can be compared directly.

# Illustrations

![The Franka probe and its acoustic window in a Slicer 3D view of the segmented chest.](media/slicer-window.png)

The Franka probe and its acoustic window in a Slicer 3D view of the segmented chest.

<video controls muted playsinline preload="metadata" aria-label="See the CT indent, rebound and return to the same echo" style="max-width:100%;width:800px" src="media/repeat-press.mp4"></video>

[See the CT indent, rebound and return to the same echo (MP4)](media/repeat-press.mp4). The close-up shows the resting skin outline, the lens and the paired CT and synthetic ultrasound frames. The dotted outline gives a fixed reference while the surface moves.

![Probe-aligned CT and synthetic four-chamber ultrasound during contact](media/four-chamber.png)

At contact, the CT section and synthetic echo share the four-chamber probe plane.

# Background and References

- [CT-ORG (Rister, Shivakumar, Nobashi and Rubin, TCIA, 2019)](https://doi.org/10.7937/tcia.2019.tt7f4v7o)
- [Xu et al., CADS anatomy and segmentation](https://doi.org/10.1038/s41467-026-78732-1)
- [Newton](https://github.com/newton-physics/newton) and [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics)
- [MONAI Physio donor motion data](https://github.com/Project-MONAI/monai-physio/tree/main/data) and [TCIA 4D-Lung](https://doi.org/10.7937/K9/TCIA.2016.ELN8YGLE)
- [Malin et al., library of 4D beating heart models](https://doi.org/10.1002/mp.17945)
- [Franka Emika Panda model](https://github.com/frankaemika/franka_ros)

The renderings adapt CADS CT-ORG 108 ([CT-ORG licence](https://creativecommons.org/licenses/by/3.0/)). Cardiac motion statistics derive from W. Paul Segars, Center for Virtual Imaging Trials, Duke University. Respiratory motion statistics derive from Hugo et al., TCIA 4D-Lung. The meshes, deformation and acoustic rendering are research illustrations.
