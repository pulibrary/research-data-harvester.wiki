Repositories we can harvest from:
* [Zenodo](#zenodo)
* [Dryad](#dryad)
* [DataVerse](#dataverse)
* [Dimensions](#dimensions)

Repositories we investigated but can't harvest from:
* [OpenNeuro](#openneuro)
* [NIMH Data Archive](#nimh-data-archive)

## Zenodo
[Zenodo](zenodo.org) - A widely respected/used, domain-general repository
Here is a dataset from a Princeton researcher: https://zenodo.org/record/3759736#.Xr2UWhPYrfY

### endpoints
* OAI-PMH - see [#10](https://github.com/pulibrary/research-data-harvester/issues/10) for info on why we won't use the OAI service.
* A [REST API](https://developers.zenodo.org/) - zenodo support has recommended that the record search api is the best option for our use case.

Info from Support (Alex):

Here's an example of a search query looking for the text "Princeton" in the author affiliation field: https://zenodo.org/search?q=creators.affiliation:Princeton. I see that there are ~400 records, which means that you could also use our REST API directly to query and parse JSON responses: https://zenodo.org/api/records/?q=creators.affiliation%3APrinceton
Using the "size" and "page" querystring parameters you could also paginate through the results.

We've recently added some documentation on our "/api/records" endpoint here: https://developers.zenodo.org/#records

### data fields
Couldn't find documentation of this. We wrote elixir code to pull all possible fields.

## Dryad
[Dryad](datadryad.org) - A domain-general repository that publishers are increasingly encouraging authors to use
Here is a link to their architecture: https://datadryad.org/stash/our_platform
Here is a dataset from a Princeton researcher: https://datadryad.org/stash/dataset/doi:10.5061/dryad.h5r7m66

### endpoints
Lori at the Dryad Helpdesk sent me a link to their REST api. Looks like the our path forward here is to GET a list of all datasets and then sift through it for any with a "Princeton" affiliation: https://datadryad.org/api/v2/docs/#/default/get_datasets

There's some [wiki documentation](http://wiki.datadryad.org/Old:Dryad_API) about an OAI-PMH service but it's labeled "old". I emailed to ask if it's current and that's when I was recommended to use the REST api.

### data fields
The link to the swagger api docs above does contain field-level documentation. I did find a few fields in the data that weren't documented; added those to the data fields matrix.


## DataVerse
[DataVerse](https://dataverse.harvard.edu) -- A Harvard developed domain-general repository that is distributed, with Harvard as the central hub. Many Princeton researchers use this one.

Here are a couple datasets from Princeton researchers:
* https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/1FUZ0S
* https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/HTMX3K

## endpoints
* oai-pmh: https://dataverse.harvard.edu/oai?verb=ListSets
  * They've created a set for us called `Princeton_Authored_Datasets`
    * There's currently an encoding issue (special characters in one of the records) resulting in malformed xml. We have an open ticket and they've been quite responsive.
    * 264 datasets are in the set
    * The set is defined by a search query for "Princeton" in the affiliation field, so new datasets will be added to the set as they are added to the dataverse repository
  * relevant documentation: http://guides.dataverse.org/en/latest/admin/harvestserver.html

## data fields
* A metadata crosswalk is maintained at [[https://docs.google.com/spreadsheets/d/10Luzti7svVTVKTA-px27oq3RxCUM-QbiTkm8iMd5C54/edit#gid=0]]


## Dimensions
[Dimensions](https://www.dimensions.ai/) -- A service that PUL [subscribes](https://library.princeton.edu/resource/40379) to that, according to their website copy, "provides research institutions with a comprehensive, linked research information platform."

Example dataset from a Princeton researcher:
* https://app.dimensions.ai/details/publication/pub.1062470138

## endpoints
* DSL (Dimensions Search Language): https://docs.dimensions.ai/dsl/
  * Custom query language.
  * Can be accessed via POST requests to https://app.dimensions.ai/api/dsl.json
  * Requires an access token in the header fields of the form `Authorization: "JWT token"`
  * Documentation describes the process of creating a token. This requires a username and password, and for the system administrators to authorize your account for API workflows. Send a support message in the app after authenticating with your Princeton credentials. They will send you a username and password to use for token generation.
  * A pre-generated token is stored in LastPass in the `dimensions_api_token` secure note.
  * Query for Princeton-affiliated datasets: `search datasets where research_orgs="grid.16750.35" return datasets[all]`

## data fields
* Documentation on available fields can be found here: https://docs.dimensions.ai/dsl/datasource-datasets.html

## OpenNeuro

[OpenNeuro](openneuro.org) - A domain-specific repository that I know several of our neuroscience researchers use

Here are a couple datasets from Princeton researchers:
* https://openneuro.org/datasets/ds001131/versions/1.0.0
* https://openneuro.org/datasets/ds002345/versions/1.0.1

### endpoints

There's a GraphQL api but they don't collect institutional affiliation so no way to programmatically pull PU-affiliated records. See [#12](https://github.com/pulibrary/research-data-harvester/issues/12) for more details and potential not-fully-automated ways forward.


## NIMH Data Archive
[NIMH Data Archive](https://nda.nih.gov) - One of several required repositories that NIH hosts for data generated from NIH-funded projects. This is one that I know has a least some Princeton-generated data. This is a different kind of repo because it includes additional information re: funding and other relevant project data. If it's too much of an odd duck, we could leave it until another round.
Here is a dataset from a Princeton researcher: https://nda.nih.gov/edit_collection.html?id=2521

### endpoints
* There is a [search API](https://nda.nih.gov/tools/apis.html) (REST) but organization name is not provided for search. See [#13](https://github.com/pulibrary/research-data-harvester/issues/13) for more details.