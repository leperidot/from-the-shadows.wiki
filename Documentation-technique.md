# Tags :

Certains tags sont utilisés pour identifier des objets dans le code. Ils sont nécéssaires au bon fonctionnement du code. Ci dessous, la liste de ceux ci :

|      Tag       |     Explication     |
| :------------: | :-------------: |
|       CU Level       | Utilisé dans l'outil de construction de niveau pour identifier le GameObject parent      "Level" représentant un tableau.  |
|       CU Triggers       | Utilisé dans l'outil de construction de niveau pour identifier le GameObject parent qui contient tous les triggers de changement de niveau d'un niveau.     |
|       CU InvisibleWalls    | Utilisé dans l'outil de création de niveau pour identifier le GameObject parent qui contient tout les murs invisibles d'un niveau. |

# Layers :

Note : 
-On défini "Solide pour le joueur" comme étant quelque chose sur lequel le joueur peut marcher.
-On défini "Solide pour la lumière" comme  étant quelque chose qui provoque l'apparition d'ombre au contact avec la lumière.

|      Layer       |     Explication     |
| :------------: | :-------------: |
|       Solid       | Contient les GameObject qui sont solides pour le joueur et la lumière.  |
|       LayeredSolid       | Contient les GameObject qui ne sont solides que pour le joueur.     |
|       DisLayeredSolid    | Contient les GameObject qui étaient sur le layer "LayeredSolid" mais qui ont été "désactivés". Exemple : une plateforme d'ombre qui est éclairée passera du layer "LayeredSolid" au layer "DisLayeredSolid" |
|       TransparentSolid       | Contient les GameObject qui laisse passer la lumière mais qui sont solides pour le joueur.     |
| Player | Regroupe les actors |
| Light | Regroupe les scripts LightSource et LightCollider |