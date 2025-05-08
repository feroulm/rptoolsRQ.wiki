### Debug a param even in a function
Add a window...it will halt the flow and you can show the param
```
[h: res = input("junk|tLogTokenId in addCombat :"+tLogTokenId+"|ignored|LABEL|SPAN=true")]
```
### Confirm window before a messy action

```
  [h: res = input("junk|This will reset all CA value, cycle & mr Nb and reroll initiative. Are you sure?  Click OK to confirm.|ignored|LABEL|SPAN=true")]
  [h: abort(res)]
```
Other exemple with html formatting:  

```
[h: patchLog = "Patching <i>combatStatus</i> properties for <b>"+getName(tokenId)+ "</b> from <i>"+currentVersion+"</i> to <b>"+patchVersionTag+"</b>"]
[h: res = input("junk|<html>"+patchLog+". <br>This will reset all token value. <br>Are you sure?  Click OK to confirm.</html>|ignored|LABEL|SPAN=true")]
[h: abort(res)]
```

### Abort a macro with a message
Use assert, abort(0) is to abort silently with no message. Abort is done if the assert condition is false.
```
[h: msgPoolEmpty = strformat("You cannot regain more pts than %{origTmp} , otherwise you go beyond the original pool...nice try :)")]
[h: assert((newPoolPts >= 0),msgPoolEmpty,0)]
```
other example - test token type

```
[h: tokenType = getPropertyType(tokenId)] 
[h: msgWrongTokenType = strformat("Token must be of type RQ_Human to be added to a combat")]
[h: assert((tokenType == "RQ_Human"),msgWrongTokenType,0)]
```
**Abort and jsut display a window with a msg**
 --> abort wether you clic on ok or cancel (because we force to 0)
```
[h: msgAssert = strformat("Tsss, you can't have more MP than your base value (%{baseMP}), nice try ;) !")]
[h: res = input("junk|"+msgAssert+"|ignored|LABEL|SPAN=true")]
[h: abort(0)]
```
**Automatic assert with a condition that is always true**
 --> to be used in an if block

```
[r, if(json.isEmpty(arguments)), code: {
  [assert(0,"<i>sheetView::openSheet</i> : no arguments, this macro can't be called without mandatory parameters",0)]
 };{
  [h: tokenId = json.get(arguments,"tokenId")]
  [h: tab = json.get(arguments,"tab")]
  [h, if(tab == "") : tab = "main"]
}]
```
### Test for empty / null value

```
[h, if(json.isEmpty(arguments)): tokenId = getSelected(); tokenId = json.get(arguments,"tokenId")]
```

```
[h, if(json.isEmpty(newGrimoire) == 0) : spellValues = json.set(spellValues,"grimoire",newGrimoire)]
```

Warning if the object is not a json, json empty will still return empty. 

```
[h: arguments = macro.args] 
[h: tokenId = json.get(arguments, "tokenId")]
[h: tokenMap = json.get(arguments, "tokenMap")]

[h: msg1 = ""]
[h: msg2 = ""]
[h: msg3 = ""]
[h: param1 = ""]
[h: param2 = ""]

[h, if(json.isEmpty(arguments)): msg1 = "no argument, json is empty "]

[h, if(json.isEmpty(tokenId) == 0): msg2 = "tokenId is Json empty "; param1 = tokenId]

[h, if(tokenId == ""): msg2 = "tokenId is empty "; param1 = "tokenId = "+tokenId+"<br>"]

[h, if(json.isEmpty(tokenMap) == 0): msg3 = "tokenMap is Json empty "; param2 = tokenMap]

[h, if(tokenMap == ""): msg1 = "tokenMap is empty"; param2 = "tokenMap = "+tokenMap+"<br>"]

[h: msg = msg1 + ", " + msg2 + ", " + msg3]
[h: param = param1 + " " + param2]

[h:macro.return=msg +"<br>"+param]
```

Note that it is the same test if the key exists in in the json objet and its value is null or if the key doesn't exists.

```
Sample macro code to test key empty values in a json object
[h: argument1 = '{"tokenId":"","tokenMap":"_Main_AE","desc":"Clothes & fur"}']
[h: argument2 = '{"tokenMap":"_Main_AE","desc":"Clothes & fur"}']

[h: tokenId1 = json.get(argument1, "tokenId")]
[h, if(tokenId1 == ""): msg1 = "tokenId1 is empty "]
[h: tokenId2 = json.get(argument2, "tokenId")]
[h, if(tokenId2 == ""): msg2 = "tokenId2 is empty "]

- [r: msg1]<br>
- [r: msg2]
```

### Get tokenID from a param or use selected Token
Useful to open a window either from the token itself or through anther window using the tokenID.

