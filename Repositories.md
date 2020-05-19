## Zenodo
[Zenodo](zenodo.org) - A widely respected/used, domain-general repository
Here is a dataset from a Princeton researcher: https://zenodo.org/record/3759736#.Xr2UWhPYrfY

### endpoints
* [OAI-PMH](https://developers.zenodo.org/#oai-pmh)
  * They are open to creating custom sets; I'm contacting them: [[https://developers.zenodo.org/#sets]]
  * Most updates are available immediately, some few updates are only reflected in the OAI sets once an hour.
  * Records are provided in xml, `oai_datacite` schema.
* A [REST API](https://developers.zenodo.org/) that will allow searching records is in development / testing but not currently available.

### data fields
* appears to use https://schema.datacite.org/meta/kernel-3/index.html

### sample data
* [[https://zenodo.org/oai2d?verb=ListRecords&metadataPrefix=oai_datacite&set=openaire_data]]


## Dryad
[Dryad](datadryad.org) - A domain-general repository that publishers are increasingly encouraging authors to use
Here is a link to their architecture: https://datadryad.org/stash/our_platform
Here is a dataset from a Princeton researcher: https://datadryad.org/stash/dataset/doi:10.5061/dryad.h5r7m66

### endpoints
I don't see any endpoints in dryad. It appears to store datasets in and get metadata (via OAI-PMH) from "Merritt Preservation Repository" for which it is a discovery front-end. not sure if it would be possible to access that.

The front-end is a geoblacklight instance. Use geoblacklight search API? Doesn't appear to over json page view.

There's some [wiki documentation](http://wiki.datadryad.org/Old:Dryad_API) about an OAI-PMH service but it's labeled "old". Emailing to ask about how to get data.

Lori at the Dryad Helpdesk sent me a link to their REST api. Looks like the our path forward here is to GET a list of all datasets and then sift through it for any with a "Princeton" affiliation: https://datadryad.org/api/v2/docs/#/default/get_datasets

### data fields
If the wiki is correct the data will be in dublin core.


## OpenNeuro

[OpenNeuro](openneuro.org) - A domain-specific repository that I know several of our neuroscience researchers use

Here are a couple datasets from Princeton researchers:
* https://openneuro.org/datasets/ds001131/versions/1.0.0
* https://openneuro.org/datasets/ds002345/versions/1.0.1

### endpoints
None are evident. Filled in their help form to inquire.

### data fields


NIMH Data Archive
[NIMH Data Archive](https://nda.nih.gov) - One of several required repositories that NIH hosts for data generated from NIH-funded projects. This is one that I know has a least some Princeton-generated data. This is a different kind of repo because it includes additional information re: funding and other relevant project data. If it's too much of an odd duck, we could leave it until another round.
Here is a dataset from a Princeton researcher: https://nda.nih.gov/edit_collection.html?id=2521

### endpoints
* There is a search API (REST) but I'm not able to retrieve the given dataset by searching for "Princeton".

### data fields

## DataVerse
[DataVerse](https://dataverse.harvard.edu) -- A Harvard developed domain-general repository that is distributed, with Harvard as the central hub. Many Princeton researchers use this one.

Here are a couple datasets from Princeton researchers:
https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/1FUZ0S
https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/HTMX3K