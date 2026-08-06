# Utilisation

Une fois le serveur démarré, ouvre [http://127.0.0.1:5050](http://127.0.0.1:5050) dans ton navigateur.

## Interface

| Zone | Rôle |
|------|------|
| **Liste de jeux** (gauche) | Jeux triés par nom + barre de recherche |
| **Filtres médias** | Afficher seulement les jeux sans image, vidéo, etc. |
| **Éditeur** (droite) | Médias + métadonnées du jeu sélectionné |
| **Outils** | Sauvegarde `.bak`, purge des `<region>` |
| **Recharger** | Relit le `gamelist.xml` depuis le disque |
| **Quitter** | Arrête le serveur et tente de fermer l’onglet |

Clique un jeu dans la liste pour l’éditer.

## Filtres « médias manquants »

Sous la recherche, des pastilles permettent de ne garder que les jeux :

- **Sans image** / **sans vidéo** / **sans marquee** / **sans manuel** / **sans boxback**
- **Au moins un média manquant**

Un petit **nombre** indique combien de jeux matchent (en tenant compte de la recherche).

## Médias (glisser-déposer)

Zones : **Image**, **Vidéo**, **Marquee**, **Manuel (PDF)**, **Box Back**.

- Fichier depuis l’explorateur → glisser sur la zone
- Image / média depuis le web → glisser l’image (ou coller une URL `http(s)` si supporté)

L’outil copie le fichier dans le bon dossier (`images/`, `videos/`, `manuals/`), met à jour le XML, et **supprime l’ancien fichier** si le chemin change (ex. `.png` → `.jpg`).

Limite de taille : **50 Mo** (fichier local ou téléchargement URL).

Le bouton **✕** retire la balise du XML **sans** supprimer le fichier sur le disque.

## Nom et description

- Champ **name** + bouton Enregistrer (ou Entrée)
- Zone **desc** + bouton Enregistrer (ou **Ctrl+S** dans le champ)

## Métadonnées

Champs modifiables :

| Champ | Notes |
|-------|--------|
| `rating` | Entre 0 et 1 |
| `releasedate` | Date de sortie |
| `developer` / `publisher` | Texte libre |
| `family` / `players` | Texte libre |
| `lang` | Code pays 2 lettres + `eu`, `wr` — drapeau affiché à côté |
| `genre` | Liste guidée (genre + sous-genre) |

Bouton **Enregistrer les métadonnées** (ou **Ctrl+S** selon le focus).

## Panneau Outils

Bouton **Outils** :

1. **Sauvegarder le gamelist.xml** → crée `gamelist.xml.bak` à côté du XML
2. **Supprimer toutes les balises `<region>`** → confirmation + case optionnelle pour créer un `.bak` avant

## Supprimer un jeu

Bouton **Supprimer ce jeu** :

- confirmation obligatoire
- case **créer une sauvegarde .bak** (cochée par défaut)
- efface ROM + médias liés + entrée XML

Irréversible (sauf restauration manuelle du `.bak`).

## Recharger la liste

Bouton **Recharger** : relit le XML depuis le disque sans redémarrer le serveur (utile si le fichier a été modifié ailleurs).

## Raccourcis clavier

| Raccourci | Action |
|-----------|--------|
| **↑** / **↓** | Jeu précédent / suivant (liste filtrée) |
| **PageUp** / **PageDown** | Saut d’environ 10 jeux |
| **Home** / **End** | Premier / dernier jeu visible |
| **Ctrl+S** | Enregistrer (selon le champ focus, ou tout si éditeur ouvert) |
| **Ctrl+F** ou **/** | Focus barre de recherche |
| **Échap** | Fermer le panneau Outils / annuler une confirmation |

Depuis la barre de recherche, **↓** entre dans la liste.

## Quitter

Bouton **Quitter** → confirmation → arrêt du serveur (la fenêtre de commande se ferme si lancée via `Lancer.bat`). L’onglet navigateur se ferme si le navigateur le permet.
