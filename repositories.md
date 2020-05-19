## Zenodo
[Zenodo](zenodo.org) - A widely respected/used, domain-general repository
Here is a dataset from a Princeton researcher: https://zenodo.org/record/3759736#.Xr2UWhPYrfY

### endpoints
* [OAI-PMH](https://developers.zenodo.org/#oai-pmh)
  * They are open to creating custom sets; we should contact them: [[https://developers.zenodo.org/#sets]]
  * Most updates are available immediately, some few updates are only reflected in the OAI sets once an hour.
  * Records are provided in xml, `oai_datacite` schema.
* A [REST API](https://developers.zenodo.org/) that will allow searching records is in development / testing but not currently available.

### data fields
* appears to use https://schema.datacite.org/meta/kernel-3/index.html

### sample data
* [[https://zenodo.org/oai2d?verb=ListRecords&metadataPrefix=oai_datacite&set=openaire_data]]
