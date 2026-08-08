# Fonctionnalités

Version documentée : **1.1.1**

## Médias

- Glisser-déposer **image**, **vidéo**, **marquee**, **manuel**, **boxback**
- Fichiers locaux ou URL `http` / `https`
- Limite **50 Mo**, chemins sécurisés sous le dossier du gamelist
- Suppression de l’ancien fichier média lors d’un remplacement (extension différente)

## Métadonnées

- **name**, **desc**, **genre** (hiérarchique via `genres.json`)
- **rating** (0–1), **releasedate**, **developer**, **publisher**, **family**, **players**, **lang** (drapeaux)

## Scrapers (depuis 1.1.0)

- **ScreenScraper** : hash ROM (y compris dans `.zip`), recherche nom, candidats, boost membre optionnel
- **Arcade Database** : romsets MAME / FBNeo
- Spinner de chargement, messages quota / rate-limit, throttling des appels

## Interface

- Filtre **médias manquants** + compteurs
- Badge **nom du système** (dossier du XML)
- Navigation clavier + raccourcis
- Panneau **Outils** (langue, SS, backup, purge `<region>`)
- Bouton **Recharger** la liste depuis le disque
- Suppression de jeu (ROM + médias + XML) avec backup optionnel
- Bouton **Quitter**

## Interface multilingue (1.1.1)

- **13 langues** pour l’UI et les messages serveur
- Sélecteur dans **Outils** + bouton **Appliquer la langue**
- Fichiers : `static/locales/*.json`
- En-tête client `X-Locale` pour aligner les erreurs API

Langues : Français, English, Español, Deutsch, Italiano, Português, Nederlands, Polski, Türkçe, Svenska, Norsk, Dansk, Русский.

## Technique

- Flask local (`127.0.0.1:5050` uniquement)
- Verrou d’écriture XML, cache mtime
- `APP_VERSION = 1.1.1` (bannière console + User-Agent unifié)
- Licence **MIT**
