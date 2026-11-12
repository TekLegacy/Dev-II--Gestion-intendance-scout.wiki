# Hatim
## 1. `Menu.cacul_cout`

### Signature :

```python
def calcul_cout(self, recette) -> float
```

### Pointeur vers le code :

Fichier : [`classe.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/classe.py)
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


## 2. `Menu.contient_frais`

### Signature:

```python
def contient_frais(self, recette) -> bool
```

### Pointeur vers le code :

Fichier : [`classe.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/classe.py)
, classe `Menu`, méthode `contient_frais` (lignes 189 à 211).


### Valeurs d'entrée/sortie :

| Entrée : `recette.ingredient` (valeurs de `est_frais`) | Sortie : `bool` |
|---|---|
| `[]` (aucun ingrédient) | `False` |
| `[False, False]` (aucun frais) | `False` |
| `[True, False]` (frais en premier) | `True` |
| `[False, True]` (frais en dernier) | `True` |


### Spécification :

* **PRE :** 
   * `recette.ingredient` est une liste d'`Ingredient` 
   * l'attribut `est_frais` de chaque ingrédient est un booléen
* **POST :** 
   * la méthode retourne `True` si au moins un ingrédient est frais 
   * la méthode retourne `False` si aucun ingrédient n'est frais
   * la méthode retourne False si la recette n'a aucun ingrédient
   * la recette n'est pas modifiée.