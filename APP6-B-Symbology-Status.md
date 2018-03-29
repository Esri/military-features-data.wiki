**Battle Dimensions**: We draw all Battle Dimension frames correctly

**Affiliation**: We draw the basic Friendly, Hostile, Neutral, and Unknown frames with the correct color fills.  
We _do not support_ the dotted line border for Assumed Friend (draws as Friend), Suspect (draws as Hostile), and Pending (draws as Unknown).This is logged in https://github.com/Esri/military-features-data/issues/295

**Faker** and **Joker** are supported.

**Planned**: We do not support Planned status dashed frame. This is logged in https://github.com/Esri/military-features-data/issues/295

**Echelon/Size/Mobility** Table B-II size/mobility - we support all the **echelon** symbols, HQ, TF, FD/HQ, FD/TF, FD/HQ TF, FD modifiers.

**Mobility**:  Modifiers on Equipment - Some are failing, issue logged (https://github.com/Esri/military-features-data/issues/316).


**Issues Resolved**
Specific issues that had been previously logged with specific sets of APP6-B symbols that have been fixed:
Issue #9 
Issue #88 
Issue #85 
Issue #215 
Issue #73 
Issue #291 

## Formatting and steps to create new test data based on what we have tested

**What do we support - what have we tested**

**_version pro version Runtime_**
* sic symbol 
* name symbol i
* mage 
* oid in featureclass in a project 
* issue number 


**What symbols have failed**

**_version pro version runtime_**
* sic
* screen standard
* page number for the standard
* identify if any other information was needed

**Steps to test Military Symbology:**

* Add the ID to the Test batch file 
* Run the Runtime APP
* Compare the images with the standard
* Screen shot the standard
* Screen shot the image in ArcGIS Pro
* Update the tested Pro Project with images
* Update the Military Symbology test results table with:
1. sic symbol 
2. name symbol i
3. mage 
4. oid in featureclass in a project 
5. issue number 