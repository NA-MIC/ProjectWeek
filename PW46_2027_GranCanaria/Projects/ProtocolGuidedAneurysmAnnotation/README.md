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

The Slicer prototype displays a public angiogram with the supplied sac and parent artery labels. It also shows simulated flow through that lumen. Our earlier aortic CT experiments gave mixed results when we used text to guide the boundary edit.

**Which location should a reader review first?** Before outlining the neck, a reader has to find the aneurysm. We developed a ranking on 110 public Lausanne MR angiograms. On 39 other scans, reordering suggestions brought one additional marked location into the first two suggestions per scan, from 13 to 14 of 22. Both full lists matched 15 locations.

**Could we recover a discarded point?** Six of the seven misses had a nearby candidate before filtering. We used these examples to develop four checks based on vessel shape, MRI signal and nearby suggestions. Replaying the same 39 scans recovered four of the six and kept all 15 earlier matches. Unmatched suggestions fell from 75 to 72. These are development results.

Two of the four recovered points fell inside their marks. The other two counted under our 1 mm allowance. We match each suggestion to at most one published location and count each location once. A point qualifies if it lies inside the mask or within 1 mm of a labelled voxel centre.

**What happened on new scans?** We fixed the rules and tested 23 different subjects from the same dataset. No list changed. Both versions found two of three marked locations and raised 38 alerts on the 20 controls. With only three marked scans, we cannot establish a detection benefit. A separate check after scoring recovered the miss by lowering the cutoff, at the cost of one extra alert on a control.

**For Project Week.** Ask two readers to apply each written neck rule to one public case. Compare their widths in millimetres and check that the adjacent branch stays open. The paired measurements and independent review are still pending.

## Technologies used

- **Source images and labels.** pynrrd reads the public MR angiogram and pydicom writes a derived DICOM series, preserving voxel values and orientation. Slicer’s DICOM module imports the scan. Its Segmentation and Segment Editor tools display and edit the supplied sac and parent-artery labels against the original anatomy. [pydicom](https://pydicom.github.io/) · [Slicer Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html)
- **Reviewing locations.** We used the [public detector and its subject splits](https://github.com/connectomicslab/Aneurysm_Detection) with our own candidate ranking. The paired views in 3D Slicer use the same vessel segmentation. The published location marks appear only during evaluation and review.
- **Text-guided drafting.** In the earlier aortic CT experiment, an OpenAI GPT model interpreted the written instruction and the nnInteractive Agent placed spatial prompts. nnInteractive produced a 3D candidate. The aneurysm module can hand the selected scan to that agent. The comparison of two written aneurysm-neck rules still needs independent expert outlines. [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent)
- **Geometry and flow.** For the existing flow example, PyVista and VTK clip and prepare the vessel surface, and TetGen fills the lumen with a tetrahedral mesh. SlicerSimVascular writes the case inputs. A Docker container runs svMultiPhysics with prescribed flow conditions, and Slicer displays velocity, pressure and wall shear. The neck-width experiment can be performed directly on the reviewed masks. [PyVista](https://docs.pyvista.org/) · [SlicerSimVascular](https://github.com/SimVascular/SlicerSimVascular) · [svMultiPhysics](https://github.com/SimVascular/svMultiPhysics)

# Illustrations

### When a nearby suggestion helps

![Four Slicer views of an earlier MRI. The revised suggestion moves closer to the reference but stays just outside it.](media/phase19-recovery.gif)

In the upper left, the original point is orange, the revised point is mint and the reference outline is gold. The nearest marked voxel is 1.70 mm from the first suggestion and 0.58 mm from the revised one. The vessel surface stays fixed. [Open the animation](media/phase19-recovery.gif).

### When the filter removes the right point

![Four Slicer views of the new missed case. The pink point inside the gold outline was removed before review.](media/phase19-filter-miss.png)

On this new scan, the filter kept the orange point and dropped the pink one inside the mark. The pink point was visible only during the audit. The score of 0.037 fell just below the 0.040 cutoff. The score ranks suggestions. It does not estimate rupture risk. [Inspect the full-size image](media/phase19-filter-miss.png).

### Anatomy and review order

![Public MR angiogram in 3D Slicer. The supplied mask separates the aneurysm sac (orange) and parent artery (blue).](media/aneurysm-anatomy.png)

Public MR angiogram in 3D Slicer. The supplied mask separates the aneurysm sac (orange) and parent artery (blue).

<video controls muted playsinline preload="metadata" aria-label="Inspect the sac and parent vessel on the source scan" style="max-width:100%;width:800px" src="media/scan-and-anatomy.mp4"></video>

[Inspect the sac and parent vessel on the source scan (MP4)](media/scan-and-anatomy.mp4). The clip introduces the source scan and labelled anatomy used in the existing Slicer prototype. The two protocol-specific outlines are the proposed next step.

![Slicer comparison of two alerts on a public MR angiogram. The matching location moves from second to first in the review order.](media/aneurysm-review-order.png)

A Lausanne development example with both ranking and point movement enabled. In the upper left, orange shows the original suggestion and mint shows the revised point. Gold outlines the published location. Compare the review order in the upper right and lower left. The lower right shows the reference in 3D.

# Background and References

- [Lausanne TOF-MRA Aneurysm Cohort, OpenNeuro ds003949](https://github.com/OpenNeuroDatasets/ds003949) and [Di Noto et al., Neuroinformatics (2022)](https://doi.org/10.1007/s12021-022-09597-0)
- [Royal Brisbane intracranial aneurysm dataset, OpenNeuro ds005096](https://openneuro.org/datasets/ds005096/versions/1.0.3) and [de Nys et al., dataset paper](https://doi.org/10.1038/s41597-024-03397-8)
- [Slicer Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html) and [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive)

The anatomy image and video use the Brisbane scan and supplied segmentations from de Nys et al. The four-pane images and animation use Lausanne scans and location marks from Di Noto et al. Both datasets are [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Slicer displays derived surfaces, reformatted images and review markers.
