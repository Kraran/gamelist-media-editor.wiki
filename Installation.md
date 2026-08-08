# Installation

Version documentée : **1.1.1**

Deux méthodes : **Setup Windows** (recommandé) ou **installation manuelle**.

## Option A — Setup Windows (recommandé)

1. Va sur la [release v1.1.1](https://github.com/Kraran/gamelist-media-editor/releases/tag/v1.1.1)
2. Télécharge **`GamelistMediaEditor-Windows-Setup-v1.1.1.zip`**
3. Décompresse le zip
4. Lance **`Installer.bat`**
5. Choisis un dossier d’installation (ex. `C:\Tools\GamelistMediaEditor`)

L’installateur :

- copie l’application ;
- installe **Python** si besoin (système, winget ou portable) ;
- installe `flask`, `lxml`, `requests` ;
- crée des raccourcis Bureau et Menu Démarrer.

Ensuite : double-clic sur le raccourci → indique ton `gamelist.xml` → ouvre [http://127.0.0.1:5050](http://127.0.0.1:5050).

## Option B — Installation manuelle

1. [Release v1.1.1](https://github.com/Kraran/gamelist-media-editor/releases/tag/v1.1.1)
2. Télécharge **`gamelist-media-editor-v1.1.1-source.zip`** (ou clone le dépôt)
3. Installe **Python 3.9+** depuis [python.org](https://www.python.org/downloads/) (coche *Add to PATH*)
4. Dans le dossier de l’app :

```bash
python -m pip install -r requirements.txt
```

5. Lance **`Lancer.bat`** (Windows) ou :

```bash
python app.py "C:\chemin\vers\gamelist.xml"
```

6. Ouvre [http://127.0.0.1:5050](http://127.0.0.1:5050)

## Structure des médias attendue

Le `gamelist.xml` et les dossiers médias sont dans le **même dossier système** RetroBat, par exemple :

```
roms\snes\
  gamelist.xml
  images\
  videos\
  manuals\
  *.sfc / *.zip …
```

L’outil lit le XML et écrit les fichiers relatifs (`./images/…`, `./videos/…`, etc.).

## Mise à jour depuis 1.1.0

- Réinstalle via le **Setup v1.1.1**, ou
- Remplace les fichiers de l’app (surtout `app.py`, `static/`, `templates/`)

**Important (1.1.1)** : conserve le dossier **`static/locales/`** (13 fichiers de langue). Sans lui, l’interface reste en français de secours.

Aucune migration de `gamelist.xml` n’est nécessaire.
