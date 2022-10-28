The **Download tool** enables users to export the dataset(s) associated with a view. Depending on the type of view, the tool may either provide a download link to an external resource (raster and custom code views) or an interactive interface to download data from the **MapX** database with customizable options (vector tiles views).
 
## How do I use the Download tool?

The **Download tool** is accessible from each view but is not necessarily active. Depending on the data license, the download may not have been authorized by the data publisher. In this case, the tool is grayed out in the **MapX** interface.

### Vector views

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198583334-3d5dd442-d8ac-43e3-bbc0-9f441a07b84a.png" width="450px">
  <br>
  <i>Figure 1: Download tool interface for vector views</i>
</p>

To export a dataset from a vector view, you must:

1. Select the output file format. The MapX team recommends exporting data in GeoPackage (GPKG) format. Details on the file formats supported by **MapX** are available in the section [5.1.2 Supported formats](https://github.com/unep-grid/map-x-mgl/wiki/Sources#supported-formats).
2. Select the Spatial Reference System (SRS) of the export. By default the data is exported in [WGS 84](https://epsg.io/4326) (EPSG:4326), the SRS in which spatial data is stored in the **MapX** database. By specifying another SRS, the **Download tool** will project the data during the export.
3. Select a list of countries for clipping the export *[optional]*. If left blank, the entire dataset will be exported. National administrative boundaries come from [GAUL 2015](https://data.apps.fao.org/map/catalog/srv/eng/catalog.search?id=12691#/metadata/9c35ba10-5649-41c8-bdfc-eb78e9e65654).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198583407-505299a9-1f50-4107-9d0f-4ac62a82cb3a.png" width="450px">
  <br>
  <i>Figure 2: List of countries for clipping the export</i>
</p>

4. Enter an email address which will be used to notify you that the file is available for download. By default, the email address of the **MapX** account is used.
5. Enter an export file name. By default, the data source name is used.

Once the export has been configured, the process can be launched by clicking on the **Download** button. The export status can be consulted from the notification panel (available from bottom-left corner). Once the export completed, the file can be downloaded either from the notification panel or from the link sent automatically by email.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198583448-40476e2c-1520-481d-8831-d180e323e59b.png" width="450px">
  <br>
  <i>Figure 3: Notification panel</i>
</p>

The downloaded `ZIP` folder contains:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198583500-507d6dbc-e83c-4762-a695-82b40f31d605.png" width="600px">
  <br>
  <i>Figure 4: Content of the ZIP folder</i>
</p>

1. the data in the selected format
2. the source metadata in `JSON` format (`metadata.json`)
3. an `info.txt` file containing the export date

### Raster and custom code views

If the view is of the raster or custom code type, the download tool will display a simple link to an external resource. It can either be a download link or a link to a web page where the data is available.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198585049-3c597f20-3470-4fdd-8cbc-fb01b4573f06.png" width="600px">
  <br>
  <i>Figure 5: Download tool interface for raster and custom code views</i>
</p>
