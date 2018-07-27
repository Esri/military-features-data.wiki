### Style Editing Scenarios

The Dictionary Renderer Style File may need to be modified from time to time to 

1.	Upgrade to newer version of CIM
2.	Fix a single symbol
3.  Fix a label
4.	Add a new symbol set
5.  Generate style file from scratch

#### Upgrade to newer version of CIM

1. Open Pro in the desired version of Pro/CIM (ex. Pro 2.2 corresponds to CIM 2.2)
2. Add the style to a Pro project and confirm when prompted to upgrade

#### Fix a single symbol

1. For small fixes such as fixing an individual symbol, simply edit the style in Pro
2. Open Pro in the desired version of Pro/CIM, add the style to a Pro project, and select manage
3. Locate and make desired changes to the symbol

#### Fix a label

1. Making label changes may require direct edits using a [SQLite Editor](./SQLite-Editors-and-Viewers)
2. Consult the [Style Design](./Style-Design) for more information on the Label Rules

#### Add a new symbol set

1. See [Creating-Dictionary-Renderer-Style-Files](./Creating-Dictionary-Renderer-Style-Files)
2. You may use this process to create a style with just the new symbols/symbol set and then
3. Merge this style with the existing style

#### Generate style file from scratch

1. See: [Creating-Dictionary-Renderer-Style-Files](./Creating-Dictionary-Renderer-Style-Files)

#### Additional Resources

* [ArcGIS Dictionary Renderer](./Dictionary-Renderer)
* [Style Design](./Style-Design)
* [Creating-Dictionary-Renderer-Style-Files](./Creating-Dictionary-Renderer-Style-Files)
* [SVG File Naming Conventions](https://github.com/Esri/military-features-data/tree/dev/military-symbology-styles/utils-and-source-data/svg)
* [SQLite Editors and Viewers](./SQLite-Editors-and-Viewers)
