### Various

#### Comments
* _For macro code_ : THERE IS NO COMMENT MECHANISM IN THE MACRO CODE. ALL PROPERLY WRITTEN MACRO COMMANDS IN A MACRO WILL BE EXECUTED. 
*  We can use : `<!-- code -->`
* _Quote and apostrophe_ : Replace the apostrophe with the HTML character code for the single quote: &#39;

### Nested Code
* Only two level are supported
* Son when using frame , it is a firsrt level, it means i can only one if or foreach block but no more inside.
* Then call sub-macro, using UDF function (cf openCombatActions) for example.
### Conditions

* Two kind of if : 
 * normal : `if(condition, trueExpr, falseExpr)` : ne permet pas du nested code...
 * if (roll option) : 
```
[if(condition): true_body]
[if(condition): true_body; false_body]
```
* Be careful the if (roll option) has a constraint regarding nested condition : 
  * `(((a =="tst")&&(b != 0))||((a == "tst2")&&(c = 0)))` will not work, in that case use the "normal" if.
  * but simple condition like `[property = if(variable > 0 && variable < 20, 1, 0)]` will work.

**Thing you sometimes need to do to overcome this limit**
Prepare your cond varibalefirst to limit the number of ().

```
  [h: existCond = true]
  [h: tokenExist = json.path.read(tokens, "[?(@.tokenId == '"+tokenId+"')]")]
  [h, if(json.isEmpty(tokenExist)) : existCond = false]

  [h, if((tokenType != "RQ_Human")&&(tokenType != "RQ_Monster")||(existCond == true)), code: {  
        [h: "<!-- Wrong token type or exist already in the pursuit : do not add -->"]
  };{
     do something
  }]
```

Condition operator are defined here : https://wiki.rptools.info/index.php/Macros:Branching_and_Looping

Exemple of _if (rolloption)_ : 
```
[h, if(tokenId == ""): msg2 = "tokenId is empty "; param1 = "tokenId = "+tokenId+"<br>"]
[h, if(tokenId == "" || tokenId == 0 ): msg2 = "tokenId is empty or equal to 0"; param1 = "tokenId = "+tokenId+"<br>"]
```

Exemple of _if (rolloption)_ with nested code: 
```
[r, if(isNPC(tokenId) && !isGM()), code: {
  [r, macro("viewWoundOnly@Lib:RQII"): macroParam]
};{
  [r, macro("viewCurrentAPHP@Lib:RQII"): macroParam]
}]
```
A noter attention avec assert il faut inverser la condition :
```
[h: assert((!isNPC(tokenId) || isGM()),"<i>sheetView::openSheet</i> : you can view an NPC sheet",0)]
```

### Macro with param

_Reminder _: you can erefence a macro on different location : 
* `macro@campaign, macro@GM, macro@lib:<libName>, macro@TOKEN (the currently impersonated token)`
* more info : https://wiki.rptools.info/index.php/macro_(roll_option)
```
<!-- call another macro, no parameters -->
[macro("macroName@lib:token"): ""]

<!-- call another macro, give parameters -->
[macro("macroName@lib:token"): json.append("","arg1","arg2")]

<!-- get return value after calling macro -->
[H: returnVal = macro.return]
```

Call from a macro : (param is a string with the format of a property list)
```
[h,macro("getWeapon@this"): "weaponNb="+weapon+"; tokId="+id]
```
* Read : 
```
[h: num = getStrProp(macro.args, "weaponNb")]
[h: id = getStrProp(macro.args, "tokId")]
```

Call from a form  : (param as a json object)

```
[h: linkUpdateCombat = macroLinkText("updateCombat@Lib:RQII", "all")]
<form action="[r:linkUpdateCombat]" method="json">
        <input type="hidden" name="id" value="[r:tokenId]">
        <input type="hidden" name="inc" value="delay">
        <input type="submit" name="edit_btn" value="delay">
</form>
```
* Read : 
```
[h: arguments = macro.args] 
[h: id = json.get(arguments, "id")]
[r: inc = json.get(arguments, "inc")]
```

Call from a macro with a json object : prepare your json first
```
[h:skillVariables = json.set("{}", "statName", statName, "skillLevel", skillLevel)]
[h,macro("yourmacro@this"): skillVariables ]
```
#### Merging Param
```
[h: macroParam = json.set("{}", "cLogTokenId", cLogTokenId)]
[h: macroParam = json.merge(macroParam,getInitiativeList())]
```
### Event Handler

#### Show an input to cancel a move to next token

```
[h: "<!-- onInitiativeChangeRequest -->"]
[h: jsonArgs = macro.args]
[h: oldInfo = json.get(jsonArgs, "old")]
[h: oldToken = json.get(oldInfo, "token")]
<!-- check activeTurn of old token to confirm is has taken an action before moving to next -->
[h: currentCombatStatus = getProperty("combatStatus",oldToken)]
[h, if(json.get(currentCombatStatus, "activeTurn")), code:{
    [h: input("junkVar|You have to select an action before switching to next token.|ignored|LABEL|SPAN=true")]
    [r: init.denyChange = 1]
    <!-- Refresh  Action Window for old token -->
    [r: macroParam = json.set("{}", "id", oldToken,"msg",)]
    [r, macro("openCombatAction@Lib:RQII"): macroParam]
}]
```

### User Define Function
* in libRQII function are defined in eventHandler/onCampaignLoad

### Debug / log 
* best practice for macro : 
 * set log-level to FATAL using _GM/zzLogging/NO Logging_ macro. (this to minimise the number of msg in the console log...)
 * set only macro logging to debug using _GM/zzLogging/Macro Logging_ macro.

In the macro code, use *log.debug* function and *strformat" for your message.
- Note : use assert if you want to stop your macro and display the logs msg also in the chat log window

```
[h, if(cLogTokenId == "none" && action != "reset"), code:{
	[h: logMsg = strformat("<i>combatAction::updateGlobalCombat</i> : there is no current combat token (cLogTokenId=%{cLogTokenId}). Create a combat first")]
  [h: log.debug(logMsg)]
	[assert(0,logMsg,0)]
};{}]
```
