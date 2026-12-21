# Informations sur le document : 

* **Titre :** Compte-rendu du projet avec la présences de  Mme Delhaye 
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com

# Diagramme Use Case

<img width="724" height="724" alt="Diagramme use casse  " src="https://github.com/user-attachments/assets/9ae71b71-dd30-4285-b3cb-d301750a6963" />

## Fiches Use Case : 

* **F-01 :** Lister et choisir différentes recettes. 
* **F-02 :** Calculer le budget en fonction du nombre de personnes.
* **F-03 :** Calculer le nombre de portions afin d’acheter les quantités exactes.
* **F-04 :** Alerter la présence d’aliments frais. 
* **F-08 :** Déduire le coût de la recette sur le budget.
* **F-09 :** Ajouter/Supprimer de nouveaux ingrédients. 
* **F-05, F-06, F-07 :** Non développés. 

## F-01 lister et choisir différentes recettes : (Antonin)
### **Résumer :**

Madame Delhaye souhaite pouvoir choisir une recette dans une liste. Une fois celle-ci validée, elle est ajoutée au menu des recettes déjà validées.  

### **Acteur :**

* Acteur principal :  Madame Delhaye 
* Acteur secondaire : Aucun  

### **Préconditions :**
* Au moins une recette doit être existante dans le menu du camp.

### **Postconditions :** 

* **En cas de succès** : Le programme proposera une liste des recettes disponibles.
* **En cas d’échec** : Aucune liste ne sera proposée sur le programme.

### **Scenario nominal :**
 
1. Madame Delhaye parcourt la liste des recettes
2. Elle en sélectionne une d’entre elles
3. Le programme lui demande si elle est sûre de bien vouloir choisir celle-ci.
4. Le programme notifie la présence d’aliments frais s’il y en a **(F-04)**, affiche les quantités à acheter **(RM-04)** et déduit le coût de cette recette du budget principal. 

### **Scenario Alternatif :**

* Madame Delhaye peut la liste des ingrédients présents dans la recette (EF-01.2), avant de valider celle-ci. (Etape 2)
* En cas de liste vide, rien ne s'affiche et il faudra ajouter des recettes au menu du camp (F-05). 
* En cas de recette sans ingrédients, rien ne s'affiche et il faudra en ajouter à cette recette (F-07). 
* En cas de budget insuffisant, la recette ne peut pas être ajoutée au menu des recettes sélectionnées.    

### **Traçabilité :** 

* **Exigences couvertes** : EF-01.1, EF-01.2, EF-01.3  
* **Données impliquées** : D-02, D-03.  


## F-02 : Calculer le budget en fonction du nombre de personnes (Hatim)

### **Résumer :**   

Permet de calculer automatiquement le budget total du camp à partir de la durée du camp, du nombre de personnes présentes et du montant journalier par personne.

### **Acteurs :**
* **Acteur principal :** Madame Delhaye
* **Acteur secondaire :** Aucun

### **Préconditions :**
* Le montant journalier par personne de l’année en cours est enregistré dans la solution.

### **Postconditions :**
* **En cas de succès :** Le budget global du camp est calculé et affiché.
* **En cas d’échec :** Le calcul est interrompu et un message d’erreur s’affiche si l'un des champs obligatoires est manquant (nombre de personnes ou montant journalier) ou incorrect (valeur négative, non-numérique).

### **Scénario nominal :**
1. Mme Delhaye saisit le nombre de personnes présentes au camp.
2. Mme Delhaye saisit ou met à jour le montant journalier de référence **(RM-02)**.
3. La solution multiplie le nombre de personnes présentes par la durée fixe du camp **(D-07)** et par le montant journalier.
4. La solution affiche instantanément le montant total du budget global.

### **Scénario alternatif :**
* En cas de valeur incorrect ou de champ manquant, la solution interrompt le calcul et demande à Mme Delhaye de saisir une valeur correcte ou de compléter les champs manquants.

### **Traçabilité :**
* **Exigences couvertes :** EF-02.1, EF-02.2, EF-02.3
* **Données impliquées :** D-07, RM-02


## F-03 : Calculer le nombre de portions afin d’acheter les quantités exactes : (Nathan)

### **Résumé :** 

Calculer automatiquement le nombre total de portions d’un repas en fonction du nombre de personnes et des différentes tranches d’âge, afin d’obtenir les quantités précises d’ingrédients à acheter.

### **Acteur :**

- Acteur principal : Madame Delhaye

- Acteur secondaire : Aucun

### **Préconditions :**

- Le nombre de personnes par tranche d'âge doit être rempli au préalable.

  
### **Postconditions :**

- **En cas de succès** : Le nombre total de portions est calculé quand une recette est sélectionnée.

- **En cas d’échec** : Le nombre de portions ne peut pas être calculé quand il y as une erreur dans les valeurs enregistré.

### **Scénario nominal :** 

1. Madame Delhaye sélectionne le nombre de personnes pour chaque tranche d’âge.
2. L’application calcule le total des portions en appliquant les coefficients correspondants **(RM-03)**.
 
