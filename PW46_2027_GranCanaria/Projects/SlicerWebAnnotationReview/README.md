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

**If you could check only three places in a vessel segmentation, where would you look first?** We are building two tools in SlicerWeb. The **anatomical atlas** lets you explore how structures and branches fit together. The **Anatomy Review workspace** lets you inspect a draft, try a correction and keep the original. We are testing whether patterns learned from other patients can help reviewers find missing vessels.

## Objective

Find more genuine errors in the same review time without introducing new false connections. Bring a hard case, a segmentation method or an annotation rule. Help us choose what the reviewer should see first.

## Approach and Plan

1. **Choose a review task.** Trace a vessel from its parent to its tip. Mark a missing branch, a false join or a disconnected fragment. Define when the image is too ambiguous to decide.
2. **Compare two workflows.** Review matched cases in a balanced order, with and without suggestions. Use the source slices to accept, reject or defer each proposed edit. Have a second reviewer check the changes independently.
3. **Measure the difference.** Count confirmed errors found in the first three checks, paths restored from fork to tip, new false connections and minutes spent. Compare the same detector with and without atlas information.

## Progress and Next Steps

**Where should we look?** In Atlas XXXIX we trained separate lung and brain detectors. The visual atlas is for exploration. The detector uses a separate statistical atlas built from donor branches. It compares local direction, position and vessel shape. A likely branch still needs evidence in the patient's scan.

**Lung CT.** On a repeated benchmark of 143 held-out scans, we allowed three suggestions per scan. Of 243 missing branches, the local detector located **12** and restored **10** complete paths. With anatomical training and donor information, it located **9** and restored **6**. We counted a location when the suggestion started within 4 mm of the right artery or vein fork. A full repair had to reconnect the fork to the tip and follow the missing branch.

**Why the ranking matters.** Checking all candidate routes against the reference revealed that 144 of the 243 branches had a viable route. After choosing one route per location, 127 still had a viable option. Most fell outside the first three suggestions. Can we show the right branch earlier without creating shortcuts?

**Brain MR angiography.** Only one missing branch in 21 original drafts met our strict definition. We also hid 88 branches in 24 separate scans. The search contained a viable route for 17. In a separate transfer experiment, both versions of the detector restored zero within three suggestions. We need more independently traced examples of naturally missed branches.

**Join the review.** Which findings deserve a second look? How should we handle a branch that leaves the scan? We keep uncertain pieces visible. The experiments have yet to demonstrate that anatomical guidance makes editing safer or faster.

## Technologies used

- **Atlas V.** We used Blender MCP to inspect source anatomy and Blender to build the editable model. CT data from 60 studies guided the shapes of 114 structures. The reference combines 3,078 surfaces in 26 layers, with binary label maps for 1,666 structures. Some layers are modeled estimates.
- **Anatomy Review.** SlicerWeb displays the scan and runs the review interface. Local GPU services support whole-scan or targeted segmentation. We have tested Qwen3-VL for scan context, TotalSegmentator and MONAI Auto3DSeg for drafts, nnInteractive and its agent for interactive work, and MedGemma 2 for narrowly defined review questions. The reviewer can reject a change, accept a copy or continue in Segment Editor.
- **Vessel review.** We compared alternative paths on TotalSegmentator lung drafts and VesSynth cerebral drafts. Coloured traces illustrate connectivity. They do not measure blood flow. The vascular reviewer is an experimental prototype.
- **Future integration.** We welcome collaborators interested in shared review history through MONAI Label and a second viewer through SlicerLive.

# Illustrations

## Anatomical atlas · Explore the reference

**1 · From the body to the heart.** Peel back muscle, fascia and bone to see how the heart sits inside the chest.

![Atlas V in SlicerWeb reveals successive layers from the muscles to the heart.](media/atlas-layers.gif)

[Watch the Atlas V tour](media/atlas-v.mp4) · [See a vertebra as a surface and a label map](media/atlas-vertebra.mp4)

**2 · Inspect the coronary tree.** Rotate a detailed human left coronary cast to see how smaller vessels branch off the main arteries.

![The human left coronary arterial cast rotates in SlicerWeb.](media/coronary-tree.gif)

**3 · Follow one branch.** Watch the yellow route run through a single connected path. It illustrates continuity in the reference.

![One route through the coronary cast appears in yellow against the surrounding branches.](media/trace-branch.gif)

## Anatomy Review · Work on a patient scan

