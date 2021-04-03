_Example de code / pratique_
## Utilisation des structures JSON 

## Exemple de code
src : https://forums.rptools.net/viewtopic.php?t=12481

`<!-- json functions -->`
`[H: json.object1 = json.set("", 'first', 1, 'second', 2, 'third', 3)]`
`[H: json.object2 = json.set("", 'first', 2, 'second', 4, 'fourth', 6)]`
`[json.union(json.object1, json.object2)]    <!-- array of all field names in either object -->`
`[json.intersection(json.object1, json.object2)]    <!-- array of all field names in BOTH object -->`
`[json.merge(json.object1, json.object2)]    <!-- object with keys from both objects -->`
`[R: json.evaluate(json.object1)]`

`<!-- sum of JSON object values -->`
`[R: json.object1 = json.set("", 0, 1, 1, 2, 2, 3)]`
`[R: json.get(json.object1, "first")]`
`[R: valueList = ""]`
`[R, C(json.length(json.object1), ";"): valueList = listAppend(valueList, string(json.get(json.object1,roll.count)) )]`
`[R: valueArray = json.fromList(valueList)]`
`[sum(json.toList(valueArray))]    <!-- still only creates a string list -->`
`[eval( "sum("+ valueList +")" )]    <!-- the eval wrapper is needed because the math functions dont work on STRING lists ( each item must be a separate argument )-->`

`<!--    building dynamic input parameter from a string    -->`
`[ inputLine = "%s | %s | %s | %s | %s" ]`
`[ inputParam = strformat( inputLine, "varName", defaultValue, promptLabel, inputType, parameters )]    <!-- if optional parameters are not used, a blank string ("") must still be specified as an argument for strformat() to work -->`
`[ input( inputParam )]`
`<!-- e.g. -->`
`[H: inputLine = "%s | %s | %s | %s | %s" ]`
`[H: inputArg = strformat( inputLine, "varName", "defaultValue", "promptLabel", "TEXT", "" )]    <!-- if optional parameters are not used, a blank string ("") must still be specified as an argument for strformat() to work -->`
`[H: input( inputArg, "", inputArg )]    <!-- input still works with empty arguments -->`
`[R: varName ]`
`[H: inputParameters = json.append( "", inputArg, inputArg )]`
`[H: inputParameters = json.toList( inputParameters, "##" )]`
`[H: input( inputParameters )]    <!-- input still works with empty arguments, but NOT if separated by "##"  -->`
`<br>[R: varName ]`

`<!-- building dynamic inputs from a string list!`
`Thanks again, zEal`
`http://forums.rptools.net/viewtopic.php?f=20&t=10114&start=0 -->`
`<!-- use json.merge() to insert a previously built section somewhere in the middle -->`
`[ InputParameters = json.append( "",`
    `"tab|Tab|Tab|TAB",`
    `"text|Default Text|Text|TEXT",`
    `"list|List Item 1, List Item 2|List|LIST",`
    `"check|1|Check Box|CHECK",`
    `"radio|Radio1, Radio2|Radio|RADIO",`
    `"label|Label|Label|LABEL",`
    `"props|Prop1=1;Prop2=2|Props|PROPS"`
`)]`
`[ InputParameters = json.toList( InputParameters, "##" )]`
`[ input( InputParameters )]`

 