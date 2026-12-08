---
layout: pw46-project

permalink: /:path/

project_title: Multi-Resolution Brick Representation of Volumes in Cornerstone, Slicer and Static
  DICOMweb
category: DICOM
presenter_location: 

key_investigators:

- name: Bill Wallace
  affiliation: Radical Imaging
  country: Canada

- name: Andras Lasso
  
- name: Andrey Federov

---

# Project Description

<!-- Add a short paragraph describing the project. -->


Large volumes in DICOM take a long time to load for anything but acquisition orientation views since every slice needs to be loaded.  The plan is to use existing research into multi-resolution rendering and display formats to create an encoder for an alternate format based on bricks inside the Static DICOMweb project, and to create a loader first in CornerstoneJS and subsequently in Slicer to load said data to demonstrate multi-resolution loading and rendering.



## Objective

<!-- Describe here WHAT you would like to achieve (what you will have as end result). -->


1. Significantly improve time to full resolution load for MPR non-acquisition views
2. Provide an efficient, REST access based format for re-encoding DICOM images into a multi-resolution brick based load format
3. Demonstrate improved performance and reduced network load in both OHIF/CornerstoneJS and Slicer



## Approach and Plan

<!-- Describe here HOW you would like to achieve the objectives stated above. -->


1. Summarize existing research into multi-resolution/limited GPU memory high texture size rendering
2. Define a format for multi-resolution loading
3. Implement brick loading inside CS3D demonstrating improved network performance in CS3D
4. Implement brick loading inside Slicer, demonstrating improved network performance in Slicer
5. Implement multi-resolution direct brick usage in CS3D using vtk-wasm for reduced-memory GPU implementations



## Progress and Next Steps

<!-- Update this section as you make progress, describing of what you have ACTUALLY DONE.
     If there are specific steps that you could not complete then you can describe them here, too. -->


1. Research and initial definition of format in https://github.com/RadicalImaging/Static-DICOMWeb/pull/130



# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->


_No response_



# Background and References

<!-- If you developed any software, include link to the source code repository.
     If possible, also add links to sample data, and to any relevant publications. -->


https://github.com/cornerstonejs/cornerstone3D/pull/2931 Multi-resolution display rendering in CS3D

https://github.com/OHIF/Viewers/pull/6295  Multi-resolution use in OHIF for rendering (not loading)

Suggest using human cryosections IDC study 1.3.6.1.4.1.5962.1.2.0.1672334394.26545

Look at Zarr for encoding instead of JLS multi-dimensional

## Introduction to Static DICOMweb

- https://github.com/RadicalImaging/Static-DICOMWeb
- Provided by Radical Imaging
- Primary Author: Bill Wallace
- See https://viewer-dev.ohif.org for example usage from a viewer

Static DICOMweb is a dcmjs based tool set that converts DICOM part 10 files into static DICOMweb based
files for metadata, frame encoding and bulkdata.  This enables DICOMweb servers to just serve the basic
data files needed for viewing from S3 or a static file system without further processing. 

This includes additional processing for things like legacy enhanced multiframe encoding, thumbnail generation,
rendering and now the brick format as specified above.

