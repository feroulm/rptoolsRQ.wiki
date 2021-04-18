### Pour maintenir plusieurs token

- on peut on faire une macro que l'on applique à plusieurs tokens sélectionnés
- attention le macro est executé chaque fois, si ensuite les sous-macro sont concues pour fonctionner avec un tokenId cela peut creer une erreur (soit car le même id sera donné pls fois, soit car ce sera un tableau des tous les id des token selectionné (cas du getSelected()).

Ce qu'il faut faire :
  - la sous macro dans Lib:RQII qui est codé proprement pour un seul token avec un tokenId en param.
  - puis faire une macro au niveau GM ou Campaign qui va etre celle qui sera appellée sur pls token.
  - cette derniere initialisera le tokenId en utilisant la fct _currentToken()_ (car elle va etre re-executée sur chaque token)

Exemple : la fonction _initCharaJson _(group zAdmin and Debug, GM) qui appelle _initCharacJson@Lib:RQII_.