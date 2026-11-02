# Diagrammes de séquence

# F-02 : Calcul du budget : (Hatim)
<img width="689" height="572" alt="Diagramme_Sequence_F-02 drawio" src="https://github.com/user-attachments/assets/2245fc28-b69a-44ba-a090-e7f1b1c377e7" />

## Scénario nominal :

**Ce diagramme suit le scénario nominal de la fiche F-02 :** Mme Delhaye saisit le nombre de personne présente et le montant journalier, et le système affiche le budget global. 

Le diagramme montre aussi le cas d’un échec, où d’une valeur manquante ou négative, le calcul s’arrête.

***

### Déroulement :
Mme Delhaye saisit le nombre de personnes et met à jour le montant journalier via l’interface de la solution. L’interface appelle `calcul_budget` sur la classe `Camp`. Si les valeurs sont valides alors `camp` retourne un `float` et l’interface affiche le budget. Sinon, elle affiche un message d’erreur.

***


### Choix de conception :
- **Le calcul est dans la classe `Camp` :** Qui possède la durée fixe, nombre de personne et le budget journalière.
- **L’interface ne calcule rien :** Elle transmet les saisies de Mme Delhaye et affiche le résultat final.
- **Le retour est un `float` :** Comme déclaré dans le diagramme de classes. Le message d’erreur n’a pas de type, car ce n’est pas une valeur directement calculée mais elle sera en `string`.
- **Le bloc `alt` couvre les scénarios alternatifs :** La solution va déclencher la même réaction : le calcul s’arrête et le système va redemander une valeur correcte à Mme Delhaye.
- **La précondition :** La durée et le montant journalier de l’année en cours sont déjà enregistrés. Les messages « saisit ou met à jour » servent donc à les modifier chaque année.




# F-03 : Calculer le nombre de portions : (Nathan)

<img width="768" height="681" alt="Diagramme_sequence_F-03" src="https://github.com/user-attachments/assets/b2546d1e-bd09-4be9-a3c0-32d4e6fb28dc" />

## Scénario nominal :

**Ce diagramme suit le scénario nominal de la fiche F-03 :** Mme Delhaye indique le nombre de personne qu'il y a par tranche d'age afin que le système puisse calculer le nombre de portion. 

Le diagramme montre aussi le cas d’un échec, si il y a un problème avec les valeurs indiquée, un message d'erreur est envoyée.

***


### Déroulement :
Mme Delhaye indique le nombre de personne qu'il y as par tranche d'age. Suite a cela, la solution appelle la fonction calcul_portion qui va en fonction du nombre de personne et leur tranche d'âge, calculer le nombre de portion totale.

***


### Choix de conception :
- **Le calcul est dans la classe `Camp` :** Qui possède les nombre de personne totale presente durant le camp.
- **L’interface ne calcule rien :** Elle transmet les saisies de Mme Delhaye et affiche le résultat final.
- **Le retour est un `float` :** Comme déclaré dans le diagramme de classes. Le message d’erreur n’a pas de type, car ce n’est pas une valeur directement calculée mais elle sera en `string`.
- **Le bloc `alt` couvre les scénarios alternatifs :** La solution va déclencher la même réaction : le calcule s’arrête et affichera un message d'erreur pour prévenir qu'il n'arrive pas à calculer.
- **La précondition :** Aucune.



# F-04 : Alerter la présence d’aliment frais : (Louis)
<img width="692" height="642" alt="Diagramme_sequence_F-04" src="https://github.com/user-attachments/assets/1ef6eaee-c211-4e92-be76-77990b9a912f" />

## Scénario nominal :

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
<img width="768" height="681" alt="Capture d&#39;écran 2026-10-31 232958" src="https://github.com/user-attachments/assets/91c8f2df-889d-4a91-a9aa-edd05d85b1f4" />
