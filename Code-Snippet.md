### Confirm window before a messy action

```
  [h: res = input("junk|This will reset all CA value, cycle & mr Nb and reroll initiative. Are you sure?  Click OK to confirm.|ignored|LABEL|SPAN=true")]
  [h: abort(res)]
```
### Test for empty / null value

```
[h, if(json.isEmpty(arguments)): tokenId = getSelected(); tokenId = json.get(arguments,"tokenId")]
```

```
[h, if(json.isEmpty(newGrimoire) == 0) : spellValues = json.set(spellValues,"grimoire",newGrimoire)]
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