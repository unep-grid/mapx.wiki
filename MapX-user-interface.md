## Introduction

MapX is a web application constituted by an interactive map where geospatial layers can be displayed, a data catalog environment, and a set of functionalities (tools) to, among other things, interrogate, interact, export the data displayed in the map.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/93db165d-1cb6-42e8-a84a-2de6e399dd4b">
  <br>
  <i>MapX user interface elements</i>
</p>

The MapX user interface is made up of 4 distinct elements which complete the interactive map and which are:

1. The **Work environment** contains several key elements of MapX: the **Data catalog** which allows users to select views to display on the map, the **Toolbox** and the **Search tool**. This environment also allows users to register in the application, select a project to explore and change the interface language.
2. The **Menu bar** contains the **Navigation buttons** that allow interaction with the map (e.g. zoom, rotation, theme, globe mode) and provides access to some of the MapX tools such as the **Map composer** or the **Sharing tool**.
3. The **Notification panel** informs users if an error has occurred in MapX. In addition, some tools (e.g. download) send information to users via the notification system.
4. The scale of the map as well as the coordinates of the pointer are displayed in this area.

**Tip**: Except for the scale and pointer coordinates, other interface elements can be hidden by clicking on the square buttons located in the corners of the application.

## Work environment

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191923569-5bb4af16-0caa-4045-9044-713e2aba5835.png" width=500>
  <br>
  <i>Project, login and language buttons</i>
</p>

### Project

Each project gives access to a specific data catalog that is defined by a topic, geographic location or mission of the institution that manages the project.

By default, the "HOME" project is loaded (as in the figure above). If a user previously visited MapX within the last 30 days, the last project they consulted will be loaded. Users can change project and explore MapX content by clicking on the dedicated button (name of the current project). A panel listing all the projects to which they have access (public and private projects in which they are members) is displayed in the interface.
 
<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191923071-adb736e8-ac01-4d17-82e4-c2be2a640f41.png" width=400>
  <br>
  <i>List of projects available to the user</i>
</p>

### Login

No password to remember! To login in MapX, users only have to provide their email address to receive a single use password valid for 20 minutes. If after a few seconds no email from <bot@mapx.org> is visible in your inbox, don't forget to check your SPAM folder. By logging in MapX, users have access to additional functionalities and datasets/content according to their privileges in the different projects.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191929743-17310fea-9300-4461-b460-2ef973810477.png" width=400>
  <br>
  <i>Login panel</i>
</p>

### Language of the interface

The MapX user interface is currently available in all the UN's six official languages (Arabic, Chinese, English, French, Russian, Spanish) and in German, Bengali, Dari/Persian and Pashto. It can be changed simply by clicking on the dedicated button. Note that only the interface is translated into these languages. The data itself remains in the language provided by the publishers.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191956765-8a3e154a-8698-4ac3-8576-86c2dfeb9985.png" width=600>
  <br>
  <i>Language panel</i>
</p>

### Data catalog

In a project, the data catalog is available in the **Project’s views** tab. The list of views in the data catalog depends on the user's role in the project. Each of these views can be consulted by clicking either on its title or on the colored circle next to the title. This action will display the geospatial layer on the map and will expose data specific functionalities and settings to the users. Views in catalog can be filtered by keyword(s) or using one of the available filters under **Advanced filter**.

#### Filtering views

Users can filter views that are available on the list through keyword(s). The process can be performed by typing manually the keyword(s) in the text field below the name of the project. The keywords are searched in title and abstract of all available views for the selected project and on the metadata of the source layers from which the views were generated. Views can also be filtered by features from the **Advanced filter** module. Multiple selection is allowed and can be managed in two different ways depending on the user’s choice at the bottom of the module: 1) “Intersection” (default) or 2) “Union”. The first option displays views that satisfy all parameters while the second results in a larger list of views, where displayed views are those that satisfy at least one parameter. Finally, views can be filtered according to their status (active on map or not).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191980169-85fa96b6-6919-446c-ac16-ea5a6d7c8992.png" width=500>
  <br>
  <i>Advanced filter module</i>
</p>

#### Sorting views

