# _Jebbour Hatim_
## 1. `Menu.cacul_cout`

### Signature :

```python
def calcul_cout(self, recette) -> float
```

### Pointeur vers le code :

**Fichier :** `classe.py`, classe `Menu`, 
méthode [`calcul_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L180) (lignes 180 à 200).

### Valeurs d'entrée/sortie :

| Cas | Entrée : `recette.ingredient` | Sortie : `cout` |
|---|---|---|
| Aucun ingrédient | [ ] (aucun ingrédient) | `0` |
| Un ingrédient | un ingrédient avec un prix de 1.2 | `1.2` |
| Deux ingrédients | deux ingrédients avec des prix 2.5 et 3.0 | `5.5` |


### Spécification :

* **PRE :** 
   * `recette.ingredient` est une liste d'`Ingredient`
   * Le prix de chaque ingrédient est un nombre positif.

* **POST :** 
  * La méthode retourne la somme des prix de tous les ingrédients 
  * La méthode retourne `0` si la recette n'a pas d'ingrédient
  * La liste `recette.ingredient` n'est pas modifiée.

### Pointeur vers le Test Unitaire :
Fichier : [`TestCaculCout.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestCaculCout.py)

**Utilité :** Ce test vérifie tout les cas possible sur le calcul du coût d'une recette dans les cas normaux (vide, un ingrédient ou plusieurs ingrédients) mais aussi qu'il vérifie le fait que la méthode ne modifie pas la recette.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Recette sans ingrédient | `0` |
| 2 | Un ingrédient (prix 2.0, paquets 3) | `6.0` |
| 3 | Deux ingrédients (3.0 + 3.0) | `6.0` |
| 4 | Recette après calcul | ingrédients inchangés ou validation du test |

---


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

### Pointeur vers le Test Unitaire :
**Fichier :** [`TestContientFrais.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestContientFrais.py)

**Utilité :** Ce test vérifie la détection d'un ingrédient frais dans les différentes positions de la liste mais aussi il vérifie avec les cas qu'il y a pas d'ingrédient frais  dans la liste ou bien sans ingrédient du tout et pour terminé il contrôle aussi que la recette n'as pas été changée.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Un / des ingrédient(s) frais est / sont dans la liste  | `True` |
| 2 | Aucun ingrédient frais n'est dans la liste | `False` |
| 3 | Recette avec zéro ingrédient | `False` |
| 4 | Après la vérification des ingrédients  frais  | ingrédients inchangés / ok|

---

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
| Menu vide | `self.all_recette = []`, `old_recette = "R1"` | `ValueError` |
| Recette présente, seule | `self.all_recette = [R1]`, `old_recette = "R1"` | message de confirmation,   La liste contient rien, `self.all_recette = []`|
| Recette présente, en premier | `self.all_recette = [R1, R2]`, `old_recette = "R1"` | message de confirmation,   La liste contient `self.all_recette = []` |
| Recette absente | `self.all_recette = [R1, R2]`, `old_recette = "R3"` | `ValueError` |

### Spécification :

* **PRE :**
   * `self.all_recette` est une liste de recettes  


* **POST :** 
   * retourne un message de confirmation **" `old recette` a bien été supprimé de la liste"** si la suppression a réussi 
   * si `old_recette` ne se trouve pas dans `self.all_recette` alors la méthode retourne `ValuError` **"La recette n'existe pas dans le menu"**


### Pointeur vers le Test Unitaire :
**Fichier :** [`TestSupprimeRecette.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestSupprimeRecette.py)

**Utilité :** Ce test vérifie que la suppression renvoie bien le bon message et retire uniquement la recette demandée. Ils contrôlent aussi l'erreur levée quand la recette est absente ou quand le menu est vide, et que le menu reste inchangé dans ce cas.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Suppression réussie | message de confirmation |
| 2 | Suppression d'une recette seule | menu vide |
| 3 | Deux recettes, on supprime la première | reste `[Riz]` |
| 4 | Recette absente | `ValueError` |
| 5 | Recette absente | menu inchangé |
| 6 | Menu vide | `ValueError` |

---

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

### Pointeur vers le test unitaire :

