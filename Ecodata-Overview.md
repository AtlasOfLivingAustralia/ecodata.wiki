Ecodata has dependencies on several ALA services.  These are illustrated in the diagram below.

![Ecodata dependencies](http://www.plantuml.com/plantuml/png/DSoz3S9030RGdYd20CGz5UcHcC7SEOc5xqVdpqHiZoWeN_Dk3Xw8OgUprcIH9OPDEz3zIZJuc3V57izm6QbLICMSMg53NqeBZFsntlMjTLl2CTYKILBB3APLJVolIvPkxLD-GOzYNm00)


| System / component | Description | Ref |
| -------|-------------|---|
| ecodata data store | ecodata persists all data in a mongodb database | [mongodb](https://www.mongodb.com)|
| attached documents | Documents attached to projects, including logo's and photo's are stored on the file system.  The ecodata data store references the file system path to allow the document to be retrieved | |
| elasticsearch | An embedded instance of elasticsearch is used to support searching and faceting of data stored in the ecodata data store. |[elasticsearch](https://www.elastic.co/)|
| elasticsearch index | The search index is stored on the file system | |
| CAS | CAS is the ALA authentication system.  MERIT redirects the user's browser to CAS when it detects they need to login and will subsequently check user credentials (CAS service granting tickets) with CAS to ensure they are valid. | [CAS](https://github.com/AtlasOfLivingAustralia/ala-cas-2.0)|
| CAS Tickets | The CAS application uses a mongodb database to store ticket granting tickets and service tickets. ||
| User data | User information, including system roles are stored in the user database | |
| User details | MERIT permissions are stored in ecodata as IDs.  The User details application is used to lookup names and email addresses for an ID when that is required.  Access to the User details system is restricted by both IP address and API key | [userdetails](https://github.com/AtlasOfLivingAustralia/userdetails) |
| API Key service | ecodata uses the ALA API Key service to validate that API keys presented by client applications are valid.  Access to the API Key service is restricted by IP address and API key | [apikey](https://github.com/AtlasOfLivingAustralia/apikey)|
| Spatial service | The ALA spatial service is used by ecodata to turn shapefiles into geojson (and converting the to the WGS84 CRS).  When a site geometry in MERIT is modified, it is also used to intersect the site geometry against many of the layers in the spatial database to determine the State, Local Government Area, Electorate and more the site resides in. |
| geoserver | Some sites (known shapes) in MERIT are displayed as image tiles generated and served by the ALA geoserver installation |
| Collectory | The ALA Collectory maintains metadata about the data sets that have been imported into the ALA main database (biocache).  Ecodata maps Organisations to Collectory institutions, and Projects to data resources.  This supports referencing the source of occurrence data that is exported out of ecodata into the ALA biocache |
| ALA BioCache Management | The ALA BioCache management system queries ecodata for the existence of data sets that contain occurrence data suitable for export into the ALA.  This is configured on a per project basis and is opt-in.  Ecodata provides occurance data in the form a Darwin Core Archive |
| SMTP Server | Ecodata will send management emails to administrator under some error conditions |
| BioCollect | BioCollect is an ALA project which provides a web front end to ecodata |
| MERIT | MERIT is an ALA / Dept. of the Environment and Energy project which provides a web front end to ecodata focusing on natural resource management projects |