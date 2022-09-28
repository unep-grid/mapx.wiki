## How do I use the code sharing tool?

The **Code share** tool is an interactive workspace allowing users to copy the style of a **MapX** view and use it in diverse contexts.
Only vector type views provide the ability to access this tool. They are identifiable in the data catalog by their green color (circle to the left of their title). Once a vector view is open, the **Code sharing** tool table can be accessed via the dedicated button in the options bar.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176630369-7722ef71-3356-4cc7-8ddc-4c1c03392b8b.png" width="500px">
  <br>
  <i>Figure 1: Code share icon</i>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176630441-d24ca463-0e13-455b-9fc4-5c409b7cdb85.png" width="700px">
  <br>
  <i>Figure 2: Code share layout</i>
</p>

The **Code share** tool allows users to export the style in several formats which are described in the following sections:

1. **Simple html/js app, using maplibre**: this option allows to copy the code of a basic but complete web page which displays the view. [Maplibre](https://maplibre.org/) and the MapX API are used to display the map in an interactive way.

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176633846-666702d3-1d39-4b55-8792-55c900f4d68b.png" width="1100px">
  <br>
  <i>Figure 3: JSFiddle integration example [<a href="https://jsfiddle.net/zorgdevalmont/p45rnkod/" target="_blank">link</a>]</i>
</p>

2. **Mapbox style (layers only)**: this option allows to copy the code of all [Mapbox](https://www.mapbox.com/) layers composing the view knowing that each rule defined in the style of the view corresponds to a layer. Link to the Mapbox documentation:  https://docs.mapbox.com/mapbox-gl-js/style-spec/layers/

3. **Mapbox style (full)**: this option allows to copy the code of the complete [Mapbox](https://www.mapbox.com/) style (source & layers) of the view. This option can be useful for integrating MapX content into another cartographic application based on Mapbox.

4. **SLD format**: the last option allows to copy the style of the view as a Styled Layer Descriptor (SLD). This format is supported by multiple open source softwares: [QGIS](https://www.qgis.org/fr/site/), [GeoServer](https://geoserver.org/), [MapServer](https://mapserver.org/).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/176693729-b9efc773-674e-4adc-90ba-e0e8b0051c97.gif">
  <br>
  <i>Figure 4: Style integration in QGIS</i>
</p>
