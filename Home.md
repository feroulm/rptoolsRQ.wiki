Welcome to the rptoolsRQ wiki!

## Usage de maptool pendant le jeu
Documenté dans le xwiki, ce wiki ne documente que ce qui concerne le dev des outils.

- Usage Maptool : https://www.inyanga.me/xwiki/bin/view/Rq/MapTool/
- Combat : https://www.inyanga.me/xwiki/bin/view/Rq/MapTool/MaptoolCombat/
## Gestion des tokens
- Lorsque qu'on installe via le gestionnaire de ressource, Maptool les ajoute par defaut dans C:\Users\maxime.feroul\.maptool-rptools\resource
- Il faut les recentraliser dans C:\Users\maxime.feroul\Documents\GraphicStuff\01_Cartographie, 02_Token ou 03_Divers

Ressources déjà prises en comptes :
- Devin Night's Tokens
- Encounter Maps
- Torstan's Basic Map Set
- Phergus Markers
- Default

## IT infra & Env
* [Inyanga01 Server](Inyanga01---Server) : linode server used to host the Rq wiki and to be used as a proxy to my internal maptool servr

Principle to proxy from Inyanga01 to internal GM workstation : 
- Check that openvpn is up on Inyanga01
- Mount VPN from workstation
- Check that workstation VPN IP is the same as the one defined in /etc/systemd/system/simpleproxy.service (on Inyanga01)
- Start MapTool on workstation (port 51235)

Then on Inyanga : 
- Add fw rule : ufw allow 51235/tcp
- Start proxy : sudo systemctl start simpleproxy

## Dev convention

### Data model
Each model is described with two files, using the same name as the token type that is defined in Campain Properties in Maptool (example with RQ_Human)
  - dataModel/RQ_human.md : description of the model & versionning follow-up
  - dataModel/RQ_Human.rqm : the last version of the model itself. To be copied in Maptool (don't forget to use the apply button !)

(!) Each time a properties is modified don't forget to update : 
  - libRQII/tokenPropertyManagement/initToken.rqm : re-open the issue #38


Versioning
- managed using a tokenPropertie : modelVersion
- MajorVersion : 
  - each time a propertie is removed
  - each time the data model of an existing propertie is changed and require migration
- Minor Version : 
  - each time a propertie is added

Note : MapTool Behavior
- each time a property is added, it will be added automatically to all existing token
- this the model is new but the modelProperty in the token is not updated
- the current version (and its history) is documented in the md file describing the model.
  - i.e cf dataModel/RQ_Human.md
  - current version is added as default value in the property file : i.e modelversion:v1.0.1 (it will be used for new token but it will not change existing value in exsiting token)

### Notepad++ ###
Set up specific UDL for rptools macro : Language > User Defined Language > Define your language Then import : rpToolsMacroUDL.xml

### Mermaid diag
* Macro flow are described using mermaid diagram (https://mermaid-js.github.io/mermaid-live-editor/) with the following convention

```
Logic - Mermaid Diagram
graph TD
    A1[macro dialog box] -->|param or info| B1(macro)
    B1 -->|info| C1[/form/]
    B1 -->|info| C2>macro link]
    C1 -->|param|D1(macro)
    C2 -->|param|D2(macro)
    D1 & D2 -->|default|Z1
    D2 -->|param|E2[[function]]
	Z1(macro dialog box - callback)
```
[[/assets/mermaidConvention01.png]]

