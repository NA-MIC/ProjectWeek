---
layout: pw46-project

permalink: /:path/

project_title: HandsHover for OHIF
category: IGT
presenter_location: 

key_investigators:

- name: Martin Bellehumeur
  affiliation: Radical Imaging
  country: Germany

---

# Project Description

<!-- Add a short paragraph describing the project. -->


Touchless 3D camera control via webcam hand tracking. 




## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->


- Hand gesture control for OHIF
- Interoperability poc with gestures controlling OHIF and  WebXR in parallel




## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->


- Use the HandsHover slicer extension from  Dr Paul Martre (Le Havre, France)
- Use the WebSubslicer extension to make it interoperable with different viewers
- Publish medical reality scripted object notation ([MRSON](https://github.com/pieper/SlicerLive/blob/main/docs/MRSON-LIVESCENE.md)) scene-update events to Image Display actors.
- Add a segment to mesh WebSub worker for the WebXR image display.



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


Prototype is here, under the "hand" icon top right in OHIF  (open  3D hanging protocol first):
https://bellehumeur-engineering.com/worklist-client/




# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->




<img width="480" height="272" alt="HandsHoverWebSub" src="https://github.com/user-attachments/assets/7dbb0094-0184-4271-be2c-34c0c1b2f9f8" />



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->



https://github.com/PaulMLH/HandsHover

https://github.com/mbellehumeur/SlicerWebSub

https://github.com/pieper/SlicerLive/blob/main/docs/MRSON-LIVESCENE.md

