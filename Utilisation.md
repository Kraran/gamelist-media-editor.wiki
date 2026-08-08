# Utilisation

Version documentée : **1.1.1**

## Interface

Après le lancement :

1. **Barre du haut** : titre, nombre de jeux, **nom du système** (dossier du gamelist), boutons Recharger / Outils / Quitter  
2. **Liste à gauche** : recherche + filtres « médias manquants »  
3. **Éditeur à droite** : nom, médias, description, métadonnées, boutons **ScreenScraper** et **Arcade DB**

Sélectionne un jeu dans la liste pour l’éditer.

## Changer de langue (1.1.1)

1. Ouvre **Outils** (engrenage)
2. Section **Langue de l’interface**
3. Choisis la langue dans la liste
4. Clique **Appliquer la langue**

Le choix est mémorisé dans le navigateur (`localStorage`).  
Les messages d’erreur du serveur (quota, fichier introuvable, etc.) suivent aussi la langue choisie.

Langues disponibles : **Français · English · Español · Deutsch · Italiano · Português · Nederlands · Polski · Türkçe · Svenska · Norsk · Dansk · Русский**.

## Filtres « médias manquants »

Au-dessus de la liste : **Tous**, **Sans image**, **Sans vidéo**, **Sans marquee**, **Sans manuel**, **Sans boxback**, **Un média manquant**.

La pastille indique le **nombre** de jeux concernés (en tenant compte de la recherche).

## Médias (glisser-déposer)

Zones : **Image**, **Vidéo**, **Marquee**, **Manuel (PDF)**, **Box Back**.

- Fichier depuis l’explorateur → glisser sur la zone  
- Depuis le web → glisser une image ou fournir une URL `http(s)`

L’outil copie le fichier dans le bon dossier, met à jour le XML, et **supprime l’ancien fichier** si le chemin change (ex. `.png` → `.jpg`).

Limite : **50 Mo**.

Le bouton **✕** retire la balise du XML **sans** supprimer le fichier sur le disque.

## Scrapers

Voir la page dédiée **[Scrapers](Scrapers)**.

En résumé :

1. Sélectionne un jeu  
2. Clique **ScreenScraper** ou **Arcade DB**  
3. Attends (curseur de chargement)  
4. Coche les champs à importer → **Appliquer**

## Métadonnées

Nom, description, genre (liste hiérarchique), note (0–1), date de sortie, développeur, éditeur, famille, joueurs, langue (code + drapeau).

Enregistre avec les boutons **Sauver** / **Ctrl+S**.

## Panneau Outils

- **Langue** de l’interface  
- Identifiants **membre ScreenScraper** (boost optionnel)  
- **Sauvegarde** manuelle `gamelist.xml.bak`  
- **Purge** de toutes les balises `<region>` (avec confirmation)

## Raccourcis

| Touche | Action |
|--------|--------|
| ↑ / ↓ | Jeu précédent / suivant |
| Page Up / Page Down | Sauter dans la liste |
| Home / End | Premier / dernier jeu |
| Ctrl+S | Enregistrer (nom → desc → meta) |
| Ctrl+F ou / | Focus recherche |

## Quitter

Bouton **Quitter** : arrête le serveur local. Avec `Lancer.bat`, la fenêtre console se ferme aussi.
