---
layout: pw46-project
permalink: /:path/
project_title: Coronary Doppler echo in 3D Slicer
category: Quantification and Computation
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
---

# Project Description

How does a sonographer’s probe angle change the colour seen in a small coronary artery? This Slicer project pairs a virtual probe with the left anterior descending coronary artery (LAD). A second example at the aortic root makes the geometry easier to inspect. A reader can watch the valve open on acquired CT and see where the same probe plane intersects it.

[Watch the four Slicer clips](#illustrations)

## Objective

Save and recover two views of one LAD segment. Test whether the Doppler colour follows the velocity component along the beam, and use an acquired valve sequence to check that the probe and CT planes stay aligned through a heartbeat.

## Approach and Plan

1. Mark a short LAD segment on the coronary CTA. Save one pose aligned with the vessel and one across it, keeping the sampled segment fixed.
2. Project simulated velocities along the beam. Compare the direction and magnitude with the expected projection and then restore the first pose.
3. On the porcine cardiac CT, sweep away from an open leaflet and return. Have a second reviewer recover its cross-section and identify closure on the source CT.

## Progress and Next Steps

The coronary prototype uses a single-phase CTA and archived flow simulation from the Vascular Model Repository. The porcine example follows ten acquired CT phases with linked anatomy, CT and synthetic ultrasound views. Its Doppler overlay uses a prescribed waveform. A paired clinical coronary Doppler acquisition would allow an assessment of realism.

## Technologies used

- **Probe and display.** The Python Coronary Doppler Echo module uses Qt for the probe sweep and cardiac phase controls. VTK keeps the 3D anatomy, CT section and synthetic ultrasound on the same physical probe plane.
- **Coronary flow.** The LAD example reuses an archived rigid-wall SimVascular solution from the Vascular Model Repository. VTK samples the velocity field at the probe plane, and NumPy projects each velocity onto the local beam to determine the Doppler sign and magnitude. [Source case and flow solution](https://doi.org/10.25740/dh173bw0673)
- **Rib shadow.** TotalSegmentator rib weights run through nnU-Net v2 to locate ribs on the coronary CTA. The acoustic model estimates attenuation along each beam passing through rib or air. [TotalSegmentator](https://github.com/wasserth/TotalSegmentator) · [nnU-Net](https://github.com/MIC-DKFZ/nnUNet)
- **Valve motion and echo.** In the porcine recording, SimpleITK reads the image geometry, PyTorch fits the motion used to carry chamber surfaces through ten acquired phases, and VTK renders those surfaces. NumPy and SciPy sample the CT plane and synthesize grayscale echo from tissue boundaries, attenuation and speckle. A prescribed flow waveform supplies the valve’s Doppler colour.
- **Separate coronary signal experiment.** A C++17 kernel with OpenMP simulates echoes from repeated ultrasound pulses. A lag-one autocorrelation estimate recovers their Doppler shift for comparison with the geometric beam projection. The porcine video uses the waveform approach described above.

# Illustrations

## Follow the LAD along its length

Watch the pale green vessel outline on the acquired CTA at left. As the probe sweeps, a longer section of the left anterior descending artery enters the plane. The fan at right shows the simulated Doppler signal from that same plane.

<video controls muted playsinline preload="none" aria-label="Follow the LAD along its length" poster="media/lad-sweep.jpg" src="media/lad-sweep.mp4" style="max-width:100%;width:800px"></video>

[Open video · 6 s](media/lad-sweep.mp4) · [Watch as a looping GIF](media/lad-sweep.gif)

## Where does the colour at the coronary opening come from?

The probe angle and gain stay fixed. Watch the colour near the opening as the simulation switches from coronary flow alone to combined coronary and aortic flow, then to aortic flow alone.

<video controls muted playsinline preload="none" aria-label="Where does the colour at the coronary opening come from?" poster="media/colour-at-coronary-origin.jpg" src="media/colour-at-coronary-origin.mp4" style="max-width:100%;width:800px"></video>

[Open video · 9 s](media/colour-at-coronary-origin.mp4)

## Slide behind a rib and recover the left main view

The flow phase stays fixed while the probe slides. Compare the clear view of the left main coronary artery with the shadow behind the fifth rib, then watch the signal recover on return.

<video controls muted playsinline preload="none" aria-label="Slide behind a rib and recover the left main view" poster="media/left-main-rib-shadow.jpg" src="media/left-main-rib-shadow.mp4" style="max-width:100%;width:800px"></video>

[Open video · 10 s](media/left-main-rib-shadow.mp4)

## Sweep across the porcine aortic valve

In this second dataset, leaflet opening and closure come from ten acquired CT phases. The linked ultrasound and Doppler colour are simulated.

<video controls muted playsinline preload="none" aria-label="Sweep across the porcine aortic valve" poster="media/porcine-open.png" src="media/valve-sweep.mp4" style="max-width:100%;width:800px"></video>

[Open video · 18 s](media/valve-sweep.mp4) · [Open the CT and Doppler still](media/porcine-open.png)

![Slicer scene showing the LAD on coronary CTA and the colour along the virtual beam.](media/coronary-window.png)

# Background and References

- [Stanford Vascular Model Repository, coronary case and simulated flow](https://doi.org/10.25740/dh173bw0673)
- [Øyvind Nordbø et al., A Heart for Pigs, version 2](https://doi.org/10.25452/figshare.plus.30398977.v2)
- [3D Slicer Sequences](https://slicer.readthedocs.io/en/latest/user_guide/modules/sequences.html)

Porcine CT by Øyvind Nordbø et al., *A Heart for Pigs*, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The CT was reformatted, segmented and paired with simulated ultrasound. The coronary CTA still and three coronary clips adapt Vascular Model Repository case 0066 and its archived flow simulation. [Source copyright notice](README-COPYRIGHT).
