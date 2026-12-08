---
layout: pw46-project

permalink: /:path/

project_title: Pip-installable scripted modules
category: Infrastructure
presenter_location:

key_investigators:

- name: Thibault Pelletier
  affiliation: Kitware SAS
  country: France

- name: Kyle Sunderland
  affiliation: Queen's Univ.
  country: Canada

- name: Ebrahim Ebrahim
  affiliation: Kitware
  country: USA

---

# Project Description

Slicer scripted modules are currently accessible through the extension index repository and built by the CI.
The goal of this project is to provide a way to directly install the extensions from GitHub / PyPI. 

# Objective

1. Add the bootstrap as an extension provided by the extension index.
2. Let pip packages publish scripted modules by registering a file to the `slicer_ext.modules` namespace.
3. Create a user interface to discover and install existing extensions on GitHub / PyPI.
4. Create a template `pyproject.toml` for first class PyPI modules.

## Approach and Plan

1. Ship a `slicer-ext` extension combining a Python package and a scripted module that hooks the module discovery at application startup.
2. Discover packages through PEP420 `pkgutil.iter_modules(slicer_ext.modules.__path__)`, import each entry, and register the `ScriptedLoadableModule` subclasses they export.
3. Provide a `pyproject.toml` template for first class PyPI modules.
4. Submit the extension to the index and document.

## Progress and Next Steps

1. Prototype implemented in a Slicer dev branch.
2. ...

# Illustrations

<!-- Add pictures and links to videos that demonstrate what has been accomplished. -->

# Background and References

- Extension index: https://github.com/Slicer/ExtensionsIndex
- PEP 420 – Implicit Namespace Packages: https://peps.python.org/pep-0420/
