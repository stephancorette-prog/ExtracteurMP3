# Extracteur MP3

Coupez un extrait de n'importe quel fichier audio ou vidéo et exportez-le en **MP3**, directement dans votre navigateur.
Par [MrGreatStephan](https://x.com/mrgreatstephan).

Site : https://extracteurmp3.vercel.app

## Utilisation

1. Ouvrez le site et importez un fichier : **mp3, wav, mp4, mov, mpeg/mpg, mkv, avi, webm…** (tout ce que ffmpeg sait lire).
2. Indiquez le **nombre de secondes** à exporter.
3. Faites glisser le curseur pour choisir **où commence** l'extrait. Le début et la fin s'affichent en dessous.
4. Cliquez sur **Exporter en MP3** : le fichier `nom (début-fin).mp3` se télécharge.

## Comment ça fonctionne

Il n'y a **aucun serveur** : le site est une simple page statique (`index.html`) hébergée sur Vercel. Tout le travail est fait par votre navigateur.

- **ffmpeg.wasm** : la vraie ffmpeg compilée en WebAssembly (dossier `vendor/`). Elle est téléchargée une fois (~30 Mo) à l'import du premier fichier, puis mise en cache par le navigateur.
- **Import** : le fichier est copié dans le système de fichiers virtuel de ffmpeg, en mémoire. Il n'est **envoyé à personne**.
- **Durée** : ffmpeg est lancée sur le fichier sans sortie ; elle échoue volontairement mais affiche `Duration: hh:mm:ss` dans son journal, que la page lit pour régler le curseur.
- **Coupe et conversion** : une seule commande ffmpeg, équivalente à
  ```
  ffmpeg -ss <début> -t <secondes> -i input -vn -c:a libmp3lame -b:a 192k out.mp3
  ```
  `-vn` retire l'image (cas des vidéos), `libmp3lame` encode en MP3 à 192 kb/s.
- **Téléchargement** : le MP3 produit est lu depuis la mémoire de ffmpeg puis proposé via un lien `blob:` local.

### Limites

- Le fichier entier doit tenir en mémoire du navigateur : au-delà de 1 à 2 Go environ, l'import peut échouer.
- La conversion est plus lente qu'une ffmpeg installée sur l'ordinateur (version WebAssembly, un seul thread).
- Pas de téléchargement depuis YouTube : un navigateur n'a pas le droit de le faire, et les serveurs cloud (Vercel inclus) sont bloqués par YouTube.

## Structure

```
index.html            la page (HTML + CSS + JS, aucun framework)
vendor/ffmpeg.js      bibliothèque @ffmpeg/ffmpeg 0.12.15
vendor/814.ffmpeg.js  son worker
vendor/ffmpeg-core.*  ffmpeg compilée en WebAssembly (@ffmpeg/core 0.12.10)
```

## Lancer en local

Les workers WebAssembly ne marchent pas en `file://`, il faut un petit serveur :

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000.

## Déploiement

Vercel détecte un site statique sans configuration : importer le dépôt GitHub dans Vercel, laisser les réglages par défaut (pas de build, dossier racine) et déployer.

## Licences

Le code de la page est libre. ffmpeg est sous LGPL/GPL selon la compilation ; `@ffmpeg/ffmpeg` est sous licence MIT.
