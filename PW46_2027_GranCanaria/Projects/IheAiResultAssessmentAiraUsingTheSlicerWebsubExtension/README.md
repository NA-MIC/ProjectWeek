---
layout: pw46-project

permalink: /:path/

project_title: IHE AI Result Assessment using the Slicer WebSub extension
category: Segmentation / Classification / Landmarking
presenter_location: 

key_investigators:

- name: Martin Bellehumeur
  affiliation: Radical Imaging
  country: Germany

---

# Project Description

<!-- Add a short paragraph describing the project. -->


Add an example "Quality Note Creator" to the Slicer WebSub extension web clients  to an produce AI assessment result when modifying a labelmap segmentation.  




## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->


Interoperability is the goal so the AI assessment application should work with more the one viewer; OHIF and OsiriX. 




## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->


We will use [Slicer WebSub extension](https://github.com/mbellehumeur/SlicerWebSub) with the DKFZ tumour detection models.
Three objects will be generated: new labelmap, assessment status SR, KOS rejection note.
Modifying existing TID1500 is not in scope.



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


Repository will be here: 
https://github.com/mbellehumeur/SlicerWebSub-js/tree/main/packages/ihe-aira

And test server here:
https://bellehumeur-engineering.com/worklist-client



# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->


<img width="1418" height="737" alt="image" src="https://github.com/user-attachments/assets/4a0550ee-1533-4f44-9efb-6bf02018f50b" />






<img width="1632" height="917" alt="image" src="https://github.com/user-attachments/assets/92a22710-497c-4265-9018-b6cf609dcf16" />




# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


https://cancerimage.eu/

https://github.com/MIC-DKFZ/nnunet-eucaim-docker

https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_Suppl_AIRA_Rev1-1_TI_2025-06-12.pdf

https://github.com/mbellehumeur/SlicerWebSub



_No response_

