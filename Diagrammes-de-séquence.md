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