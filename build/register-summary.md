# Aerial Survey Metadata

A building blocks architecture for supporting the description of aerial surveys and the data products generated


Aerial surveys have many facets that may impact the interpretation of the generated data and the ability to accurately re-survey. 

Accordingly this model supports both coarse and fine-grained descriptions of flight plans and systems.

The goal is to identify and re-use existing OGC standards that address common parts of the domain challenge.

This includes a detail description of an actual flight path using the moving features standard, which allows for correlation of changing conditions in time and space.

Metadata using OGC API records, STAC and DCAT is enabled - and ISO or other metadata record models may be introduced as required,


## Building Blocks

### `ogc.domain.aerial-survey.survey-process-prov` — Aerial Survey Postprocessing

**Type:** schema

Provenance model for describing post processing undertaken

### `ogc.domain.aerial-survey.aerial-survey-metadata` — Metadata properties for Aerial Survey descriptions

**Type:** schema

Describes aspects of aerial surveys to allow generated data to be understood

### `ogc.domain.aerial-survey.stac-aerial-survey` — STAC profile for Aerial Survey descriptions

**Type:** schema

STAC profile for Aerial survey