**Classe :** [`TestUnitaireCalculQuantite(unittest.TestCase):`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/7c3352ca585c0793d3dc94166a9736a52ab7cb5b/test_unitaire/test_unitaire_Antonin.py#L70) . 

**Utilité :** Ce test vérifie que les différentes bornes de test sont correctes en fonction de différentes spécifications donner pour cette fonction qui calcul le quantités en fonction du nombre de personnes . 

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | nombre de personnes invalide (valeur = 0 ) | `ValuError` |
| 2 | nombre de personnes invalide (valeur = -3 )  | `ValueError` |
| 3 | quantités valide (' 2 Tomate' et nb_personne = 2 )  | 4 (2 * 2) |


## 2. `def __init__(self,nom : str, prix : float, paquets : int, est_frais : bool)`

### Signature :
```python
def __init__(self,nom : str, prix : float, paquets : int, est_frais : bool) -> None: 
```

Fichier : `classe.py`, classe `Ingredient`,
, fonction [`__init__(self,nom : str, prix : float, paquets : int, est_frais : bool)`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L133), `(ligne 133 à 161)`.

### Valeurs d'entrée/sortie :

| nom | prix | paquets |  est_frais | Sortie :  |
|---|---|---|---|---|
| ' '    |  5  |  2 | True| ValueError("Le nom de l'ingrédient ne peut pas être vide.") |
| 'Tomate' |  0  |  2 | True | ValueError("Le prix de l'ingrédient doit être un nombre plus grand que 0.")|
| 'Tomate' |  -2 |  2 | True | ValueError("Le prix de l'ingrédient doit être un nombre plus grand que 0.")|
| 'Tomate' |  3  |  0 | True |ValueError("Le nombre de paquets de l'ingrédient doit être un entier plus grand que 1.")|
| 'Tomate' |  5  |  2 | True | None (ajout fait)|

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

### Pointeur vers le test unitaire:

**Classe :** [`TestUnitaireIngredient(unittest.TestCase):`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/7c3352ca585c0793d3dc94166a9736a52ab7cb5b/test_unitaire/test_unitaire_Antonin.py#L10) . 

**Utilité :** Ce test vérifie que les différentes bornes de test sont correctes en fonction de différentes spécifications donner pour cette fonction qui créer un ingrédient . 

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | test Valide | None (creation de l'ingrédient)|
| 2 | nom d'ingrédient vide (" ")| `ValueError` |
| 3 | prix négatif | `ValueErrror` |
| 4 | prix = 0 | `ValueErrror` |
| 5 | prix négatif | `ValueErrror` |
| 6 | prix négatif | `ValueErrror` |
| 7 | prix négatif | `ValueErrror` |
| 8 | nb_paquet negatif | `ValueErrror` |
| 9 | nb_paquet = 0  | `ValueErrror` |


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

### Pointeur vers le test unitaire :

**Classe :** [`TestUnitaireMenuAjoutRecette(unittest.TestCase):`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/85062f585e07bf6651355a92c259e6a0cd3a876c/test_unitaire/test_unitaire_Antonin.py#L38) . 

**Utilité :** Ce test vérifie que les différentes bornes de test sont correctes en fonction de différentes spécifications donner pour cette fonction qui ajoute une recette au menu . 

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | nom de recette vide | `ValueError` |
| 2 | nbr_ingredient invalide (valeur < 0 )| `ValueError` |
| 3 | nbr_ingredient invalide (valeur = 0 )| `ValueError` |
| 4 | la recette est deja existant | `ValueError` |
| 5 | recettes et nb_ingredient valide | None (ajout de la recette au menu) |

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

### Pointeur vers le code :

**Classe :** [`TestUnitaireRecette(unittest.TestCase):`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/test_unitaire_louis.py#L22) . 

**Utilité :** Ce test vérifie que les différentes bornes de test sont correctes en fonction de différentes spécifications données pour cette fonction qui ajoute un ingrédient à une recette. 

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | test valide | None (ajout du nouvel ingrédient) |
| 2 | test valide | None (le premier ingrédient de la liste est maintenant le deuxième et toujours valide) |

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
|---|---|
| Pate | ingredient Pate supprimé de la liste ingredient  |
| Bolo | ingredient Bolo supprimé de la liste ingredient |
| Pate | Ingredient Pate n'est pas dans ingredient |



### Spécification :
Supprime l'ingrédient avec le nom "ingre" de la liste ingrédient
* **PRE :** 
   * ingre est un string non vide
   * la liste ingrédient ne peut pas être vide

* **POST :** 
  * ne retourne rien
  * supprime l'ingrédient de la liste
  * si l'ingrédient n'est pas dans la liste, ne fait rien

### Pointeur vers le code :

**Classe :** [`TestUnitaireRecette(unittest.TestCase):`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/test_unitaire_louis.py#L37) . 

**Utilité :** Ce test vérifie que les différentes bornes de test sont correctes en fonction de différentes spécifications données pour cette fonction qui supprime un ingrédient d'une recette. 

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | test valide | None (l'ingrédient à bien été supprimé) |
| 2 | test valide | None (les ingrédients non supprimés sont les seuls restants dans la liste) |
| 3 | nom non existant | `ValueError` |
| 4 | suppression du dernier ingrédient | None (longueur de la liste = 0) |
| 5 | liste vide | `ValueError` |

# _Meeùs Nathan_


## 1. `Camp.__init__` (Constructeur)

### Signature :

```python
def __init__(self, nb_jours : int = 12, nb_personnes_total : int = 0, budget_jour_personne : float = 6.5, nb_pers_tranche : list = [0, 0, 0]) -> None
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, propriété [`__init__`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L4).

### Valeurs d'entrée/sortie :

| Entrées | Sortie / Effet |
|---|---|
| `nb_jours=3`, `nb_personnes_total=10`, `budget_jour_personne=5`, `nb_pers_tranche=[2, 3, 5]` | Crée un objet `Camp` avec un budget calculé de $12 \times 10 \times 6.5 = 780.0$ |
| Valeurs par défaut (`nb_jours=10`, `nb_personnes_total=5`, etc.) | Crée un objet `Camp` avec un budget initial de `150.0` |

### Spécification :

- **PRE :** 
  * `nb_jours` est un entier représentant le nombre de jours du camp
  * `nb_personnes_total` est un entier représentant le nombre total de personnes au camp
  * `budget_jour_personne` est un float représentant le budget par jour et par personne
  * `nb_pers_tranche` est une liste de trois entiers représentant le nombre de personnes dans chaque tranche d'âge

- **POST :** 
  * Un objet `Camp` est créé avec les attributs `nb_jours`, `nb_personnes_total`, `budget_jour_personne`, `nb_pers_tranche` et `budget`.
  * Le budget initial est initialisé par le produit de `nb_jours`, `nb_personnes_total` et `budget_jour_personne`.

### Pointeur vers le Test Unitaire :
Fichier : [`test_affichage_variables`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/85062f585e07bf6651355a92c259e6a0cd3a876c/test_unitaire/test_unitaire_Nathan.py#L11)

---


## 2. `Camp.calcule_portion`

### Signature :

```python
def calcule_portion(self) -> float
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, propriété [`calcule_portion`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L24).

### Valeurs d'entrée/sortie :

| Entrée : `self.__nb_pers_tranche` | Sortie : `portion` (float) |
|---|---|
| `[]` | `ValueError` |
| `[-1, 2, 3]` | `ValueError` |
| `[2, 2, 1]` | `2 * 0.8 + 2 * 1 + 1 * 1.1` |

### Spécification :

- **PRE :** 
  * `self.__nb_pers_tranche` est une liste de trois entiers représentant le nombre de personnes dans chaque tranche d'âge.

- **POST :** 
  * Retourne un `float` représentant la portion totale de nourriture nécessaire pour le camp en fonction des tranches d'âge.
  * L'état de l'objet n'est pas modifié.

### Pointeur vers le Test Unitaire :
Fichier : [`test_creation_budget`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/85062f585e07bf6651355a92c259e6a0cd3a876c/test_unitaire/test_unitaire_Nathan.py#L33)


---



## 3. `Camp.deduire_cout`

### Signature :

```python
def deduire_cout(self, cout: float) -> None
```

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, setter [`deduire_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L45).

### Valeurs d'entrée/sortie :

| Cas | Entrées (`self.budget`, `cout`) | Sortie / Effet attendu |
|---|---|---|
| Budget suffisant | `self.budget = 150.0`, `cout = 10.0` | Met à jour `self.budget` à `140.0` |
| Budget égal au coût | `self.budget = 140.0`, `cout = 140.0` | Met à jour `self.budget` à `0.0` |
| Budget insuffisant | `self.budget = 0`, `cout = 200.0` | Affiche *"Budget insuffisant pour déduire ce coût."*, le budget reste inchangé |


### Spécification :

- **PRE :** 
  * `cout` est un nombre de type `float` représentant le coût d'une recette.
  * Le budget disponible doit idéalement être supérieur ou égal au coût.

- **POST :** 
  * Si le budget est suffisant (`self.budget >= cout`), l'attribut du budget est mis à jour en soustrayant le coût.
  * Si le coût est supérieur au budget, un message d'avertissement est affiché et le budget n'est pas modifié négativement.

### Pointeur vers le Test Unitaire :
Fichier : [`test_deduire_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/85062f585e07bf6651355a92c259e6a0cd3a876c/test_unitaire/test_unitaire_Nathan.py#L48)