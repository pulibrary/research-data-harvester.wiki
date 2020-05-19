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

### data fields
If the wiki is correct the data will be in dublin core.


## 