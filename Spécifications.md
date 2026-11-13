# _Jebbour Hatim_
## 1. `Menu.cacul_cout`

### Signature :

```python
def calcul_cout(self, recette) -> float
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Menu`, 
méthode [`calcul_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L180) (lignes 180 à 200).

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

Fichier : `classe.py`, classe `Menu`, méthode [`contient_frais`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L202) (lignes 202 à 224).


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
   * la méthode retourne `False` si la recette n'a aucun ingrédient
   * la recette n'est pas modifiée.


## 3. `Menu.supprime_recette`

### Signature :

```python
def supprime_recette(self, old_recette) -> str
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Menu`, 
méthode [`supprime_recette`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L243) (lignes 243 à 267).

### Valeurs d'entrée/sortie :

| Cas | Entrée | Sortie attendue |
|---|---|---|
| Menu vide | `self.all_recette = []`, `old_recette = R1` | `ValueError` |
| Recette présente, seule | `self.all_recette = [R1]`, `old_recette = R1` | message de confirmation,   La liste contient rien |
| Recette présente, en premier | `self.all_recette = [R1, R2]`, `old_recette = R1` | message de confirmation,   La liste contient `[R2]` |
| Recette absente | `self.all_recette = [R1, R2]`, `old_recette = R3` | `ValueError` |

### Spécification :

* **PRE :**
   * `self.all_recette` est une liste de recettes  


* **POST :** 
   * retourne un message de confirmation **" `old recette` a bien été supprimé de la liste"** si la suppression a réussi 
   * si `old_recette` ne se trouve pas dans `self.all_recette` alors la méthode retourne `ValuError` **"La recette n'existe pas dans le menu"**

# _Fonteyn Antonin_
## 1. `calcul_quantite(recette, nombre_personnes)`

### Signature :
```python
def calcul_quantite(recette, nombre_personnes) -> dict: 
```

### Pointeur vers le code :

Fichier : `main.py`
, fonction [`calcul_quantite(recette, nombre_personne)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/main.py#L37), `(ligne 37 à 56)`.

### Valeurs d'entrée/sortie :

| Recette  | nombre_personne | Sortie :  |
|---|---|---|
| Pate Bolognaise   | 6 | 20 carottes, 30 tomates, 4 oignons,... |
| Pate Bolognaise   | 0 | 'Aucune personne n'est présente au camp' |



### Spécification :
Calcul la quantité total d'ingredient pour une recette choisie.
* **PRE :** 
   * recette est une objet RECETTE correspond a la recette choisie.
   * nombre_personne est un entier provenant de la classe CAMP correspond au nombre total de personne présente au camp.  

* **POST :** 
  * retourne un dictionnaire contenant chaque nom d'ingredient present dans la recette et la quantité a acheter pour la recette choisie en fonction du nombre de personnes présentes.
  * si nombre de personne est 0, retourne un message d'erreur disant que personne n'est present au camp.


## 2. `def __init__(self,nom : str, prix : float, paquets : int, est_frais : bool)`

### Signature :
```python
def __init__(self,nom : str, prix : float, paquets : int, est_frais : bool) -> None: 
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Ingredient`,
, fonction [`__init__(self,nom : str, prix : float, paquets : int, est_frais : bool)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L133), `(ligne 133 à 161)`.

### Valeurs d'entrée/sortie :

| nom | prix | paquets |  est_frais | Sortie :  |
|---|---|---|---|---|
| ' '    |  5  |  2 | True| ValueError("Le nom de l'ingrédient ne peut pas être vide.") |
| 'Tomate' |  0  |  2 | True | ValueError("Le prix de l'ingrédient doit être un nombre plus grand que 0.")|
| 'Tomate' |  -2 |  2 | True | ValueError("Le prix de l'ingrédient doit être un nombre plus grand que 0.")|
| 'Tomate' |  3  |  0 | True |ValueError("Le nombre de paquets de l'ingrédient doit être un entier plus grand que 1.")|
| 'Tomate' |  5  |  2 | True | None (ajoute fait)|

### Spécification :
Constructeur de la classe Ingredient. 
* **PRE :** 
   * nom est une chaîne de caractères représentant le nom de l'ingrédient 
                Attention: le nom ne peut pas être une chaine vide
   * prix est un nombre flottant représentant le prix de l'ingrédient 
                Attention: le prix doit etre plus grand que 0     
   * paquets est un entier représentant le nombre de paquets de l'ingrédient 
                Attention: le nombre de paquets doit etre plus grand ou egal a 1 
   * est_frais est un booléen indiquant si l'ingrédient est frais ou non

* **POST :** 
   * Un object Ingredient est crée avec les quatre attributs valide correspond aux argument nom, prix, paquets et est_frais. 

## 3. `ajout_recette(self, new_recette)`

### Signature :
```python
def ajout_recette(self, new_recette) -> str: 
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Menu` , 
, fonction [`ajout_recette(self, new_recette)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L226), `(ligne 226 à 241)`.

### Valeurs d'entrée/sortie :

| Menu  | new recette | Sortie :  |
|---|---|---|
| burger, hachis Parmentier  | bolognaise | 'La recette a bien été ajouté au menu'|
| burger, bolognaise  | bolognaise  | ValueError("La recette existe déjà dans le menu.")|



### Spécification :
 Ajout d'une recette au menu. 
* **PRE :** 
   * new_recette est un objet Recette qui correspond a la recette que l'on veut ajouter.
    
* **POST :** 
  * si new_recette existe deja aux menu on retourne 'erreur'.  (EXCEPTION ValueError)
  * si new_recette n'existe pas au menu on l'ajoute et on retourne 'La recette a bien été ajouté au menu' 


# _Vanlippevelde Louis_
## 1. `ajout_ingrediant`

### Signature :
```python
def ajout_ingredient(self, nom, prix, paquet, est_frais) -> None: 
```

### Pointeur vers le code :

Fichier : `classe.py`
, fonction [`ajout_ingredient(self, nom, prix, paquet, est_frais)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L83), `(ligne 83 à 105)`.

### Valeurs d'entrée/sortie :

| nom | prix | paquet | est_frais | Sortie :  |
|---|---|---|---|---|
| Pate | 1.5 | 2 | False | Ajout de l'ingrédiant Pate à la liste ingrédient |
| Bolo | 10.0 | 1 | True | Ajout de l'ingrédiant Bolo à la liste ingrédient |
| Pate | 1.0 | 1 | False | Ingredient Pate déjà dans ingredient |



### Spécification :
Crée un nouvelle objet ingrédient et l'ajoute à la liste ingrédient
* **PRE :** 
   * nom est un string non vide
   * prix est un float plus grand que 0
   * paquet est un integer plus grand que 0
   * est_frais est un booléen

* **POST :** 
  * ne retourne rien
  * si la liste Ingrédient fait le taille de nbr_ingredients, rajoute le nouvel ingrédient à la liste et augmente nbr_ingrédients de 1
  * si la taille de la liste ingrédient est plus petite que nbr_ingrédients, rajoute le nouvel ingrédient à la liste

## 2. `supprimer_ingredient`

### Signature :
```python
def supprimer_ingrediant(self, ingre) -> None: 
```

### Pointeur vers le code :

Fichier : `classe.py`
, fonction [`supprimer_ingrediant(self, ingre)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L108), `(ligne 108 à 126)`.

### Valeurs d'entrée/sortie :

| ingre | Sortie :  |
|---|---|---|---|---|
| Pate | ingredient Pate supprimé de la liste ingredient  |
| Bolo | ingredient Bolo supprimé de la liste ingredient |
| Pate | 1.0 | 1 | False | Ingredient Pate n'est pas dans ingredient |



### Spécification :
Supprime l'ingrédient avec le nom "ingre" de la liste ingrédient
* **PRE :** 
   * ingre est un string non vide
   * la liste ingrédient ne peut pas être vide

* **POST :** 
  * ne retourne rien
  * supprime l'ingrédient de la liste
  * si l'ingrédient n'est pas dans la liste, ne fait rien