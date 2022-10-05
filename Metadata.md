## Structure

**MapX** metadata is as an extension of the ISO standard for geographic information ([ISO 19115](https://www.iso.org/standard/53798.html)) developed by the **MapX** team.

Fields that must be completed are indicated below with an asterisk (`*`).

1. Text: textual description of the data using title, abstract and tags
- Title (multilingual): title you want to give your source
- Abstract (multilingual): detailed description of your dataset
- Additional notes (multilingual): any kind of information that needs to be given to other MapX users (processing performed on the data, modifications, etc.)
- Keywords: keywords (or tags) help users discover your dataset. Please include terms that would be used by both technical and non-technical users.
    - Keywords (user-defined)
    - Geographic Keywords (M49)
    - GEMET keywords
- Attribute description (multilingual): description of the attributes contained in the dataset
- Alias for attribute names: set short names (aliases) for attributes
- Language: language(s) used in content

Temporal: description of the dataset using temporal references, e.g., periodicity, initial release, update and range
- Issuance: description of the data issuance
    - Periodicity: frequency with which data is published or updated
    - Release date: date of formal issuance
    - Last update: date of the latest update
- Range: the temporal range of the data
    - Check box: there is no time range for this data (yes/no)
    - Start: temporal beginning of the data
    - End: temporal ending of the data

Spatial: description of the data using spatial reference, e.g., bounding box and spatial reference system (SRS) (automatically filled by MapX)
- Spatial reference system: description of the spatial reference system
    - Code of the SRS: EPSG of the dataset
    - URL to the SRS code definition: the title speaks for itself
- Bounding box: spatial bounding box of the data using latitude and longitude

Contact: information about people or organization related to this data

Source: origin of the data and how to retrieve it
- Homepage: homepage (URL) for the data
- Sources: method to retrieve the data
    - Check box: the URL contain a request to retrieve the data automatically (yes/no)
    - Url: URL to the dataset (exact download link)
- Licensing: If any, description of the data licenses
- List of licenses: name and/or description of the license

Annexes: URL to related documents, such as technical information about a dataset
