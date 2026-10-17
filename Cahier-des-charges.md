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



