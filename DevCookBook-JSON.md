_Example de code / pratique_
## Utilisation des structures JSON 
* https://wiki.rptools.info/index.php/Using_JSON_Datatypes_in_Macros

## Exemple de code

### Create a json object

```
[h: armorPenalty = '{"base":0,"current":0,"desc":"Clothes & fur"}']
[h: armorPenalty = json.set("{}", "base", 0, "current", 0, "desc", "Clothes & fur")]
```
Create an empty array : ```[h: emptyArray = "[]"]```

Reset an array inside un json Object : 
```
[h: combatStatusProp = getProperty("combatStatus",thugTokenId)]
[h: combatStatusProp = json.set(combatStatusProp,"weaponReach","[]")]
[h: setProperty("combatStatus",currentCombatStatus,tokenId)]
```

### Test for an empty object and set a default value

```
[h: unarmedValue = json.get(aSkills,"Unarmed")]
[h, if(json.isEmpty(unarmedValue)), code:{
  [h: unarmedValue = json.set("{}", "current", 0)]
};{}]
```

### Play with JSON path

```
{
    "totMP":{
	   "Base": 2,
       "Current": 2,
	},
    "fullPOW":[18,17],
    "dedPOW": 1,
    "artefacts": {
        "src1": {
            "base": 10,
            "current": 10,
            "name": "crystal of the dead"
        },
        "src2": {
            "base": 5,
            "current": 5,
            "name": "moon relic"
        }
    }
}
```
```
Full POW : [r: json.path.read(magicPoint,"fullPOW.[0]")]<br>
Base for SRC1 : [r: json.path.read(magicPoint,"artefacts.src1.base")]<br>
Arryy of current value for src1 & src2 : [r: json.path.read(magicPoint,"artefacts.*.current")]<br>
```
### Show two skill value in humanSheet
Json Structure : `{"acrobatie":{"cur":56, "orig":24"},"eloquence":{"cur":45, "orig":14"}}`

```
h: id = macro.args]
[r, if(listCount(id)!=1), code: {};{
<table>
  <tr class="WeaponName">
      <th>
        Advanced Skill
      </th>
    <th>Current</th>
    <th>Orig</th>
  </tr>
  [h: class = "oddRow"]
  [h: aSkills = getProperty("advSkills", id)]
  [foreach(skill, aSkills, ""), code: {
  	[h: skillValues = json.get(aSkills,skill)]
    <tr class="[r:class]">
      <th>
        [r: skill]
      </th>
      <td>[r: json.get(skillValues,"cur")]</td>
      <td>[r: json.get(skillValues,"orig")]</td>
    </tr>
    [h: class = if(class=="oddRow", "evenRow", "oddRow")]
  }]
</table>
}]
```
### Set value within a JSON Object
Object : `Locations:{"HD":{"LocationHas":1, "LocationCurr":1}, "MB":{"LocationHas":1, "LocationCurr":1}}`

