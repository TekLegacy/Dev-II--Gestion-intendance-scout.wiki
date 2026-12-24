# Informations sur le document : 

* **Titre :** Diagrammes de séquence
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com

# Diagrammes de séquence

## F-01 : lister et choisir différentes recettes: (Antonin)

<img width="1072" height="542" alt="Diagramme séquence F-01" src="https://github.com/user-attachments/assets/36c9e988-48d0-4b7b-9884-3267ab0292ac" />

### Scénario nominal :

Ce diagramme suit le scénario nominal de la fiche F-01 : Mme Delhaye choisit une recette parmi la liste des recettes du menu. Une fois choisi, le système déduit le coût de la recette du budget restant ; celui-ci indique aussi le nombre de portions à prévoir ainsi que la quantité à acheter. Le système prévient également la présence d’aliments frais dans la recette.

En cas de problème, seule la possibilité de voir la recette existante sera possible. 

***

### Déroulement :

Le menu affiche la liste des recettes une fois que le camp a été créé. La liste des recettes est donc déjà affichée dans l'interface (Etape 1). 
Mme Delhaye choisit ensuite la recette qu’elle aimerait cuisiner ; une fois choisie, le coût de la recette va être calculé (`calcul_cout(recette)`). Et sera également déduit du budget total affiché dans l’interface (`deduire_cout()`). 
Une fois la recette sélectionnée, celle-ci est ajoutée dans un menu afin de pouvoir les visualiser.
Au niveau du menu, il va aussi y avoir la vérification de la présence d’un aliment frais ou non dans cette recette (`contient_frais(recette)`). Explication dans le diagramme de séquence de la F-04. 
L’interface va également afficher les quantités exactes à acheter provenant de la F-07 qui calcule les quantités. 

***

### Choix de conception :

- **La liste des recettes :** Les recettes sont présentes dans le menu et proviennent du menu pour être affichées dans l’interface. 

- **Le calcul du coût de la recette :** le calcul du coût se trouve dans la partie menue car c’est là que la liste des recettes se trouve. La fonction va donc calculer en fonction de la recette choisie dans le menu. 

Le retour est un `float` car les portions se font en fonction de l’âge ( D-02)

- **Déduire le coût du budget :** Cela s’effectue une fois le calcul du coût de la recette choisie effectué. 

- **La recette contient-elle du frais :** celle-ci est aussi tirée du menu, car nous regardons uniquement les ingrédients de la recette choisie dans le menu. 

Le retour est un `bool` car cela nous retourne False en fonction de la présence d’un aliment frais ou non. 

- **Le calcul des quantités :** se fait dans la dernière partie après avoir au minimum calculé le nombre de portions nécessaires. Celui-ci se fait à partir du camp car nous avons besoin de savoir le nombre de personnes.

- **Préconditions :** Afin de pouvoir calculer le bon nombre de quantité à acheter, il faut que le nombre de portions soit calculé


## F-02 : Calcul du budget : (Hatim)
<img width="1052" height="722" alt="Diagramme-sequence-f-02 drawio" src="https://github.com/user-attachments/assets/ef1152a7-8ba6-4fbd-9401-9612c051ca91" />


### Scénario nominal :

