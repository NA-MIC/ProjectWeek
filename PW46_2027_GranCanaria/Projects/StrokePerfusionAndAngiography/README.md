---
layout: pw46-project
permalink: /:path/
project_title: Stroke perfusion and angiography in 3D Slicer
category: Quantification and Computation
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
  - name: Dr. Ken Butcher
    affiliation: University of New South Wales
    country: Australia
---

# Project Description

Which parts of the brain that received contrast late on admission show injury on follow-up MRI? Stroke Fate lets a reviewer pick a location in 3D Slicer, inspect the measured CT perfusion (CTP) curve and compare it with the opposite side. CT angiography (CTA) shows the nearby arteries. The reviewer can then reveal the registered MRI and see whether the location falls inside the lesion.

A second question concerns the vessels. If a simulated angiogram fills in two waves, how much depends on the extracted vessel connections and how much depends on how the simulation moves the dye?

## Objective

Have a second reviewer work through two public ISLES’24 cases. For each case, record one region where an admission estimate agrees with the later MRI and one where it disagrees. Record when coverage, motion or a weak contrast signal prevents a comparison.

## Approach and Plan

1. Pick tissue inside the scanned region. Read the estimated delay (Tmax, seconds) and relative cerebral blood flow (rCBF, percent) alongside the measured curve. Inspect the reference artery and the timing of each section of the scan.
2. Compare the outlines for Tmax above 6 seconds and rCBF below 30% with the continuous injury score. Reveal the later MRI last. Check alignment and measure overlap only where both scans provide usable data.
3. Trace a CTA branch back to the source slices. Review proposed connections in multiple planes. Compare the same tree before and after the proposed joins, keeping the injection and transport settings fixed. Then change those settings with the tree held fixed.
4. Where available, play the acquired catheter angiograms separately. Record which branches are visible in each projection. Compare timing only when the acquisition times are known.

## Progress and Next Steps

**What the scans show.** Stroke Fate links tissue selection, contrast playback, delay, relative flow and follow-up MRI. The public video below shows measured contrast enhancement inside a CTA vessel mask. The coloured tissue overlay is a model estimate. The scanned region can miss part of a lesion or the site of a blockage.

**What the estimates tell us.** In 12 public ISLES’24 cases, each held out in turn, the model combining perfusion maps and curves ranked later injury better than the 30% flow cutoff (mean average precision 0.169 versus 0.077). Its mean absolute error in lesion volume was larger (38.3 versus 25.6 mL). In a separate 86-patient analysis, adding time to artery reopening showed no clear improvement. Reopening time only approximates when blood reached the tissue again.

**What the simulations tell us.** On 5,935 usable held-out synthetic curves, a weighted fit reduced mean absolute delay error from 2.18 to 1.12 seconds. It also missed more delays above six seconds, so we kept the existing default. We also compared the same CTA vessel tree before and after adding proposed connections. Both versions produced a second wave when simulated dye could travel in either direction. The late wave depended on a narrow connection already present in both trees. Its continuity remains uncertain on the source scan. A pressure-driven model with mixing at the neck inlets produced one peak in each tree. Several assumptions changed together, so the simulation cannot identify a single cause or establish actual blood flow.

**Next steps.** Review weak signals and scan edges before filtering out small regions. Check whether averaging nearby curves recovers usable measurements without hiding small defects. Check spatial overlap alongside total volume. For angiography, verify narrow connections on the original CTA, then repeat the comparison with a fixed injection site and explicit rules for disconnected branches. The research prototype has no clinical validation.

## Technologies used

- **Scan alignment.** NiBabel reads NIfTI coordinates. [SimpleITK](https://simpleitk.org/) aligns the follow-up MRI to the admission scan and applies the same transform to its lesion outline.
- **Perfusion.** NumPy and SciPy estimate tissue response using a reference artery. The time to its peak gives Tmax. Its height relative to reference tissue gives a flow estimate. Supplied RAPID outlines provide a comparison for delayed tissue. Follow-up MRI supplies the lesion reference.
- **Injury estimate.** A [scikit-learn logistic regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) combines perfusion features. Evaluation separates patients used for fitting from those used for testing.
- **Vessel review.** scikit-image extracts centrelines. SciPy traces connected paths and simulates dye transport. Slicer, Qt and VTK link the 3D tree to source slices. [Slicer Sequences](https://slicer.readthedocs.io/en/latest/user_guide/modules/sequences.html) supports frame-by-frame review. The vessel comparisons use precomputed results.

# Illustrations

![Two tissue regions on the admission CT, their enhancement curves and the surrounding vessels in Slicer.](media/stroke-review.png)

Two tissue regions on the admission CT, their enhancement curves and the surrounding vessels in Slicer.

<video controls muted playsinline preload="metadata" aria-label="Compare acquired contrast filling with the injury estimate" style="max-width:100%;width:800px" src="media/contrast-filling.mp4"></video>

[Compare acquired contrast filling with the injury estimate (MP4)](media/contrast-filling.mp4). The animation shows two ISLES’24 cases. The contrast signal comes from the scan. The coloured injury estimate comes from the model.

![Six aligned views on a second ISLES’24 case compare the threshold and experimental estimates with the later lesion outline.](media/stroke-comparison.png)

Six aligned views on a second ISLES’24 case compare the threshold and experimental estimates with the later lesion outline.

# Background and References

- [Riedel et al., ISLES’24 imaging data and reuse terms](https://zenodo.org/records/17652035)
- [ISLES’24 dataset paper](https://doi.org/10.1148/ryai.250603) and [de la Rosa et al., challenge description](https://arxiv.org/abs/2408.10966)
- [TopCoW Circle of Willis annotations](https://arxiv.org/abs/2312.17670)
- [3D Slicer Sequences](https://slicer.readthedocs.io/en/latest/user_guide/modules/sequences.html)

The screenshots and animation adapt ISLES’24 images with image registration, overlays, curves and display windowing. Adapted media retain [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
