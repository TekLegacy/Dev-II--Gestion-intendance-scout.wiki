Suite à notre démonstration de MVP, nous avons envisagé d’implémenter des fonctionnalités en plus afin d’avancer dans le projet.

## Fichier de recette : 

Un fichier JSON sera créé afin de pouvoir mettre en mémoire toutes les recettes créées ainsi que tous les ingrédients qui les composent.

## Fonction ajoutée : 
 
* **calcule_portion** : Une première itération de la fonction permettant de calculer le nombre de portions nécessaires en fonction des tranches d’âge a été réalisée.

* **ajout_ingredient(self, nom, prix, paquet, est_frais)** : une première version de la fonction ajout_ingredient a aussi été ajoutée ; celle-ci permet d’ajouter un ingrédient qui permettrait ensuite aussi de l’intégrer à la recette voulue. Une deuxième itération est prévue afin que l’ingrédient ajouté soit ajouté au fichier Json avec les recettes.

* **supprimer_ingredient(self, ingre)** : la fonction supprime_ingredient a aussi été ajoutée afin de pouvoir supprimer un ingrédient. Celle-ci aussi doit avoir une deuxième itération afin de pouvoir supprimer l’ingrédient dans le fichier JSON.

* **contient_frais** : Une première itération de la fonction frais a été réalisée ; celle-ci permet de vérifier si la recette contient des aliments frais.

* **ajout_recette(self, nom_recette, nbr_ingredient) **: une première itération de la fonction ajouter recette a été écrite. Celle-ci permet d’ajouter une recette au menu. Une deuxième itération devra être faite afin de pouvoir gérer le fait d’ajouter cette recette dans le fichier JSON.

* **supprime_recette(self, old_recette)** : une première itération de la fonction supprimer recette a été écrite ; celle-ci permet de supprimer une recette du menu. Une deuxième itération devra être faite afin de pouvoir gérer le fait de supprimer cette recette dans le fichier JSON.


Orthographe corrigée sur Grammarly .com