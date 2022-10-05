## What is a view in MapX?

A two levels-data management system exists in MapX: "sources" and "views". Simply put, sources are raw spatial data stored in the **MapX** database while views are a cartographic representation of it. As you will see below, the concept of view can go beyond this simple definition.

The different types of views available in **MapX** are:

- **[Vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles/) views** are used to display on the map data published in the **MapX** database.
- **[Raster](https://docs.mapbox.com/help/glossary/raster/) views** are based on external data services as **MapX** does not support raster storage.
- **Custom coded views** are fully customisable views that allow, among other things, to display data from external sources or to implement advanced features (e.g. drop-down list, slider). Advanced knowledge in web development is required to code this type of view.
- **Story maps** are communication products consisting of a mix of spatial data and other types of information (text, images, graphes, videos).
- **Local GeoJSON views** are a special type of view allowing users to visualize their vector data without having to upload it to the **MapX** database. The data is thus temporarily stored in the user's browser.

The different view types are identifiable in MapX by the color of the circle displayed to the left of their title:
- green: vector
- purple: raster
- blue: story map
- red: custom code
- orange: local GeoJSON

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194010938-923531f0-439a-4da3-8820-cf7acfad7355.png">
  <br>
  <i>Figure 1: Types of view</i>
</p>

In the **MapX** interface, a view is presented as follows in the data catalog:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/194015816-dcbb69ec-ed67-4ed9-a94c-78a2b9ae4c3a.png" width="500px">
  <br>
  <i>Figure 2: Anatomy of a View</i>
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
  <i>Figure 3: Badges of a view</i>
</p>

The badges that can be displayed in a view are the following:

|Badge                                                                                                     |Description                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://user-images.githubusercontent.com/19908801/194005143-01e7dc32-5a20-47b7-9a72-500521fd31b1.png)|This view is temporarily associated with the current project. If MapX is reloaded, it will no longer be displayed.                                                      |
|![](https://user-images.githubusercontent.com/19908801/194005250-9717469c-ffc7-4bff-9b14-6ca70d7471e5.png)                                                                                                     |By clicking on this badge, users can consult the metadata of the view as well as that of the data source.                                                               |
|![](https://user-images.githubusercontent.com/19908801/194005251-9ad333e7-e20d-4d9f-b9bc-8012ba2d7a01.png)                                                                                                     |This badge indicates to the user whether or not they can edit the view. :warning: Views shared from other projects cannot be edited outside of the main project.|
|![](https://user-images.githubusercontent.com/19908801/194005252-6e96dcdc-ec7d-45a9-ba9b-8ae9f6102c20.png)                                                                                                     |This view was shared from another project.                                                                                                                              |
|![](https://user-images.githubusercontent.com/19908801/194005254-02360111-2e54-4754-a394-27cee314e52a.png)                                                                                                     |This view is public and can be visualized by all MapX users regardless of their role.                                                                                   |
|![](https://user-images.githubusercontent.com/19908801/194005256-be784cf0-4b1c-49f4-9491-7de02b79fd7f.png)                                                                                                     |This view is public but some metadata fields have not been filled in. To find out which fields are missing, just click on the badge.                                    |


