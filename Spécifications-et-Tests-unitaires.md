# Informations sur le document : 

* **Titre :** Spécifications et Tests unitaires
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com

# _Jebbour Hatim_
## 1. `Menu.cacul_cout`

### Méthode :
```python
def calcul_cout(self, recette) -> float
```

### Résumé :
Calcule le coût total d'une recette de chaque ingrédient qui lui compose via la formule : `prix × paquets`

### Pointeur vers le code :
**Fichier :** `classe/classe_menu.py`, 
**Méthode :** [`calcul_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L180) (lignes XXX à XXX).

### Valeurs d'entrée/sortie :
| Cas | Entrée : `recette.ingredient` | Sortie : `cout` |
|---|---|---|
| Aucun ingrédient | [ ] (aucun ingrédient) | `0.0` |
| Un ingrédient | un ingrédient avec un prix de 1.2 | `1.2` |
| Un ingrédient, 3 paquets | trois ingrédient avec un prix de chaqu'un de 2.0 | `6.0` |
| Deux ingrédients | deux ingrédients avec des prix 2.5 et 3.0 | `5.5` |
| Deux ingrédients, 2 paquets et 1 paquets | deux ingrédients avec des prix 2.5 et 3.0 | `8.0` |
| Un ingrédient, paquets <= 0 | Impossible : `Ingredient` lève une `ValueError` à la création de l'ingredient | Pas de cas à traiter dans cette méthode |
| Prix négatif d'un ingrédient | Impossible : `Ingredient` lève une `ValueError` à la création de l'ingredient | Pas de cas à traiter dans cette méthode |

### Spécification :
* **PRE :** 
   * `recette.ingredient` est une liste d'`Ingredient`.
   * Le prix de chaque ingrédient est un nombre positif.
   * Le nombre de paquets de chaque ingrédient est un entier au moins égal à 1.
* **POST :** 
  * La méthode retourne la somme des prix de tous les ingrédients 
  * La méthode retourne `0.0` si la recette n'a pas d'ingrédient
  * La liste `recette.ingredient` n'est pas modifiée.
* **Exception :**
  * La méthode ne lève aucune exception.
  * Les valeurs invalides de prix et de paquets sont directement refusées à la création de l'`Ingredient`

### Référence au cahier des charges
* **RM-09 :** le coût calculé est directement déduit du budget lors du choix d'une recette.
* Critère de validation de `F-01` : le coût s'affiche uniquement après le choix d'une recette.

### Pointeur vers le Test Unitaire :
Fichier : [`test_unitaire/classeMenu/TestCaculCout.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestCaculCout.py)

**Utilité :** Ce test vérifie tout les cas possible sur le calcul du coût d'une recette dans les cas normaux (vide, un ingrédient ou plusieurs ingrédients) mais aussi qu'il vérifie le fait que la méthode ne modifie pas la recette.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Recette sans ingrédient | `0` |
| 2 | Un ingrédient (prix 2.0, paquets 3) | `6.0` |
| 3 | Deux ingrédients (prix 1.5, paquets 2) et (prix 3.0, paquets 1) | `6.0` |
| 4 | Le calcul ne modifie pas la recette (un ingrédient : prix 2.0, paquets 3) | ingrédients inchangés et validation du test `6.0` |

---


## 2. `Menu.contient_frais`

### Méthode :
```python
def contient_frais(self, recette) -> bool
```

### Résumé :
La méthode indique si la recette contient au moins un ingrédient frais.

### Pointeur vers le code :
Fichier : `classe/classe_menu.py`,  
méthode [`contient_frais`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L202) (lignes xxx à xxx).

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
* **Exception :**
  * La méthode ne lève aucune exception.

### Référence au cahier des charges
* EF-04.1 : il doit identifier et lister les ingrédients frais de la recette.
* EF-04.2 : il doit afficher si la recette contient au moins un aliment frais.

