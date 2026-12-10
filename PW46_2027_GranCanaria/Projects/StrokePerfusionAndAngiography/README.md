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
---

# Project Description

When a brain artery reopens after stroke treatment, which tissue goes on to show injury? A reviewer can ask that question at one anatomical location in 3D Slicer, moving from admission CT perfusion and CT angiography to follow-up diffusion MRI. Catheter angiograms, when available, add a before-and-after view of contrast passing through the treated artery.

## Objective

Let a second reviewer compare a threshold outline, a continuous injury estimate and the later MRI lesion on two public cases. Record one region of agreement and one of disagreement, with the acquired imaging coverage visible.

## Approach and Plan

1. Select a region in the scanned perfusion slab and a comparison region on the opposite side. Play the measured contrast series and inspect both curves.
2. Use CTA to locate the arterial territory. For a case with catheter angiograms, scrub the original projections before and after treatment. Keep each acquisition time visible.
3. Reveal the registered MRI last. Check the alignment at the lesion and measure overlap only where both acquisitions cover the same anatomy.

## Progress and Next Steps

The prototype displays CT contrast curves, CTA anatomy, an experimental tissue-injury score and a follow-up lesion outline in Slicer. In a public-data pilot, a continuous model ranked injured tissue better than a single flow threshold but estimated lesion volume less accurately. This makes both the threshold and the MRI useful comparators. The public film below uses acquired CT perfusion and a separately rendered model overlay. The catheter projection review is a separate capability.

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
