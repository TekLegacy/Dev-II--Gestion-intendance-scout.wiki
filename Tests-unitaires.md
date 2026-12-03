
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

