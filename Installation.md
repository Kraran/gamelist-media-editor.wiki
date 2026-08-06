# Installation

Version documentée : **1.0.2**

Deux méthodes : **Setup Windows** (recommandé) ou **installation manuelle**.

---

## A — Setup Windows (recommandé)

Aucun Python à installer à la main : l’installateur s’en charge si besoin.

1. Va sur la [release v1.0.2](https://github.com/Kraran/gamelist-media-editor/releases/tag/v1.0.2)
2. Télécharge **`GamelistMediaEditor-Windows-Setup-v1.0.2.zip`**
3. Dézippe l’archive (dossier temporaire OK)
4. Double-clique sur **`Installer.bat`**
5. Choisis le dossier d’installation  
   (ex. `C:\Users\Toi\AppData\Local\GamelistMediaEditor`)
6. Attends la fin (copie des fichiers, Python système ou portable, dépendances)
7. Un raccourci **Gamelist Media Editor** est créé sur le Bureau et dans le Menu Démarrer

### Premier lancement

1. Double-clic sur le raccourci (ou `Lancer.bat` dans le dossier d’install)
2. Indique le chemin de ton `gamelist.xml`  
   (tu peux **glisser-déposer** le fichier dans la fenêtre noire, puis Entrée)
3. Le navigateur s’ouvre sur [http://127.0.0.1:5050](http://127.0.0.1:5050)

### Python géré par l’installateur

Ordre de recherche :

1. Python déjà présent dans le dossier d’install (portable)
2. Python système (PATH)
3. Installation via **winget** (Windows 10/11)
4. Téléchargement d’un **Python portable** (embeddable) dans le dossier d’install — sans droits admin

Versions : **Python 3.9+**. Dépendances : `flask`, `lxml`, `requests`.

### Désinstallation

Menu Démarrer → **Gamelist Media Editor** → **Désinstaller**, puis supprimer le dossier d’installation si besoin.

---

## B — Installation manuelle

### Prérequis

- **Python 3.9** ou plus récent  
  - Windows : [python.org/downloads](https://www.python.org/downloads/) — coche **« Add python.exe to PATH »**
  - Linux : `sudo apt install python3 python3-pip` (ou équivalent)
  - macOS : [python.org](https://www.python.org/downloads/) ou Homebrew

### 1. Télécharger le code

**Option A — ZIP source (release)**

1. [Release v1.0.2](https://github.com/Kraran/gamelist-media-editor/releases/tag/v1.0.2)
2. Télécharge **`gamelist-media-editor-v1.0.2-source.zip`**
3. Dézippe où tu veux

**Option B — Git**

```bash
git clone https://github.com/Kraran/gamelist-media-editor.git
cd gamelist-media-editor
```

### 2. Dépendances

Dans le dossier du projet :

```bash
python -m pip install -r requirements.txt
```

Paquets : `flask`, `lxml`, `requests`.

### 3. Lancer

**Windows**

1. Double-clic sur **`Lancer.bat`**
2. Chemin du `gamelist.xml` (glisser-déposer possible)
3. Navigateur → [http://127.0.0.1:5050](http://127.0.0.1:5050)

**Ligne de commande (Windows / Linux / macOS)**

```bash
python app.py
# ou
python app.py "D:\RetroBat\roms\amstradcpc\gamelist.xml"
```

### Raccourci Bureau (install manuelle Windows)

```powershell
powershell -ExecutionPolicy Bypass -File .\Creer-Raccourci.ps1
```

---

## Structure des médias

Les dossiers médias sont **à côté** du `gamelist.xml` (arborescence RetroBat) :

```
roms/systeme/
├── gamelist.xml
├── images/          ← captures, marquees, boxback
├── videos/          ← vidéos de preview
├── manuals/         ← manuels PDF
└── *.zip / *.dsk …  ← les ROMs
```

L’outil crée les sous-dossiers manquants si besoin lors d’un upload.

---

## Arrêter le serveur

- Bouton **Quitter** dans l’interface (recommandé), ou
- **Ctrl+C** dans la fenêtre de commande, ou
- Fermer la fenêtre de commande
