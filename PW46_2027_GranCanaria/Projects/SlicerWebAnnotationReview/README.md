---
layout: pw46-project
permalink: /:path/
project_title: Anatomy-aware AI-assisted segmentation and review in SlicerWeb
category: Cloud / Web
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
  - name: Andras Lasso
    affiliation: Queen’s University
    country: Canada
---

# Project Description

**Which vessel would you reconnect, and which would you leave alone?** On a chest CT, a small gap might interrupt a real vein. Joining it to the nearest bright structure could create a false connection to an artery. We want to learn when a suggestion makes this decision easier for a reviewer.

In **Anatomy Review**, a reviewer can inspect a segmentation in SlicerWeb, try a change on a copy and keep the original. **Atlas V** provides a whole-body reference. In a separate vascular experiment (Atlas XXXVIII), we trained small models to compare possible routes using the scan and branching patterns learned from other patients. A four-pane SlicerWeb view shows the scan, volume rendering, original segmentation and proposed edit together.

## Objective

Can a reviewer find and correct more clinically meaningful errors in the same amount of time? We aim to leave Project Week with one reproducible review task, a comparison with ordinary editing and a decision about which suggestions to keep.

## Approach and Plan

1. **Inspect a difficult case.** Choose a public scan, trace a vessel from its parent to its tip and mark a gap, a false join or an uncertain fragment. Bring a different task if you have a clear rule for what belongs in the segmentation.
2. **Compare decisions.** Review matched cases with and without suggestions. Rotate the two vessel views together, inspect the source slices and choose to reconnect, reject or defer. A second reviewer will check the edits independently.
3. **Measure the trade-off.** Record review time, restored paths, new false connections and missed errors. Test whether anatomical guidance changes the decision when the candidate routes stay the same.

## Progress and Next Steps

**Lung CT.** In a repeated benchmark on 143 held-out scans, we allowed three suggestions per scan. A warning flags a possible connection between vessels that should stay separate. The earlier ranking (Atlas XXXVII) restored 10 of 243 missing branches from fork to tip and triggered 13 possible shortcut warnings. The new ranking restored 6 and triggered 6 warnings. With the same training locations, teaching anatomy increased recoveries from 4 to 6. Consulting the atlas again at review still yielded 6. These small differences do not establish an atlas benefit.

**Brain MR angiography.** In a separate test, we deliberately hid 88 branches in 24 scans. The expanded search found a viable route for 17, up from 1. None reached the first three suggestions per scan. In 21 original MR drafts only one missing branch met our strict test, so we need more independently traced cases.

**Disconnected pieces.** In a separate review of small gaps, the reference supported both ends and every new voxel in 82 of 133 proposed lung links and 5 of 7 brain links. Missing labels can also explain a disagreement. We left disputed fragments in place.

**What participants can change.** Help us decide which disconnected pieces deserve review, when a scan ends too early to judge and what would make an edit trustworthy. The original masks remain intact. We have yet to show that suggestions save clinicians time.

**Earlier kidney pilot.** In a ten-case subset of 29 public CTs, nnInteractive improved overlap in every case, yet boundary agreement within 3 mm worsened in four. MedGemma 2 changed its choice in 24 of 34 comparisons after the two outlines swapped positions. The examples below illustrate why the target definition matters.

## Technologies used

- **Atlas V.** We used Blender MCP to inspect source anatomy and Blender to build the editable model. CT data from 60 studies guided the shapes of 114 structures. The reference combines 3,078 surfaces in 26 layers, with binary label maps for 1,666 structures. Some layers are modeled estimates.
- **Anatomy Review.** SlicerWeb displays the scan and runs the review interface. Local GPU services support whole-scan or targeted segmentation. We have tested Qwen3-VL for scan context, TotalSegmentator and MONAI Auto3DSeg for drafts, nnInteractive and its agent for interactive work, and MedGemma 2 for narrowly defined review questions. The reviewer can reject a change, accept a copy or continue in Segment Editor.
- **Vessel review.** We compared alternative paths on TotalSegmentator lung drafts and VesSynth cerebral drafts. Coloured traces illustrate connectivity. They do not measure blood flow. The vascular reviewer is an experimental prototype.
- **Future integration.** We welcome collaborators interested in shared review history through MONAI Label and a second viewer through SlicerLive.

# Illustrations

## 1. Explore Atlas V

