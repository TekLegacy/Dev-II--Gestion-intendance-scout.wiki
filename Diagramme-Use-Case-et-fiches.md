# Diagramme Use Case

![alt](url)
<img width="705" height="612" alt="Diagramme use case fd blanc " src="https://github.com/user-attachments/assets/bc8cdf9a-db60-45ef-b92a-05b09d4ebaa9" />

## Fiches Use Case : 

* F-01 lister et choisir différentes recettes. 
* F-02 Calculer le budget en fonction du nombre de personnes.
* F-03 Calculer le nombre de portions afin d’acheter les quantités exactes.
* F-04 Alerter la présence d’aliments frais. 
* F-08 Déduire le coût de la recette sur le budget.
* F-09 Ajouter/Supprimer de nouveaux ingrédients. 
* F-05,F-06,F-07 non développés. 

## F-01 lister et choisir différentes recettes : (Antonin)
**Résumer**

Madame Delhaye souhaite pouvoir, grâce à une liste de recettes, en choisir une. 

**Acteur**

* Acteur principal :  Madame Delhaye 
* Acteur secondaire : Aucun 

**Postconditions**

* **En cas de succès** : Le programme proposera une liste avec la possibilité de choisir une recette présente dans cette liste.
* **En cas d’échec** : Aucune liste ne sera proposée sur le programme.

**Scenario nominal**

1. Madame Delhaye parcourt la liste des recettes
2. Elle en sélectionne une d’entre elles
3. Le programme lui demande si elle est sûre de bien vouloir choisir celle-ci.
4. Le programme alerte la présence d’aliments frais s’il y en a (F-04), affiche les quantités à acheter (F-07) et déduit le coût de cette recette du budget principal. 

**Scenario Alternatif**

* Madame Delhaye consulte la liste des ingrédients présents dans la recette (EF-01.2)

**Traçabilité**

* **Exigences couvertes** : EF-01.1, EF-01.2, EF-01.3  
* **Données impliquées** : D-04.  








