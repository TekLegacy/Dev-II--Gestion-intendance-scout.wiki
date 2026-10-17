# Cahier des charges – Intendance Scoute (Mme. Delhaye)

## Informations sur le document : 

* **Titre :** Cahier des charges – Intendance Scoute Célestine Delhaye 
* **Auteurs :** Fonteyn Antonin, Jebbour El Mahfouf Hatim, Meeus Nathan, Vanlippelvelde Louis 
* **Validation par le client :** En attente de réponse à la suite de la prise de contact avec Mme 

| Version | Date | Modification |
| :--: | :--: | :--: |
| v0.1 | 12/10/2026 | Version initial  |
| v0.2 | 13/10/2026 | Ajout de la description du produit |
| v0.3 | 14/10/2026 | Identification des fonctionnalités |
| v0.4 | 15/10/2026 | Identification de zones d'ombre et ajout des contraintes |
| v0.5 | 16/10/2026 | Correction de l'orthographe et des incohérences |

## Conventions d’identification : 

| Élément | Format | Exemple |
| :--: | :--: | :--: |
| Règles métier  | RM-xx | RM-01  |
| Donnée  | D-xx  | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigences fonctionnelles  | EF-xx.y (rapport avec la fonctionnalité) | EF-03.1 |
| Exigences non fonctionnelles | ENF-xx | ENF-04 |
| Questions ouvertes  | QO-xx | QO-05 |

## 1.Contexte 

**1.1 Présentation de la cliente :**

La cliente, Madame Delhaye, est intendante du camp d’été des Hérons. Elle gère une unité de 44 personnes (35 éclaireurs, 8 animateurs et elle-même). C’est elle qui supervise habituellement toute la nourriture du camp ainsi que le budget lié à cela

**1.2 Présentation du projet :** 

Mme Delhaye, comme nous l’avons mentionné, s’occupe de la nourriture à acheter pour nourrir tout le monde ainsi que du budget correspondant. Seulement, à ce jour, elle se sent dépassée par l’utilisation de son carnet et d’un fichier Excel pour gérer tout cela. Elle a donc besoin d’une solution qui l’aiderait à définir les bonnes quantités pour le nombre de personnes présentes ainsi qu’à respecter le budget afin de ne pas le dépasser. 

Elle a aussi tendance à rencontrer des difficultés à gérer les aliments frais et secs ; la solution l’aiderait donc à savoir quand acheter les produits frais qui se conservent évidemment moins longtemps qu’un produit sec.

La solution sera exclusivement destinée à Mme Delhaye. 

**1.3 Objectif du projet :** 

Madame Delhaye annonce qu'elle rencontre des difficultés à gérer la nourriture ainsi que le budget de son camp. Grâce à ce projet, elle aimerait pouvoir calculer les quantités exactes ainsi que le coût induit en choisissant une recette. Le calcul des quantités lui permettra aussi de diminuer le gaspillage.

Afin d’être le plus précis pour les objectifs : 

* Possibilité de choisir une recette 
* Gestion du nombre de personnes à nourrir 
* Calcul et gestion du budget 

Le risque en cas de non-réalisation du projet est que Madame Delhaye continue à gaspiller de la nourriture ainsi qu’à dépasser son budget.


## 2. Description générale

### 2.1 : Vue d’ensemble du produit
Ce produit est créé afin de remplacer le cahier à spirale et un fichier Excel appartenant à Mme Delhaye. L’interface proposée permettra de superviser le budget nourriture ainsi que la gestion des courses à faire pour éviter le gaspillage.

### 2.2 : Profils utilisateur
Le produit est destiné seulement à Madame Delhaye, qui est plutôt à l’aise avec les applications qui ont une interface simple d’utilisation et intuitive, contrairement à un programme complexe ou spécialisé.

### 2.3 Périmètre
La solution développée permettra une gestion du budget nourriture. L’application permettra également de calculer la quantité de nourriture ainsi que le choix des recettes pour les scouts. Une attention sera également portée aux scouts ayant des allergies. Elle permettra également de savoir si une recette contient des aliments frais. La gestion des stocks sera gérée par la cliente directement de son côté

