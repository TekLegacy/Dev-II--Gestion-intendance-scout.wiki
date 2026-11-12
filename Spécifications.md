# Hatim
## 1. `Menu.cacul_cout`

### Signature

```python
def calcul_cout(self, recette) -> float
```

### Pointeur vers le code :

Fichier : [`classe.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/classe.py/classe.py)
, classe `Menu`, méthode `calcul_cout` (lignes 167 à 187).

### Valeurs d'entrée/sortie :

| Entrée : `recette.ingredient` | Sortie : `cout` |
|---|---|
| [ ] (aucun ingrédient) | `0` |
| un ingrédient de prix 1.2 | `1.2` |
| deux ingrédients de prix 2.5 et 3.0 | `5.5` |

### Spécification :

* **PRE :** 
   * `recette.ingredient` est une liste d'`Ingredient`
   * Le prix de chaque ingrédient est un nombre positif.

* **POST :** 
  * La méthode retourne la somme des prix de tous les ingrédients 
  * La méthode retourne `0` si la recette n'a pas d'ingrédient
  * La liste `recette.ingredient` n'est pas modifiée.