```
[h: arguments = macro.args]
[h, if(json.isEmpty(arguments)): tokenId = getSelected(); tokenId = json.get(arguments,"tokenId")]
[dialog("CC Weapon"): {
  <html>
    <head>
      <link rel="onChangeSelection" type="macro" href="[r:link]">
      <link rel="stylesheet" type="text/css" href="sheetCss@Lib:RQII">
      <title>Cc Weapon Edition</title>
    </head>
    <body>
      [r, macro("editCcWeapon@Lib:RQII"): tokenId]
    </body>
</html>
}]
```
### Dialog - Form principle
The reason for so many macro is overcome more easily of the nested code limit
- usually one macro just to create the dialog window - openMyForm
- the a macro to design the form - editMyForm
. then a macro to process the form - updateMyForm

### get token info on a map

more conditions : https://wiki.rptools.info/index.php/getTokenNames

Get name of selected token on _Spirit_Lib map:
```
[h: cond = '{ selected:1, mapName:"_Spirit_Lib" }']
[r: names = getTokenNames("json", cond)]
```

Find and return a JSON Array containing all NPC tokens' names that are within 2 squares or hexes, except Dead token.
```
[h: cond = '{ range: {upto:2, distancePerCell:0}, npc:1, unsetStates:["Dead"] }']
[r: names = getTokenNames("json", cond)]
```
### Execute a macro on both GM and connected Player
Example, we want to reopen / refresh the combat action window on all Player & GM screen.

```
[h: macroParam = json.set("{}", "tokenId", newToken)]
[h: lnkTxt = macroLinktext("openCombatAction@Lib:RQII", "all",macroParam)]
[h: execLink(lnkTxt,0,"all")]
```

(!) : the _execLink _must have a target (in our exemple it set to "all", otherwise by default it is executed only loccaly : cf https://wiki.rptools.info/index.php/execLink

Could also be used insed a broadcast macro (not sure when it is useful...) : 
* [h: broadcast(execLink(lnkTxt,0,"all"))]

### Relaucnh a macro on event onChangeSlection
The below example will:

 - 1) open a dialog window when you click on a token (or several if you have selected several token) and display the token name
 - 2) then if you select another token, the event onChange we be triggere and the mcaro will be executed again and a new windows will be opened

```
[h: link = macroLinkText("openSheetTest@Lib:RQII", "none")]
[h: tokenId = getSelected()]
[h: dialogName = "Sheet"+tokenId]

[h, if(listCount(tokenId) != 1): abort(0)]

[dialog5(dialogName,"width=888; height=830; temporary=1"): {
  <html>
    <head>
      <link rel="onChangeSelection" type="macro" href="[r:link]">
      <link rel="stylesheet" type="text/css" href="pureCss@Lib:RQII">
      <link rel="stylesheet" type="text/css" href="rqCss@Lib:RQII">
      <title>[r: getName(tokenId)]</title>
    </head>
    <body>
	  [r: getName(tokenId)]
    </body>
</html>
}]
```
#### Foreach with an internal if and without a comma in the output
- Trick is to set the _output_separator_ to ""
```
[r, FOREACH(logger, loggers,""), CODE: {
    [h: lname = json.get(logger,"name")]
    [h: llevel = json.get(logger,"level")]
    [r, if(llevel != "INFO"), code:{
    	[r: lname] : [r: llevel]<br>
    };{}]
}]
```
### String - Diasply line feed in json object into html

Use a replace function on the json string : 
Exemple : 
```
[r: replace(holdEquipment,"\\\n","<br>")]
```

## Input Form

### A select from a json Arry and some radio button

```
[h: opponentArray = '[]']
    [h: selectOpponent = '[]']
    [r, foreach(item, weaponReach, ""), code: {
      [h: oppTokenId = json.get(item,"tokenId")]
      [h: oppTokenName = getName(oppTokenId)]
      [h: opponentArray = json.append(opponentArray, oppTokenId)]
      [h: selectOpponent = json.append(selectOpponent, oppTokenName)]
    }]
    
    [h: inputStr = strformat("tip|Select an opponent and the change Reach action:)||LABEL|SPAN=TRUE")]
    [h: inputStr = json.append(inputStr, strformat("oppIdx|"+selectOpponent+"|Engaged opponents|LIST|VALUE=NUMBER DELIMITER=JSON"))]
    [h: inputStr = json.append(inputStr, strformat("changeReach|closing,outranging,outmanoeuvring,engaged|<html>Change reach :</html>|RADIO|VALUE=STRING ORIENT=V SELECT=0"))]
    [h: abort(input(json.toList(inputStr,"##")))] 
```