### Pointeur vers le Test Unitaire :
**Fichier :** [`TestContientFrais.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestContientFrais.py)

**Utilité :** Ce test vérifie la détection d'un ingrédient frais dans les différentes positions de la liste mais aussi il vérifie avec les cas qu'il y a pas d'ingrédient frais  dans la liste ou bien sans ingrédient du tout et pour terminé il contrôle aussi que la recette n'as pas été changée.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Un / des ingrédient(s) frais est / sont dans la liste  | `True` |
| 2 | Aucun ingrédient frais n'est dans la liste | `False` |
| 3 | Recette avec zéro ingrédient | `False` |
| 4 | Un ingrédient est frais : la recette est inchangée   | Recette inchangés / `True`|

---


## 3. `Menu.supprime_recette`

### Méthode :
```python
def supprime_recette(self, old_recette) -> str
```

### Résumé :
Supprime du menu, la recette dont le nom est `old_recette` et retourne un message de confirmation de la supression de `old_recette`.

### Pointeur vers le code :

Fichier : `classe/classe_menu.py`, 
méthode [`supprime_recette`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L243) (lignes 243 à 267).

### Valeurs d'entrée/sortie :
| Cas | Entrée | Sortie attendue |
|---|---|---|
| Menu vide | `self.all_recette = []`, `old_recette = "R1"` | `ValueError` |
| Une seule recette | `self.all_recette = [R1]`, `old_recette = "R1"` | message de confirmation,   La liste contient rien, `self.all_recette = []`|
| Deux recettes mais on supprime la première | `self.all_recette = [R1, R2]`, `old_recette = "R1"` | message de confirmation,   La liste contient `self.all_recette = [R2]` |
| Deux recettes mais on supprime la dernière | `self.all_recette = [R1, R2]`, `old_recette = "R2"` | Message de confirmation, La liste contient `self.all_recette = [R1]` |
| Recette absente | `self.all_recette = [R1, R2]`, `old_recette = "R3"` | `ValueError` |
| Nom vide | `self.all_recette = [R1]`, `old_recette = ""` | `ValueError` |


### Spécification :

* **PRE :**
   * `self.all_recette` est une liste de recettes  
   * `old_recette` est une string qui contient le nom de la recette à supprimer.
   * Si il y a un doublons de nom d'une recette dans `self.all_recette` alors `ajout_recette` va directement refusé si le nom existe dèja.

* **POST :** 
   * Retourne un message de confirmation **" `old recette` a bien été supprimé de la liste"** si la recette portant le nom old_recette figurée dans self.all_recette
   * Si `old_recette` ne se trouve pas dans `self.all_recette` alors la méthode retourne ValuError "La recette n'existe pas dans le menu" 

* **Exception :**
  * La méthode lève une exception si aucune recette portant le nom `old_recette` ne figure pas dans liste `self.all_recette` même si le menu est vide.

### Référence au cahier des charges :
* EF-05.3 : L’application doit pouvoir donner la possibilité d’altérer une recette en cas d’ajout/suppression d’un ingrédient. (F-09)

### Pointeur vers le Test Unitaire :
**Fichier :** [`test_unitaire/classeMenu/TestSupprimeRecette.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/classeMenu/TestSupprimeRecette.py)

**Utilité :** Ce test vérifie que la suppression renvoie bien le bon message et retire uniquement la recette demandée. Ils contrôlent aussi l'erreur levée quand la recette est absente ou quand le menu est vide, et que le menu reste inchangé dans ce cas.

| Test | Cas testé | Résultat attendu |
|---|---|---|
| 1 | Suppression de la recette `Pâtes`, seule dans le menu | message de confirmation |
| 2 | Suppression de la recette `Pâtes`, seule dans le menu | menu vide : `self.all_recette = []` |
| 3 | Menu : `Pâtes`, `Riz` suppression de `Pâtes` | `self.all_recette = [Riz]` |
| 4 | Menu : `Pâtes`, suppression de `Riz` | `ValueError` |
| 5 | Menu : `Pâtes`, suppression de `Riz` | menu inchangé |
| 6 | Menu vide, suppression de `Pâtes` | `ValueError` |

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

# *Meeùs Nathan*

## 1. `Camp.__init__` (Constructeur)

### Signature :

def __init__(self, nb_jours : int = 12, nb_personnes_total : int = 0, budget_jour_personne : float = 6.5, nb_pers_tranche : list = [0, 0, 0]) -> None

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, méthode [`__init__`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L4).

### Valeurs d'entrée/sortie :

| Entrées | Sortie / Effet |
| ------- | -------------- |
| `nb_jours=3`, `nb_personnes_total=10`, `budget_jour_personne=5`, `nb_pers_tranche=[2, 3, 5]` | Crée un objet `Camp` avec un budget de 3 × 10 × 5 = `150` |
| `nb_jours=-3`, `nb_personnes_total=10`, `budget_jour_personne=5` | `ValueError` |
| `nb_jours=3`, `nb_personnes_total=-10`, `budget_jour_personne=5` | `ValueError` |
| `nb_jours=3`, `nb_personnes_total=10`, `budget_jour_personne=-5` | `ValueError` |
| Valeurs par défaut (`nb_jours=12`, `nb_personnes_total=0`, `budget_jour_personne=6.5`) | Crée un objet `Camp` avec un budget de `0` |

### Spécification :

- **PRE :**
  * `nb_jours` est un entier positif représentant le nombre de jours du camp
  * `nb_personnes_total` est un entier positif représentant le nombre total de personnes au camp
  * `budget_jour_personne` est un float positif représentant le budget par jour et par personne
  * `nb_pers_tranche` est une liste de trois entiers représentant le nombre de personnes dans chaque tranche d'âge

- **POST :**
  * Un objet `Camp` est créé avec les attributs `nb_jours`, `nb_personnes_total`, `budget_jour_personne`, `nb_pers_tranche` et `budget`.
  * Le budget initial vaut `nb_jours × nb_personnes_total × budget_jour_personne`.
  * Si `nb_jours`, `nb_personnes_total` ou `budget_jour_personne` est négatif, une `ValueError` est levée et aucun objet n'est créé.

### Pointeur vers le Test Unitaire :