<video controls muted playsinline preload="metadata" aria-label="Atlas V in SlicerWeb, from the whole body to the heart and abdomen" style="max-width:100%;width:800px" poster="media/atlas-v.jpg" src="media/atlas-v.mp4"></video>

[Watch the atlas tour (24 seconds)](media/atlas-v.mp4). Move through muscle, fascia and ribs to see how the heart, vessels and abdominal organs fit together.

## 2. From a surface to a label map

<video controls muted playsinline loop preload="metadata" aria-label="Isolate the third lumbar vertebra and inspect its label map in three planes" style="max-width:100%;width:800px" poster="media/atlas-vertebra.jpg" src="media/atlas-vertebra.mp4"></video>

[Inspect L3 (10-second loop)](media/atlas-vertebra.mp4). The three outlines are slices through the atlas mask of the same vertebra. They show reference anatomy before any patient fitting.

## 3. Review one correction

<video controls muted playsinline preload="metadata" aria-label="Create a left kidney draft, compare the original and two proposed edits, then open a copy in Segment Editor" style="max-width:100%;width:800px" poster="media/anatomy-review.jpg" src="media/anatomy-review.mp4"></video>

[Follow the reviewer (30 seconds)](media/anatomy-review.mp4). MONAI Auto3DSeg creates the first mask on a clean CT. nnInteractive suggests places to check. Pause at 25 seconds to compare the original, the full edit and the edit restricted to 15 mm around a point. Which would you keep?

## 4. What exactly should the segmentation include?

![The same prediction scored against kidney tissue alone and against tissue plus the mass. Full-volume Dice is 50.89% and 95.38% respectively.](media/renal-definition.jpg)

[Inspect the comparison at full size](media/renal-definition.jpg). On this separate CT, the nnInteractive edit **reduced** 3D overlap from 62.45% to 50.89% for kidney tissue alone. It **increased** overlap from 75.25% to 95.38% when the mass counted. Both scores use the same prediction across both kidneys. The crop shows where the rules differ.

# Background and References

- We used [LIDC-IDRI](https://www.cancerimagingarchive.net/collection/lidc-idri/) with assisted AirRC v6 artery and vein labels, and the cropped [TopCoW 2024](https://topcow24.grand-challenge.org/) arterial region. Controlled tests used [TubeTK MRI-Normals](https://data.kitware.com/#folder/5fc696de50a41e3d197cccc4) with [converted annotations](https://github.com/EllisLyu/TubeTK-Dateset-Annotation) and [IXI](https://brain-development.org/ixi-dataset/) with [released vessel masks](https://zenodo.org/records/17393202).

- [SlicerWeb](https://github.com/Slicer/SlicerWeb) · [Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html) · [MONAI Label](https://github.com/Project-MONAI/MONAILabel) · [SlicerLive](https://github.com/pieper/SlicerLive)
- [MONAI Auto3DSeg in Slicer](https://github.com/lassoan/SlicerMONAIAuto3DSeg) · [TotalSegmentator](https://github.com/wasserth/TotalSegmentator) · [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive) · [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent) · [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) · [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma)
- Atlas V draws on [Blender](https://www.blender.org/), [Z-Anatomy](https://www.z-anatomy.com/), BodyParts3D from the Database Center for Life Science, [TotalSegmentator CT v3](https://doi.org/10.5281/zenodo.22688904), anatomical literature and the [NLM Visible Human Project](https://www.nlm.nih.gov/research/visible/visible_human.html). See [atlas adaptations and source credits](media/atlas-credits.txt).
- The review film uses [Landman et al., BCV](https://www.synapse.org/Synapse:syn3193805/wiki/89480) CT 0006 via [Xu et al., CADS](https://doi.org/10.1038/s41467-026-78732-1) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The scan interpretation was cached. We enlarged the SlicerWeb controls, added captions and shortened processing waits.
- The comparison uses a cropped and windowed [Akin et al., TCGA-KIRC](https://doi.org/10.7937/K9/TCIA.2016.V6PBVTDR) scan from TCIA under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), with overlays from [de Boer et al., RCC-AID](https://doi.org/10.59275/j.melba.2026-2dg2) via the [NCI Imaging Data Commons](https://doi.org/10.5281/zenodo.22284133) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These results are based in part on data generated by [The Cancer Genome Atlas Research Network](https://www.cancer.gov/tcga).

These research demonstrations use public data. The examples illustrate workflow decisions and do not establish clinical performance.
