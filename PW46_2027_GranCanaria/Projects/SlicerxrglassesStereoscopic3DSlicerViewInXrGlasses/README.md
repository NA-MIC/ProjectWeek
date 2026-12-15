---
layout: pw46-project

permalink: /:path/

project_title: SlicerXRGlasses, stereoscopic 3D Slicer view in XR glasses
category: VR/AR and Rendering
presenter_location: 

key_investigators:

- name: Domenico Riggio
  affiliation: Karlsruhe Institute of Technology
  country: Germany

- name: Edoardo De Rose
  affiliation: Karlsruhe Institute of Technology
  country: Germany

- name: Maria Francesca Spadea
  affiliation: Karlsruhe Institute of Technology
  country: Germany

- name: Steve Pieper
  affiliation: Isomics
  country: Inc., USA

- name: Ron Kikinis
  affiliation: Brigham and Women's Hospital
  country: Harvard Medical School, USA

---

# Project Description

<!-- Add a short paragraph describing the project. -->


SlicerXRGlasses is a 3D Slicer extension that shows the Slicer 3D view in stereo in consumer XR glasses, one rendered view per eye side by side, with optional 6DoF head tracking. It currently supports VITURE XR glasses (tested with the VITURE Luma Ultra) through the VITURE XR Glasses SDK, which users download for free. The extension is pure Python: there is nothing to compile, the user only selects the SDK folder for their operating system. A toolbar keeps the controls available in every module (start/stop 3D, mirror or head-tracking mode, recenter, depth, frame rate), the 3D view decorations (box, axis labels, orientation marker, rendering settings) are mirrored in the glasses, and the glasses' grayscale tracking cameras can be shown live in Slicer views. It works on Slicer for macOS Apple Silicon, a first preliminary test on Windows was successful, and Linux support is written but not yet tested.



## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->


1. Test the extension with the Project Week community on macOS, Windows and Linux, with different datasets (volume rendering, segmentations, models).
2. Find and fix bugs and performance issues that come up during testing.
3. Decide together the next steps of the project (for example hand tracking, the RGB camera, support for other glasses, and publishing in the Slicer Extensions Manager).



## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->


1. Bring VITURE glasses and let participants try the extension on their own laptops and data.
2. Run test sessions on macOS (Apple Silicon), Windows and Linux, and record issues on GitHub.
3. Debug and fix the problems found, especially on Windows and Linux.
4. Discuss with the Slicer developers and the VR/AR community the roadmap and how to prepare the extension for the Extensions Manager.



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


1. To be updated during the Project Week.



# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->


_No response_



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


- Source code: https://github.com/DomenicoRiggio/SlicerXRGlasses
- VITURE XR Glasses SDK (free download): https://www.viture.com/developer

