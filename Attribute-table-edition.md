:warning: Using the **Edit vector source** tool may cause data to be irreparably altered or even deleted, as with desktop spreadsheet editors. MapX do not offer data recovery services for data sources. Please use this tool with caution.

## General description

The **Edit vector source** is an interactive workspace allowing to access the tabular data of a vector source and edit its content dynamically. It is available to publishers from the **Toolbox** or directly from vector views (more details in [3.3.3 Attribute table](https://github.com/unep-grid/map-x-mgl/wiki/Attribute-table#how-can-i-edit-the-content-of-the-attribute-table)).

For the moment, only attributes can be edited from the **Edit vector source** tool. Any modification on the geometries must be done outside MapX and therefore requires republishing the dataset in your project.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200014694-6fe9b196-b9f1-442d-93e6-41c35f63a9ee.png" width="1000px">
  <br>
  <i>Figure 1: Edit vector source tool layout</i>
</p>

## How do I edit the content of the attribute table?


### Advanced tools

Four advanced tools are available from the dedicated button at the bottom of the panel:

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/200313362-16559852-ffac-464c-9536-3a3b12a953b9.png" width="200px">
  <br>
  <i>Figure 2: Advanced tools</i>
</p>

1. **Add a new column**: allows to add a new empty column to the source. Available types are `text`, `numeric` and `boolean`. Naming rules are as follows:
   - cannot start with a number
   - spaces, special characters and [reserved keywords](https://www.postgresql.org/docs/current/sql-keywords-appendix.html) are prohibited
   - length should be more than 3 and less than 50 characters
   - no duplicates
2. **Remove a column**: allows to remove a specific column from the source. The deletion will be performed in the database and all interactive tables. It is not possible to undo this operation. As MapX does not offer a recovery service, data will be permanently deleted.
3. **Validate the geometry**: assesses the [validity](https://postgis.net/docs/using_postgis_dbmanagement.html#OGC_Validity) of all the source geometries (i.e. well-formed and valid in 2D according to the OGC rules). The result is stored in a MapX-specific column `_mx_valid`. Validity is evaluated with the **PostGIS** function [St_IsValid()](https://postgis.net/docs/ST_IsValid.html). Some spatial operations on data can be problematic if geometries are invalid.
4. **Repair the geometry**: repairs the invalid geometries present in the source. Only geometries with a `FALSE` value in the `_mx_valid` column will be repaired by applying a zero meter buffer on polygons (`ST_Multi(ST_Buffer(geom,0)`). Keep in mind that this method can alter the geometries or even make them disappear (e.g. a polygon with a hole and another polygon in it).