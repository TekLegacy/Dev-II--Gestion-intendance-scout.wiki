 ### F-01 : Liste et choix des différentes recettes : (Antonin)

* **Acteur :** Mme Delhaye  
* **Priorité :** Indispensable

**Description :**

Parcourir la liste des recettes disponibles et en choisir une. 

**Exigences :**

* **EF-01.1:** L’application doit afficher la liste des recettes sous forme de liste. 
* **EF-01.2:** L’utilisateur doit pouvoir consulter la liste des ingrédients que contient cette recette. 
* **EF-01.3:** L’application doit permettre de pouvoir sélectionner la recette voulue 

**Données impliquées :**D-02**.

**Critère de validation :**  

Les recettes s'affichent sous forme d'une liste et l'on peut choisir l'une d'entre elles.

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
Calculer le nombre de portions exactes afin de pouvoir calculer les quantités pour les courses.

**Exigences :**

* **EF-03.1 :** L’application doit identifier le nombre de personnes mais aussi les tranches d’âge des différents enfants.
* **EF-03.2 :** L’application doit identifier le bon nombre de portions en fonction de l’âge des personnes **(EF-03.1)**.
* **EF-03.3 :** L’application doit additionner l’ensemble de ces différentes tailles de portions afin d’afficher à Mme Delhaye le nombre total de portions. Pour ensuite calculer les quantités d’ingrédient à acheter.

**Règles métier impliquées :** **RM-03**.

**Critère de validation :** 

Les quantités exactes sont calculées en fonction du nombre de portions par tranches d'âge.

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
* **EF-05.3 :** L’application doit pouvoir donner la possibilité d’altérer une recette en cas d’ajout/suppression d’un ingrédient. **(F-09)**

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
  * **Priorité :** Optionnel  

**Description :** 
Ajouter ou supprimer un ingrédient dans la recette sélectionnée.

**Exigences :**

  * **EF-07.1 :** La solution doit permettre de sélectionner une recette. **(F-01)**
  * **EF-07.2 :** Les ingrédients doivent être disponibles pour les recettes une fois créés.
  * **EF-07.3 :** Un ingrédient doit avoir ses informations au complet et aussi préciser s’il est frais ou non.

**Données impliquées :** **D-04, D-02**.

**Critère de validation :**

Un aliment pourra être ajouté ou supprimé après avoir sélectionné une recette.

**3.2 Exigences non fonctionnelles :**

* **ENF-01 :** L’application doit fonctionner sur l’ordinateur portable de Madame Delhaye.
* **ENF-02 :** L’application doit proposer une interface facile d'utilisation.