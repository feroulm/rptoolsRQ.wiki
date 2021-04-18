### Pour maintenir plusieurs token

- on peut on faire une macro que l'on applique à plusieurs tokens sélectionnés
- attention le macr est exceuté chaque fois, si ensuite les sous-macro sont concu pour fonctinner avec un tokenID pour un seul token, il faut mieux faire :
  - la sous macro dans Lib:RQII qui est codé proprement pouru nseul token avec in tokenId en param
  - puis faire une macro au niveau GM ou Campaign qui va etre celle qui sera appellée sur pls token
  - cette dernier initialiser le tokenID en utilisant la fct currentToken() (car elle va etre rexecutée sur chaque token)

Exemple : la fonction initCharaJson (group zAdmin and Debug, GM) qui appelle initCharacJson@Lib:RQII.