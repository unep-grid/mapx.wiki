# :warning: work in progress :warning:

The `Search tool` enables users to do a full-text search on the MapX public catalog. Views that are returned by the tool can be filtered, displayed in the map and/or added to the current project if the user's privileges allow it (i.e. publisher, admin).

## General description

Users regardless of their privileges can access the `search tool` from the left panel. The tool consists of five elements:

1. a field where search keywords can be specified
2. a button to reset the search criteria
3. a button allowing access to advanced filter options
4. a list of results returned by the search tool
5. a footer where the number of views matching the search criteria and pagination elements to access the different results are displayed

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/Msr5mzjPLckY1MB/download">
  <br>
  <i>Figure 1: Search tool layout</i>
</p>

:warning: In the `Project's views` tab, the search field allows users to filter views within the current project, while the `Search tool` available in the `🔍 Catalog` tab allows users to search the MapX public catalog.

## How do I use the search tool?

To perform a search, enter a series of keywords in the search field separated by a space. These keywords can be related to a specific topic, a geographic entity (e.g. country, region) or even a date. The `Search tool` is dynamic meaning that the list of views matching the search criteria is re-evaluated each time a new character is added in the search field.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/Xx6ztWZYgQ5WIga/download">
  <br>
  <i>Figure 2: Full-text search</i>
</p>

### Structure of a result

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/0ki8eIDx6qkBhac/download">
  <br>
  <i>Figure 3: Result</i>
</p>

* orange: title of the view followed by text elements matching the search criteria.
* green: list of tools available for a view.
  1. `Direct link`: generate a share link to the view in a new tab
  2. `Metadata`: opens a panel containing the metadata of the view and the data source
  3. `Display on map`: displays the view in the map. If this option is activated, the view is added temporarily to the views catalog of the current project. In the project's catalog, views shared from the `Search tool` (called temporary views in MapX) are indicated with a badge (orange circle in Figue 4). Temporary views can be removed from the project's catalog by clicking on the `Remove / unlink this temporary view` tool (red circle in Figue 4).

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/exSJ3AkBHM7OEzC/download">
  <br>
  <i>Figure 4: Shared view from the search tool</i>
</p>

* blue: list of thematic and geographic keywords and type of view
* red: time interval covered by the view (start year & end year)

### How can I filter the results?

There are two methods to filter the results returned by the search tool: dynamic items in the list of results and the advanced filtering options. Whatever method is used, filters can be combined to reduce the list of results. When a filter is activated, a red circle is displayed in the upper right corner of the `Advanced filtering options` button.

#### Advanced filtering options

The `Advanced filtering options` allows users to filter the results of a search according to five different criteria:
1. temporal range: start and end year can be defined
2. thematic keywords
3. thematic keywords from the [GEMET](https://www.eionet.europa.eu/gemet/en/about/) thesaurus
4. geographic keywords (generally corresponding to the spatial extent of the data)
5. type of view

By activating the `Advanced filtering by date` option, users can make more precise filters on dates than with the temporal range.

#### List of results

Some items in the interface are dynamic and allow users to filter the results with a single click:
* thematic keywords
* geographic keywords
* type of view
* start and end year

If an item is clicked to activate a filter, its font becomes bold. A filter can be removed simply by clicking again on the item.

In the example below (Figure 5), a click on "Man-Made" triggers a filter equal to `keywords = "Man-Made"`.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/fUgalTovUcEFF9t/download">
  <br>
  <i>Figure 5: Filter from results</i>
</p>