---
layout: pw46-project

permalink: /:path/

project_title: openEHR with OHIF integration
category: Infrastructure
presenter_location: 

key_investigators:

- name: Martin Bellehumeur
  affiliation: Radical Imaging
  country: Germany

---

# Project Description

<!-- Add a short paragraph describing the project. -->


In Europe, imaging reports are sometimes hosted in an **openEHR** clinical data repository. This project connects openEHR as a worklist data source in the WebSub worklist example.  Each openEHR entry opens in a template-driven report editor that reads and writes an openEHR composition. 



## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->


Explore and optimize OHIF integration with openEHR imaging exam result compositions (reports).




## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->


  - EHRbase as the openEHR server — hosted here: https://imaging-openehr.fly.dev/ehrbase/swagger-ui/index.html
  - Demonstrate the round trip: find the patient in the WebSub worklist, open the composition, open the images in OHIF, write a new report, and see it in the list again.



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


OpenEHR server is online with an example imaging result composition.




# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->


openEHR server API:

<img width="845" height="774" alt="image" src="https://github.com/user-attachments/assets/50755b84-0cf9-4ae8-afbb-db083d2fc489" />




Example reporting application with DUICOM and AI results on the left/ openEHR report on the right:

<img width="1382" height="610" alt="image" src="https://github.com/user-attachments/assets/3e7031b8-9e5c-49da-9a86-63a8f3285a6a" />



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


- openEHR: https://www.openehr.org
- EHRbase: https://ehrbase.org
- static-DICOMweb: https://github.com/ImagingDataCommons/static-dicomweb
- openEHR imaging report templates : https://ckm.openehr.org/ckm/templates/1013.26.421