### 2.4 Règles métier
* **RM-01 :** Un aliment frais (viande, lait, légumes, pain, …) doit être conservé au maximum deux jours.
* **RM-02 :** Le budget est de 6,50 euros par jour et par personnes chaque année.
* **RM-03 :** Chaque enfant ou adulte reçois une portion précise en fonction de l’âge.
* **RM-04 :** Lors du calcul de la quantité de nourriture, celle-ci est arrondie vers le haut.
* **RM-05 :** L’achat d’aliment sec se fait en amont du camp.
* **RM-06 :** La fréquence journalière de distribution de repas est de 4.
* **RM-07 :** Les ressources en eau se font via une source qui est proche du camp.
* **RM_08 :** Les courses concernant les aliments frais se font généralement tous les deux jours.


<!-- point de repère pour Nathan : Nathan quand t'as fini d'ajouter ta partie au-dessus de moi  enlève ce commentaire -->

### F-02 : Calcul du budget en fonction du nombre de personne : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

La solution devra calculer automatiquement le budget alloué à la troupe pour l’intendance afin d’avoir le montant exact de celui-ci. Le calcul est fait en fonction de la durée du camp et du nombre de personnes s’y trouvant **(RM-02)**.

**Exigences :**
* **EF-02.1 :** L’application doit utiliser un montant de référence du budget par jour et par personne défini dans **(RM-02)**.
* **EF-02.2 :** L’application doit tenir compte du nombre de personnes présente au camp.
* **EF-02.3 :** L’application doit multiplier le nombre de personnes par le budget journalier **(RM-02)** et la durée du camp pour pouvoir calculer automatiquement le budget global.

**Données impliquées :** **D-07**.

**Critère de validation :**  
La fonctionnalité sera validée si l’application calcule instantanément le budget total du camp lors de l’insertion du nombre de participants et du nombre de jours que dure le camp. Tout cela en appliquant le tarif journalier par personne **(RM-02)**.

---

### F-03 : Calcul du nombre de portion afin d’acheter les quantités exactes : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

La solution doit permettre de calculer automatiquement le nombre total de portions à distribuer pour un repas en tenant compte du nombre de personnes. Ce nombre de portions permettra de calculer les quantités exactes pour les courses.

**Exigences :**
* **EF-03.1 :** L’application doit identifier le nombre de personne mais aussi les tranches d’âge des différents enfants.
* **EF-03.2 :** L’application doit distribuer le bon nombre de portions en fonction de l’âge des personnes **(EF-03.1)**.
* **EF-03.3 :** L’application doit additionner l’ensemble de ces différentes tailles de portions afin d’afficher à Mme Delhaye le nombre total de portions. Pour ensuite calculer les quantités d’ingrédient à acheter.

**Données impliquées :** **D-02**.

**Critère de validation :**  
La fonctionnalité sera validée si l’application calcule le bon nombre de portions en fonction de la tranche d’âge. Et ensuite en donnant exactement les quantités d’ingrédients à acheter. L’application doit prendre en compte un arrondissement vers l’unité supérieure.

---

### F-04 : Alerte sur la présence d’aliment frais : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

La solution doit analyser la recette sélectionnée par Mme Delhaye et avertir explicitement si celle-ci contient des produits frais afin d’aider Mme Delhaye à anticiper leur achat et la conservation de courte durée de l’aliment **(RM-01)**.

**Exigences :**
* **EF-04.1 :** L’application doit identifier et lister les ingrédients de la recette sélectionnée qui sont défini comme aliment frais **(RM-01)**.
* **EF-04.2 :** L’application doit afficher une alerte visuelle à Mme Delhaye si la recette comporte au moins un aliment frais afin de planifier ses courses.

**Données impliquées :** **D-04**.

**Critère de validation :**  
La fonctionnalité sera validée si l’application est capable d’identifier les aliments frais dans la liste d’ingrédients de la recette choisie. Et ensuite avertir l’utilisateur que la recette contient des aliments frais.

