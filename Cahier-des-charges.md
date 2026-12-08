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


**2.5 Donnée :**

* **D-01 :** Une quarantaine de recettes préexistantes **(QO-01)**
* **D-02 :** Liste des aliments frais et secs **(QO-02)**
* **D-03 :** 3 différentes boissons achetées : sirop, lait et chocolat en poudre
* **D-04 :** Un aliment est caractérisé par un nom, un prix, une taille de sachet **(QO-03)**
* **D-05 :** La durée du camp est de 12 jours

## 3. Exigences
 
**3.1 Exigences fonctionnelles :**

### 3.1.1 Vue d'ensemble :

| ID | Fonctionnalité | Acteurs | Priorité |
| --- | --- | --- | --- |
| F-01  | Liste et choix des différentes recettes | Mme Delhaye | Indispensable |
| F-02  | Calcul du budget en fonction du nombre de personnes | Mme Delhaye | Indispensable |
| F-03  | Calcul du nombre de portions afin d'acheter les quantités exactes | Mme Delhaye | Indispensable |
| F-04  | Alerte sur la présence d'aliment frais | Mme Delhaye | Indispensable |
| F-05  | Création et modification de recette | Mme Delhaye | Optionnel |
| F-06  | Modification du prix d'un aliment | Mme Delhaye | Optionnel |
| F-07  | Affichage des quantités en arrondissant vers le haut (afin d'acheter des paquets entiers) | Mme Delhaye | Optionnel |
| F-08  | Déduction du coût de la recette sur le budget restant | Mme Delhaye | Indispensable |
| F-09  | Ajout/suppression de nouveaux ingrédients | Mme Delhaye | Indispensable |

Le minimum viable du produit sera une interface fonctionnelle qui permettra de choisir une recette parmi la liste entière de celles-ci. Il sera également possible de choisir le nombre de personnes pour une recette et de calculer le coût total qu'il faudra payer pour préparer ce même plat.

---

 ### F-01 : Liste et choix des différentes recettes : (Antonin)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable

**Description :**
Madame Delhaye voudrait parcourir la liste des recettes disponibles afin de pouvoir sélectionner celles qu’elle souhaiterait préparer pour la troupe de scouts. 

**Exigences :**

* **EF-01.1:** L’application doit afficher la liste des recettes sous forme de liste. 
* **EF-01.2:** L’utilisateur doit pouvoir consulter la liste des ingrédients que contient cette recette. 
* **EF-01.3:** L’application doit permettre de pouvoir sélectionner la recette voulue 

**Données impliquées :**D-02**.

**Critère de validation :**  

La fonctionnalité sera validée dès que l’ensemble des recettes s’affichera sous forme de liste. Ainsi que la possibilité de choisir l’une d’entre elles pour le menu. Et ensuite avoir un détail de celle-ci afin de voir les aliments qui la composent. 

---

### F-02 : Calcul du budget en fonction du nombre de personnes : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable 
 
**Description :**
La solution devra calculer automatiquement le budget alloué à la troupe pour l’intendance afin d’avoir le montant exact de celui-ci. Le calcul est fait en fonction de la durée du camp et du nombre de personnes s’y trouvant **(RM-02)**.

**Exigences :**

* **EF-02.1 :** L’application doit utiliser un montant de référence du budget par jour et par personne défini dans **(RM-02)**.
* **EF-02.2 :** L’application doit tenir compte du nombre de personnes présentes au camp.
* **EF-02.3 :** L’application doit multiplier le nombre de personnes par le budget journalier **(RM-02)** et la durée du camp pour pouvoir calculer automatiquement le budget global.

**Données impliquées :** **D-05**.

**Critère de validation :**  

La fonctionnalité sera validée si l’application calcule instantanément le budget total du camp lors de l’insertion du nombre de participants et du nombre de jours que dure le camp. Tout cela en appliquant le tarif journalier par personne **(RM-02)**.

---

### F-03 : Calcul du nombre de portion afin d’acheter les quantités exactes : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

**Description :**
La solution doit permettre de calculer automatiquement le nombre total de portions à distribuer pour un repas en tenant compte du nombre de personnes. Ce nombre de portions permettra de calculer les quantités exactes pour les courses.

**Exigences :**

* **EF-03.1 :** L’application doit identifier le nombre de personnes mais aussi les tranches d’âge des différents enfants.
* **EF-03.2 :** L’application doit distribuer le bon nombre de portions en fonction de l’âge des personnes **(EF-03.1)**.
* **EF-03.3 :** L’application doit additionner l’ensemble de ces différentes tailles de portions afin d’afficher à Mme Delhaye le nombre total de portions. Pour ensuite calculer les quantités d’ingrédient à acheter.

**Règles métier impliquées :** **RM-03**.

**Critère de validation :** 
 
La fonctionnalité sera validée si l’application calcule le bon nombre de portions en fonction de la tranche d’âge. Et ensuite en donnant exactement les quantités d’ingrédients à acheter. L’application doit prendre en compte un arrondissement vers l’unité supérieure.

---

### F-04 : Alerte sur la présence d’aliment frais : (Hatim)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable  

**Description :**
La solution doit analyser la recette sélectionnée par Mme Delhaye et avertir explicitement si celle-ci contient des produits frais afin d’aider Mme Delhaye à anticiper leur achat et la conservation de courte durée de l’aliment **(RM-01)**.

**Exigences :**

* **EF-04.1 :** L’application doit identifier et lister les ingrédients de la recette sélectionnée qui sont défini comme aliment frais **(RM-01)**.
* **EF-04.2 :** L’application doit afficher une alerte visuelle à Mme Delhaye si la recette comporte au moins un aliment frais afin de planifier ses courses.

**Données impliquées :** **D-02**.

**Critère de validation :**  

La fonctionnalité sera validée si l’application est capable d’identifier les aliments frais dans la liste d’ingrédients de la recette choisie. Et ensuite avertir l’utilisateur que la recette contient des aliments frais.

---

### F-05 : Création et modification de recette : (Antonin) 

* **Acteur :** Mme Delhaye
* **Priorité :** Optionnel

**Description :**
L’application doit permettre à Madame Delhaye de créer une nouvelle recette qu’elle désire faire ou de pouvoir en modifier une déjà existante. 

**Exigences :**

* **EF-05.1 :** L’application doit pouvoir insérer une nouvelle recette dans la liste. 
* **EF-05.2 :** Lors d’une création de recette, l’utilisateur doit pouvoir y insérer les ingrédients nécessaires pour la confection de celle-ci  
* **EF-05.3 :** L’application doit pouvoir donner la possibilité d’altérer une recette en cas d’ajout/suppression d’un ingrédient. **(F-09)**

---

### F-06 : Modification du prix d'un aliment : (Louis)

* **Acteur :** Mme Delhaye
* **Priorité :** Optionnel

**Description :**  
L’application doit permettre à Mme Delhaye de pouvoir aller changer le prix actuel d’un aliment en particulier ce qui aurait comme conséquence de mettre à jour toutes les recettes contenant ce même aliment.

**Exigences :** 

* **EF-06.1 :** L’application doit permettre de voir une liste de tous les aliments déjà existants.
* **EF-06.2 :** L’application doit laisser la possibilité de pouvoir modifier les prix liés aux aliments.
* **EF-06.3 :** L’application doit posséder un lien entre ses aliments et ses recettes.

**Données impliquées :** **D-04**.

---

### F-07 : Affichage des quantités en arrondissant vers le haut (afin d'acheter des paquets entiers) : (Louis)

* **Acteur :** Mme Delhaye
* **Priorité :** Optionnel

**Description :**  
La solution doit être capable, après calcul de la quantité requise pour une recette, de donner le nombre de sachets qu’il faudra acheter pour avoir assez de nourriture. (Ex. : 3 sachets de 500 g de pâtes). **(RM-04)**

**Exigences :**

* **EF-07.1 :** La solution doit connaitre au préalable la taille des sachets de chaque aliment disponible en magasin.
* **EF-07.2 :** La solution doit arrondir vers le haut la quantité calculée pour connaitre le nombre de sachets d’aliments requis.
* **EF-07.3 :** La solution doit prévenir Mme Delhaye de la valeur du surplus généré par cet arrondi pour chaque aliment.

**Données impliquées :** **D-04**.

---

### F-08 : Déduction du coût de la recette sur le budget restant : (Nathan)

  * **Acteur :** Mme Delhaye  
  * **Priorité :** Optionnel  

**Description :**
La solution doit être capable de calculer le prix total d’une recette et de soustraire ce coût du budget restant une fois la recette validée.

  **Exigences :**

  * **EF-08.1 :** La solution doit connaitre les prix de chaque ingrédient.
  * **EF-08.2 :** La solution doit connaitre les quantités de sachet d’ingrédient à acheter.
  * **EF-08.3 :** La solution doit calculer le prix total de la recette une fois choisie.
  * **EF-08.4 :** La solution doit soustraire le prix de la recette au reste du budget.
  * **EF-08.5 :** Calcul du maximum de dépense journalière en fonction du budget restant.

  **Données impliquées :** **D-04**.

**Critère de validation :**  

La fonctionnalité sera validée quand la solution sera capable de donner le prix total que coûtera une recette et par conséquent de mettre à jour le budget restant en fonction de ce même prix. Le reste des dépenses journalières devra également être mis à jour en corrélation avec le budget.

---

### F-09 : Ajout/suppression de nouveaux ingrédients : (Nathan)

  * **Acteur :** Mme Delhaye  
  * **Priorité :** Optionnel  

**Description :**
La solution doit être capable d’ajouter ou de supprimer un ingrédient dans la liste d’aliments si l’utilisateur le souhaite.

  **Exigences :**

  * **EF-09.1 :** La solution doit permettre la modification de la liste d’aliments.
  * **EF-09.2 :** Les ingrédients doivent être disponibles pour les recettes une fois créés.
  * **EF-09.3 :** Un ingrédient doit avoir ses informations au complet et aussi préciser s’il est frais ou non.

  **Données impliquées :** **D-04, D-02**.


**3.2 Exigences non fonctionnelles :**

* **ENF-01 :** L’application doit fonctionner sur l’ordinateur portable de Madame Delhaye.
* **ENF-02 :** L’application doit retenir le budget nourriture restant au fur et à mesure des dépenses du camp.
* **ENF-03 :** L’application doit proposer une interface simple d’utilisation et intuitive 

## 4. Contraintes : 

Madame Delhaye, lors de son camp, disposera de peu de connexion Internet ; la solution développée doit pouvoir fonctionner en mode hors ligne.

## 5. Enveloppe budgétaire : 

Le budget global alloué pour le développement de ce projet est estimé à **150 €**.

Nous estimons 3 mois de travail. 

## 6. Planification et livrables : 

* **L-01 :** Le cahier des charges sera rendu le **19/10/2026** à 08h30
* **L-02 :** La démo MVP sur GitHub sera rendu le **09/11**
* **L-03 :** La mise en production de la solution de Mme Delhaye sera déployée pour le **07/12**

Les dates indiquées ci-dessus sont à titre indicatif, elles seront probablement ajustées au fur et à mesure du dialogue avec Mme Delhaye. 

## 7. Question Ouverte : 

| ID | Question | À poser à | Éléments impactés | Statut |
| :--: | :--: | :--: | :--: | :--: |
| QO-01 | Quelles sont les principales recettes provenant de votre cahier à intégrer au programme afin de pouvoir les choisir comme menu ? | Mme Delhaye | D-01 | Ouverte |
| QO-02 | Pouvez-vous nous définir exactement ce qui, pour vous, lors du camp, est défini comme aliment frais ou sec ? | Mme Delhaye | D-02 | Ouverte |
| QO-03 | Savez-vous quelles sont les tailles de sachets d’aliments que vous prenez généralement lorsque vous faites les courses pour le camp afin de vous faire une idée précise ? | Mme Delhaye | D-04 | Ouverte |
| QO-04 | Si une recette a été sélectionnée par inadvertance, que se passe-t-il? | Mme Delhaye | D-01 | Ouverte |
| QO-05 | Si un ingrédient est supprimé et qu’il est présent dans une recette, que se passe-t-il ? | Mme Delhaye | D-04 | Ouverte |

## 8. Maintenance : 

Madame Delhaye nous annonce ne pas avoir spécialement besoin de maintenance prévue pour toute l’année sur le système, car elle ne l’utilisera que pendant ses périodes de camp. Cependant, elle voudrait pouvoir nous joindre par téléphone pour que l’on puisse dépanner en cas de problèmes sur l’application.

## 9. Glossaire : 

* **MVP :** Minimum Viable Product ; première itération du projet.
* **Système et application :** Dans ce cahier des charges l’utilisation des mots **« système »** et **« application »** correspond à la solution créée.
* **Mise en production :** Étape où le projet est entièrement utilisable et rendu à Madame Delhaye.

## 10. Usage des IAG : 

Pour la rédaction de notre cahier des charges nous n'avons pas utilisé d'intelligence artificielle quelconque. 


Orthographe et ponctuation corrigée sur Grammarly.com

