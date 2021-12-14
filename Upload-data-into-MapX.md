## Supported formats

Here is a list of formats supported by MapX for importing and exporting data:

Format | Import: drag and drop | Import: module | Export
-- | -- | -- | --
GeoJSON | yes | yes | yes
GeoPackage *(vector only)* | no<sup>3</sup>  | yes | yes
SQLite | no<sup>3</sup> | yes | yes
KML | yes<sup>1</sup> | yes<sup>1</sup>  | yes<sup>1</sup>
ESRI Shapefile | yes<sup>1</sup>| yes<sup>1</sup> | yes
DXF | no<sup>3</sup> | yes<sup>1,</sup><sup>4</sup>  | yes<sup>1</sup>
CSV *(tabular only)* | no<sup>3</sup> | yes<sup>1</sup>  | yes<sup>1</sup>
GPX | yes<sup>1</sup> | yes<sup>1</sup> | no<sup>2</sup>

<sup>1</sup> partial support, data could be altered, missing attribute, missing geometry<br>
<sup>2</sup> driver error<br>
<sup>3</sup> not yet available<br>
<sup>4</sup> need SRS assignation

#### Spatial reference system (SRS)
- Drag and drop: WGS 84 (EPSG: 4326)
- Upload module: this tool offers a reprojection option. If your dataset is not in WGS 84, simply specify its SRS during the upload process.

#### Types of geometry
- Geometry primitives: Point, LineString & Polygon
- Multipart geometries: MultiPoint, MultiLineString & MultiPolygon

MapX only partially supports GeometryCollection. For this reason, the MapX team recommends that you do not use this type of geometry to upload your data into the platform.

## A few tricks to import ESRI Shapefiles

### Structure for a successful import

ESRI Shapefiles being composed of multiple files, it's necessary to zip them in an archive to be uploaded in MapX. The files (at least: `.shp`, `.shx`, `.dbf` & `.prj`) should be located at the first level of the archive. 

If the files are not at the top level of the zip archive, the importation process will end up with an error that will be forwarded to you by email and in MapX's interface.

### Column format might not be respected

In a ESRI Shapefile, the column format in the dbf file may not be respected in the data. This can be problematic during the upload process in MapX. In PostgreSQL, the table will be created according to what is specified in the dbf headers. If the data stored in the dbf doesn't respect the format, the upload will most certainly fail.

**Example**
- header: Shape_Area,N,19,11
- value found in the dbf: 62124125000.00000000000

**Solutions (user side)**
- open & save the dbf in `R`
- delete problematic columns for the ESRI Shapefile
- save the ESRI Shapefile in another format such as GeoJSON

## Layer cleaning and simplification

Mapping performance and visualization experience could be heavily impacted by the quality and shape of the uploaded data. The simpler and cleaner the layer is, the smoother the experience will be. Sometimes, complexity is not negotiable and simplification is only advisable at render time, at a given zoom level. MapX handle this automatically. In other cases, the data can be poorly optimized and can be simplified without losing any meaningful information. In all cases, it is recommended to pre-process the data to improve the final user experience. There is a lot of tools to help: any GIS software have solutions. However, some specialized tools outperform all others, in terms of simplicity, quality and speed.

### Mapshaper

One of those tool that will help tremendously is [mapshaper](https://mapshaper.org). There is a lot of options and it has a nice GUI and a very performant command-line version. Here is a use case and a single command line to solve most of the issues encountered within a layer. 

The layer `CobVeg_180615.shp` has > 100'000 features, 75 classes in the main attribute (`Simbolo`), ~10 attributes and many polygons are vectorised rasters, at high resolution. The original file size is > 600MB. There are also encoding issues and line artefacts in many polygons. The strategy will be to simplify the arcs as much as possible without losing data and merge all geometries into a multi-features per class, and then convert back into cleaned single features. MapX requires data to have a specific projection type. Our layer has a `.prj' file, so we can handle the re-projection in the same step: 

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