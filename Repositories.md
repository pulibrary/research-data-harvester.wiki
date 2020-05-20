Table of Contents
* [Zenodo](#zenodo)
* [Dryad](#dryad)
* [OpenNeuro](#openneuro)
* [NIMH Data Archive](#nimh-data-archive)
* [DataVerse](#dataverse)

## Zenodo
[Zenodo](zenodo.org) - A widely respected/used, domain-general repository
Here is a dataset from a Princeton researcher: https://zenodo.org/record/3759736#.Xr2UWhPYrfY

### endpoints
* [OAI-PMH](https://developers.zenodo.org/#oai-pmh)
  * They are open to [creating custom sets](https://developers.zenodo.org/#sets); I've contacted them via their support form and have an open ticket.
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
Lori at the Dryad Helpdesk sent me a link to their REST api. Looks like the our path forward here is to GET a list of all datasets and then sift through it for any with a "Princeton" affiliation: https://datadryad.org/api/v2/docs/#/default/get_datasets

There's some [wiki documentation](http://wiki.datadryad.org/Old:Dryad_API) about an OAI-PMH service but it's labeled "old". I emailed to ask if it's current and that's when I was recommended to use the REST api.


### data fields
If the wiki is correct the data will be in dublin core.


## OpenNeuro

[OpenNeuro](openneuro.org) - A domain-specific repository that I know several of our neuroscience researchers use

Here are a couple datasets from Princeton researchers:
* https://openneuro.org/datasets/ds001131/versions/1.0.0
* https://openneuro.org/datasets/ds002345/versions/1.0.1

### endpoints

Couldn't find any info but emailed support and got some leads from Franklin:

* GraphQL: We use a GraphQL API endpoint that you can submit queries to. We recently spun up a [docs](https://docs.openneuro.org) for more information regarding our infrastructure. Currently a WIP but is a good starting place. Our API follows the Relay spec - https://relay.dev/docs/en/graphql-server-specification.html - for constructing requests.
  * Looking at the graphql documentation I don't see a way to get institutional affiliation
* Google Sheets: Depending on the type of metadata you are looking for we also have a public metadata sheet (metadata.openneuro.org) that captures several fields. This is maintained by the OpenNeuro team. 
  * I looked at this and it does not include institutional affiliation.

Lack of institutional affiliation data might be a blocker here; I've followed up.

### data fields


## NIMH Data Archive
[NIMH Data Archive](https://nda.nih.gov) - One of several required repositories that NIH hosts for data generated from NIH-funded projects. This is one that I know has a least some Princeton-generated data. This is a different kind of repo because it includes additional information re: funding and other relevant project data. If it's too much of an odd duck, we could leave it until another round.
Here is a dataset from a Princeton researcher: https://nda.nih.gov/edit_collection.html?id=2521

### endpoints
* There is a [search API](https://nda.nih.gov/tools/apis.html) (REST) but I'm not able to retrieve the given dataset by searching for "Princeton". Emailed to ask:
  * Whether this is the best way to harvest data
  * why I'm getting a 401 unauthorized (docs say no authentication is required)
  * what querystring to use to search by organization.

### data fields


## DataVerse
[DataVerse](https://dataverse.harvard.edu) -- A Harvard developed domain-general repository that is distributed, with Harvard as the central hub. Many Princeton researchers use this one.

Here are a couple datasets from Princeton researchers:
* https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/1FUZ0S
* https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/HTMX3K

## endpoints
* oai-pmh: https://dataverse.harvard.edu/oai?verb=ListSets
  * do we need to create our own "dataverse" in order to have our own set? I emailed support.
  * relevant documentation: http://guides.dataverse.org/en/latest/admin/harvestserver.html

## data fields
* looks like datacite