**Ce diagramme suit le scénario nominal de la [fiche use case F-02](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/wiki/Diagramme-Use-Case-et-fiches#f-02--calculer-le-budget-en-fonction-du-nombre-de-personnes-hatim):**
 
  - Mme Delhaye saisit le nombre de personnes présentes, met à jour ou confirme le montant journalier et la durée du camp et puis le système affiche le budget global. 

  - En cas d'échec (valeurs manquantes ou négatives), le calcul est interrompu et un message d'erreur est affiché afin de demander une nouvelle saisie.

***

### Déroulement :
- Mme Delhaye saisit le nombre de personnes et met à jour ou confirme le montant journalier et la durée du camp via l’interface de la solution.  
- L’interface appelle `calcul_budget` sur la classe `Camp`.  
- Si les valeurs sont valides alors `camp` retourne un `float` et l’interface affiche le budget. Sinon, elle affiche un message d’erreur.

***


### Choix de conception :

- **Calcul du budget à l'instanciation :** Le budget global est calculé directement dans la classe **Camp (nb_jours * nb_personnes_total * budget_jour_personne)**, avec des valeurs par défaut (`10` jours, `6.5` € jour/personne).

- **Un seul budget de suivi :** L'application garde un budget de départ qui diminue au fur et à mesure des dépenses.

- **méthode de calcul du budget:** L'application ne modifie pas un camp de manière chaud (elle repart de manière de zéro)

- en cour de redaction :
- **Le calcul est dans la classe `Camp` :** Qui possède la durée fixe, nombre de personne et le budget journalière.
- **L’interface ne calcule rien :** Elle transmet les saisies de Mme Delhaye et affiche le résultat final.
- **Le retour est un `float` :** Comme déclaré dans le diagramme de classes. Le message d’erreur n’a pas de type, car ce n’est pas une valeur directement calculée mais elle sera en `string`.
- **Le bloc `alt` couvre les scénarios alternatifs :** La solution va déclencher la même réaction : le calcul s’arrête et le système va redemander une valeur correcte à Mme Delhaye.
- **La précondition :** La durée et le montant journalier de l’année en cours sont déjà enregistrés. Les messages « saisit ou met à jour » servent donc à les modifier chaque année.




## F-03 : Calculer le nombre de portions : (Nathan)

<img width="893" height="754" alt="Capture d&#39;écran 2026-12-24 161248" src="https://github.com/user-attachments/assets/df7e0651-e0be-4211-bc75-9aa61aeab216" />


### Scénario nominal :

**Ce diagramme suit le scénario nominal de la fiche F-03 :** Mme Delhaye indique le nombre de personne qu'il y a par tranche d'age afin que le système puisse calculer le nombre de portion. 

Le diagramme montre aussi le cas d’un échec, si il y a un problème avec les valeurs indiquée, un message d'erreur est envoyée.

***


### Déroulement :
Mme Delhaye indique le nombre de personne qu'il y as par tranche d'age. Suite a cela, la solution appelle la fonction calcul_portion qui va en fonction du nombre de personne et leur tranche d'âge, calculer le nombre de portion totale.

***


### Choix de conception :
- **Le calcul est dans la classe `Camp` :** Qui possède les nombre de personne totale presente durant le camp.
- **L’interface ne calcule rien :** Elle transmet les saisies de Mme Delhaye et affiche le résultat final.
- **Le retour est un `float` :** Comme déclaré dans le diagramme de classes. Le message d’erreur seras affichée au niveau de l'interface et une valueError seras levée.
- **Le bloc `alt` couvre les scénarios alternatifs :** La solution va déclencher la même réaction : le calcule s’arrête et affichera un message d'erreur pour prévenir qu'il n'arrive pas à calculer.

- **La précondition :** Au moins une recette existe.



## F-04 : Alerter la présence d’aliment frais : (Louis)
<img width="692" height="642" alt="Diagramme_sequence_F-04" src="https://github.com/user-attachments/assets/1ef6eaee-c211-4e92-be76-77990b9a912f" />

### Scénario nominal :

**Ce diagramme suit le scénario nominal de la fiche F-04 :** Mme Delhaye choisi une recette et le système lui indique si celle-ci contient des produits frais ou non. 

Le diagramme montre aussi le cas d’un échec, si il y a un problème avec les ingrédients, la recherche s’arrête.

***


### Déroulement :
Mme Delhaye choisi une recette via l'interface. Suite à cela, la solution appelle la fonction contient_frais() de la classe Menu. Si tout se passe bien, le système lui indique les aliments qui sont frais ou rien si il n'y en a pas. Sinon, elle affiche un message d'erreur.

***


### Choix de conception :
- **La vérification est dans la classe `Menu` :** Qui possède les recettes et la fonction permettant de vérifier si les aliments sont frais.
- **L’interface ne calcule rien :** Elle transmet les saisies de Mme Delhaye et affiche le résultat final.
- **Le retour est une `liste` :** Comme déclaré dans le diagramme de classes. Le message d’erreur n’a pas de type, car ce n’est pas une valeur directement calculée mais elle sera en `string`.
- **Le bloc `alt` couvre les scénarios alternatifs :** La solution va déclencher la même réaction : la vérification s’arrête et affichera un message d'erreur pour prévenir qu'il n'arrive pas à vérifier.
- **La précondition :** Les recettes ont bien été créées et leurs ingrédients sont déjà enregistrés correctement.

