### Convert CSV file to Markdown

**Requirements: ** Python 2.7

### How the scripts work:
 - You can run either ConvertCsvToHTML or ConvertCsvToMarkdownTable batch files.
   - These batch files have hard coded values looking for:
    - a CSV file named App6b-Tests-Results.csv in the same directory as the batch file.
    - The Python install directory.

  - Upon running the batch file, the script will generate either a markdown or HTML file, depending which batch file you run.

  - The App6b-Tests-Results.csv file contains the following columns:
     ```
    Issue Number SIDC	Hierarchy Code	Name	ProSampleOID	Standard	Runtime	Pro
    ```
- Issue Number:
    - Enter the associated GitHub issue number.
- SIDC:
    - Symbol ID Code for the associated symbol.
- Hierarchy Code
    - Symbol's Hierarchy Code - based off of the standard.
- Name:
    - Symbol's name - based off the standard.
- ProSampleOID:
    - Object ID for the symbol.  This is used to find the symbol in the associated ArcGIS Pro Project.
- Standard:
    - Name of the Image file for the associated symbol in the Standard.
- Runtime:
    - Name of the Image file for the associated symbol in Runtime.
- Pro:
    - Name of the Image file for the associated symbol in ArcGIS Pro.

- Example Entry in the App6b-Tests-Results.csv file:
  - The first line is how the .csv file should look.
  - The second line is how the output should look after running the HTML and/or Markdown scripts.

|Issue Number |SIDC           |Hierarchy Code |Name     |ProSampleOID |Standard |Runtime |Pro  |
|-------------|---------------|---------------|---------|-------------|---------|--------|-----|
|#290 	      |SFGPUCI--------|1.X.3.2.1.1    |INFANTRY |	1          |	``![](./Standard/SFGPUCI--------.png)`` | 	``![](./Runtime/SFGPUCI--------.png)`` | 	``![](./Pro/SFGPUCI--------.png)`` |
|#290 	     |SFGPUCI--------|1.X.3.2.1.1    |INFANTRY |	1          |	![](./Standard/SFGPUCI--------.png) | 	![](./Runtime/SFGPUCI--------.png) | 	![](./Pro/SFGPUCI--------.png) |

#### How to use the scripts:

1. Download scripts folder from the [military-features-data](https://github.com/Esri/military-features-data/tree/dev/military-symbology-styles/utils-and-source-data/issue-verification/) repository.
  - military-features-data\military-symbology-styles\utils-and-source-data\issue-verification

2. Add the symbol 