The order of the views in the views’ panel can be customized by each user with a simple dragging action operated on the title of the view or by using predefined alphabetic and date sorting methods. Furthermore, each user can customize the appearance of its panel by grouping views into user-made “categories” that can be seen as containers for views that cover the same topic (i.e., “contextual layers” vs “biodiversity”) or share any similarity.

The category-dedicated module is the environment that offers the possibility to create new categories, rename them and change their identity color within the views panel. The module can be accessed by right clicking on the views panel or, directly, on a view. If a new category is created after a right click on a view, the view is automatically added to the new category. Otherwise, the new category will be empty. Views can be inserted to and removed from each category by dragging them across the panel. Users can create as many categories and sub-categories as needed and move views as they please within the panel of a project. The category module also offers two sorting methods for views: by alphabetic order and by date. The action applies to the content of a category. If no category exists, the sorting will affect the whole catalog.

Users can save their data catalog organization in their web browser without affecting the way other users experience the project by clicking on “Save this state locally” in the categories’ module. Please mind the fact that using a different browser or clearing the cache from your browser will reset the organization of all projects in their original state. The original state is the organization of the views panel as it is defined by the administrator of the project (i.e., the best way to explore its content). This action can also be accomplished voluntarily by clicking on the option “Reset original state” from the categories’ module. Users should not forget to click “Save this state locally” after loading the original state or after any modification of the organization.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/191984857-7f58f343-8fad-450a-9182-c1401e180f5a.png" width=700>
  <br>
  <i>Categories’ module</i>
</p>

## Toolbox (basics)

The toolbox offers users a series of tools for creating and editing content in MapX, managing projects and members, and perform some basic analysis on their data. Depending on the user's role in the project, the list of available tools varies. The tools presented in this section are those available to users with a public role. Advanced tools are presented and described in the Advanced tools chapter.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216624916-10db234d-8b31-4a0f-9ab7-6e2f943874cb.png" width=450>
  <br>
  <i>Toolbox basic tools</i>
</p>


