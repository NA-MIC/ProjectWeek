---
layout: pw46-project

permalink: /:path/

project_title: IHE AI Result Assessment AIRA using the Slicer WebSub extension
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


We will use [Slicer WebSub extension](https://github.com/mbellehumeur/SlicerWebSub) with the DFKZ tumour detection models.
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


<img width="1501" height="405" alt="image" src="https://github.com/user-attachments/assets/c8951c16-d563-4dff-b79c-3286d8e394d4" />


<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/c21d0645-75db-4b7d-96e3-da3be84bcf45" />



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


https://cancerimage.eu/

https://github.com/MIC-DKFZ/nnunet-eucaim-docker

https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_Suppl_AIRA_Rev1-1_TI_2025-06-12.pdf

https://github.com/mbellehumeur/SlicerWebSub



_No response_

