# Informations sur le document : 

* **Titre :** Compte-rendu du projet avec la présences de  Mme Delhaye 
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com


# Compte-rendu du projet 17/11/2026

Suite à notre démonstration du MVP avec la présences de Mme Delhaye, nous avons envisagé d’implémenter des nouvelles fonctionnalités en plus de ce qui été fait précédemment afin d’avancer dans le projet.


## Ajout d'un fichier de sauvegarde des recettes : 

Un fichier JSON sera créé afin de pouvoir mettre en mémoire toutes les recettes créées ainsi que les ingrédients qui les composent.


## Fonction ajoutée : 
 
- [x] **calcule_portion :**  
  - Une première itération de la fonction permettant de calculer le nombre de portions nécessaires en fonction des tranches d’âge a été réalisée.


- [x] **ajout_ingredient(self, nom, prix, paquet, est_frais) :**   
  - Une première version de la fonction `ajout_ingredient` a également été développée. Elle permet d’ajouter un ingrédient pour ensuite l’intégrer à la recette choisis.  

  - Par la suite, il est prévu de sauvegarder directement l’ingrédient créé dans le fichier JSON des recettes


- [x] **supprimer_ingredient(self, ingre)** : 
  - La fonction `supprime_ingredient` a aussi été développée afin de pouvoir supprimer un ingrédient. 

  - Il est également prévu de sauvegarder la suppression de l’ingrédient directement dans le fichier JSON.


- [x] **contient_frais** : 
  - Une première itération de la fonction frais a été réalisée ; celle-ci permet de vérifier si la recette contient des aliments frais ou non.


- [x] **ajout_recette(self, nom_recette, nbr_ingredient)** : 
  - Une première version de la fonction `ajouter_recette` a été écrite. Celle-ci permet d’ajouter une recette au menu. 

  - Par la suite, il est prévu de sauvegarder directement la recette créé dans le fichier JSON des recettes.

- [x] **supprime_recette(self, old_recette)** : 

une première itération de la fonction supprimer recette a été écrite ; celle-ci permet de supprimer une recette du menu. Une deuxième itération devra être faite afin de pouvoir gérer le fait de supprimer cette recette dans le fichier JSON.

  - Une première version de la fonction `supprimer_recette` a été écrite ; celle-ci permet de retirer une recette du menu.

  - Il est également prévu de sauvegarder la suppression de la recette directement dans le fichier JSON.