**4 · Create a draft.** Start with a clean abdominal CT, review the scan description and select the left kidney. MONAI Auto3DSeg creates the initial outline.

![Anatomy Review in SlicerWeb moves from a clean CT to a left kidney draft.](media/scan-to-draft.gif)

**5 · Compare edits.** Inspect an nnInteractive suggestion, limit the change to a small region and open a copy in Segment Editor. The original stays available.

![A reviewer compares the original with full and local edits, then opens a copy in Segment Editor.](media/handoff.gif)

[Watch the 30-second review](media/anatomy-review.mp4)

**6 · Check a missing vein.** The top row shows CT and volume rendering. Below, compare the TotalSegmentator draft on the left with the proposal on the right. Yellow marks the site. Green marks the proposed extension. The moving lines illustrate continuity.

![Four linked SlicerWeb views show a missing pulmonary vein and a gap beside two proposed edits.](media/vessel-review.gif)

This selected demonstration comes from outside the benchmark. The vein ranked **tenth** in the detector's list. A reviewer limited to three checks would have missed it.

## A question for participants · What should the segmentation include?


![The same prediction scored against kidney tissue alone and against tissue plus the mass. Full-volume Dice is 50.89% and 95.38% respectively.](media/renal-definition.jpg)

[Inspect the comparison at full size](media/renal-definition.jpg). On this separate CT, the nnInteractive edit **reduced** 3D overlap from 62.45% to 50.89% for kidney tissue alone. It **increased** overlap from 75.25% to 95.38% when the mass counted. Both scores use the same prediction across both kidneys. The crop shows where the rules differ.

# Background and References

- The two coronary clips use the [Schwarz et al. human coronary cast](https://doi.org/10.34894/XYF65X), released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). We rendered the cast in SlicerWeb and highlighted one route.
- The four-pane clip uses a cropped, resampled and windowed CT from [Armato et al., LIDC-IDRI, The Cancer Imaging Archive](https://doi.org/10.7937/K9/TCIA.2015.LO9QL9SX) under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The masks show a prediction and proposed edits. We shortened the SlicerWeb recordings for these GIFs.
- We used [LIDC-IDRI](https://www.cancerimagingarchive.net/collection/lidc-idri/) with assisted AirRC v6 artery and vein labels, and the cropped [TopCoW 2024](https://topcow24.grand-challenge.org/) arterial region. Controlled tests used [TubeTK MRI-Normals](https://data.kitware.com/#folder/5fc696de50a41e3d197cccc4) with [converted annotations](https://github.com/EllisLyu/TubeTK-Dateset-Annotation) and [IXI](https://brain-development.org/ixi-dataset/) with [released vessel masks](https://zenodo.org/records/17393202).

- [SlicerWeb](https://github.com/Slicer/SlicerWeb) · [Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html) · [MONAI Label](https://github.com/Project-MONAI/MONAILabel) · [SlicerLive](https://github.com/pieper/SlicerLive)
- [MONAI Auto3DSeg in Slicer](https://github.com/lassoan/SlicerMONAIAuto3DSeg) · [TotalSegmentator](https://github.com/wasserth/TotalSegmentator) · [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive) · [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent) · [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) · [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma)
- Atlas V draws on [Blender](https://www.blender.org/), [Z-Anatomy](https://www.z-anatomy.com/), BodyParts3D from the Database Center for Life Science, [TotalSegmentator CT v3](https://doi.org/10.5281/zenodo.22688904), anatomical literature and the [NLM Visible Human Project](https://www.nlm.nih.gov/research/visible/visible_human.html). See [atlas adaptations and source credits](media/atlas-credits.txt).
- The review film uses [Landman et al., BCV](https://www.synapse.org/Synapse:syn3193805/wiki/89480) CT 0006 via [Xu et al., CADS](https://doi.org/10.1038/s41467-026-78732-1) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The scan interpretation was cached. We enlarged the SlicerWeb controls, added captions and shortened processing waits.
- The comparison uses a cropped and windowed [Akin et al., TCGA-KIRC](https://doi.org/10.7937/K9/TCIA.2016.V6PBVTDR) scan from TCIA under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), with overlays from [de Boer et al., RCC-AID](https://doi.org/10.59275/j.melba.2026-2dg2) via the [NCI Imaging Data Commons](https://doi.org/10.5281/zenodo.22284133) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These results are based in part on data generated by [The Cancer Genome Atlas Research Network](https://www.cancer.gov/tcga).

These research demonstrations use public data. The examples illustrate workflow decisions and do not establish clinical performance.
