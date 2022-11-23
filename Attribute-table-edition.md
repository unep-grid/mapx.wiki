:warning: Using the **Edit vector source** tool may cause data to be irreparably altered or even deleted, as with desktop spreadsheet editors. MapX do not offer data recovery services for data sources. Please use this tool with caution.

## General description

The **Edit vector source** is an interactive workspace allowing to access the tabular data of a vector source and edit its content dynamically (i.e update values, add/remove columns, validate/repair geometries). It is available to publishers from the **Toolbox** or directly from vector views (more details in [3.3.3 Attribute table](https://github.com/unep-grid/map-x-mgl/wiki/Attribute-table#how-can-i-edit-the-content-of-the-attribute-table)).

For the moment, only attributes (`text`, `numeric` or `boolean` types) can be edited as the **Edit vector source** tool does not offer drawing functions (e.g. reshape, merge, split, trim) to manually modify the shape of geometries as in GIS software (e.g. [QGIS](https://www.qgis.org/en/site/), [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200014694-6fe9b196-b9f1-442d-93e6-41c35f63a9ee.png" width="1000px">
  <br>
  <i>Figure 1: Edit vector source tool layout</i>
</p>

## How does the tool work?

### Selecting the source to edit

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200317892-e372e844-7061-4774-80d8-17cefc9e2050.png" width="500px">
  <br>
  <i>Figure 2: Selection of the source to edit</i>
</p>

Once the tool is opened from the **Toolbox**, a drop-down list presents all the sources editable by the current user. For each source, the following information is provided:

- title
- last modification date
- type of source
- dimensions (rows x columns)
- list of views based on source

A search can be performed on the list by entering text in the interactive field. All the information listed above are parsed and matching texts are underlined.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200328177-ae8690df-94e7-4562-838e-a6750b7f0f4a.gif" width="550px">
</p>

:warning: In order not to compromise the user experience and to avoid any performance problem, editing is limited to sources having less than 10,000 rows and 1,000 columns. Beyond these dimensions, the source is grayed out in the list and cannot be selected.

### Editing the content of the attribute table

As several users can edit the same source in parallel, two editing modes have been developed:
1. auto-save `ON (default)`: all edits are automatically pushed to the database and dynamically transmitted to all users viewing/editing the same source. Parallel edits are allowed in this mode. This behavior is similar to what other spreadsheet applications offer (e.g. Google Sheets, Microsoft Excel online).
2. auto-save `OFF`: table editing is blocked for everyone except the active user. Parallel edits are therefore not allowed in this mode. Changes are not automatically saved to the database. The **Save** button must be clicked to push all changes to the database and to all users viewing/editing the source. The number of modifications that have not been saved in the database is indicated in the **Save** button.

   <p align="center">
     <img src="https://user-images.githubusercontent.com/19908801/200340400-6857ae97-7fcf-4c76-b4d5-b2c4189f1f21.png" width="600px">
     <br>
     <i>Figure 3: Blocked user when auto-save is deactivated</i>
   </p>

By default, auto-save is `ON`. The MapX team advises users to use this mode when editing sources.

In either mode, editing is straightforward. First, select the cell(s) to edit and then enter or paste the new value(s). If invalid values are entered during this operation (i.e. the data type does not match), a warning message will be displayed in MapX and the cell(s) will be highlighted in red in the table. Invalid values are obviously not saved to the database.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200494830-7d34f8a1-43fb-423a-9bfa-735cc32ec3e6.gif" width="798px">
</p>

:warning: As long as the **Edit vector source** tool has not been closed, it is possible to undo/redo all the changes using the dedicated buttons (located at the bottom of the panel).

:warning: Numeric values must be formatted with a `.` as a decimal separator.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200344486-57a5245c-2520-4510-9030-1a9cd2932427.gif" width="798px">
</p>

### Advanced tools

Four advanced tools are available from the dedicated button at the bottom of the panel:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200313362-16559852-ffac-464c-9536-3a3b12a953b9.png" width="200px">
  <br>
  <i>Figure 4: Advanced tools</i>
</p>

1. **Add a new column**: allows to add a new empty column to the source. Available types are `text`, `numeric` and `boolean`. Naming rules are as follows:
   - cannot start with a number
   - spaces, special characters and [reserved keywords](https://www.postgresql.org/docs/current/sql-keywords-appendix.html) are prohibited
   - length should be more than 3 and less than 50 characters
   - no duplicates
   
   :warning: New columns are not automatically added to secondary attributes of views. Therefore, the view settings need to be updated to use them in a dashboard or visualize them (i.e., attributes table, pop-up) (more details [here](https://github.com/unep-grid/map-x-mgl/wiki/Views#configuring-a-view)).

2. **Remove a column**: allows to remove a specific column from the source. The deletion will be performed in the database and all interactive tables. It is not possible to undo this operation. As MapX does not offer a recovery service, data will be permanently deleted.

3. **Validate the geometry**: checks the [validity](https://postgis.net/docs/using_postgis_dbmanagement.html#OGC_Validity) of all the source geometries ([most important for polygons as lines and points cannot be invalid](https://postgis.net/workshops/postgis-intro/validity.html)) without repairing them. Validity is evaluated with the **PostGIS** function [ST_IsValid()](https://postgis.net/docs/ST_IsValid.html) and the result is saved in the `_mx_valid` column which is automatically generated by MapX. Having a source with valid geometries (`_mx_valid IS TRUE`) is crucial as it is a prerequisite for using algorithms for geometry calculations (e.g. [Area intersection tools](https://github.com/unep-grid/map-x-mgl/wiki/Area-intersection-tools)).

4. **Repair the geometry**: repairs the invalid geometries present in the source. Polygons (remember lines and points are always valid) with a `FALSE` value in the `_mx_valid` column will be repaired using the **PostGIS** [ST_Buffer()](https://postgis.net/docs/ST_Buffer.html) function. Buffer output is always a valid polygonal geometry and it can handle invalid inputs, so buffering by distance 0 is used as a way of repairing invalid polygons ([source](https://postgis.net/docs/ST_Buffer.html)). :warning: In rare cases, valid outputs may not conform to your intuition as to their appearance.