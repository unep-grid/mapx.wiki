_For optimal use of the tool, we recommend using the latest version of Google Chrome._

MapX enables users to access the attribute table of vector views from the data catalog. This tool allows users to filter the data in the map dynamically using multiple conditions and extract data (filtered or not) in CSV format.

## General description

The attribute table is an interactive workspace allowing to access the tabular data of the view. Each row in the table represents a feature displayed in the map and each column contains a specific information about the feature. Features in the table can be easily sorted and/or filter.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/QEFQR8oOYgFcqFx/download">
  <br>
  <i>Figure 1: Attribute table layout</i>
</p>

## How do I use the attribute table?

Only vector type views provide the ability to access their attribute table. They are identifiable in the data catalog by their green color (circle to the left of their title). Once a vector view is open, its attribute table can be accessed via the dedicated button in the options bar.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/JkZySZOQsQUsqkw/download">
  <br>
  <i>Figure 2: Attribute table icon</i>
</p>

### How can I filter the data?

The filter system is very similar to the solution offered in softwares such as MS Excel, Google Sheets or LibreOffice Calc. You can access the filter function from the headers of the attribute table by clicking on one of the triangular icons. The filter interface offers many options that will change depending on the type of data (numeric or textual). From this interface, you must:

1) select a filter condition
2) provide a value that can be either numeric or textual
3) if you wish, a second condition can be defined. In that case, you must specify the logical relation between your conditions using one of these logical operators: "AND" or "OR" (more information [here](https://www.ibm.com/support/knowledgecenter/en/SSLVMB_24.0.0/spss/base/syn_transformation_expressions_and_or_logical_operators.html)).

The attribute table also allows you to filter the data by specifying conditions on multiple columns. To do so, simply repeat steps 1 to 3 for each column.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/SycYkAXK4Xvn1mn/download">
</p>

Columns with an active filter are identifiable by the red color of the filter button.

A "Clear filter" button is present at the bottom of the modal panel to erase all filters and thus return the data to their initial state.

Once the filters have been defined, the data in the map is automatically updated to reflect these conditions.

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/nL1gs2fkJVqvflC/download">
</p>

### How can I sort the data?

To sort the data, just click on the header of the column. Depending on the type of your data, sorting will be done by:

- alphabetical order (A to Z OR Z to A)
- numerical order (lower to higher OR higher to lower values)

<p align="center">
  <img src="https://owncloud.unepgrid.ch/index.php/s/AeaKC6OkNQewJqP/download">
</p>

### How do I export the data I just filtered?

Once ready, click on the button “Export CSV” located at the bottom of the modal panel to export your data in CSV format. If the button is grayed out, it means that the data license does not allow their download. The file should be available in the “download” folder of your device.
