## Informations sur le document : 

* **Titre :** Guide d'installation et d'utilisation
* **Auteurs :** **Fonteyn** Antonin, **Jebbour** Hatim, **Meeus** Nathan, **Vanlippelvelde** Louis 
* **Usage de l'IA :** Aucune
* **Usage d'un correcteur grammaticale et d'orthographe :** Grammarly.com


# Guide d'installation : Dev-II--Gestion-intendance-scout
Ce projet a été conçu pour remplacer le cahier à spirale et le fichier Excel de Mme Delhaye, afin de tout centraliser comme la supervision du budget nourriture et l'organisation des courses pour limiter le gaspillage.

## Prérequis de l'installation 
* **Git** déjà préinstallé avant l'installation du program
* **Python3** déjà préinstallé avant l'installation du program

## Installation du program

1. **Clonez ce dépôt** sur votre machine locale :
   ```bash
   git clone <url soit ssh ou https>
   ```
    ```bash
   cd Dev-II--Gestion-intendance-scout
   ```


2. **Créez un environnement virtuel** :
   ```bash
   python -m venv .venv
   ```

3. **Activez l'environnement virtuel** :
   * **Windows** :
     ```bash
     .venv\Scripts\activate
     ```
   * **macOS / Linux** :
     ```bash
     source .venv/bin/activate
     ```

4. **Installez les dépendances** :
   ```bash
   pip install -r requirements.txt
   ```

5. **Lancement du projet** :
   ```bash
   python main.py          # lance l'interface graphique (GUI), par défaut
   python main.py -g       # lance l'interface graphique (GUI), de manière manuelle  
   python main.py -t       # lance l'interface terminal (TUI), de manière manuelle 
   ```



 