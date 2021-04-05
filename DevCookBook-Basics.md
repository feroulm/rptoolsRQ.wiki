### Various
* _For macro code_ : THERE IS NO COMMENT MECHANISM IN THE MACRO CODE. ALL PROPERLY WRITTEN MACRO COMMANDS IN A MACRO WILL BE EXECUTED. 
* _For html use_ : `<!-- code -->`
* _Quote and apostrophe_ : Replace the apostrophe with the HTML character code for the single quote: &#39;

### Conditions

* [if (condition), code: { }

TO-BE investigated : Following Nested condition seems to produces error : 
* `(((a =="tst")&&(b != 0))||((a == "tst2")&&(c = 0)))`

### Macro with param

Call :
* `[h,macro("getWeapon@this"): "weaponNb="+weapon+"; tokId="+id] `

Read : 
```
[h: num = getStrProp(macro.args, "weaponNb")]
[h: id = getStrProp(macro.args, "tokId")]
```
