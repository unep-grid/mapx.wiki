MapX enables users to access the attribute table of vector views from the data catalog. This tool allows users to visualize and extract the data in tabular format.

## General description

The attribute table is an interactive workspace allowing to access the tabular data of the view. Each row in the table represents a feature displayed in the map and each column contains a specific information about the feature. Features in the table can be easily sorted.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216628447-9da258ab-020d-41a8-becc-d771895d650f.png" width="800px">
  <br>
  <i>Attribute table layout</i>
</p>

## How do I use the attribute table?

Only vector type views provide the ability to access their attribute table. They are identifiable in the data catalog by their green color (circle to the left of their title). Once a vector view is open, its attribute table can be accessed via the dedicated button in the options bar.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176105815-452d1485-7d96-4849-bf58-ba0603520a8d.png">
  <br>
  <i>Attribute table icon</i>
</p>

### How can I sort the data?

Click on the header of the column. Depending on the type of your data, sorting will be done by:

- alphabetical order (A to Z OR Z to A)
- numerical order (lower to higher OR higher to lower values)

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/216629369-3a90b341-d734-43e6-92f4-314b548b8585.gif">
</p>

### How do I export the data I just filtered?

Click on the button **Export CSV** located at the bottom of the modal panel to export your data in CSV format. If the button is grayed out, it means that the data license does not allow data to be downloaded. The file should be available in the download folder of your device.

### How can I edit the content of the attribute table?

If you have editing rights on the data source, the **Edit** button located at the bottom of the panel will be active and by clicking on it, you will automatically load the current data source into the **Edit vector source** tool. Please refer to section [5.3 Editing sources](https://github.com/unep-grid/map-x-mgl/wiki/Attribute-table-edition) for more information.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/199990579-aeb74181-389b-4be9-bd17-2916e62ef644.png" width="500px">
  <br>
  <i>Shortcut to vector source editing tool</i>
</p>