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
  - name: Jin Zheng
    affiliation: Imperial College London
    country: UK
---

# Project Description

When a coronary artery fades on ultrasound, which way should you move the probe to find it again? In this educational prototype, the target is the **left coronary origin**, the opening where the artery leaves the aorta. In 3D Slicer, a virtual probe, a matching CT angiography (CTA) slice and a synthetic colour Doppler image let a learner see how each probe movement changes the view.

![Animated Slicer sweep showing the left anterior descending coronary artery on CTA beside the simulated colour Doppler.](media/lad-sweep.gif)

[Watch the probe sweep on two CTs (24 s)](#tilt-the-probe-or-slide-across-bone). The heart stays still so you can follow what the probe does.

[Watch the aortic valve open and close (18 s)](#sweep-across-the-porcine-aortic-valve). The leaflet motion comes from a porcine CT sequence. The Doppler colour is simulated.

## Objective

Practise finding and recovering the coronary opening on different patients’ anatomy. The proposed learning task is to recognise the opening on synthetic echo, lose the view, then recover it and check the probe plane against the source CTA.

## Approach and Plan

1. In **Coronary origins across patients**, start at the saved open window. Find the gold marker in 3D and the mint vessel outline on the matching CTA. The lower-right pane shows the simulated echo from that plane.
2. Select **Tilt at fixed contact**. Keep the probe on the same skin point and tilt until the opening leaves the CT plane. Reverse the tilt to recover the artery. **Restore open window** lets you check your result against the starting view.
3. Restore the window and slide across the chest while keeping the beam aimed at the opening. Watch the CTA and echo together. The opening stays on the CT slice as chest bone attenuates the ultrasound signal. Repeat on the second scan to see which part of its chest wall the beam crosses.

## Progress and Next Steps

Both coronary sweeps use one acquired CT phase per patient and the same illustrative vessel speed of 30 cm/s. Holding anatomy and flow fixed isolates the effect of moving the probe. The heart stays still in this comparison.

- **VMR 0066.** A 10° tilt put the opening 26.4 mm outside the imaging plane and its colour disappeared. A 13.7 mm slide kept the opening in-plane, crossed 4.5 mm of segmented rib and reduced modeled central-beam transmission from 100% to 21%.
- **VMR 0073.** The same tilt put the opening 15.9 mm outside the plane. A 5.2 mm slide kept it in-plane and reduced modeled transmission from 98% to 12% through 8.0 mm of sternum. The scan captures only part of the chest wall. The tested path crossed the breastbone.
- **Reproducibility.** Restoring each starting pose recovered both displayed images pixel for pixel. More than 44,000 independent samples from the two source CTs agreed with the displayed CT slices to within 1.1 Hounsfield units.

The coronary openings are model landmarks. In case 0073 the opening is estimated where the archived vessel path exits the modeled aortic wall. Transmission and Doppler colour are simulated. Their agreement with clinical echo and the exercise’s value for learners remain untested.

During Project Week we plan to agree with an echo reviewer on the landmarks that identify a recovered view. Try an echo-only sweep, record the chosen probe pose, then reveal the matching CTA to check whether the opening and proximal artery are in-plane. A paired clinical Doppler acquisition would support a separate comparison of image appearance and velocity.

The separate valve example pairs acquired porcine CT with simulated colour Doppler.

![Open porcine aortic valve on acquired CT alongside the simulated colour Doppler view.](media/porcine-open.png)

## Technologies used

- **Anatomy and probe.** 3D Slicer, Qt and VTK link the probe, CT plane and 3D landmarks. TotalSegmentator and nnU-Net supply the chest bone masks used for attenuation. [TotalSegmentator](https://github.com/wasserth/TotalSegmentator) · [nnU-Net](https://github.com/MIC-DKFZ/nnUNet)
- **Echo and flow.** NumPy and SciPy generate the synthetic echo. The two-patient comparison projects an illustrative velocity along the ultrasound beam. The three case 0066 clips below use an archived rigid-wall SimVascular flow solution sampled with VTK. A separate C++/OpenMP experiment estimates Doppler shift from repeated pulses. [Case 0066 and flow solution](https://doi.org/10.25740/dh173bw0673)
- **Valve motion.** The porcine clip uses SimpleITK for CT geometry, PyTorch for tracking chamber surfaces across ten acquired phases and VTK for display. A prescribed waveform supplies the Doppler colour.

# Illustrations

## Tilt the probe or slide across bone

Start with the mint vessel outline on the lower-left CTA. During the tilt it leaves the slice. During the slide it stays visible while the lower-right echo darkens. The Slicer controls show which movement and patient you are watching.

<video controls muted playsinline preload="none" aria-label="Probe tilt and chest bone shadow on two coronary CTs" poster="media/coronary-origins.jpg" src="media/coronary-origins.mp4" style="max-width:100%;width:800px"></video>

[Open video · 24 s](media/coronary-origins.mp4)

## Follow the LAD along its length

Watch the pale green vessel outline on the acquired CTA at left. As the probe sweeps, a longer section of the left anterior descending artery enters the plane. The fan at right shows the simulated Doppler signal from that same plane.

![Slicer scene showing the LAD on coronary CTA and the colour along the virtual beam.](media/coronary-window.png)

<video controls muted playsinline preload="none" aria-label="Follow the LAD along its length" poster="media/lad-sweep.jpg" src="media/lad-sweep.mp4" style="max-width:100%;width:800px"></video>

[Open video · 6 s](media/lad-sweep.mp4)

## Where does the colour at the coronary opening come from?

The probe angle and gain stay fixed. Watch the colour near the opening as the simulation switches from coronary flow alone to combined coronary and aortic flow, then to aortic flow alone.

<video controls muted playsinline preload="none" aria-label="Where does the colour at the coronary opening come from?" poster="media/colour-at-coronary-origin.jpg" src="media/colour-at-coronary-origin.mp4" style="max-width:100%;width:800px"></video>

[Open video · 9 s](media/colour-at-coronary-origin.mp4)

## Slide behind a rib and recover the left main view

The flow phase stays fixed while the probe slides. Compare the clear view of the left main coronary artery with the shadow behind the fifth rib, then watch the signal recover on return.

<video controls muted playsinline preload="none" aria-label="Slide behind a rib and recover the left main view" poster="media/left-main-rib-shadow.jpg" src="media/left-main-rib-shadow.mp4" style="max-width:100%;width:800px"></video>

[Open video · 10 s](media/left-main-rib-shadow.mp4)

## Sweep across the porcine aortic valve

Watch the leaflets open and close through ten acquired porcine CT phases. The lower panes pair the CT slice with synthetic echo and simulated colour Doppler. This clip shows the motion of the scanned valve.

<video controls muted playsinline preload="none" aria-label="Sweep across the porcine aortic valve" poster="media/porcine-open.png" src="media/valve-sweep.mp4" style="max-width:100%;width:800px"></video>

[Open video · 18 s](media/valve-sweep.mp4)

# Background and References

- [Stanford Vascular Model Repository, coronary case and simulated flow](https://doi.org/10.25740/dh173bw0673)
- [Stanford Vascular Model Repository, coronary case 0073](https://doi.org/10.25740/bh903zh5040)
- [Øyvind Nordbø et al., A Heart for Pigs, version 2](https://doi.org/10.25452/figshare.plus.30398977.v2)
- [3D Slicer Sequences](https://slicer.readthedocs.io/en/latest/user_guide/modules/sequences.html)

Porcine CT by Øyvind Nordbø et al., *A Heart for Pigs*, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The CT was reformatted, segmented and paired with simulated ultrasound. The two-patient recording and its still use Vascular Model Repository cases 0066 and 0073. The other coronary still and three clips use case 0066 and its archived flow simulation. The VMR acknowledges support from the US National Library of Medicine and the National Heart, Lung, and Blood Institute. [Source copyright notice](README-COPYRIGHT).
