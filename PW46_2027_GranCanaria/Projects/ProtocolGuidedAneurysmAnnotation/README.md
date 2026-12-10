---
layout: pw46-project
permalink: /:path/
project_title: Protocol-guided aneurysm annotation
category: Segmentation / Classification / Landmarking
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
---

# Project Description

Where does an aneurysm sac end and its parent artery begin? Two readers can follow different neck conventions on the same scan and obtain different widths. The aim is to make the written boundary rule visible alongside the mask, so a second reader can reproduce the measurement and check that a nearby branch survives the edit.

## Objective

Compare two explicit neck definitions on one angiogram while holding the scan, starting mask and measurement method fixed. Save both reviewed boundaries and report the change in neck width in millimetres.

## Approach and Plan

1. Write down what each neck rule includes, where it stops and which adjacent branch must stay connected. Use one source mask and retain a separate candidate for each rule.
2. Inspect the first slice on which the candidates diverge. Let the reviewer correct each draft in Slicer and compare it with an independent outline drawn under the same rule.
3. Measure neck width and check branch continuity. Use a synthetic tight vessel bend to test whether the check detects a false connection as well as an accidental branch cut.

## Progress and Next Steps

A native Slicer prototype already displays a public time-of-flight MR angiogram, its supplied sac and artery labels, and simulated flow on the segmented lumen. Earlier text-guided boundary tests on aortic CT gave mixed results. The paired aneurysm-neck annotation and independent expert comparisons are the proposed Project Week experiment.

## Technologies used

- **Source images and labels.** pynrrd reads the public MR angiogram and pydicom writes a derived DICOM series, preserving voxel values and orientation. Slicer’s DICOM module imports the scan. Its Segmentation and Segment Editor tools display and edit the supplied sac and parent-artery labels against the original anatomy. [pydicom](https://pydicom.github.io/) · [Slicer Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html)
- **Text-guided drafting.** In the earlier aortic CT experiment, an OpenAI GPT model interpreted the written instruction and the nnInteractive Agent placed spatial prompts. nnInteractive produced a 3D candidate. The aneurysm module can hand the selected scan to that agent. The comparison of two written aneurysm-neck rules still needs independent expert outlines. [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent)
- **Geometry and flow.** For the existing flow example, PyVista and VTK clip and prepare the vessel surface, and TetGen fills the lumen with a tetrahedral mesh. SlicerSimVascular writes the case inputs. A Docker container runs svMultiPhysics with prescribed flow conditions, and Slicer displays velocity, pressure and wall shear. The neck-width experiment can be performed directly on the reviewed masks. [PyVista](https://docs.pyvista.org/) · [SlicerSimVascular](https://github.com/SimVascular/SlicerSimVascular) · [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics)

# Illustrations

![Public MR angiogram in 3D Slicer. The supplied mask separates the aneurysm sac (orange) and parent artery (blue).](media/aneurysm-anatomy.png)

Public MR angiogram in 3D Slicer. The supplied mask separates the aneurysm sac (orange) and parent artery (blue).

<video controls muted playsinline preload="metadata" aria-label="Inspect the sac and parent vessel on the source scan" style="max-width:100%;width:800px" src="media/scan-and-anatomy.mp4"></video>

[Inspect the sac and parent vessel on the source scan (MP4)](media/scan-and-anatomy.mp4). The clip introduces the source scan and labelled anatomy used in the existing Slicer prototype. The two protocol-specific outlines are the proposed next step.

# Background and References

- [Royal Brisbane intracranial aneurysm dataset, OpenNeuro ds005096](https://openneuro.org/datasets/ds005096/versions/1.0.3) and [de Nys et al., dataset paper](https://doi.org/10.1038/s41597-024-03397-8)
- [Slicer Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html) and [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive)

Images and supplied segmentations from de Nys et al., OpenNeuro ds005096 v1.0.3 ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)). Slicer screenshots and the clip show reformatted images and coloured surfaces.