```
[h:locList = json.fields(Locations)]
[h,foreach(locName, locList),CODE:
{
    <!--Get the nested object for whatever is currently locName-->
    [tmpLocObject = json.get(Locations, locName)]

    <!--Get LocationHas from the nested object-->
    [tmpLocHas = json.get(tmpLocObject, "LocationHas")]
 
    <!--Set LocationCurr in the nested object to the value you just retrieved-->
    [modLocObject = json.set(tmpLocObject, "LocationCurr", tmpLocHas)]

    <!--Now update the Locations property with the new object-->
    [Locations = json.set(Locations, locName, modLocObject)]
}]
```
### Dialog for editing a json array
```
<!-- Im assuming the combatSkillList is a json object -->
[H: propList = ""]
[h: inputStr = "tip|Enter your skill levels||LABEL|SPAN=TRUE"]
[h, foreach(skillName, combatSkillList), CODE:{
   <!-- make sure your skill name has a valid variable format -->
   [H: prop = "input." + replace(lower(skillName),"[^a-zA-Z0-1_.]","")]
   <!-- save the variable name for later use -->
   [H: propList = json.set(propList,prop,skillName)]
   [H: value = json.get(combatSkillList,skillName)]
   [h: inputStr = json.append(inputStr, strformat("%{prop}|%{value}|%{skillName}|Text")]
}]

<!-- get user input -->
[H: abort(input(json.toList(inputStr,"##")))]

<!-- validate and set new values -->
[H: updatedSkills = "{}"]
[H, foreach(prop,propList), code: {
   [H: skillName = json.get(propList,prop)]
   [H: value = eval(prop)]
   <!-- validate value -->
   [H, if(json.isEmpty(value)): value = 0]
   [H, if(! isNumber(value)): value = 0]
   <!-- set new value -->
   [H: updatedSkills = json.set(updatedSkills,skillName,value)]
}]

[H: combatSkillList = updatedSkills] 
```
### Various functions
src : https://forums.rptools.net/viewtopic.php?t=12481
```
<!-- json functions -->
[H: json.object1 = json.set("", 'first', 1, 'second', 2, 'third', 3)]
[H: json.object2 = json.set("", 'first', 2, 'second', 4, 'fourth', 6)]
[json.union(json.object1, json.object2)]    <!-- array of all field names in either object -->
[json.intersection(json.object1, json.object2)]    <!-- array of all field names in BOTH object -->
[json.merge(json.object1, json.object2)]    <!-- object with keys from both objects -->
[R: json.evaluate(json.object1)]

<!-- sum of JSON object values -->
[R: json.object1 = json.set("", 0, 1, 1, 2, 2, 3)]
[R: json.get(json.object1, "first")]
[R: valueList = ""]
[R, C(json.length(json.object1), ";"): valueList = listAppend(valueList, string(json.get(json.object1,roll.count)) )]
[R: valueArray = json.fromList(valueList)]
[sum(json.toList(valueArray))]    <!-- still only creates a string list -->
[eval( "sum("+ valueList +")" )]    <!-- the eval wrapper is needed because the math functions dont work on STRING lists ( each item must be a separate argument )-->

<!--    building dynamic input parameter from a string    -->
[ inputLine = "%s | %s | %s | %s | %s" ]
[ inputParam = strformat( inputLine, "varName", defaultValue, promptLabel, inputType, parameters )]    <!-- if optional parameters are not used, a blank string ("") must still be specified as an argument for strformat() to work -->
[ input( inputParam )]
<!-- e.g. -->
[H: inputLine = "%s | %s | %s | %s | %s" ]
[H: inputArg = strformat( inputLine, "varName", "defaultValue", "promptLabel", "TEXT", "" )]    <!-- if optional parameters are not used, a blank string ("") must still be specified as an argument for strformat() to work -->
[H: input( inputArg, "", inputArg )]    <!-- input still works with empty arguments -->
[R: varName ]
[H: inputParameters = json.append( "", inputArg, inputArg )]
[H: inputParameters = json.toList( inputParameters, "##" )]
[H: input( inputParameters )]    <!-- input still works with empty arguments, but NOT if separated by "##"  -->
<br>[R: varName ]

<!-- building dynamic inputs from a string list!
Thanks again, zEal
http://forums.rptools.net/viewtopic.php?f=20&t=10114&start=0 -->
<!-- use json.merge() to insert a previously built section somewhere in the middle -->
[ InputParameters = json.append( "",
    "tab|Tab|Tab|TAB",
    "text|Default Text|Text|TEXT",
    "list|List Item 1, List Item 2|List|LIST",
    "check|1|Check Box|CHECK",
    "radio|Radio1, Radio2|Radio|RADIO",
    "label|Label|Label|LABEL",
    "props|Prop1=1;Prop2=2|Props|PROPS"
)]
[ InputParameters = json.toList( InputParameters, "##" )]
[ input( InputParameters )]
```
 