## Fields we want to harvest

### core identifiers
* repository - source of metadata for this dataset
* identifier - repository-level identifier we use to harvest metadata
* resource_id - id of dataset
* resource_link - url of dataset entry in the repository
* doi

### descriptive
* title
* creator / contributor - list of foreign keys for princeton researchers
  * Do we want to also store non-princeton creators / contributors? If so, how? Also as foreign key?
  * institutional affiliation
* description / summary
* subject / field of research
* license
* date (created and/or deposited)
* data format

### analytic
* pageviews of dataset record in source repository
* downloads of dataset record from source repository


## Matrix
* [field matrix](https://docs.google.com/spreadsheets/d/1a1nIoHEn3WIw7kyYSsvyFX2Z9QTUsTqOP66eDPcNSlc/edit#gid=0)
