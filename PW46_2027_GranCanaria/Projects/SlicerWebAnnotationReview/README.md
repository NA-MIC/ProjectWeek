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

**Where would a second look help?** A missing artery branch can be easy to overlook. A kidney mass raises a different question. Should the outline include it? A useful review tool has to respect both the patient’s anatomy and the task.

We have two working prototypes in SlicerWeb. **Atlas V** lets us explore anatomy in 3D and as cross-sections. **Anatomy Review** lets a reviewer inspect an AI draft on a patient scan, compare possible edits and keep the original. Help us choose a case where seeing the expected anatomy alongside the patient might change a reviewer’s decision.

## Objective

Can we help a reviewer find a meaningful error faster while preserving the quality of the final segmentation? By the end of Project Week we aim to share one reproducible review task, a comparison with ordinary editing and a decision about what to build next.

## Approach and Plan

1. **Choose a difficult case together.** Bring a public example and a one-sentence rule for what to include. Possibilities include a renal mass, a cerebral artery branch in the ROAR aneurysm project or two touching bowel loops.
2. **Change one thing at a time.** Start from the same draft. Compare manual review with a suggested correction. Then test whether a written instruction, an atlas view or a small error-detection model helps the reviewer find the right place. Allow the reviewer to make no change.
3. **Measure the trade-off.** Record review time, missed errors and unnecessary edits. Have a second reviewer check the result. Match the measure to the task, such as boundary agreement for a mass or branch continuity for a vessel.

## Progress and Next Steps

In a development pilot with 29 public CTs, we tested several ways to propose and review edits. On a ten-case subset, full nnInteractive edits improved kidney overlap in every case (mean Dice from 82.40% to 85.98%). Yet agreement on the boundary within 3 mm worsened in four. In a separate test, MedGemma 2 switched its choice in 24 of 34 comparisons when we swapped the positions of the two outlines.

We have yet to establish whether Atlas V improves patient-specific segmentation or whether the workflow saves clinicians time. **Help shape the next experiment.** Clinicians can define an ambiguous boundary, developers can prototype a review cue, and researchers can help us test when to leave an outline alone.

## Technologies used

- **Atlas V.** We used Blender MCP to inspect source anatomy and Blender to build the editable model. CT data from 60 studies guided the shapes of 114 structures. The reference combines 3,078 surfaces in 26 layers, with binary label maps for 1,666 structures. Some layers are modeled estimates.
- **Anatomy Review.** SlicerWeb displays the scan and runs the review interface. Local GPU services support whole-scan or targeted segmentation. We have tested Qwen3-VL for scan context, TotalSegmentator and MONAI Auto3DSeg for drafts, nnInteractive and its agent for interactive work, and MedGemma 2 for narrowly defined review questions. The reviewer can reject a change, accept a copy or continue in Segment Editor.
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

- [SlicerWeb](https://github.com/Slicer/SlicerWeb) · [Segment Editor](https://slicer.readthedocs.io/en/latest/user_guide/modules/segmenteditor.html) · [MONAI Label](https://github.com/Project-MONAI/MONAILabel) · [SlicerLive](https://github.com/pieper/SlicerLive)
- [MONAI Auto3DSeg in Slicer](https://github.com/lassoan/SlicerMONAIAuto3DSeg) · [TotalSegmentator](https://github.com/wasserth/TotalSegmentator) · [nnInteractive](https://github.com/MIC-DKFZ/nnInteractive) · [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent) · [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) · [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma)
- Atlas V draws on [Blender](https://www.blender.org/), [Z-Anatomy](https://www.z-anatomy.com/), BodyParts3D from the Database Center for Life Science, [TotalSegmentator CT v3](https://doi.org/10.5281/zenodo.22688904), anatomical literature and the [NLM Visible Human Project](https://www.nlm.nih.gov/research/visible/visible_human.html). See [atlas adaptations and source credits](media/atlas-credits.txt).
- The review film uses [Landman et al., BCV](https://www.synapse.org/Synapse:syn3193805/wiki/89480) CT 0006 via [Xu et al., CADS](https://doi.org/10.1038/s41467-026-78732-1) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The scan interpretation was cached. We enlarged the SlicerWeb controls, added captions and shortened processing waits.
- The comparison uses a cropped and windowed [Akin et al., TCGA-KIRC](https://doi.org/10.7937/K9/TCIA.2016.V6PBVTDR) scan from TCIA under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), with overlays from [de Boer et al., RCC-AID](https://doi.org/10.59275/j.melba.2026-2dg2) via the [NCI Imaging Data Commons](https://doi.org/10.5281/zenodo.22284133) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These results are based in part on data generated by [The Cancer Genome Atlas Research Network](https://www.cancer.gov/tcga).

These research demonstrations use public data. The examples illustrate workflow decisions and do not establish clinical performance.
