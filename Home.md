Welcome to the rptoolsRQ wiki!

## Usage de maptool pendant le jeu
Documenté dans le xwiki, ce wiki ne documente que ce qui concerne le dev des outils.

- Usage Maptool : https://www.inyanga.me/xwiki/bin/view/Rq/MapTool/
- Combat : https://www.inyanga.me/xwiki/bin/view/Rq/MapTool/MaptoolCombat/

## Project & tasks management
- Dev activities are followed using issues & project management card in GIT
  - enhancement, bug, etc.
- Tasks related to the content management are managed in xwiki using the TO_DO tags in page comments
  - cf xWiki : 
  - some migration tasks related to change in the model can be followed in GIT.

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

## Dev convention & tools

### Macro ###
- Macro code is put in an .rqm file in order to be versionned.
- folder path is based on the tokenLib name (i.e libRQII) or the macro visible Window (global, campaign or GM) and the macro Group Name
- Macro short desc & usage is describe in the tooltip section when editing the macro in Maptool
- a documentation (macroName + tooltip) can be generated and exported to xwiki using the macro *libRQII/xDocumentation/openListTokenMacro*
  - xwiki page is : https://www.inyanga.me/xwiki/bin/view/Rq/MapTool/RptoolMacroList/
#### Archiving Macro
- Macros that are no longuer needed are archived in git and removed from Maptool
- This is done using git mv
  - ex. for a folder : git mv libRQII/monsterSheet/ zArchive/libRQII/

### Notepad++ ###
- Set up specific UDL for rptools macro : *Language* > *User Defined Languag*e > *Define your language* Then *import* : *rpToolsMacroUDL.xml*
- Use two *space* instead of *tab* : *Settings" > "Preferences* > *Language* : *Tab size* = 2 and tick *Replace by space*
  - to convert tab to space in an existing file : *Edit* > *Blank Operations* > *TAB to Space*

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

