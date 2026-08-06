# Dépannage

## `ModuleNotFoundError: No module named 'flask'`

Dépendances absentes.

```bash
python -m pip install -r requirements.txt
# ou
python -m pip install flask lxml requests
```

Avec le **Setup Windows**, relance `Installer.bat`.

## « Une tentative d’accès à un socket de manière interdite… »

Souvent lié à un ancien port **5000** réservé sous Windows. Ce projet utilise **5050**.

Si le message persiste :

- ferme les autres fenêtres de l’éditeur ;
- vérifie l’antivirus / pare-feu pour Python ;
- change le port à la fin de `app.py` (`port=5050`).

## Le navigateur ne s’ouvre pas / page blanche

1. Ouvre manuellement [http://127.0.0.1:5050](http://127.0.0.1:5050)
2. Vérifie que la fenêtre noire (`Lancer.bat`) est toujours ouverte
3. Lis les messages d’erreur dans cette fenêtre

## Fichier `gamelist.xml` introuvable

- Vérifie le chemin (préfère le **glisser-déposer**)
- Enlève les guillemets en trop si tu as collé le chemin à la main
- Le fichier doit exister **avant** le lancement

## Aucun jeu dans la liste

- Le XML est-il valide et contient-il des balises `<game>` ?
- Clique **Recharger**
- Regarde le message d’état en bas de l’interface / dans la console

## Images / vidéos absentes dans RetroBat après édition

1. Redémarre EmulationStation / RetroBat (ou « Update Gamelists »)
2. Vérifie que les fichiers sont bien dans `images/` ou `videos/` à côté du XML
3. Chemins attendus dans le XML : `./images/monjeu-image.png`

## Fichier trop volumineux

Limite **50 Mo**. Compresse la vidéo ou réduis l’image, puis réessaie.

## Suppression de jeu : certains fichiers restent

Permissions disque, fichier ouvert ailleurs, ou chemin hors du dossier du XML (refusé volontairement). Les fichiers bloqués sont listés dans le message de l’outil — suppression manuelle si besoin.

## `Lancer.bat` affiche des erreurs bizarres (`'cho' n’est pas…`)

Fins de ligne incorrectes (fichier modifié avec un éditeur incompatible).  
**Solution** : re-télécharge `Lancer.bat` depuis le dépôt ou la release.

## Installateur Windows échoue

1. Relance `Installer.bat` en tant qu’utilisateur normal (souvent sans admin)
2. Vérifie la connexion Internet (téléchargement Python / pip)
3. Installe Python manuellement depuis [python.org](https://www.python.org/downloads/) (coche PATH), puis relance l’installateur

## Toujours bloqué ?

Note le message d’erreur exact du terminal et ouvre une [issue](https://github.com/Kraran/gamelist-media-editor/issues) avec :

- Windows 10/11 (ou autre)
- version de Python (`python --version`) si install manuelle
- message complet
