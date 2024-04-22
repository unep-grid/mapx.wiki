## Publication of new sources

### Data preparation

Before adding a new source to MapX, it is necessary to prepare the spatial dataset to be compatible with the application. A  geographic information system (GIS) software such as [QGIS](https://www.qgis.org/en/site/) (cross-platform, free & open-source) or [ArcGIS Desktop](https://www.esri.com/en-us/arcgis/products/arcgis-desktop/overview) can be used to check the compatibility of your spatial dataset, to edit it and to convert it into another format if necessary.

Users should pay attention that:
- the geometries of the spatial dataset are valid
- the attribute table is encoded in UTF-8
- the columns of the attribute table are associated to the right data type (e.g. text attributes don't offer the same styling possibilities as numerical ones)
- the dataset is stored in a format supported by MapX

**IMPORTANT**: Dates must be stored in one of two formats `YYYY-MM-DD` or `YYYY/MM/DD`. If not, dates will be imported as text into the MapX database.

**IMPORTANT**: If your data has a time component and you want to activate the time-slider in MapX, you will need to preformat your dataset before importing it. To be integrated in a time-slider, dates must be stored in a column named `mx_t0` and time intervals must be stored in columns `mx_t0` (start date) and `mx_t1` (end date). The format of these columns must be [Unix epoch](https://en.wikipedia.org/wiki/Unix_time) (⚠ in seconds). Relevant information for converting from and to Unix epoch can be found at this address: [https://www.epochconverter.com/](https://www.epochconverter.com/). Alternatively, it is possible to perform date <-> epoch conversions using the [Field Calculator](https://docs.qgis.org/3.22/en/docs/user_manual/working_with_vector/attribute_table.html?using-the-field-calculator#using-the-field-calculator) in [QGIS](https://www.qgis.org/en/site/).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/217478734-3e08a358-e55e-4088-8b14-c2c42d88c441.png" width=800>
  <br>
</p>


### Supported formats

Here is a list of formats supported by MapX for importing and exporting data:

| Format                     | Import: module               | Import: drag and drop        | Export          |
|----------------------------|------------------------------|------------------------------|-----------------|
| GeoPackage *(vector only)* | yes                          | no                           | yes             |
| GeoJSON                    | yes                          | yes                          | yes             |
| ESRI Shapefile             | yes<sup>1</sup>              | yes<sup>1,</sup><sup>Z</sup> | yes<sup>1</sup> |
| SQLite                     | yes                          | no                           | yes             |
| KML                        | yes<sup>1</sup>              | yes<sup>1</sup>              | yes<sup>1</sup> |
| GML                        | yes<sup>1</sup>              | no                           | yes<sup>1</sup> |
| GPX                        | yes<sup>1</sup>              | yes<sup>1</sup>              | no<sup>2</sup>  |
| CSV *(tabular only)*       | yes<sup>1</sup>              | no                           | yes<sup>1</sup> |
| DXF                        | yes<sup>1,</sup><sup>3</sup> | no                           | no<sup>2</sup>  |
| PostgreSQL SQL Dump        | no                           | no                           | yes             |


<sup>1</sup> partial support, data could be altered, missing attribute, missing geometry<br>
<sup>2</sup> driver error<br>
<sup>3</sup> need SRS assignation<br>
<sup>Z</sup> ESRI Shapefiles being composed of multiple files, it's necessary to zip them in an archive to be uploaded with the drag and drop method. The files (at least: `.shp`, `.shx`, `.dbf`, `.cpg` & `.prj`) should be located at the first level of the archive.

#### Types of geometry
- Geometry primitives: Point, LineString & Polygon
- Multipart geometries: MultiPoint, MultiLineString & MultiPolygon

MapX only partially supports GeometryCollection. For this reason, the MapX team recommends that you do not use this type of geometry to upload your data into the platform.

### Data publication

_⚠ Sources are linked to the project in which they were uploaded and will only be accessible from there. Be careful to be in the right project when uploading sources._

There are two different ways to upload datasets to a project in MapX:
1. the **Add a source layer** tool (also called **Upload tool**)
2. the **drag and drop** method

#### Upload tool

1. Click on the **Add a source layer** button in the **Toolbox** to load the **Upload tool** in the MapX UI.

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222718982-4a3a0c1e-03c4-4339-b11d-cf6743c48b6d.png" width=450>
   </p>

2. Add the dataset(s) you want to import into MapX. For this, two methods are available (they can be combined):
   1. drag and drop your file(s) from your computer
   2. click on **Add files...** to open your device file browser and select your chosen file(s)

3. By default, the name of the dataset is assigned to the source that will be created in MapX. If required, you can edit it before the import.

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222720479-a50c5c28-0268-4c66-b4b3-67497f191914.png" width=450>
   </p>

4. The import of each dataset can be configured by expanding its **Settings** section:

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222720801-24286b5b-716e-47f2-8b7b-d24f7d635de1.png" width=450>
   </p>

   - **Automatically create a view**: creates a preconfigured view during the upload process using the data source. The view will automatically be added at the top of the data catalog.
   - **Enable WMS services**: In a public project, if public views are created using this source, enabling WMS service will automatically create a layer and a style (SLD) in the [MapX GeoServer](https://geoserver.mapx.org/geoserver/web/?0).
   - **Allow this source to be downloaded**: If the data license allows for redistribution, enabling this option will activate the [Download tool](https://github.com/unep-grid/mapx/wiki/Download-tool) for this data source for all users.
   - **Assign the SRS**: The upload tool will automatically retrieve the Spatial Reference System (SRS) of the dataset and will reproject it to [WGS 84](https://epsg.io/4326) (EPSG:4326), the SRS used to store all data in the MapX database. If you want to bypass this behavior, you can enable this option and manually select the SRS corresponding to your dataset.

5. If needed, you can remove a dataset from the **Upload tool** by clicking on the **X** button located in its upper left corner. Moreover, it is possible to empty the entire **Upload tool** by clicking on the **Reset** button.

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222730208-00bc37b3-6586-4ccd-b14b-90ca4a5bd7ea.png" width=450>
   </p>

6. Once configured, datasets can be imported into MapX one by one by clicking on the **Send** button located in their upper right corner or in bulk mode by clicking on the **Upload** button.

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222728074-53b810b2-aa06-4416-a8ee-723f10d4006c.png" width=450>
   </p>

   The import status can be consulted from the MapX notification panel:

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/222729187-cf41291a-acb0-44e7-bac3-54c3285b5b21.png" width=450>
   </p>

7. Once the upload process is completed, you will be notified by email. In the event of failure, the error is returned in the body of the email.

#### Drag and drop

_⚠ The **drag and drop** method only allows to upload spatial datasets with a SRS equal to [WGS 84](https://epsg.io/4326) (EPSG:4326)._

1. Drag and drop your file from your computer to the map in MapX.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30286565/186212561-47574b02-ac95-45bd-89da-735d2e04364d.png" width=650>
</p>

2. A progress bar indicates the status of loading.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30286565/186212546-544e519e-2388-41cb-81b1-7e2f5741d047.png" width=1000>
</p>

3. Once your file is loaded, it will appear in the data catalog on top of the list of views. An orange circle on the left side of the view indicates that its type is **Local GeoJSON**. This means that the data linked to the view has been temporarily stored in the local storage of your web browser and **not** in the MapX database.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30286565/186212518-b284a777-6695-4f14-aea5-dfc4c81417cd.png" width=400>
</p>

4. To add your dataset as a source to MapX (your dataset will be stored in the MapX database):

    1. click on the view corresponding to your dataset
    2. click on **Upload**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30286565/186212500-f1e74f2a-e3b2-43a0-bd01-899335696269.png" width=200>
</p>

5. The **Upload tool** automatically opens in the MapX interface with your dataset (**Local GeoJSON**) included. See the **Upload tool** section above for the rest of the operations.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/222697815-706a691f-19fe-484d-a3ae-ab6150ec8061.png" width=400>
</p>

6. Once your dataset has been added to the MapX database and to avoid duplicates, you can delete the **Local GeoJSON** (orange circle) by clicking on **Delete**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/30286565/186212387-3c690a7a-1215-4e58-bac9-e6c9eaabcec9.png" width=225>
</p>

### Tips & tricks

#### ESRI Shapefiles import: column format might not be respected

In a ESRI Shapefile, the column format in the dbf file may not be respected in the data. This can be problematic during the upload process in MapX. In PostgreSQL, the table will be created according to what is specified in the dbf headers. If the data stored in the dbf doesn't respect the format, the upload will most certainly fail.

**Example**
- header: Shape_Area,N,19,11
- value found in the dbf: 62124125000.00000000000

**Solutions (user side)**
- open & save the dbf in `R`
- delete problematic columns for the ESRI Shapefile
- save the ESRI Shapefile in another format such as GeoPackage

#### Layer cleaning and simplification

Mapping performance and visualization experience could be heavily impacted by the quality and shape of the uploaded data. The simpler and cleaner the layer is, the smoother the experience will be. Sometimes, complexity is not negotiable and simplification is only advisable at render time, at a given zoom level. MapX handle this automatically. In other cases, the data can be poorly optimized and can be simplified without losing any meaningful information. In all cases, it is recommended to pre-process the data to improve the final user experience. There is a lot of tools to help: any GIS software have solutions. However, some specialized tools outperform all others, in terms of simplicity, quality and speed.

##### Mapshaper

One of those tool that will help tremendously is [mapshaper](https://mapshaper.org). There is a lot of options and it has a nice GUI and a very performant command-line version. Here is a use case and a single command line to solve most of the issues encountered within a layer. 

The layer `CobVeg_180615.shp` has > 100'000 features, 75 classes in the main attribute (`Simbolo`), ~10 attributes and many polygons are vectorised rasters, at high resolution. The original file size is > 600MB. There are also encoding issues and line artefacts in many polygons. The strategy will be to simplify the arcs as much as possible without losing data and merge all geometries into a multi-features per class, and then convert back into cleaned single features. MapX requires data to have a specific projection type. Our layer has a `.prj` file, so we can handle the re-projection in the same step: 

```sh 
mapshaper-xl \
  CobVeg_180615.shp \
  -simplify 20% keep-shapes \
  -dissolve Simbolo copy-fields=Simbolo,CobVeg2013 \
  -explode \
  -clean \
  -proj EPSG:4326 \
  -o out/mapa_cobertura_vegetal_2015.shp
```
-> ~100'000 features, ~ 137MB

The option -explode is not required, but the upload and validation will be slower. However, the rendering time online for the end user will be faster : 

```sh 
mapshaper-xl \
  CobVeg_180615.shp \
  -simplify 20% keep-shapes \
  -dissolve Simbolo copy-fields=Simbolo,CobVeg2013 \
  -clean \
  -proj EPSG:4326 \
  -o out/mapa_cobertura_vegetal_2015.shp
```
-> ~75 multi features,  ~ 132MB

## Managing sources

In MapX, it is possible to define for each source:
1. which types of users can use the source layer to create views within the project
2. which type of users can edit the source layer (i.e., attribute table, metadata, settings)

Editors can also allow the dataset to be downloaded from the MapX interface (e.g. activation of the **Download** tool in all views using the source) and/or published in the GeoServer instance of MapX from which the dataset will be available through web services in compliance with the Open GeoConsortium (OGC) Standards.

Additionally, superusers have the option to enable global mode, allowing vector data sources to be accessible across all MapX projects. This enables publishers from all projects to utilize key data sources (e.g., UNMap, EEZ) for creating vector views in their projects or as a component of a join-type source.

Here are the steps to follow to configure a source:

1. To manage a source, click on the **Toolbox** tab and then on **Edit source settings**:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194057210-5f10bb32-6844-4f98-88d6-7aaf46659543.png">
</p>

2. A window appears, enabling you to manage all sources for which you have editing rights:
    1. Select the desired source.
    2. Configure the source as necessary:
       - Specify the types of users who can utilize or edit the source.
       - Activate any required services (e.g., allow download, publish in GeoServer).
       - Enable global mode to make the source accessible in all MapX projects (superusers only).
    3. Save your edits by clicking on **Update**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216616778-d3366fe4-4687-446b-8605-4170322f7de2.png" width="400px">
</p>
<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/02b0b1cd-18e8-477b-bab2-5fd4292f6e1e" width="400px">
</p>
<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/cadd7524-a7de-45f8-8425-cd2be561b551" width="400px">
</p>

You can erase a source from the database by clicking on **Delete**, but be careful this action is irreversible. A source can only be deleted if it has no dependencies (e.g., views, joins). At the bottom of the panel, a table indicates all its dependencies in detail.
