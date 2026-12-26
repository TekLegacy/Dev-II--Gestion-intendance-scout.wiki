## Informations sur le document : 

* **Titre :** Usage IA
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com


## Jebbour Hatim

- J’ai utilisé l’IA **(Claude)** comme si c’était un prof auprès de moi, pour qu’elle puisse me débloquer dans certaines situations. 
  
- Par exemple, quand je ne comprenais pas, pourquoi mon code me renvoyait un message d' erreur alors que tout me semblait correct.

- Alors je lui demandais d’où venait l’erreur et qu’elle me l’explique de façon abstraite avec des exemples concrets que je peux comprendre directement plutôt que d’avoir uniquement des lignes de code expliquées une par une. 

- Mes principales sources d’erreurs : 
  - **Indexation :** 65 %
  - **`True` et `False` avec un oubli de mettre la majuscule au début :** 20 %
  - **Mauvaise base de la construction du code :**  15 % 

- Et pour terminer, j’ai demandé à l’IA s’il n’y avait pas moyen de réduire le nombre de lignes de codes de mon fichier [**test unitaire**](https://github.com/TekLegacy/Dev-II--Gestion-intendance-scout/tree/main/test_unitaire/classeMenu) en le **découpant en plusieurs sous-fichiers par méthode** que plutôt que de garder un gros fichier avec plusieurs dizaines de ligne de code. 
  - Par exemple, j'ai crée un fichier **`conftest.py`** en ajoutant **`@pytest.fixture`** qui me permet d'avoir une même base pour tous sans devoir les importer ni les réécrire dans chaque fichier.

## Meeùs Nathan  

L'IA m'a été utile pour plusieurs choses :

- Corriger les fautes d'orthographe.
- Consulter de la documentation (comprendre le fonctionnement d'une bibliothèque ou de certaines fonctions).
- Comprendre certaines erreurs, mais cela n'est arrivé que deux ou trois fois.
- Je l'ai également utilisée pour générer des données dans le JSON ; les 10 premières recettes ont tout de même été réalisées par le groupe.
- L'autocomplétion a également été utilisée, mais uniquement quand elle proposait ce que je voulais faire ou pour les phrases.

## Fonteyn Antonin 

- J'ai principalement utilisé l'IA (Gemini) afin de comprendre certaines parties du code où je ne comprenais pas la logique qu'il y avait. La plupart du temps, j'essayais de demander à la personne du groupe de m'expliquer, mais lorsque l'occasion ne se présentait pas et que je ne comprenais pas tout à fait, je demandais à l'IA de m'expliquer. 

- J'ai aussi utilisé l'IA dans le code afin de gérer la manipulation des imports dans les fichiers. En effet, suite à l'avancement du projet, nous avons fait différents dossiers afin de rendre notre code propre. Cependant, nous avions des erreurs de chemin. J'ai simplement montré l'erreur obtenue et signalé la structure de notre projet au niveau du code, et l'IA m'a donné la ligne de code à rajouter afin de remonter dans un dossier et pouvoir importer ce que je voulais. 

* Exemple : 
 `Prompt : Voici l'erreur de chemin rencontrée dans mon projet suite à la création de dossier. Tu a la structure de notre projecteur sur la gauche. Comment régler celui-ci.`  

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/d27bba2b-61be-4204-8b98-206b67c4ae13" />

`Réponse utilisée afin de résoudre le problème; Tu peux ajouter le dossier parent au sys.path au tout début de ton fichier test_unitaire_Antonin.py (avant d'importer classe) :`  

`# Ajoute le dossier racine (parent de test_unitaire) au chemin de recherche Python
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..')))`

- La plupart du temps, lorsque j'avais une erreur, j'ai réussi à la résoudre par moi-même car c'étaient de petites erreurs compréhensibles; il m'est parfois arrivé de corriger des erreurs avec l'IA. Je prends par exemple le moment où j'avais un problème avec le `.venv` sur mon pc et ne voulais pas lancer notre programme Python.

- J'ai utilisé l'IA afin de renommer correctement les boutons de notre programme afin que ceux-ci soient clairs et intuitifs. Je me suis également inspiré d'un croquis réalisé par l'IA afin de mettre en page notre `GUI`. 

* Exemple :  
`Prompt : Sais-tu sans modifier les fonctionnalités m’aider à faire une GUI clair en modifiant le nom de bouton ou emplacement. (Avec le code de notre GUI donné afin que l'IA sache de quoi je parle.)`

`Partie retenue :`
Nom actuel | Nouveau nom
-- | --
Valider | Créer le camp
Auto remplisage | Remplir automatiquement
Informations recette | Voir la recette
Ajouter au menu | Ajouter cette recette
Gérer les recettes | Modifier les recettes
Afficher les recettes choisies | Voir mon menu
Recommencer | Nouveau camp
Quitter | Quitter l'application

`Prompt 2 : Avec le code donné, serais-tu me faire un croquis de notre Gui simple et épuré.` 

`Image utilisée comme modèle : photo ci-dessous.` 

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/1ef19af5-a824-4968-b035-56e1382392dc" /> 

Je me suis inspiré de cette image afin d'ajouter un peu de couleur et de style à notre interface.

## Vanlippelvelde Louis 