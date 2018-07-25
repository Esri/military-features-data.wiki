## The Dictionary Renderer 

### General Information

The ArcGIS Dictionary Renderer is a renderer used to draw military symbols and labels within the ArcGIS platform. For general information consult the platform help at: 

* Pro Help - http://pro.arcgis.com/en/pro-app/help/mapping/layer-properties/dictionary-renderer.htm 
* Runtime Help - https://developers.arcgis.com/java/latest/guide/display-military-symbols-with-a-dictionary-renderer.htm

### Components

#### Dictionary Renderer 

The Dictionary Renderer is a multiple attribute renderer used to create composite, multilayer symbols. It is composed of

* Style File - a set of symbol layers/primitives with unique IDs (keys)
* Rule Engine - software to convert a features attributes into a multilayer symbol
* Map Renderer - software to draw multilayer symbols 

![Image of Military Features Data](./images/DictionaryRenderer.png)

#### Dictionary Style Files

The Style Files used by the Dictionary Renderer are maintained in this repo and are published to end users at: http://solutions.arcgis.com/defense/help/military-symbology-styles/

The Dictionary Style File contains:

1. Symbol parts/layers/primitives organized with unique IDs as 
   1. Point
   2. Line
   3. Polygon
   4. Text  
   5. Maplex Placement
2. Label Rules - a label definition made up of
   1. Label Expression - label text and attributes to expand
   2. Text Symbol - text symbol used to draw label
   3. Maplex Placement
3. Mapping between Symbols and Label Rules





