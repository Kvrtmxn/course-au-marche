# Course au Marché

Karty traverse le marché de Conakry en courant, poursuivi par Tantie et son pilon.
Le jeu tient dans un seul fichier : `docs/index.html`.

## Jouer sur téléphone ou tablette (le plus simple)

Le dossier `docs/` est publié avec GitHub Pages. Ouvre l'adresse du jeu :

- **iPhone** : dans Safari, touche Partager, puis « Sur l'écran d'accueil ». Le jeu s'ouvre ensuite en plein écran, comme une app.
- **Tablette Android** : dans Chrome, ouvre le menu ⋮, puis « Ajouter à l'écran d'accueil » ou « Installer l'application ».

## Installer l'app Android (GitHub Actions)

À chaque changement du jeu sur `main`, GitHub construit une app Android de test (fichier `.apk`) et la met en téléchargement direct :

https://github.com/Kvrtmxn/course-au-marche/releases/download/apk-latest/course-au-marche.apk

1. Ouvre ce lien sur la tablette Android.
2. Ouvre le fichier téléchargé. Android demande d'autoriser l'installation depuis le navigateur : accepte-la pour ce fichier.

Chaque construction est signée avec une nouvelle clé de test. Pour installer une version plus récente, désinstalle d'abord l'ancienne.

Pour relancer une construction à la main : onglet **Actions**, puis **APK Android**, puis **Run workflow**.

## Construire les apps avec Codemagic

Le fichier `codemagic.yaml` contient deux constructions. Capacitor y emballe `docs/index.html` dans une vraie app.

### Android : APK de test (gratuit)

1. Crée un compte sur codemagic.io avec ton compte GitHub.
2. Ajoute ce dépôt, puis choisis « codemagic.yaml » comme configuration.
3. Lance la construction **Android - APK de test**.
4. Une fois finie, télécharge le fichier `.apk` depuis la page de la construction, sur la tablette.
5. Ouvre-le. Android demande d'autoriser l'installation d'apps venant de cette source : accepte-la pour ce fichier.

### iPhone : TestFlight (compte Apple Developer nécessaire)

Pour installer une vraie app sur un iPhone, Apple exige un compte Apple Developer (99 $ par an).

1. Dans App Store Connect, crée l'app avec l'identifiant `com.courseaumarche.karty`.
2. Dans Codemagic, ajoute une clé API App Store Connect (Team settings, puis Integrations) et nomme-la `codemagic`.
3. Dans `codemagic.yaml`, remplace `A_REMPLACER` par l'Apple ID de l'app (un nombre affiché dans App Store Connect).
4. Lance la construction **iOS - TestFlight**. L'app arrive ensuite dans l'app TestFlight sur ton iPhone.

Sans compte Apple Developer, la version web ajoutée à l'écran d'accueil reste la façon de jouer sur iPhone.

## Changer l'identifiant de l'app

`com.courseaumarche.karty` est un identifiant provisoire. Pour le changer, modifie `capacitor.config.json` et `codemagic.yaml` avant la première publication sur les stores.
