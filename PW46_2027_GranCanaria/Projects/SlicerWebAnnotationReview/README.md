---
layout: pw46-project
permalink: /:path/
project_title: Annotation review in SlicerWeb and SlicerLive with MONAI Label
category: Cloud / Web
presenter_location: In-person
key_investigators:
  - name: Andres Diaz-Pinto
    affiliation: NVIDIA
    country: UK
---

# Project Description

A reviewer should be able to start with an AI-generated organ outline, correct it by hand and reopen the edit on the same CT. This project connects interactive segmentation and native Slicer editing in a browser. MONAI Label can supply shared cases, review history and a training handoff when a team needs them.

## Objective

Take one CT from an agent draft to an accepted correction. Reopen both revisions on the source anatomy and let a second reviewer find the changed slice. Establish this workflow in SlicerWeb and identify the interfaces needed to repeat it in SlicerLive.

## Approach and Plan

1. Start a kidney or liver mask with nnInteractive. Let the reviewer choose whether to act on a MedGemma suggestion about a specific gap.
2. Keep the original mask and create a separate revision for manual edits in Segment Editor. Record the parent revision, source geometry and changed voxels.
3. Reopen the saved case independently. Check the edited voxels, their physical location and recovery of the original. Exercise the same handoff against a shared MONAI Label case.

## Progress and Next Steps

The browser recording shows an nnInteractive Agent kidney and liver draft, a bounded MedGemma liver-gap review and a separate manual right-lobe draft made with Fill between slices. A saved Slicer scene retains all four masks. The recording uses SlicerWeb. SlicerLive and a shared MONAI Label revision history are separate integration milestones.

# Illustrations

![Native Segment Editor in SlicerWeb. The reviewer can switch between the starting and edited liver masks and the separate manual lobe draft.](media/kidney-liver-slicer.jpg)

Native Segment Editor in SlicerWeb. The reviewer can switch between the starting and edited liver masks and the separate manual lobe draft.

<video controls muted playsinline preload="metadata" aria-label="Follow one scan from an agent draft to manual editing in SlicerWeb" style="max-width:100%;width:800px" src="media/kidney-liver-review.mp4"></video>

[Follow one scan from an agent draft to manual editing in SlicerWeb (MP4)](media/kidney-liver-review.mp4). The video starts with a clean abdominal CT. At about 18 seconds the liver gap is reviewed. At 27 seconds the reviewer starts a manual lobe segment.

# Background and References

- [SlicerWeb](https://github.com/Slicer/SlicerWeb) and [SlicerLive](https://github.com/pieper/SlicerLive)
- [nnInteractive Agent](https://github.com/MIC-DKFZ/nninteractive-agent), [MedGemma](https://developers.google.com/health-ai-developer-foundations/medgemma) and [MONAI Label](https://github.com/Project-MONAI/MONAILabel)
- [Landman et al., Beyond the Cranial Vault abdominal CT challenge](https://www.synapse.org/Synapse:syn3193805/wiki/89480) and [Xu et al., CADS](https://doi.org/10.1038/s41467-026-78732-1)

The illustrations adapt BCV abdominal CT 0006, distributed through CADS. Display windowing, organ overlays and the browser review sequence were added. [BCV data licence](https://creativecommons.org/licenses/by/4.0/).
