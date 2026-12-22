# Cahier des charges – Intendance Scoute (Mme. Delhaye)

## Informations sur le document : 

* **Titre :** Cahier des charges – Intendance Scoute Célestine Delhaye 
* **Auteurs :** **Fonteyn** Antonin, **Jebbour El Mahfouf** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Validation par le client :** En attente de réponse à la suite de la prise de contact avec Mme Delhaye
* **Discussion avec la cliente :** [Discussion avec Mme Delhaye](https://oui.ephec.be/channels/85017a36-af64-44ad-aafa-16bd93a509d5)

| Version | Date | Modification |
| :--: | :--: | :--: |
| v0.1 | 12/10/2026 | Version initiale  |
| v0.2 | 13/10/2026 | Ajout de la description du produit |
| v0.3 | 14/10/2026 | Identification des fonctionnalités |
| v0.4 | 15/10/2026 | Identification de zones d'ombre et ajout des contraintes |
| v0.5 | 16/10/2026 | Correction de l'orthographe et des incohérences |
| v1 | 08/12/2026 | Amélioration du cahier des charges suite à la première évaluation |
| v1.1 | 09/12/2026 | Réécriture de certaine Fonctionnalités  |
| v1.2 | 17/12/2026 | Fermeture des questions ouvertes suite a la correction de la modélisation |
| v1.3 | 21/12/2026 | Modification des fonctionnalités par rapport aux fiches Use Case |
| v2 | 22/12/2026 | Ajout de fonctionnalité suite a la discussion avec la cliente |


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

**2.1 : Vue d’ensemble du produit :**

Ce produit est créé afin de remplacer le cahier à spirale et un fichier Excel appartenant à Mme Delhaye. L’interface proposée permettra de superviser le budget nourriture ainsi que la gestion des courses à faire pour éviter le gaspillage.

**2.2 : Profils utilisateur :** 


Le produit est destiné seulement à Madame Delhaye, qui est plutôt à l’aise avec les applications qui ont une interface simple d’utilisation et intuitive, contrairement à un programme complexe ou spécialisé.

**2.3 Périmètre :**

La solution développée permettra une gestion du budget nourriture. L’application permettra également de calculer la quantité de nourriture ainsi que le choix des recettes pour les scouts. Une attention sera également portée aux scouts ayant des allergies. Elle permettra également de savoir si une recette contient des aliments frais. La gestion des stocks sera gérée par la cliente directement de son côté

**2.4 Règles métier :**

* **RM-01 :** Les aliment frais (viande, lait, légumes, pain, …) sont achetés tous les deux jours et donc conservés le même temps.
* **RM-02 :** Le budget est de **6,50 euros** par jour et par personne chaque année.
* **RM-03 :** Trois portions de nourriture sont possibles pour les scouts en fonction de leur âge : 
  * Les enfants de 12 - 13 ans : **0.8** d'une portion d'adulte
  * Les enfants de 14 – 16 ans : **1.1** d'une portion d'adulte
  * Les adultes : **1.0** portion
* **RM-04 :** Lors du calcul de la quantité de nourriture, celle-ci est arrondie vers le haut.
* **RM-05 :** L’achat d’aliment sec se fait en amont du camp.
* **RM-06 :** La fréquence journalière de distribution de repas est de 4.
* **RM-07 :** Allergies/Régime alimentaire : 2 végétariens, 1 sans-gluten et 1 allergie aux fruits à coque
* **RM-08 :** Le budget est calculé en fonction de la durée du camp ainsi que le nombre de personnes et le budget journalier. 
* **RM-09 :** Le choix d'une recette déduit son coût du budget.

**2.5 Donnée :**

* **D-01 :** Une quarantaine de recettes préexistantes **(QO-01)**
* **D-02 :** Liste des aliments frais et secs **(QO-02)**
* **D-03 :** 3 différentes boissons achetées : sirop, lait et chocolat en poudre
* **D-04 :** Un aliment est caractérisé par un nom, un prix, une taille de sachet **(QO-03)**
* **D-05 :** La durée du camp est de 12 jours

## 3. Exigences
 
**3.1 Exigences fonctionnelles :**

**3.1.1 Vue d'ensemble :**

| ID | Fonctionnalité | Acteurs | Priorité |
| --- | --- | --- | --- |
| F-01  | Liste et choix des différentes recettes | Mme Delhaye | Indispensable |
| F-02  | Calcul du budget en fonction du nombre de personnes | Mme Delhaye | Indispensable |
| F-03  | Calcul du nombre de portions afin d'acheter les quantités exactes | Mme Delhaye | Indispensable |
| F-04  | Affichage de la présence d’aliment frais | Mme Delhaye | Indispensable |
| F-05  | Création et modification de recette | Mme Delhaye | Optionnel |
| F-06  | Modification des caractéristiques d'un aliment | Mme Delhaye | Optionnel |
| F-07  | Ajout/suppression de nouveaux ingrédients | Mme Delhaye | Indispensable |
| F-08  | Suppression d'une recette | Mme Delhaye | Optionnel |
| F-09  | Ajout d'une recette au menu | Mme Delhaye | Indispensable  |
 
 
 
---

 ### F-01 : Liste et choix des différentes recettes : (Antonin)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable

**Description :**

Parcourir la liste des recettes disponibles et en choisir une. 

**Exigences :**

* **EF-01.1:** L’application doit afficher la liste des recettes sous forme de liste. 
* **EF-01.2:** L’utilisateur doit pouvoir consulter la liste des ingrédients que contient cette recette. 
* **EF-01.3:** L’application doit permettre de pouvoir sélectionner la recette voulue 

**Données impliquées :** **D-02**.
 
**Critère de validation :**  

Les recettes s'affichent sous forme d'une liste et l'on peut choisir l'une d'entre elles. Suite a ce choix, le coût et les différents aliments frais seront affichées (RM-09, RM-04).

---

### F-02 : Calcul du budget en fonction du nombre de personnes : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable 
 
**Description :**
Calculer le budget du camp en fonction de la durée de celui-ci et du nombre de personnes présentes **(RM-02)**.

**Exigences :**

* **EF-02.1 :** L’application doit utiliser un montant de référence du budget par jour et par personne défini dans **(RM-02)**.
* **EF-02.2 :** L’application doit tenir compte du nombre de personnes présentes au camp.

**Données impliquées :** **D-05, RM-08**.

**Critère de validation :**  

Le budget total du camp s'affiche après avoir choisi le nombre de participants, le nombre de jours et le budget journalier du camp. 
**(RM-02)**.

---

### F-03 : Calcul du nombre de portion afin d’acheter les quantités exactes : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

**Description :**
Calculer le nombre de portions exactes afin de pouvoir calculer les quantités d'une recette sélectionnée pour les courses.

**Exigences :**

* **EF-03.1 :** L’application doit identifier le nombre de personnes mais aussi les tranches d’âge des différents enfants.
* **EF-03.2 :** L’application doit identifier le bon nombre de portions en fonction de l’âge des personnes **(EF-03.1)**.
* **EF-03.3 :** L’application doit additionner l’ensemble de ces différentes tailles de portions afin d’afficher à Mme Delhaye le nombre total de portions. Pour ensuite calculer les quantités d’ingrédient à acheter.

**Règles métier impliquées :** **RM-03**.

**Critère de validation :** 

Les quantités exactes sont calculées en fonction du nombre de portions par tranches d'âge pour la recette selectionnée.

---

### F-04 : Affichage de la présence d’aliment frais : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

**Description :**
Afficher le(s) produit(s) frais de la recette sélectionnée. **(RM-01)**

**Exigences :**

* **EF-04.1 :** L’application doit identifier et lister les ingrédients de la recette sélectionnée qui sont défini comme aliment frais **(RM-01)**.
* **EF-04.2 :** L’application doit afficher à Mme Delhaye si la recette comporte au moins un aliment frais afin de planifier ses courses.

**Données impliquées :** **D-02**.

**Critère de validation :**  

Les aliments frais sont affichés après avoir choisi une recette.

---

### F-05 : Création et modification de recette : (Antonin) 

* **Acteur :** Mme Delhaye
* **Priorité :** Optionnel

**Description :**
Creation ou modification de recette. 

**Exigences :**

* **EF-05.1 :** L’application doit pouvoir insérer une nouvelle recette dans la liste. 
* **EF-05.2 :** Lors d’une création de recette, l’utilisateur doit pouvoir y insérer les ingrédients nécessaires pour la confection de celle-ci  
* **EF-05.3 :** L’application doit pouvoir donner la possibilité d’altérer une recette en cas d’ajout/suppression d’un ingrédient. **(F-07)**

**Critère de validation :**  

Une recette peut être créée ou modifiée par l'utilisateur après qu'elles aient été listées.

---

### F-06 : Modification des caractéristiques d'un aliment : (Louis)

* **Acteur :** Mme Delhaye
* **Priorité :** Optionnel

**Description :**  
Modification des caractéristiques d'un aliment de la recette sélectionnée.

**Exigences :** 

* **EF-06.1 :** L’application doit permettre de voir une liste de tous les aliments de la recette sélectionnée. **(F-01)**
* **EF-06.2 :** L’application doit laisser la possibilité de pouvoir modifier les caractéristiques liés aux aliments.
 
**Données impliquées :** **D-04**.

**Critère de validation :**  

Les caractéristiques d'un aliment pourront être modifiées après avoir sélectionné une recette.

---

### F-07 : Ajout/suppression de nouveaux ingrédients : (Nathan)

  * **Acteur :** Mme Delhaye  
  * **Priorité :** Indispensable  

**Description :** 
Ajouter ou supprimer un ingrédient dans la recette sélectionnée.

**Exigences :**

  * **EF-07.1 :** La solution doit permettre de sélectionner une recette. **(F-01)**
  * **EF-07.2 :** Les ingrédients doivent être disponibles pour les recettes une fois créés.
  * **EF-07.3 :** Un ingrédient doit avoir ses informations au complet et aussi préciser s’il est frais ou non.

**Données impliquées :** **D-04, D-02**.

**Critère de validation :**

Un aliment pourra être ajouté ou supprimé après avoir sélectionné une recette.

---
### F-08 : Suppression d'une recette : (Antonin)

  * **Acteur :** Mme Delhaye  
  * **Priorité :** Optionnel  

**Description :** 
Suppression d'une recette dans le menu du camp.

**Exigences :**

* **EF-08.1 :** L’application doit permettre de supprimer une recette depuis la liste. 
* **EF-08.2 :** L'application demande confirmation avant de supprimer la recette.

**Données impliquées :** **D-01**. 

**Critère de validation :**  

Une recette peut être supprimée par Mme Delhaye.

---
### F-09 : Ajout d'une recette au menu : (Antonin)

  * **Acteur :** Mme Delhaye  
  * **Priorité :** Indispensable  

**Description :** 
Permettre à Mme Delhaye d'ajouter une recette sélectionnée au menu du camp et d'afficher l'ensemble des recettes retenues. 

**Exigences :**

* **EF-09.1 :** L’application doit permettre d'ajouter la recette sélectionnée au menu. 
* **EF-09.2 :** L'application doit permettre de visualiser ce menu. 

**Données impliquées :** **RM-09**. 

**Critère de validation :**  

Une recette peut être ajoutée au menu par Mme Delhaye.

---


**3.2 Exigences non fonctionnelles :**

* **ENF-01 :** L’application doit fonctionner sur l’ordinateur portable de Madame Delhaye.
* **ENF-02 :** L’application doit proposer une interface facile d'utilisation.

## 4. MVP : 

Le minimum viable du produit sera une interface fonctionnelle qui permettra de choisir une recette parmi la liste entière de celles-ci. Il sera également possible de choisir le nombre de personnes pour une recette et de calculer le coût total qu'il faudra payer pour préparer ce même plat. Les quantités à acheter pour la recette choisie seront également affichées.

## 5. Contraintes : 

Madame Delhaye, lors de son camp, disposera de peu de connexion Internet ; la solution développée doit pouvoir fonctionner en mode hors ligne.

## 6. Enveloppe budgétaire : 

Le budget global alloué pour le développement de ce projet est estimé à **150 €**.

Nous estimons 3 mois de travail. 

## 7. Planification et livrables : 

* **L-01 :** Le cahier des charges sera rendu le **19/10/2026** à 08h30
* **L-02 :** La démo MVP sur GitHub sera rendu le **09/11**
* **L-03 :** La mise en production de la solution de Mme Delhaye sera déployée pour le **07/12**

Les dates indiquées ci-dessus sont à titre indicatif, elles seront probablement ajustées au fur et à mesure du dialogue avec Mme Delhaye. 

## 8. Question Ouverte : 

| ID | Question | À poser à | Éléments impactés | Statut |
| :--: | :--: | :--: | :--: | :--: |
| QO-01 | Quelles sont les principales recettes provenant de votre cahier à intégrer au programme afin de pouvoir les choisir comme menu ? | Mme Delhaye | D-01 | Fermée |
| QO-02 | Pouvez-vous nous définir exactement ce qui, pour vous, lors du camp, est défini comme aliment frais ou sec ? | Mme Delhaye | D-02 | Fermée |
| QO-03 | Savez-vous quelles sont les tailles de sachets d’aliments que vous prenez généralement lorsque vous faites les courses pour le camp afin de vous faire une idée précise ? | Mme Delhaye | D-04 | Fermée |
| QO-04 | Si une recette a été sélectionnée par inadvertance, que se passe-t-il? | Mme Delhaye | D-01 | Fermée |
| QO-05 | Si un ingrédient est supprimé et qu’il est présent dans une recette, que se passe-t-il ? | Mme Delhaye | D-04 | Fermée |

## 9. Maintenance : 

Madame Delhaye nous annonce ne pas avoir spécialement besoin de maintenance prévue pour toute l’année sur le système, car elle ne l’utilisera que pendant ses périodes de camp. Cependant, elle voudrait pouvoir nous joindre par téléphone pour que l’on puisse dépanner en cas de problèmes sur l’application.

## 10. Glossaire : 

* **MVP :** Minimum Viable Product ; première itération du projet.
* **Système et application :** Dans ce cahier des charges l’utilisation des mots **« système »** et **« application »** correspond à la solution créée.
* **Mise en production :** Étape où le projet est entièrement utilisable et rendu à Madame Delhaye.

## 11. Usage des IAG : 

Pour la rédaction de notre cahier des charges nous n'avons pas utilisé d'intelligence artificielle quelconque. 


Orthographe et ponctuation corrigée sur Grammarly.com

