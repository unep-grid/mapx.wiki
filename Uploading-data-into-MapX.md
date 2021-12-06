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

#### Geometry
- geometry primitives: Point, LineString & Polygon
- multipart geometries: MultiPoint, MultiLineString & MultiPolygon

MapX only partially supports GeometryCollection. For this reason, the MapX team recommends that you do not use this type of geometry to upload your data into the platform.
