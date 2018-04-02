**Battle Dimensions**: We draw all Battle Dimension frames correctly

**Affiliation**: We draw the basic Friendly, Hostile, Neutral, and Unknown frames with the correct color fills.  
We _do not support_ the dotted line border for Assumed Friend (draws as Friend), Suspect (draws as Hostile), and Pending (draws as Unknown).This is logged in https://github.com/Esri/military-features-data/issues/295

**Faker** and **Joker** are supported.

**Planned**: We do not support Planned status dashed frame. This is logged in https://github.com/Esri/military-features-data/issues/295

**Echelon/Size/Mobility** Table B-II size/mobility - we support all the **echelon** symbols, HQ, TF, FD/HQ, FD/TF, FD/HQ TF, FD modifiers.

**Mobility**:  Modifiers on Equipment - Some are failing, issue logged (https://github.com/Esri/military-features-data/issues/316).

**Country Code**: APP-6B standard doc indicates that positions 13 and 14 may indicate county, using the FIPS Pub 10 series. The codes are not included in the APP6-B standard document. This series has subsequently been [deprecated for use by the US military](http://bea.osd.mil/bea11/htm/DoDCountryCode.htm), though they are listed here, in a [wikipedia entry](https://en.wikipedia.org/wiki/List_of_FIPS_country_codes).
Issue logged: https://github.com/Esri/military-features-data/issues/320

**Order of battle**, position 15. This position provides additional information about the role of a symbol in the battlespace. For example, a bomber that has nuclear weapons on board may be strategic force-related, or a tactical
graphic may also perform the role of a control point.
Runtime app is not drawing any Order of Battle modifiers. May appear in Pro as labels. Issue submitted: https://github.com/Esri/military-features-data/issues/321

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
* name 
* symbol image 
* oid in featureclass in a project 
* issue number 
* status (pass or failed)


**What symbols have failed**

**_version pro version runtime_**
* sic
* screen standard
* page number for the standard
* identify if any other information was needed
* status (pass or failed)

**Steps to test Military Symbology:**

1. Add the ID to the Test batch file 
2. Run the Runtime APP
3. Compare the images with the standard
4. Screen shot the standard
5. Screen shot the image in ArcGIS Pro
6. Update the tested Pro Project with images
7. Update the Military Symbology test results table with:

* sic symbol 
* name symbol 
* image 
* oid in featureclass in a project 
* issue number 