1. **URL Mirror helper**: MapX requires that the connection to external resources (e.g. web services, APIs) be secure (i.e., https) and that [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) be enabled. To bypass this restriction, a system has been developed by the MapX team which allows to generate a valid link from any URL.
2. **Clear cached data**: This tool allows to remove all cached data set by MapX, including map tiles, GeoJSON layers, drafts, WMS responses, summaries and custom scripts. This tool will only impact data stored in the user's browser. No data will be removed server side.
3. **Reset default panel sizes**: Panels and menu bars can be resized in MapX. All modifications made by the users are cached in their browser to keep them from session to session. This tool simply allows users to reset the interface of MapX.
4. **Get search API key and configuration**: All the information to use the MapX search tool API is provided in this tool. The API technical documentation is available [here](https://github.com/unep-grid/mapx/wiki/Search-tool-API).
5. **Theme configuration**: The MapX user interface as well as the basemap can be customized from this tool. For each element, users can enable/disable its display, and change its color and/or opacity. If the element is a text/label, its font can also be changed. These modifications are only effective during the current session and will therefore not be preserved if MapX is reloaded. However, if you want to keep your custom theme for future sessions, it is possible to export it in `JSON` format on your computer and then import it as needed.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/236398889-623006db-18d5-4a11-af1b-4aa811ad3ef3.png"  width=400>
  <br>
  <i>Theme configuration</i>
</p>

6. **MapX version and changelog**: This tool allows users to consult the version of MapX they are using as well as the change-log of the application listing all the improvements, bug fixes and new functionalities deployed over the versions.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216625258-e33eab75-8572-4b6c-bd31-070ec4e7f404.png" width=450>
  <br>
  <i>MapX changelog</i>
</p>


## Search tool

The **Search tool** enables users to do a full-text search on the MapX public catalog. Views that are returned by the tool can be filtered, displayed in the map and/or added to the current project if the user's privileges allow it (i.e., publisher, admin).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/192721095-66804104-50ee-403a-be58-2df99b857485.png" width=450>
  <br>
  <i>Search tool</i>
</p>

The **Search tool** and its use are documented in detail [here](https://github.com/unep-grid/mapx/wiki/Search-tool-UI).

## Menu bar

The right-side **Menu bar** contains the **Navigation buttons** that allow interaction with the map and provides access to some of the MapX tools. All of these buttons/tools are accessible to users regardless of their role in MapX.

### Navigation buttons

| Button                                                                                                     | Description                                                                                           |
|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| ![](https://user-images.githubusercontent.com/19908801/192723136-e42c0bea-8ea1-4660-8683-8eb23402eca9.png) | Restore default map northing and tilting                                                              |
| ![](https://user-images.githubusercontent.com/19908801/192728411-74d9b63c-ad2e-4afc-b51f-c2742c6ed5d8.png) | Zoom in                                                                                               |
| ![](https://user-images.githubusercontent.com/19908801/192729630-354499a8-b900-4262-b67e-4ba44e9f2f99.png) | Zoom out                                                                                              |
| ![](https://user-images.githubusercontent.com/19908801/192728420-e5a14b8d-4989-4879-b1e8-ffc9f51b6509.png) | Rotate the map to the left                                                                            |
| ![](https://user-images.githubusercontent.com/19908801/192728421-e4465951-d54c-4a56-8416-0bdfc732aad0.png) | Rotate the map to the right                                                                           |
| ![](https://user-images.githubusercontent.com/19908801/192728430-6f2a923d-5748-44c1-8d05-b9c83df85c07.png) | Enable/disable 3D terrain mode in the map                                                             |
| ![](https://user-images.githubusercontent.com/19908801/192728435-a1782cf0-2c67-4583-a33d-a4cd49ab3f64.png) | Enable/disable the aerial photography theme                                                           |
| ![](https://github.com/unep-grid/mapx/assets/19908801/8afb48ec-3f6a-4daa-9f05-320fa12cdd2e)                | Enable/disable the globe mode                                                                         |
| ![](https://user-images.githubusercontent.com/19908801/192728440-d2d0cb9a-fb24-4f6e-9d3f-ccc0bb36627b.png) | Change MapX theme. This will change the appearance of the basemap as well as the MapX user interface. |

In addition to the navigation buttons, some interactions with the map can also be done via mouse and keyboard:
- Dragging through the map can be performed by clicking the left button of the mouse and moving the pointer. 
- Zoom can be performed by scrolling the mouse’s wheel. 
- Clicking `Shift` and dragging with the mouse allows selecting an area where to zoom in.
- Clicking the right button of the mouse (or clicking `Ctrl` and clicking the left mouse button) and moving the pointer allows the map to be tilted and rotated.

### Tools

|Button                                                                                                    |Description                                                                                          |Link to the specific documentation                                 |
|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
|![](https://user-images.githubusercontent.com/19908801/192738448-dfc2cab9-c3dc-42f3-8e60-31393b1e4725.png)|Map composer                                                                                         |[link](https://github.com/unep-grid/mapx/wiki/Map-composer)   |
|![](https://user-images.githubusercontent.com/19908801/192738455-657b2f83-bebe-470b-9ec0-c5be48e73314.png)|Draw tool                                                                                            |[link](https://github.com/unep-grid/mapx/wiki/Draw-tool)      |
|![](https://user-images.githubusercontent.com/19908801/192738456-9ab68d3d-9c19-4af5-82b1-56c93515e2fa.png)|Sharing manager                                                                                      |[link](https://github.com/unep-grid/mapx/wiki/Sharing-Manager)|
|![](https://user-images.githubusercontent.com/19908801/192738450-cf09b822-cce9-419c-ba5a-14a21c30a3ec.png)|Highlight vector features                                                                            |[link](https://github.com/unep-grid/mapx/wiki/Highlight-vector-features)                                                           |

### Others

|Button                                                                                                    |Description                                                                                          |
|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
|![](https://user-images.githubusercontent.com/19908801/192728425-6a463947-2428-42b1-a89b-0e0ae84cf9b8.png)|Enable/disable fullscreen mode                                                                       |
|![](https://user-images.githubusercontent.com/19908801/192728443-ee333ecd-45ba-4802-80a9-884f80fcb234.png)|Terms of use                                                                                         |
|![](https://user-images.githubusercontent.com/19908801/192728446-ce622239-1733-4a53-b957-61cb7cda42cf.png)|Report a bug / feature request (link to the MapX GitHub repository)                                  |
