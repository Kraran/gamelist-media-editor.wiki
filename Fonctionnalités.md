# Fonctionnalités

Documentation alignée sur la **v1.0.2**.

## Médias

| Fonction | Description |
|----------|-------------|
| Glisser-déposer fichier | Image, vidéo, marquee, manuel PDF, boxback |
| Glisser depuis le web | URL `http`/`https` → téléchargement local |
| Limite de taille | **50 Mo** (fichier ou URL) |
| Remplacement | L’ancien fichier média est supprimé si le chemin change |
| Aperçu | Image, vidéo (lecteur), lien manuel PDF |
| Retirer du XML | Bouton ✕ : retire la balise, **garde** le fichier disque |

## Liste et filtres

| Fonction | Description |
|----------|-------------|
| Tri alphabétique | Par `name` |
| Recherche | Nom ou chemin ROM |
| Filtres médias manquants | Sans image / vidéo / marquee / manuel / boxback / au moins un manquant |
| Compteurs | Pastille numérique sur chaque filtre |
| Recharger | Relit le `gamelist.xml` depuis le disque |

## Métadonnées

| Champ | Particularité |
|-------|----------------|
| `name` | Renommage + re-tri de la liste |
| `desc` | Éditeur multiligne |
| `rating` | 0 à 1 |
| `releasedate`, `developer`, `publisher`, `family`, `players` | Texte |
| `lang` | Codes pays + `eu` / `wr` + **drapeau** |
| `genre` | Liste hiérarchique (genre / sous-genre) via `static/genres.json` |

## Sécurité et sauvegardes

| Fonction | Description |
|----------|-------------|
| Sauvegarde manuelle `.bak` | Panneau Outils |
| Case `.bak` avant purge / suppression de jeu | Dans la boîte de confirmation |
| Chemins médias | Résolution sous le dossier du XML uniquement (anti path-traversal) |
| Serveur | Écoute **127.0.0.1:5050** uniquement (pas d’accès réseau) |
| Verrou XML | Écritures sérialisées |

## Actions globales

| Action | Description |
|--------|-------------|
| Purge `<region>` | Toutes les balises `<region>` de tous les jeux |
| Suppression de jeu | ROM + médias + entrée XML |
| Quitter | Arrêt propre du serveur (+ tentative fermeture onglet) |

## Clavier et accessibilité

- Navigation liste : flèches, PageUp/PageDown, Home/End
- **Ctrl+S** enregistrement contextuel
- **Ctrl+F** / **/** focus recherche
- Attributs `aria` de base sur la liste et les filtres

## Installation

- **Setup Windows** : `Installer.bat` + Python auto (système, winget ou portable)
- **Manuel** : `pip install -r requirements.txt` + `Lancer.bat` / `python app.py`
