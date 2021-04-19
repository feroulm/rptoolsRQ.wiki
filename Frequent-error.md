### Create a variable with the same name as the properties

```
[h: combatStatus = getProperty("combatStatus",tokenId)]
```
-> create weird behavior , for example if a token is selected and you do a foreaech, the combatStatus propertie of the selected will be able the property combatStatuts of a tokenId

Solution is to use, a different variable :
[h: currentCombatStatus = getProperty("combatStatus",tokenId)]

