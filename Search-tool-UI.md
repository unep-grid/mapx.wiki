The **Search tool** enables users to do a full-text search on the MapX public catalog. Views that are returned by the tool can be filtered, displayed in the map and/or added to the current project if the user's privileges allow it (i.e. publisher, admin).

## General description

Users regardless of their privileges can access the **Search tool** from the left panel by clicking on the **Catalog** tab. The tool consists of five elements:

1. a field where search keywords can be specified
2. a button to access the help of the **Search tool** (this page)
3. a button to reset the search criteria
4. a button allowing access to advanced filter options
5. a list of results returned by the search tool
6. a footer where the number of views matching the search criteria is displayed

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/207256343-0ffad81e-2d6f-48c2-9eb5-7ad8a3174f6e.png" width=450>
  <br>
  <i>Search tool layout</i>
</p>

ℹ In the **Project's views** tab, the search field allows users to filter views within the current project, while the **Search tool** available in the **Catalog** tab allows users to search the MapX public catalog (cross-projects).

## How do I use the Search tool?

To perform a search, enter a series of keywords in the search field separated by a space. These keywords can be related to a specific topic, a geographic entity (e.g. country, region) or even a date. The **Search tool** is dynamic meaning that the list of views matching the search criteria is re-evaluated each time a new character is added in the search field.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176605055-73ffe3eb-65ee-4edd-a258-93b1f7c063ea.gif" width=450>
  <br>
  <i>Full-text search</i>
</p>

### Structure of a result

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176606319-3ac3f262-beb2-4cb3-95af-5ccaacd843a8.png" width=400>
  <br>
  <i>Result</i>
</p>

* yellow: title of the view followed by text elements matching the search criteria
* green: list of tools available for a view:
  1. **Direct link**: generates a share link to the view in a new tab
  2. **Metadata**: opens a panel containing the metadata of the view and the data source
  3. **Activate this view**: displays the view in the map. If this option is activated, the view is added temporarily to the views catalog of the current project. In the project's catalog, views shared from the **Search tool** (called temporary views in MapX) are indicated with a badge (orange circle in the image below). Temporary views can be removed from the project's catalog by clicking on the **Remove / unlink this temporary view** button (red circle in the image below).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/222653788-a0761456-c68f-4c03-8c21-d9474d504685.png" width=400>
  <br>
  <i>Shared view from the search tool (temporary views)</i>
</p>

* blue: list of thematic and geographic keywords and type of view
* red: time interval covered by the view (start year & end year)

### How can I filter the results?

There are two methods to filter the results returned by the **Search tool**: the advanced filtering options and dynamic items in the list of results. Whatever method is used, filters can be combined to reduce the list of results. When a filter is activated, a red circle is displayed in the upper right corner of the **Advanced filtering options** button and matching items in the list of results are underlined.

#### Advanced filtering options

The **Advanced filtering options** allow users to filter the results of a search according to five different criteria:
1. temporal range: start and end year can be defined independently
2. thematic keywords
3. thematic keywords from the [GEMET](https://www.eionet.europa.eu/gemet/en/about/) thesaurus
4. geographic keywords (generally corresponding to the spatial extent of the data)
5. type of view

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176607907-5141bd47-2b26-4e03-b910-c6b8b6f5155c.gif" width=450>
  <br>
  <i>Filter from the advanced filtering options</i>
</p>

ℹ Advanced users can make more precise filters on dates (all those recorded in the views metadata) than with the temporal range by activating the **Advanced filtering by date** option.

#### Filtering from the list of results

Some items in the interface are dynamic and allow users to filter the results with a single click:
* <img src="https://user-images.githubusercontent.com/19908801/176609625-efd62c1e-617a-47cb-b35a-5d4105fbb5bf.png"> GEMET thematic keywords
* <img src="https://user-images.githubusercontent.com/19908801/176608196-094eada9-d091-449d-b794-774a299a3102.png"> geographic keywords
* <img src="https://user-images.githubusercontent.com/19908801/176608244-37067450-c865-4ea5-8c1a-682367b81d95.png"> type of view
* <img src="https://user-images.githubusercontent.com/19908801/176608281-40771188-cd1d-456d-8e81-559de3912672.png"> start and <img src="https://user-images.githubusercontent.com/19908801/176608322-485c9765-c38d-4d4d-af88-0e7cf630418a.png"> end year

If an item is clicked to activate a filter, it is underlined. A filter can be removed by clicking again on the item (underlined) or from the **Advanced filtering options**.

In the example below, a click on "Water quality" triggers a filter equal to `keywords GEMET = "Water quality"`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176611577-6b5ebeb3-54e7-466a-8cfe-29695adb6dd9.gif" width=450>
  <br>
  <i>Filter from the list of results</i>
</p>

### How can I import a view into my project from the search tool?

First, temporarily add the view to the project's data catalog by clicking the **Activate this view** option in the search tool. Then, to add it to the project permanently, click on the **Import as external view** button in the view toolbar. Views imported like this are handled from the **Manage external views** tool in the toolbox.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/222655950-4f9445e6-af27-43d0-af69-3577ebd0de92.png" width=450>
  <br>
  <i>Import a temporary view to the current project</i>
</p>
