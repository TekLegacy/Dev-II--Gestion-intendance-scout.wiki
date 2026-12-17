# Informations sur le document : 

* **Titre :** Compte-rendu du projet avec la présences de  Mme Delhaye 
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com


# Diagramme de classes

<img width="762" height="482" alt="Diagramme classe fd blanc " src="https://github.com/user-attachments/assets/00f7bedc-9cff-407b-b6a8-429a64930545" />

## Explications et justifications des choix de modélisation : 

Le diagramme s’organise autour du menu. Un menu est créé pour le camp scout qui dure un certain nombre de jours et avec un certain nombre de personnes. L’intendante Scout reçoit un certain montant par jour et par personne afin de gérer le budget nourriture de ce camp. Des portions de nourriture sont aussi définies selon l’âge du scout présent à ce camp.   

Le menu est une liste contenant toutes les recettes ajoutées dans l’application. Chaque recette a un coût à prendre en compte par rapport au budget. Il y a la possibilité d’ajouter ou de supprimer une recette dans ce menu. 

Une recette possède un nom ainsi que la quantité d’ingrédients nécessaire à sa réalisation. L’ajout ou la suppression d’un ingrédient dans une recette est possible. 
Un ingrédient possède un nom, un prix et s’achète en une certaine quantité (un paquet de pâtes de 500 g par exemple), et un ingrédient est sec ou frais. 

* _Un camp contient un menu (1/1) :_ Lors d’un camp, il n’y a qu’un seul et un seul menu. 
* _Le menu réunit des recettes (1/0..*) :_ le menu est composé de 0 à plusieurs recettes.
Il peut contenir 0 recette si celui-ci vient d’être créé, mais le menu peut également en contenir plusieurs en fonction des recettes souhaitées.   
Si le menu est supprimé, les recettes existeront toujours et, inversement, si une ou plusieurs recettes sont supprimées, le menu existera toujours.   

* _Une recette est composée d’ingrédients (1..* / 0..*) :_ Une recette contient plusieurs ingrédients et plusieurs ingrédients peuvent être dans une recette. Cependant, un ingrédient peut aussi être ajouté, mais se trouver pendant un moment sans recette.

