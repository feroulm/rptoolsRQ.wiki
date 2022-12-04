### Concatener des range avec une condition

`=JOINDRE.TEXTE(", ";VRAI;SI($B:$B2>0;$A:$A2;""))`

### Tips copy sheet between workbook and remove ref to old workbook
- Copy the sheets from the original file (Original.xlsx) to the new Excel file (New.xlsx) as you normally would. Generally, I right-- - click on the name and choose "Move or Copy...".
- Save the second - newly created file (New.xlsx).
- In the new file, under Data, click "Edit Links"
- In the pop-up, choose "Change Source..."
- Locate the file (New.xlsx) and click Open.
