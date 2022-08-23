**Source layers are linked to the project from which they were uploaded. This means that data cannot be accessed from any project to create views.**

***

# Data preparation
Before adding a new source layer to MapX, it is necessary to prepare your spatial dataset to be compatible with MapX. 

The user should pay attention that:
- the geometries of the layer are valid,
- the attribute table is correctly encoded in UTF-8, 
- the columns of the attribute table are associated to the right data type (e.g. a text attribute doesn't offer the same styling possibilities of a numerical attrbute),
- the file is saved in one of the supported formats of MapX



### Supported formats:


Format | Drag and drop | Upload module | export
-- | -- | -- | -- 
GeoJSON | Yes | Yes | Yes 
GeoPackage (only vector features) | No <sup>3</sup>  | Yes | Yes 
SQLite | No <sup>3</sup> | Yes | Yes 
KML | Yes <sup>1</sup> | Yes <sup>1</sup>  | Yes <sup>1</sup> 
ESRI Shapefile (in a .zip archive) | Yes <sup>1</sup>| Yes <sup>1</sup> | Yes 
DXF | No <sup>3</sup> | Yes <sup>1,</sup><sup>4</sup>  | Yes <sup>1</sup> 
CSV | No <sup>3</sup> | Yes <sup>1,</sup><sup>4</sup>  | Yes <sup>1</sup> 
GPX (GPS eXchange Format) | Yes <sup>1</sup> | Yes <sup>1</sup> | No <sup>2</sup> 

1. partial support, data could be altered, missing attribute, missing geometry
1. driver error
1. not yet available
1. need SRS assignation


***
### Supported geometries 
**Geometry primitives**: Point, LineString & Polygon

**Multipart geometries**: MultiPoint, MultiLineString & MultiPolygon

MapX only partially supports GeometryCollection. For this reason, the MapX team recommends that you do not use this type of geometry to upload your data into the platform.

***

# Data publication

The upload function can be reached in two different ways in MapX interface. 1) The **Add a source layer** button in **Toolbox** and 2) the **drag and drop** method.

The **drag and drop** method only allows to upload datasets with **Spatial reference system (SRS) WGS 84 (EPSG: 4326)**.

The **Add a source layer** module offer a **reprojection option** instead. If your dataset is not in WGS 84, simply specify its SRS during the upload process.


***




## Add a source layer

1. Click on the **Add a source layer** button in **Toolbox** and, then, specify (1) a name for your dataset and (2) -_optionally_- its EPSG code, (3) click on **Browse…**, (4) select the file to upload to MapX database, and (5) click on **Open**.

![image](https://user-images.githubusercontent.com/30286565/186213288-eeaad01c-8655-4796-b6f5-622b55aab357.png)
![image](https://user-images.githubusercontent.com/30286565/186213358-ebef2f90-8c2c-41c0-b5b5-b4ac055b1f2f.png)

2. You will be notified in two different ways when the upload process is completed: 1 - a message will be sent to you in the MapX interface, and 2 - an email will be sent to your inbox.

![image](https://user-images.githubusercontent.com/30286565/186213415-58adab05-da44-45ea-9ad9-ae6a8b7e1c19.png)



***



## Drag and drop

1. Drag and drop your file from your computer to the map in MapX

![image](https://user-images.githubusercontent.com/30286565/186212561-47574b02-ac95-45bd-89da-735d2e04364d.png)

2. A progress bar indicates the status of loading.

![image](https://user-images.githubusercontent.com/30286565/186212546-544e519e-2388-41cb-81b1-7e2f5741d047.png)

3. Once your file is loaded, it will appear in the left panel on top of the list of views. An orange circle on the left side of the box, indicates that this specific type of view (item) is “Local GeoJSON”. It means that it is a dataset that was loaded in MapX and was temporarily saved in the local storage of your web browser. Your data can be viewed on map but a style cannot be associated with it.

![image](https://user-images.githubusercontent.com/30286565/186212518-b284a777-6695-4f14-aea5-dfc4c81417cd.png)

4. To add your dataset as a source to MapX (your dataset will be stored in the MapX database) (1) click on the view corresponding to your dataset, and (2) click on **Upload**.

![image](https://user-images.githubusercontent.com/30286565/186212500-f1e74f2a-e3b2-43a0-bd01-899335696269.png)

5. A pop-up appears. You must specify a name for your dataset and click on **Upload**.

![image](https://user-images.githubusercontent.com/30286565/186212445-fe49444a-cd5d-4eb1-9d22-9f83717252b7.png)

6. You will be notified in two different ways when the upload process is completed: 1 - a message will be sent to you in the MapX interface, and 2 - an email will be sent to your inbox.

![image](https://user-images.githubusercontent.com/30286565/186212409-f5e10708-b491-4968-983a-89a0df313614.png)

7. Once your dataset has been imported into the MapX database, it still appears in the left panel. If you want, you can delete the “Local GeoJSON” (view with the orange circle) by clicking on **Delete**, as your dataset is now stored in the database.

![image](https://user-images.githubusercontent.com/30286565/186212387-3c690a7a-1215-4e58-bac9-e6c9eaabcec9.png)
