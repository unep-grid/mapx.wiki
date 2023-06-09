## What is a view in MapX?

A two levels-data management system exists in MapX: "sources" and "views". Simply put, sources are raw spatial data stored in the MapX database while views are a cartographic representation of it. As you will see below, the concept of view can go beyond this simple definition.

The different types of views available in MapX are:

- **[Vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles/) views** are used to display on the map data published in the MapX database.
- **[Raster](https://docs.mapbox.com/help/glossary/raster/) views** are based on external data services as MapX does not support raster storage.
- **Custom coded views** are fully customisable views that allow, among other things, to display data from external sources or to implement advanced features (e.g. drop-down list, slider). Advanced knowledge in web development is required to code this type of view.
- **Story maps** are communication products consisting of a mix of spatial data and other types of information (text, images, graphes, videos).
- **Local GeoJSON views** are a special type of view allowing users to visualize their vector data without having to upload it to the MapX database. The data is thus temporarily stored in the user's browser.

The different view types are identifiable in MapX by the color of the circle displayed to the left of their title:
- green: vector
- purple: raster
- blue: story map
- red: custom code
- orange: local GeoJSON

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194010938-923531f0-439a-4da3-8820-cf7acfad7355.png">
  <br>
  <i>Types of view</i>
</p>

In the MapX interface, a view is presented as follows in the data catalog:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194015816-dcbb69ec-ed67-4ed9-a94c-78a2b9ae4c3a.png" width="500px">
  <br>
  <i>Anatomy of a View</i>
</p>

1. view title
2. badges associated with the view
3. legend of the style applied to the data
4. abstract providing users with key information to understand the data
5. tools associated with the view

To display the data associated with a view on the map, simply click the button next to the view’s title. Multiple views can be activated at the same time. When this is the case, the order in which views are displayed in the map is defined by the position of the views in the catalog. It is possible to modify the order by grabbing the view with the pointer and dragging it in the catalog to change its position.

## Badges

Each view is coupled with a series of badges giving users key information about the view. These badges are displayed to the right of the view title.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194006680-30a7984c-bb4e-4775-af2e-1eb29385e77e.png">
  <br>
  <i>Badges of a view</i>
</p>

The badges that can be displayed in a view are the following:

|Badge                                                                                                     |Description                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://user-images.githubusercontent.com/19908801/194005143-01e7dc32-5a20-47b7-9a72-500521fd31b1.png)|This view is temporarily associated with the current project. If MapX is reloaded, it will no longer be displayed.                                                      |
|![](https://user-images.githubusercontent.com/19908801/194005250-9717469c-ffc7-4bff-9b14-6ca70d7471e5.png)                                                                                                     |By clicking on this badge, users can consult the metadata of the view as well as that of the data source.                                                               |
|![](https://user-images.githubusercontent.com/19908801/194005251-9ad333e7-e20d-4d9f-b9bc-8012ba2d7a01.png)                                                                                                     |This badge indicates to the user whether or not they can edit the view. ⚠ Views shared from other projects cannot be edited outside of the main project.|
|![](https://user-images.githubusercontent.com/19908801/194005252-6e96dcdc-ec7d-45a9-ba9b-8ae9f6102c20.png)                                                                                                     |This view was shared from another project.                                                                                                                              |
|![](https://user-images.githubusercontent.com/19908801/194005254-02360111-2e54-4754-a394-27cee314e52a.png)                                                                                                     |This view is public and can be visualized by all MapX users regardless of their role.                                                                                   |
|![](https://user-images.githubusercontent.com/19908801/194005256-be784cf0-4b1c-49f4-9491-7de02b79fd7f.png)                                                                                                     |This view is public but some metadata fields have not been filled in. To find out which fields are missing, just click on the badge.                                    |

## Tools

Each view in MapX offers a series of tools which allow among other things to configure it or to interact with the data. The number of tools available for a view varies according to its type and the user's role in the project.

Here is the complete list of tools that you will encounter when using MapX (some tools are described in detail in dedicated pages or later in this one):

| Tool                                       | Icon                                                                                                       | Type of view<SUP>1</SUP> | Restriction<SUP>2</SUP> | Description                                                                                                                                                                                                                                                                                                                                                     |
|--------------------------------------------|------------------------------------------------------------------------------------------------------------|--------------------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Zoom to all features                       | ![](https://user-images.githubusercontent.com/19908801/194045290-867c88cd-4f44-4dcd-a60c-b19af1b1f6da.png) | rt, vt, lg               | no                      | Zoom to all features (dataset extent)                                                                                                                                                                                                                                                                                                                           |
| Zoom on displayed features                 | ![](https://user-images.githubusercontent.com/19908801/194045291-8311a448-7284-41d9-b42d-041a2c884a1a.png) | vt, lg                   | no                      | Zoom to visible features (extent covered by the features displayed on the map)                                                                                                                                                                                                                                                                                  |
| Reset the view                             | ![](https://user-images.githubusercontent.com/19908801/194046932-eaeb0235-bb5c-4b9a-9d82-74791719de4b.png) | rt, vt, cc, lg           | no                      | Reset the view to its original state                                                                                                                                                                                                                                                                                                                            |
| Settings                                   | ![](https://user-images.githubusercontent.com/19908801/194045295-d007ed65-78d3-47c5-b485-76dab37b60b3.png) | rt, vt, cc, lg           | no                      | Depending on the type of data, different data filter options may be available: filter by value, numeric value or/and date. Transparency of the view can also be adjusted from this tool.                                                                                                                                                                        |
| Upload                                     | ![](https://user-images.githubusercontent.com/19908801/221505960-c0f5e3bb-9441-4d32-a598-0bf60d7c24ce.png) | lg                       | yes                     | This tool allows users to upload a local GeoJSON to the MapX database. More information [here](https://github.com/unep-grid/mapx/wiki/Sources#drag-and-drop).                                                                                                                                                                                               |
| Download the data                          | ![](https://user-images.githubusercontent.com/19908801/194045296-dcd95dc7-02a1-4593-aaab-be83785305fb.png) | rt, vt, cc, lg           | no                      | This tool allows users to download the spatial dataset associated with the view. Depending on the type of view, the process can rely on a link to an external file (raster and custom code views) or offers an interactive tool to set export options (vector tiles views). More information [here](https://github.com/unep-grid/mapx/wiki/Download-tool). |
| Code template / boilerplate / other format | ![](https://user-images.githubusercontent.com/19908801/194045298-a20353db-1c6e-4086-8bb7-740faa4010e4.png) | vt                       | no                      | This tool allows users to copy the style of a MapX vector view and use it in diverse contexts. More information [here](https://github.com/unep-grid/mapx/wiki/Code-share).                                                                                                                                                                                 |
| Attribute table                            | ![](https://user-images.githubusercontent.com/19908801/194045301-0ec9b59f-4dd9-4e69-97f7-b87301f2dc4a.png) | vt                       | no                      | This tool allows user to consult the attribute table of a vector view. More information [here](https://github.com/unep-grid/mapx/wiki/Attribute-table).                                                                                                                                                                                                    |
| Edit this view                             | ![](https://user-images.githubusercontent.com/19908801/194046931-159555a2-5518-473d-8b5d-7a60e0c5cd64.png) | rt, vt, cc, sm           | yes                     | Configure this view                                                                                                                                                                                                                                                                                                                                             |
| Edit dashboard                             | ![](https://user-images.githubusercontent.com/19908801/194045303-5588fa5b-8e11-400d-b3fe-bac393f894ac.png) | rt, vt, cc, lg           | yes                     | (De)activate and edit the dashboard associated with this view                                                                                                                                                                                                                                                                                                   |
| Set the style of this view                 | ![](https://user-images.githubusercontent.com/19908801/194046384-aa99dd08-71da-42d5-93ef-3c885a781bd9.png) | vt                       | yes                     | Set the style of this view. The way the symbology and the legend are built can be defined here and can be edited at any time.                                                                                                                                                                                                                                   |
| Remove this view                           | ![](https://user-images.githubusercontent.com/19908801/194045306-4d49e133-14a9-48d0-bf3e-e90d0fcbe6fd.png) | all                      | yes                     | Remove this view from the MapX database. ::warning This operation is permanent and cannot be undone.                                                                                                                                                                                                                                                            |
| Share this view in another project         | ![](https://user-images.githubusercontent.com/19908801/194045307-17db8ce3-ffd5-4b80-968f-9e0194a2ccc2.png) | all                      | yes                     | Share this view to another project where your role is at least “publisher”. The access restrictions of the view will be conserved in secondary projects.                                                                                                                                                                                                        |
| Open original project                      | ![](https://user-images.githubusercontent.com/19908801/194045309-29bc0970-5a33-4a15-b6b8-6f3be5b107a1.png) | all                      | no                      | Open the project where the view was originally published. If the project is private, only members of the project will be able to load it.                                                                                                                                                                                                                       |
| Import as external view                    | ![](https://user-images.githubusercontent.com/19908801/221506234-a0ca84e2-ef06-47d5-a60c-6ecb2c67f044.png) | rt, vt, cc, sm           | yes                     | Import this view to the current project                                                                                                                                                                                                                                                                                                                         |
| Remove / unlink this temporary view        | ![](https://user-images.githubusercontent.com/19908801/221506348-4a04a751-8907-4f97-a79c-39128204f754.png) | rt, vt, cc, sm           | no                      | Remove / unlink this temporary view from the current project                                                                                                                                                                                                                                                                                                    |
| Edit code                                  | ![](https://user-images.githubusercontent.com/19908801/194045311-96006f14-b6ad-4902-8c8c-a013bffa12e1.png) | cc                       | yes                     | Edit the code of a custom view                                                                                                                                                                                                                                                                                                                                  |
| Read this story map                        | ![](https://user-images.githubusercontent.com/19908801/194045312-fc21a107-c521-4ce7-a4e5-8a8b2884f9f1.png) | sm                       | no                      | Play the Story map                                                                                                                                                                                                                                                                                                                                              |
| Edit story map                             | ![](https://user-images.githubusercontent.com/19908801/194046631-1ccf3aa0-adda-4307-9781-be9f7dd6edd2.png) | sm                       | yes                     | Edit the structure and content of the Story map                                                                                                                                                                                                                                                                                                                 |

<SUP>1</SUP> vt = vector; rt = raster; sm = story map; cc = custom code; lg = local GeoJSON

<SUP>2</SUP> access to these tools will depend on the rights specified in the view and your role in the project

## Querying and filtering data

When a feature is selected/clicked on the map, a pop-up showing its attribute values is displayed. The list of attributes is determined by the view creator in its settings (i.e. secondary attributes). It is possible to filter the data displayed on the map from this pop-up by clicking on any attribute values (vector views only). By doing so, only features having the selected attribute value will be displayed on the map. If several values are clicked, filters will be combined with the logical operator `OR` meaning that all features satisfying at least one filter/condition will be displayed on the map. To return to the initial state of the view, simply close the pop-up or click elsewhere in the map.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201324227-5edd5dad-2912-42f0-a39d-2c468d57da17.gif" width="800px">
</p>

Data can also be filtered from the interactive legend of vector views by clicking on any rules which will trigger a filter on the map.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201322429-09460337-6d06-4a10-8398-6f848c5692fa.gif" width="800px">
</p>

Other data filter tools (e.g. time-slider) are available to users from the dedicated tool (see the above section).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201345297-23836fb2-1d2b-4211-bf35-7275f3d65666.gif" width="900px">
</p>

## Publication of new views

As described above, there are currently 4 types of views in MapX which all have particularities in their publishing process. In this section, the publishing process is described in detail for vector views and then the specifics of raster and custom codes views will be discussed. Story maps are covered in chapter **6. Story maps**.

Remember that publishing (and editing) views is limited to publishers and administrators.

### Vector views

#### Creating a new view

1. To add a view, click on **Create a new view** from the **Toolbox**.
2. In the panel:
   1. Select the desired type of view (vector, raster (WMS/WMTS), story map or custom code) - select **Vector tiles** to create a new view based on a source stored in MapX database
   2. Define the view title
   3. Click on **Create** to validate. A message will confirm that everything went well.
      <p align="center">
        <img src="https://user-images.githubusercontent.com/19908801/201612864-29a427e2-ff56-4a08-9c1e-8507aa5a20d0.png" width="400px">
        </br>
      </p>
      <p align="center">
        <img src="https://user-images.githubusercontent.com/19908801/201613211-84ac875f-fde0-4a0a-b77e-ae55b655c70c.png" width="400px">
      </p>

3. The new view is now available in the left panel but it is empty.
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201603716-90c25e05-2b3f-440a-8ca7-1ffef0446b0f.png" width="800px">
   </p>

#### configuring a view

1. To configure a vector view, click on it and then click on **Edit this view**:
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201613662-6f9707d9-7962-486e-8fb8-ba753c09b0ea.png" width="200px">
   </p>

2. A configuration panel appears, fill out the form and once it is done, click on **Save**.
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201616010-5ef8ae33-525b-41ea-8ad0-4bcda394ff94.png" width="350px">
   </p>

    1. View title *[multilingual]*
    2. Small description of your view (data, source, etc.) *[multilingual]*
    3. Select other projects where the view will be visible. The view will not be editable from these projects.
    4. Define who can access this view in MapX
    5. Define who can edit this view in MapX
    6. Select the source layer from the database
    7. Type of geometry (cannot be changed)
    8. Select the source attribute to display in the view
    9. Select secondary attribute(s) to be displayed in the pop-up and in the attribute table, and/or used in the dashboard
    10. Get layer summary
    11. Add a mask to the view. This will produce an intersection between the two data sources (useful to observe overlapping features).
        <p align="center">
          <img src="https://user-images.githubusercontent.com/19908801/201616622-87ae0458-e55f-4b59-9803-dc7233902e2e.png" width="350px">
        </p>

The view is now configured. The selected source variable is displayed on the map when the view is activated but no style has been defined.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201606904-9b6addc1-fde8-4d6d-955b-26b636530ce9.png">
</p>

#### Creating a style

1. To create a style for a vector view, click on **Set the style of this view**:
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201617251-7bc5b911-4ea6-4a13-8cb7-b400f88e15d4.png" width="200px">
   </p>

2. A configuration panel appears, fill out the form and once it is done, click on **Save**.
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201605614-7e89e522-8ea0-4480-925a-4bbb777a662a.png" width="450px">
   </p>

   1. Missing values: rule allowing to style NA/null value.
   2. Rules to classify the data displayed in the map can be set manually:
      - `+` Rule: add a class in the legend.
      - Value: values defining the intervals of each class.
      - Label: labels will be displayed in the view’s legend in the left panel.
      - Color, opacity & size: each class can be set independently of each other.
      - Symbol: additional symbol can be added to each class feature.
   3. The **Auto style** tool automatically classifies data according to a **Number of bins** and **Binning method** (user-defined). Two visualization modes are available:
      1. **Colors**: a color ramp is selected by the user and from this, a color is assigned to each class automatically. In addition, it is  possible to define a size (points and lines only) and an opacity which will be attributed to all classes.
      2. **Sizes**: a size is automatically calculated for each class between a start and end value defined by the user. In addition, it is possible to define a color and an opacity which will be attributed to all classes.

      A click on **Update rules** transfers all generated rules to the main **Edit style** panel.

      <p align="center">
        <img src="https://github.com/unep-grid/mapx/assets/19908801/afd6e718-80db-429e-9f3c-ca7af304bbd2">
      </p>
   4. Include upper bound in interval: if checked, the intervals will include the upper bound. Whatever option is selected, the minimum and maximum value are always included in the first and last intervals.
   5. Reverse displayed layers order: if checked, the layer stack will be reversed (the top rule will draw a layer at the bottom of the stack).
   6. Show symbol with label: if using symbols with point data, should MapX add labels around it?
   7. Zoom settings: option to vary the size of the points according to the zoom level.
   8. Custom style (advanced users - requires knowledge of Mapbox style specifications): creating a style by directly editing the view code. More information in Mapbox documentation.
   9. Legend title *[multilingual]*: title you want to give the legend.

***

##### Classification methods

- **Equal interval** divides the range of values into equal-sized classes. MapX determines automatically where the breaks should be depending on the number of classes you specified. This type of classification is best used for continuous data such as precipitation or temperature.

- **Quantile** divides the range of values into classes containing an equal number of features. It is best used for data that is evenly distributed across its range.

- **Natural breaks (Jenks)** generates classes based on natural groupings inherent in the data. Breaks are calculated in a way that best groups similar values together and maximizes the differences between classes. It is best used for data that is unevenly distributed but not skewed toward either end of the distribution.

- **Head/tail breaks** is a classification scheme for grouping data with a heavy-tailed distribution that is characterized by a majority of small values in the tail and a minority of large values in the head (i.e., heavily right skewed). Heavy tailed distributions are commonly characterized by a power law, a lognormal or an exponential function.

For more information and examples, see the sources on which this section is based:

- [ArcGIS Pro Help](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/data-classification-methods.htm)
- [Essentials of Geographic Information Systems v1.0](https://saylordotorg.github.io/text_essentials-of-geographic-information-systems/s10-03-data-classification.html) by Saylor Academy
- [Head/tail breaks](https://en.wikipedia.org/wiki/Head/tail_breaks) on Wikipedia

***

Once the style is defined, it will be applied to the layer automatically when it is consulted from the data catalog.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201605419-c7da8539-7d94-41d4-a8de-91bfab690e43.png">
</p>

If the vector view contains polygon type features, an additional option is present in the **Edit style** panel which allows to (de)activate and configure an outline (applied to every rule defined in the style).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216604724-38bcf470-3898-4319-be1f-803d0ce115c9.png" width="500px">
</p>

## Raster views

Unlike vector views which displays data published in the MapX database, raster views can only display data from external sources. They support Web Map Service (WMS) and Web Map Tile Service (WMTS) protocols from platforms that comply with the Open GeoConsortium (OGC) Standards. Their configuration differs a little from that of vector views:

- the external data source and the source metadata are defined from the view's configuration panel.
- the style of the layer and the legend are defined by the data provider and not in MapX.

After having created a new raster view, publishers can use the additional fields in the configuration panel to set up the data source and to fill the metadata.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201645784-edbd4d18-a0cf-4ad2-8cc1-3eeea0ba5e16.png" width="400px">
  <br>
  <i>Addition fields in the raster views' configuration panel</i>
</p>

1. Size of the tiles: this value should match image dimensions (width x height in pixels) returned by the server. If the URL of the tiles server specifies other dimensions, it will not work.
2. Use URL mirroring: as MapX requires an https connection with CORS enabled to fetch external content, this option can be activated to solve issues related to a missing TLS certificate (e.g., `http` protocol instead of `https`) or misconfigured CORS headers. It will not work if TLS certificate is outdated or invalid.
3. Display WMS configurator: this tool allows to automatically build tiles and legend URLs for a WMS endpoint. Publishers can choose from a drop-down list of predefined endpoints or manually enter a WMS endpoint to get the list of available layers. Once the layer to be published in MapX has been selected, a click on the **Update generated URL** button will automatically generate the queries to fetch the tiles and the legend from the service. As for WMTS, the **WMS configurator** does not support this type of service. Queries must be entered manually in the dedicated fields.
   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/201645733-4af9835c-eba2-4a18-b6f6-01e1d1067b2a.png" width="400px">
     <br>
     <i>WMS configurator</i>
   </p>
4. URL of tiles endpoint: query to fetch the tiles (WMS/WMTS).
5. URL of the legend: query to fetch the legend. Please note that only the PNG format is supported.
6. Legend title *[multilingual]*: legend title to display in the view catalog.
7. Source metadata: since 2021, users can describe the view using the complete MapX metadata template (see [4. Metadata](https://github.com/unep-grid/mapx/wiki/Metadata)) within the raster view configuration panel. A link to download the data source can be provided in the **Source** section of the metadata template.

## Custom code views

To have a larger spectrum of solutions when creating a view, MapX allows developers (more details [here](https://github.com/unep-grid/mapx/wiki/Introduction#developer)) to code a view and thus customize it to their needs. Custom code views allow, among other things, to publish external data (raster and/or vector), to integrate advanced features such as sliders and/or drop-down lists or even to interact with the map (e.g. zoom in on specific areas). The development of this type of view is reserved for advanced users as it requires knowledge of JavaScript, HTML, CSS and the Mapbox library.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/221499041-a7200a1a-055a-4a98-bc00-127145e50d50.png" width="800px">
  <br>
  <i>Custom code view development interface</i>
</p>

As it is for raster views, users can describe the view using the complete MapX metadata template (see [4. Metadata](https://github.com/unep-grid/mapx/wiki/Metadata)) within the custom code view configuration panel.

If you are interested in developing your own custom code views, please contact the MapX team at: [info@mapx.org](mailto:info@mapx.org).

## Dashboards

⚠ To maintain the environment as flexible as possible, the creation and edition of dashboard is addressed to developers as coding skills are needed (JavaScript, HTML, CSS) but all users can interact with them regardless of their technical level.

In MapX, a dashboard is an informative environment which can be developed/coded in a view by publishers to complement and/or synthesize the information displayed on the map. It is composed of one or several elements called widgets which can contain for example an interactive graphic, some text, an image or even a video. Data from the view as well as data and/or media from external sources can be used in a dashboard to present relevant information to users. Dashboards can be used for example to show aggregated data at different geographic scales (e.g., global, national, local), temporal trends or the distribution of a variable by category (e.g., exports by sector of activity). There is almost no restriction on the way data can be processed (except for spatial operations) and then displayed in a dashboard.

As a dashboard is necessarily associated with a view, it is automatically displayed in the MapX interface when the view is opened from the data catalog. It can be resized from its active vertices, hidden by clicking on the icon in the bottom-right corner and even rearranged by the user (move and delete widgets). These actions are temporary and do not affect other users. The dashboard returns to its initial state when the view is consulted again.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/202470923-d66117ca-65ee-4240-ad01-63fe688a80d6.gif">
  <br>
  <i>Interactions with a dashboard</i>
</p>

In a dashboard, each widget can display data based on two major types of interactions with the map:
1. Static widgets show values that do not change with zoom or at click. Simply put, there is no interaction with the map.
2. Dynamic widgets allow interacting with the map through:
    1. zooming in and out
    2. clicking on specific features
    3. mouse hovering over specific features

The majority of widgets in MapX interact with the map via a click to display item-specific data in the widget.

If you are interested in developing your own dashboards, please contact the MapX team at: [info@mapx.org](mailto:info@mapx.org).


## Sharing views between projects

All types of views can be shared to other projects. Shared views are available without editing tools (i.e. view, style, dashboard) in secondary projects. Sharing can be done from the view editing panel by setting the name of the project(s) in which the view must be shared in the field **Other projects where the view is visible**. The available projects in which the view can be shared are those where the current editor is at least publisher. 

Views can also be imported into other projects by any user having reading right on it using the **Share this view in another project** tool (see [above](https://github.com/unep-grid/mapx/wiki/Views#tools)). However, this action can be performed only to projects in which the user is at least publisher. Views imported into a project are listed and can be removed from the project by publishers and administrators from the **Manage external views** available in the **Toolbox**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/201369854-a20fbec3-254d-4ec0-95fa-6f9dbcc766e0.jpg">
  <br>
  <i>Importing views</i>
</p>

