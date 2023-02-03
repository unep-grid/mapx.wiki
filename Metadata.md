## Structure

The **MapX Metadata Standard**, which was developed by the MapX team, is an extension of the ISO standard for describing geographic information ([ISO 19115-1:2014](https://www.iso.org/standard/53798.html)). It provides information about the identification, the content, the spatial and temporal aspects, the license, and other properties of a dataset. Moreover, some descriptive elements can be filled in all the languages supported by MapX.

The **MapX Metadata Standard** is composed of:
- mandatory metadata elements (prevent saving metadata if they are not filled in)
- recommended metadata elements (minimum to be provided so that users can discover the data and determine if it is suitable for their use; a ⚠ sign is displayed in the interface to inform users that some recommended elements are missing)
- optional metadata elements to allow for a more detailed description of the data


### Description of the MapX Metadata Standard

1. Text: textual description of the data using title, abstract and tags
    - Title<SUP><i>m</i></SUP> (multilingual): title given to the source in the MapX tools
    - Abstract<SUP><i>m</i></SUP> (multilingual): detailed description of the dataset
    - Additional notes (multilingual): any other relevant information to be provided to MapX users (processing performed on the data, modifications, disclaimer, citation, etc.)
    - Keywords: keywords (or tags) help users discover your data. Please include terms that can be used by a technical and non-technical audience.
      - Keywords<SUP><i>m</i></SUP> (user-defined)
      - Geographic Keywords<SUP><i>m</i></SUP> (based on [Standard country or area codes for statistical use (M49)](https://unstats.un.org/unsd/methodology/m49/)) 
      - GEneral Multilingual Environmental Thesaurus ([GEMET](https://www.eionet.europa.eu/gemet/en/themes/)) keywords
    - Attribute description (multilingual): description of the attributes contained in the dataset
    - Alias for attribute names: short names (aliases) for attributes can be defined in this section. It's often valuable to replace technical or truncated attribute names by something clearer. For example, a source using the attribute name `x_1Mp_mean` would be more comprehensive with: "Average monthly precipitation [mm]". Aliases are used when the attribute table is consulted or when an feature is queried in the map. More information [here](https://github.com/unep-grid/map-x-mgl/wiki/Add-alias-to-attributes-names).
    - Language: language(s) used in dataset content

2. Temporal: description of the dataset using temporal references
    - Issuance:
      - Periodicity: frequency at which the data is published or updated
      - Release date: date of formal issuance
      - Last update: date of the latest update
    - Range: the time range covered by the data
      - Check box: whether the data has no time range (yes/no)
      - Start: initial date covered by the data
      - End: end date covered by the data

3. Spatial: description of the data using spatial reference (automatically filled by MapX)
    - Spatial reference system: description of the spatial reference system
      - Code of the SRS (EPSG)
      - URL to the SRS code definition 
    - Bounding box: spatial bounding box of the data using latitude and longitude

4. Contact<SUP><i>r</i></SUP>: information about people or organization related to this data (e.g. data provider)

5. Source: origin of the dataset and how to retrieve it
    - Homepage<SUP><i>r</i></SUP>: homepage (URL) of the data or, where applicable, that of the data provider
    - Sources: link to retrieve the data
      - Check box: whether the link contains a query to retrieve the data automatically (yes/no)
      - URL<SUP><i>r</i></SUP>: direct link to download the data or, where applicable, link to a webpage where the data is accessible

6. Licensing: If any, description of the data license(s)
      - List of licenses<SUP><i>r</i></SUP>: name and/or description of the license

7. Annexes: list of online documents (URL) related to the dataset, such as a technical report or a scientific publication.

<i><SUP>m</SUP> mandatory metadata elements; <SUP>r</SUP> recommended metadata elements</i>

## Editing the metadata of a source

1. To fill in or edit the metadata of a source, click on the **Toolbox** tab and then on **Edit sources metadata**:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194092381-459d09de-29ee-4380-9f90-6743b4a2eda3.png">
  <br>
</p>

2. A window appears and allows you to edit the metadata, of each source for which you have editing rights:
    1. select the desired source
    2. edit the metadata through the form (⚠ red lines indicate fields that need to be filled in or that contain invalid values)
    3. verify that all recommended metadata elements are filled in
    4. save your edits by clicking on **Save**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216609344-97aa5153-d160-4625-aebb-4e60d1a6690b.png" width="400px">
  <br>
</p>


<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194092406-1d1a9135-90d0-46f1-8261-884cd8a0eec4.png" width="400px">
  <br>
</p>