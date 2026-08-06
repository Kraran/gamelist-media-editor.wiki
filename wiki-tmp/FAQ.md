# FAQ

## C’est accessible à un débutant en informatique ?

Oui. Sous Windows, le plus simple est le **Setup** :

1. Télécharger `GamelistMediaEditor-Windows-Setup-v1.0.2.zip` sur la [release](https://github.com/Kraran/gamelist-media-editor/releases/tag/v1.0.2)
2. Double-clic sur `Installer.bat`
3. Lancer le raccourci, indiquer (ou glisser) le `gamelist.xml`

Ensuite : glisser-déposer et formulaires. Pas besoin de coder ni d’éditer le XML à la main.

## Est-ce que je peux ajouter des vidéos ?

Oui. Zone **Vidéo** : glisse un fichier (`.mp4`, `.webm`…) ou une URL. Le fichier est copié dans `videos/` et le chemin est écrit dans le XML.

## Mes données partent-elles sur Internet ?

Non. L’app tourne en **local** (`127.0.0.1`).  
Exceptions volontaires :

- téléchargement d’un média si **tu** glisses une URL web ;
- drapeaux de langue (images depuis flagcdn.com) ;
- installateur Windows (téléchargement de Python si besoin).

## Où sont enregistrés les médias ?

À côté du `gamelist.xml` : `images/`, `videos/`, `manuals/` (créés si besoin). Les chemins dans le XML sont du type `./images/monjeu-image.png`.

## RetroBat / Batocera / Recalbox ?

Oui, dès qu’il y a un `gamelist.xml` au format EmulationStation. Pensé surtout pour **RetroBat** sous Windows.

## Comment annuler après une suppression de jeu ?

Si tu as coché la case **sauvegarde .bak** (par défaut) : restaure `gamelist.xml.bak` en `gamelist.xml`, et récupère les fichiers effacés depuis une autre sauvegarde si tu en as. Sinon, la suppression est définitive.

## Port / erreur de socket sous Windows ?

Le serveur utilise le port **5050** (pas 5000). Si le port est pris : ferme les autres instances de l’outil, ou change `port=5050` à la fin de `app.py`.

## « Python n’est pas reconnu » / modules manquants

**Avec le Setup Windows** : relance `Installer.bat`.

**En install manuelle** :

```bash
python -m pip install flask lxml requests
```

Sous Windows, réinstalle Python en cochant **Add python.exe to PATH**.

## Limite de taille des médias ?

**50 Mo** par fichier (local ou URL). Au-delà, un message d’erreur s’affiche.

## Puis-je modifier / redistribuer le code ?

Oui — licence **MIT**.