Fichier : [`test_unitaire_Nathan.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/test_unitaire_Nathan.py), méthodes `test_affichage_variables` et `test_creation_budget` de la classe `TestUnitaireCamp`.

**Utilité :** Ces tests vérifient que les attributs du camp sont bien stockés à la création, que le budget initial est correctement calculé et que les valeurs négatives (jours, personnes, budget par personne) sont refusées.

| Test | Cas testé | Résultat attendu |
| ---- | --------- | ---------------- |
| 1 | Création valide (3 jours, 10 personnes, 5 €, tranches `[2, 3, 5]`) | Les 5 attributs ont les valeurs données, `budget == 150` |
| 2 | Budget calculé (3 jours, 10 personnes, 5 €) | `budget == 150` |
| 3 | `budget_jour_personne` négatif (-5) | `ValueError` |
| 4 | `nb_jours` négatif (-3) | `ValueError` |
| 5 | `nb_personnes_total` négatif (-10) | `ValueError` |

---

## 2. `Camp.calcule_portion`

### Signature :

def calcule_portion(self) -> float

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, méthode [`calcule_portion`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L24).

### Valeurs d'entrée/sortie :

| Entrée : `nb_pers_tranche` | Sortie : `portion` (float) |
| -------------------------- | -------------------------- |
| `[]` | `ValueError` |
| `[-1, 2, 3]` | `ValueError` |
| `[2, 2, 1]` | `2 * 0.8 + 2 * 1 + 1 * 1.1` = `4.7` |

### Spécification :

- **PRE :**
  * `nb_pers_tranche` est une liste de trois entiers positifs ou nuls représentant le nombre de personnes dans chaque tranche d'âge.

- **POST :**
  * Retourne un `float` : `nb_pers_tranche[0] * 0.8 + nb_pers_tranche[1] * 1 + nb_pers_tranche[2] * 1.1`.
  * Lève une `ValueError` si la liste ne contient pas trois valeurs ou si une valeur est négative.
  * L'état de l'objet n'est pas modifié.

### Pointeur vers le Test Unitaire :

Fichier : [`test_unitaire_Nathan.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/test_unitaire_Nathan.py), méthodes `test_portion_invalide` et `test_portion_valide` de la classe `TestUnitaireCamp`.

**Utilité :** Ces tests vérifient le calcul de la portion avec des tranches d'âge valides et le refus des listes invalides (vide ou contenant une valeur négative).

| Test | Cas testé | Résultat attendu |
| ---- | --------- | ---------------- |
| 1 | Liste de tranches vide `[]` | `ValueError` |
| 2 | Tranche négative `[-1, 2, 3]` | `ValueError` |
| 3 | Tranches valides `[2, 2, 1]` | `2 * 0.8 + 2 * 1 + 1 * 1.1` |

---

## 3. `Camp.deduire_cout`

### Signature :

def deduire_cout(self, cout: float) -> float

### Pointeur vers le code :

Fichier : `classe.py`, classe `Camp`, méthode [`deduire_cout`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/eba0e48ff33540f9e34b71300b9f5156fa11be8e/classe.py#L45).

### Valeurs d'entrée/sortie :

| Cas | Entrées (`self.budget`, `cout`) | Sortie / Effet attendu |
| --- | ------------------------------- | ---------------------- |
| Coût négatif | `self.budget = 150`, `cout = -200` | `ValueError` |
| Budget suffisant | `self.budget = 150`, `cout = 10` | Budget mis à jour et retourné : `140` |
| Budget égal au coût | `self.budget = 140`, `cout = 140` | Budget mis à jour et retourné : `0` |
| Budget insuffisant | `self.budget = 0`, `cout = 200.0` | Affiche *"Budget insuffisant pour déduire ce coût."*, le budget reste inchangé |

### Spécification :

- **PRE :**
  * `cout` est un nombre (`float`) positif ou nul représentant le coût d'une recette.
  * Le budget disponible doit idéalement être supérieur ou égal au coût.

- **POST :**
  * Si `cout` est négatif, une `ValueError` est levée et le budget n'est pas modifié.
  * Si `self.budget >= cout`, le budget est mis à jour en soustrayant le coût et la nouvelle valeur du budget est retournée.
  * Si `cout > self.budget`, un message d'avertissement est affiché et le budget n'est pas modifié (il ne devient jamais négatif).

### Pointeur vers le Test Unitaire :

Fichier : [`test_unitaire_Nathan.py`](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/blob/main/test_unitaire/test_unitaire_Nathan.py), méthode `test_deduire_cout` de la classe `TestUnitaireCamp`.

**Utilité :** Ce test vérifie la déduction d'un coût du budget dans le cas normal et dans le cas limite (budget entièrement consommé), ainsi que le refus d'un coût négatif.

| Test | Cas testé | Résultat attendu |
| ---- | --------- | ---------------- |
| 1 | Coût négatif (-200) | `ValueError` |
| 2 | Déduction de 10 sur un budget de 150 | `140` |
| 3 | Déduction de 140 sur un budget de 140 (budget égal au coût) | `0` |