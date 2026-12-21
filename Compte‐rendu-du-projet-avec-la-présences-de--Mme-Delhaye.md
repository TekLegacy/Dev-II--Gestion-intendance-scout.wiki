# Informations sur le document : 

* **Titre :** Compte-rendu du projet avec la présences de  Mme Delhaye 
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com


# Compte-rendu du projet 17/11/2026

## Contenu de la présentation :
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


# Compte-rendu du projet 24/11/2026

## Contenu de la présentation :

- Suite à notre première démonstration du `MVP`, nous avons corrigé les éléments mal placés ou manquants   
Par exemple, la présence d’inputs dans notre fichier contenant les différentes classes ou encore le fait de masquer nos variables 

- Nous avons ainsi réimplémenté le `MVP` selon les retours du compte rendu précédents.  
En ajoutant les différents tests afin de respecter les spécifications.  
Cette partie ci a donc été implémentée avec une interface `GUI` en plus de la `TUI` précendante .

- Nous avons également créé un fichier `JSON` afin de ne pas hardcoder les recettes et leurs ingrédients. 

- En `TUI`, nous avons également rajouté la possibilité d’ajouter et de supprimer une recette au menu et également la possibilité d’ajouter ou de supprimer un ingrédient à une recette.

## Retour avec la cliente :

Suite au retour de la cliente, voici les principaux éléments à retenir de cette présentation :

* **Touche ENTER :**  
  * Nous avons fait ressortir la possibilité de valider les valeurs dans les cases d’input grâce à la touche `ENTER` du clavier.  
  * Cela apporterait un vrai plus au projet, car cette fonctionnalité serait plus intuitive pour Mme Delhaye.

* **Message d’erreur :**  
  * Il faut également ajouter les différents messages d’erreur dans la `GUI`.  
  * Car si une mauvaise valeur est encodée, rien ne s’affiche à l’écran (`GUI`).  
  * Afficher ces messages dans l’interface permettrait de comprendre pourquoi rien ne se passe ou bien d’identifier le  vrai problème.  
  * Actuellement, les messages d'erreur sont inscrits dans la `TUI`.  

* **Gestion des recettes et ingrédients :**  
  * Dans notre `TUI`, nous avons commencé à implémenter la fonctionnalité permettant d’ajouter et de supprimer des recettes et des ingrédients.  
  * On nous a conseillé de veiller à ne pas surcharger la page avec des boutons lors de l’implémentation de ces fonctionnalités dans la `GUI`.  
  * La `GUI` doit rester claire afin de gagner du temps et de limiter au maximum le nombre de boutons.

* **Gestion des recettes :**  
  * Nous devrons également faire attention, lorsque nous implémenterons l’ajout et la suppression des recettes dans la `GUI`, à ce que, lorsque cette fonctionnalité est appelée, notre liste de recettes ait un refresh afin que le menu soit à jour.

* **Design :**  
  * Il nous a aussi été suggéré de manière optionnelle de mettre un peu de style dans notre interface afin que celle-ci soit plus visuelle et plus chaleureuse.

* **Fonctionnalité supplémentaires :**  
  * La cliente nous a demandé de pouvoir gérer le fait d’accueillir les parents un jour,  
Par exemple, ce qui implique de devoir modifier le nombre de personnes pour les recettes.
Celle-ci est aussi réalisable, car nous pouvons revenir sur la sélection du nombre de participants au camp.

  * **Attention :** Nous ne serons pas encore au budget , c’est ce qu’il faudra faire attention à ne pas modifier pour cette fonctionnalité. `(Q-O supplémentaire)`. 
  * Et il faut bien évidemment, au fur et à mesure de l’avancement, garder cette fonctionnalité dans notre code.


# Compte-rendu du projet 08/12/2026

## Contenu de la présentation :

- Pour cette démonstration, nous avons rajouté l’élément manquant ou causant un problème lors de la dernière version présentée. Nous avons donc ajouté la possibilité d’appuyer sur la touche ENTER pour valider les valeurs dans un champ de saisie.

- Lorsque nous modifions le nom d'une recette, toutes les listes contenant cette recette modifiée sont mises à jour. 

- Nous avons également intégré dans notre `GUI` l'affichage des erreurs afin que l'utilisateur puisse savoir pourquoi rien ne se passe lorsqu'il y a une erreur. 

- Nous avons également rajouté des fonctionnalités, telles que la gestion (ajout/suppression/modification) des ingrédients dans une recette et la possibilité de renommer une recette. 
 
## Retour avec la cliente :

* **Modification des fonctions des boutons :**
    * Un premier bouton permettrait de visualiser les ingrédients de cette recette et son coût. 
    * Ainsi qu'un deuxième bouton pour valider cette recette, ce qui permet de déduire le coût de cette recette du budget et d'ajouter cette recette au menu afin de savoir quelle recette a déjà été sélectionnée durant le camp. 
    * Certains noms de boutons ne sont pas intuitifs et sont donc à revoir afin que l'interface soit plus facile à comprendre. 

* **Gestion d'erreur :**
    * La gestion d'erreur n'était pas bien implémentée, lorsque nous cliquions sur le bouton `Recommencer`, si nous avions ensuite une erreur, celle-ci ne s'affichait pas. 

* **TUI :**
    * Dans l'avancement de notre projet, l'implémentation d'une interface Textual (`TUI`) n'a pas encore été implémentée.

* **Partie Démonstration :**
    * Afin que la démonstration soit fluide, il est préférable de faire un scénario fonctionnel sans obligatoirement montrer ce que tous les boutons ont comme fonctionnalités, par exemple. 
    * Pour présenter, il faut se mettre à la place de notre client et expliquer de quelle manière le programme soutient le client. 
    * Et pour finir, il est préférable de préremplir un maximum de champs afin de fluidifier la démonstration et de ne pas perdre de temps. 

  