### **Scénario alternatif :**

- Une erreur s'affiche et le camp ne peut pas être créé si Mme Delhaye ne saisit pas des valeurs correctes pour le nombre de personnes dans les différentes tranches d'âge (Étape 1).
 
### **Traçabilité :**

- **Exigences couvertes** : EF-03.1, EF-03.2, EF-03.3

- **Données impliquées** : RM-03

## F-04 Alerter la présence d’aliment frais : (Louis)
### **Résumer :** 

Analyser la recette choisie afin de pouvoir avertir Mme Dehaye de la présence de produits frais à l’intérieur pour anticiper l’achat de ceux-ci et prévoir leur conservation. 

### **Acteur :** 

* Acteur principal :  Madame Delhaye 
* Acteur secondaire : Aucun 

### **Postconditions :** 

* **En cas de succès** : Les ingrédients frais sont clairement identifiés avec une alerte visuelle affichée à Mme Dehaye. 
* **En cas d’échec** : L’analyse de la recette ne parvient pas à détecter les ingrédients frais ou aucune alerte ne s’affiche.   

### **Scenario nominal :** 

1. Mme Delhaye sélectionne une recette
2. La solution analyse la liste des ingrédients de la recette. 
3. La solution va comparer les différentes données pour identifier les ingrédients qui correspondent à la catégorie des aliments frais **(RM-01)**. 
4. La solution dresse une liste des ingrédients frais. 
5. La solution affiche clairement une liste des ingrédients frais à Mme Delhaye pour lui permettre de bien prévoir ses courses et les conservations des produits à l’avance.   

### **Scenario Alternatif :**

* En cas de non-présence d’aliment frais dans une recette, un simple message indique qu’aucun aliment frais n’est présent dans cette recette. 
* En cas d’échec de l’analyse des ingrédients, la solution indiquera un avertissement expliquant qu’elle ne sait pas vérifier l’analyse d’aliment frais. 

### **Traçabilité :** 

* **Exigences couvertes** : EF-04.1, EF-04.2 
* **Données impliquées** : D-04  


## F-08 Déduire le coût de la recette sur le budget restant : (Louis)
### **Résumer :** 

Lors de la sélection et de la validation d’une recette, son montant sera déduit du budget restant du camp.  

### **Acteur :** 

* Acteur principal :  Madame Delhaye 
* Acteur secondaire : Aucun 

### **Postconditions :** 

* **En cas de succès** : Le cout de la recette est calculé puis soustrait du budget restant
* **En cas d’échec** : Le budget restant n’est pas modifié ou le calcul du montant d’une recette ne donne pas le bon résultat ayant pour conséquence une mauvaise soustraction du budget restant   

### **Scenario nominal :** 

1. Mme Dehaye sélectionne et valide une recette 
2. La solution calcule le montant sur base du prix et des quantités de chaque ingrédient de la recette sélectionnée 
3. La solution soustrait ce prix du budget restant   

### **Scenario Alternatif :**

* En cas d’erreur de soustraction du montant de la recette sélectionnée, un message d’erreur sera affiché. Le message indiquera le montant total de la recette afin que l’utilisateur puisse prendre conscience de ce qu’il faut enlever et calculer le budget restant. 

### **Traçabilité :** 

* **Exigences couvertes** : EF-0.8.1, EF-0.8.2, EF-0.8.3, EF-0.8.4
* **Données impliquées** : D-06 

## F-09 : Ajouter/supprimer un ingrédient (Hatim)

### **Résumé :**  
Permet à Mme Delhaye d’ajouter ou de supprimer un ingrédient dans une recette.

### **Acteurs :**
* **Acteur principal :** Madame Delhaye
* **Acteur secondaire :** Aucun

### **Préconditions :**
* **Pour l’ajout :** Aucune
* **Pour la suppression :** Au moins un ingrédient doit exister dans la liste des ingrédients.

### **Postconditions :**
* **En cas de succès :** La liste des ingrédients est mise à jour et les nouveaux ingrédients sont utilisables dans la création des recettes.
* **En cas d’échec :** L’ajout est refusé si une information obligatoire de l’ingrédient est manquante.


### **Scénario nominal :**
1. Mme Delhaye accède à l’interface d’ajout ou de suppression d’ingrédient.
2. Pour un ajout, Mme Delhaye saisit le nom, le prix d’achat, le nombre de paquets et indique si l’ingrédient est frais ou non.
3. Pour une suppression, Mme Delhaye choisit l’ingrédient à supprimer dans la liste.
4. La suppression retire l’ingrédient de toutes les recettes.

### **Scénarios alternatifs :**
* Lors de l’ajout d’un ingrédient, si un des champ obligatoire n’est pas renseigné, l’ajout est refusé et un message d’erreur indique le champ manquant.

### **Traçabilité :**
* **Exigences couvertes :** EF-09.1, EF-09.2, EF-09.3
* **Données impliquées :** D-06, D-04