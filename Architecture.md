Describe the architecture & main principles

## Data model
Maptool data model is based on propertie file.
- They are defined in Edit/Campain Properties in the Token Properties
Maptool offer no versionning / nor history mechanism, below are the "home made" principles to follow to maintain some coherence.

Each model (a.k.a Token Type) is described with two files, using the same name as the _Token Type_ that is defined in _Campain Properties_ in Maptool (example with RQ_Human)
  - dataModel/RQ_human.md : description of the model & versionning follow-up
  - dataModel/RQ_Human.rqm : the last version of the model itself. To be copied in Maptool (don't forget to use the apply button !)

(!) Each time a properties is modified don't forget to check if it require some macro update : 
  - libRQII/tokenPropertyManagement/initToken.rqm : re-open the issue #38. _This is needed if the property must have a specific value for some other macro to be functional._

### Versioning
- scheme : vMajor.Minor.Patch
- managed using a tokenPropertie : _modelVersion_
- MajorVersion : i.e v1.0.0
  - each time a propertie is removed
  - each time the data model of an existing propertie is changed and require migration
- Minor Version : 
  - each time a propertie is added / modified and several macro needs to be updated
- Patch Version : 
  - a propertie is added / modified but it impact only one macro (mainly the one which needed it) and doesn't require token update

Note : MapTool Behavior
- each time a property is added, it will be added automatically to all existing token
- this the model is new but the modelProperty in the token is not updated
- the current version (and its history) is documented in the md file describing the model.
  - i.e cf dataModel/RQ_Human.md
  - current version is added as default value in the property file : i.e modelversion:v1.0.1 (it will be used for new token but it will not change existing value in existing token)

## Main library and modules
