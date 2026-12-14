---
layout: pw46-project

permalink: /:path/

project_title: IHE XDS-I.b and CDA report editor for OHIF
category: Infrastructure
presenter_location: 

key_investigators:

- name: Martin Bellehumeur
  affiliation: Radical Imaging
  country: Germany

---

# Project Description

<!-- Add a short paragraph describing the project. -->


XDS-I.b (Cross-Enterprise Document Sharing for Imaging, ".b" version) is an IHE Radiology integration profile for sharing medical images and imaging reports between organizations, such as hospitals, imaging centers and regional health networks.

How it works:

It builds on IHE XDS.b, the general document-sharing profile with a central Registry (an index of what exists) and Repositories (where documents are stored).
The images themselves are not copied into the repository. The Imaging Document Source (usually a PACS) publishes a DICOM KOS (Key Object Selection) manifest, a small document listing the study's DICOM objects and where they live. The manifest is stored in the repository and registered in the registry along with patient and study metadata.
An Imaging Document Consumer (a viewer or another PACS) searches the registry, fetches the manifest, and then retrieves the actual DICOM images straight from the source.
Reports, such as PDF or CDA documents, are shared as ordinary XDS documents.

This project adds XDS-I.b as a worklist data source in that WebSub worklist. Each XDS entry opens in a report editor that displays the CDA or PDF from the registry and can author and submit a new report. 

This follows the IHE-Europe Multi-Country Working Group (MCWG) recommendations on imaging information sharing: reports and KOS manifests are found through XDS-I.b, images are retrieved with WADO-RS, and a centrally hosted viewer is launched from report metadata.



## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->



The general objective is to facilitate OHIF integration with deployment of XDS-I repositories by providing and open-source example.

1. **Worklist source.** Extend the Slicer WebSub worklist example so it can query an XDS-I.b registry (ITI-18, by patient ID). 
2. **Matching report editor.** Viewer for CDA R2 and PDF reports retrieved with ITI-43, plus authoring of a new CDA report submitted with ITI-41.
3. **Images from reports.** From the editor or worklist, resolve the KOS manifest to publish an ImagingStudy-open event to the hub.  Image displays (OHIF) connected to the users websub session will then open the study.





## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->



   - Use the NIST XDS Toolkit as the XDS-I.b registry and repository 
   - Use static-DICOMweb, holding the images and serving as the WIA-style facade.
   - Use the Slicer WebSub worklist example (`packages/worklist`) and reporting UI (`packages/reporting`).
   - Use OHIF as the image viewer launched from the worklist / report.
   - XDS gateway WebSub worker:  Since the existing XDS reposories in Canada and Europe require  mutual TLS client certificates ()machine to machine) and XUA/SAML hooks that a single page web (SPA) application cannot provide, a python WebSub worker will provide the connection between the hub users and the repository.  This will also keep the SOAP/XML transactions out of the javascript components. So a WebSub worker will perform the  ITI-18 / ITI-41 / ITI-43 against the registry/repository, and return JSON to the WebSub worklist / reporting client. The worker has no public web presence. 



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


 -  XDS repository is online at : https://imaging-xds.fly.dev/xdstools6/




# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->


_No response_



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


- IHE Cross-Enterprise Document Sharing for Imaging (XDS-I.b), IHE Radiology Technical Framework; XDS.b transactions ITI-18, ITI-41, ITI-43 in the IHE ITI Technical Framework
- IHE-Europe MCWG on Imaging Information Sharing, recommendations: https://www.ihe-europe.net/multi-country-working-group-Imaging-Information-Sharing
- MCWG Standards Positioning recommendation (V7): https://www.ihe-europe.net/sites/default/files/2025-06/MCWG-Recommendations-Positioning-Imaging-Standards-Profiles-FinalPublished-V7.pdf
- Canada Health Infoway, imaging report format guidance (CDA R2 with pan-Canadian header): https://infoscribe.infoway-inforoute.ca/x/CIAzAQ
- NIST XDS Toolkit in Docker: https://github.com/ahdis/xdstools-docker, https://github.com/medblocks/xds-starter

