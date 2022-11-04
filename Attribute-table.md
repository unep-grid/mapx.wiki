MapX enables users to access the attribute table of vector views from the data catalog. This tool allows users to filter the data in the map dynamically using multiple conditions and extract data (filtered or not) in CSV format.

## General description

The attribute table is an interactive workspace allowing to access the tabular data of the view. Each row in the table represents a feature displayed in the map and each column contains a specific information about the feature. Features in the table can be easily sorted and/or filtered. The filter effect is also reproduced on-the-fly on map, so far allowing the user to display a subset of the data.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176105557-b6bf36f9-fe3c-4a28-b2e9-7e48d31eb70b.png" width="800px">
  <br>
  <i>Figure 1: Attribute table layout</i>
</p>

## How do I use the attribute table?

Only vector type views provide the ability to access their attribute table. They are identifiable in the data catalog by their green color (circle to the left of their title). Once a vector view is open, its attribute table can be accessed via the dedicated button in the options bar.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176105815-452d1485-7d96-4849-bf58-ba0603520a8d.png">
  <br>
  <i>Figure 2: Attribute table icon</i>
</p>

### How can I filter the data?

The filter system is very similar to the solution offered in softwares such as MS Excel, Google Sheets or LibreOffice Calc. The filter function is accessible from the headers of the attribute table by clicking on one of the triangular icons. The filter interface offers many options that vary depending on the type of data (numeric or textual). 

To filter, please:
1) select a filter condition
2) provide a value that can be either numeric or textual
3) define a second condition if needed. Use logical operators `AND` or `OR` to define the logical relation between the selected conditions (more information [here](https://www.ibm.com/support/knowledgecenter/en/SSLVMB_24.0.0/spss/base/syn_transformation_expressions_and_or_logical_operators.html)).

The attribute table also allows users to filter the data by specifying conditions on multiple columns. To do so, simply repeat steps 1 to 3 for each column.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176108399-a90c7572-9c4c-4575-a2fb-278a611f4a08.gif">
</p>

Columns with an active filter are identifiable by the red color of the filter button.

A **Clear filter** button is present at the bottom of the modal panel to erase all filters and thus return the data to their initial state.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/177480874-91d61ed3-3559-4526-91d9-0b10d6e2f7ec.gif">
</p>


### How can I sort the data?

Click on the header of the column. Depending on the type of your data, sorting will be done by:

- alphabetical order (A to Z OR Z to A)
- numerical order (lower to higher OR higher to lower values)

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176108513-c4726d76-f0d7-4383-b946-749bac07e008.gif">
</p>

### How do I export the data I just filtered?

Once ready, click on the button **Export CSV** located at the bottom of the modal panel to export your data in CSV format. If the button is grayed out, it means that the data license does not allow data to be downloaded. The file should be available in the download folder of your device.

### How can I edit the content of the attribute table?

If you have editing rights on the data source, the **Edit** button located at the bottom of the panel will be active and by clicking on it, you will automatically load the current data source into the **Edit vector source** tool. Please refer to section [5.3 Editing sources](https://github.com/unep-grid/map-x-mgl/wiki/Attribute-table-edition) for more information.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/199990579-aeb74181-389b-4be9-bd17-2916e62ef644.png" width="500px">
  <br>
  <i>Figure 3: Shortcut to vector source editing tool</i>
</p>