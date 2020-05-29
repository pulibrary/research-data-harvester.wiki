## Fields we want to harvest
[Field matrix](https://docs.google.com/spreadsheets/d/1a1nIoHEn3WIw7kyYSsvyFX2Z9QTUsTqOP66eDPcNSlc/edit#gid=0) mapping these to fields in the repositories we've investigated.

### Dataset
#### core identifiers
* repository - source of metadata for this dataset -- these should be controlled values
* source_identifier - id of dataset used in the repository
* source_link - url of dataset entry in the repository
* doi

#### descriptive
* title
* creator / contributor - list of foreign keys to researcher table
* description / summary
* subjects / field of research
* license
* date (created and/or deposited)
* data format
* resource_type - add this?

#### analytic
* pageviews of dataset record in source repository
* downloads of dataset record from source repository

### researcher
* family_name
* given_name
* name (if not split out)
* affiliation - e.g. Princeton University
* orcid