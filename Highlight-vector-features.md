This **Highlight vector features** tool enables users to identify areas where several layers overlap. The tool draws a highlight over the overlapping data on map and shadows the rest of the data. The tool only accepts vector tiles views as input data, but it is fully responsive to any change to the data displayed on map through filtering processes.

⚠️ For technical reasons, this tool is currently disabled in non-blink browsers (i.e. Safari, Firefox).

## How do I use the Highlight vector features tool?

Before activating the tool from the **Menu bar**, define the “highlight mode” - minimum number of overlapping layers to be highlighted - in the **Toolbox** and activate the views that you want to overlap.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/192745194-ad307ce5-ec7a-48ee-83eb-41b6465addcf.png" width="800px">
  <br>
  <i>Highlight vector features tool.</i>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/192744376-bfede7a0-3098-4c64-bbdc-da0fbba256d6.png" width="400px">
  <br>
  <i>Highlight tool configuration.</i>
</p>

The tool additionally offers an option to estimate the overlapping area. Please note that the area estimate only takes into account what is displayed on the screen and not the complete datasets. Values are updated automatically when the position or the zoom in the map are modified by the users.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/192748937-74d1c7b5-9b41-45e9-a085-ac06bd43aa34.png" width="600px">
  <br>
  <i>Area estimation.</i>
</p>

⚠️ This tool should be used for preliminary investigation. It uses the approximated area of spatial features and is therefore not suitable for reporting. 

## Example of use

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/192785666-e65572e7-d98a-41cf-85ea-c8ebd96a9e9c.gif" width="1000px">
  <br>
  <i>Overlap area estimation.</i>
</p>