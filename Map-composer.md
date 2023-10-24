MapX enables users to create, customize and download maps on the platform through the **Map Composer** tool. The **Map Composer** exports all views displayed on the screen as well as the legends, abstracts and titles in PNG format. The tool is interactive and allows users to define the map resolution and to edit both the map layout and content.

## General description

The **Map Composer** is an interactive workspace allowing to define the dimensions and spatial extent of the data frame as well as the layout of other cartographic elements (title, legend(s), abstract(s)). Menu bars are present on each side of the window and allow to manage the dimensions and the resolution of the final product (left-side bar) and the style of text elements (right-side bar). The part of the workspace that will be exported as a map is highlighted with a red border and a white background.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/c0254825-91ff-4318-90ba-7d9989e14dfc">
  <br>
  <i>Map composer layout</i>
</p>

## How do I use the map composer?

The **Map Composer** can be accessed from the menu located on the right-side of your screen.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/db2345cc-926f-4b24-ab3c-7b74df23a492" width=450>
  <br>
  <i>Map Composer icon in the menu bar</i>
</p>

Before using the tool, activate all the views that will be exported on the map and choose carefully the order in which they are displayed on the map. This order will be saved on the **Map Composer** and cannot be modified while creating the map. Note that the cartographic elements (scale, north arrow, etc) will be loaded automatically into the **Map Composer**.

### How do I set up the map dimensions?

You can modify and adjust the size of the map using two different methods:
1. Using the left-side bar:
   1. Predefined dimensions (default): to facilitate the map export in a standard print format or for a specific screen size, presets are available. By selecting a format from the **Predefined dimensions** drop-down list, the height, width, resolution and physical measurement of the map will automatically be set. The printing resolution is automatically set to 300 dpi when a standard print format is selected.
      <p align="center">
        <img src="https://github.com/unep-grid/mapx/assets/19908801/f0636785-9c3f-44f7-8863-053f2f5abb79">
      </p>
   2. Manual input:	
      1. Define the size of your map by choosing the height and width in pixel. This option can be useful if your map is viewed on a digital device (computer, tablet, phone).
         <p align="center">
           <img src="https://github.com/unep-grid/mapx/assets/19908801/f3c88f75-290d-42f0-9e44-0185ef709a06">
         </p>
      2. Define the size of your map by choosing the height and width in physical measurement (inches or millimeters). When this option is selected, the tool automatically calculates the size of the export in pixels to satisfy the parameters you entered at a print resolution of 300 dpi. Once the paper settings are selected, the page will be automatically resized in the workspace.
         <p align="center">
           <img src="https://github.com/unep-grid/mapx/assets/19908801/46165cc7-da2b-49c9-a327-8d25f815d051">
         </p>
2. Adjusting manually the size of the page: drag the sides of the background page of your map using the handles. The values in the left-side bar will be updated accordingly.
   <p align="center">
    <img src="https://github.com/unep-grid/mapx/assets/19908801/c70027f8-ac61-4205-86c5-399b8de10b15">
   </p>

Whatever the method used to define the size of the export, it is possible to switch from portrait to landscape orientation by clicking on the dedicated button.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/199972711-681bed59-376f-4875-91ba-3b8a4752f7c4.png" width="180px">
  <br>
  <i>Portrait/landscape button</i>
</p>

### How do I design a new map?

Several tools are available in the **Map Composer** to configure your map. At any time, you can preview your work by selecting the **Preview** mode in the left side bar.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/199972898-6c036e7d-af97-4c52-abe7-91fc2b6ba569.png" width="180px">
  <br>
  <i>Preview mode</i>
</p>

You can edit the following components of the map:

- **Position:** each element has a handle in its center allowing to re-position it.
- **Size:** elements can be resized by dragging the handles located on each of their sides.
- **Content scale:** the text (e.g., title, legend, map labels) and the icons can be scaled to best fit the size of the export.
- **Zoom and map focus**: zoom in/out and move around the map to select the exact map position of your choice.
- **Text parameters:** edit the text using the tools located on the right-side bar. Select different options to change the font, size, style and alignment of the text.
- **Legends:** legends containing many classes can be re-organized in multiple columns using the **Legend columns** parameters located on the left-side bar.
- **Text boxes:** additional text boxes can be added to the map from the right-side bar to add any important information that is not included in the preloaded elements.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/20886976-cb92-48a3-8311-e61c9d8814de">
</p>

**NB:** _not_ all elements must appear on the map. If you don’t want to use one of the elements displayed in your workspace, move it off the page (delimited by red border) to the darker area of the workspace using the center-handle. Alternatively, you can permanently delete an element from the **Map Composer** by clicking the **X** button located in its upper-right corner.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/199979671-f990181b-2499-4172-8e41-86634241b487.png" width="600px">
  <br>
  <i>Hiding cartographic element(s) from the export</i>
</p>

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/7d88759f-8a02-49a2-982a-e228ad870d60">
  <br>
  <i>Removing cartographic element(s) from the export</i>
</p>


### How do I export my map?

Once ready, click on the **Export image** button located on the left-side bar to export your map in PNG format. The map is now available in the “download” folder of your device. 

## License and data credits

Make sure you checked the license of your data from the metadata window. It indicates if the source layer(s) associated to the selected view(s) is/are allowed to be exported. Any complementary information must be included in the map if/as specified in the data license.