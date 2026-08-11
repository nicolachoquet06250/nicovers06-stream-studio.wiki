# Installation

Nicovers06 Stream Studio fonctionne sur Android 7.0 ou une version plus récente. L’application n’est pas destinée à iOS, Windows, macOS ou Linux.

## Prérequis

- Android 7.0 minimum, API 24 ;
- espace libre suffisant pour l’APK, les images et les vidéos importées ;
- caméra et microphone facultatifs, selon les widgets utilisés ;
- connexion Internet pour la diffusion RTMP/RTMPS et le chat en direct.

## Installer depuis une release GitHub

1. Ouvrez la page [Releases du projet](https://github.com/nicolachoquet06250/nicovers06-stream-studio/releases).
2. Sélectionnez la dernière version publiée.
3. Téléchargez `app-production.apk` pour une installation normale ou `app-debug.apk` pour le diagnostic.
4. Ouvrez le fichier téléchargé sur l’appareil Android.
5. Si Android le demande, autorisez temporairement l’installation d’applications provenant de cette source.
6. Confirmez l’installation puis désactivez cette autorisation si vous n’en avez plus besoin.

La version de production est signée pendant le workflow GitHub Actions. Android refusera une mise à jour si l’APK installé précédemment a été signé avec une autre clé ; dans ce cas, sauvegardez ce qui doit l’être puis désinstallez l’ancienne application avant de réessayer.

## Autorisations Android

L’application demande uniquement les autorisations nécessaires aux fonctionnalités activées :

| Autorisation | Utilisation |
|---|---|
| Caméra | aperçu et composition du widget caméra |
| Microphone | piste audio réelle du stream |
| Capture d’écran | aperçu et diffusion de l’écran ou de l’application sélectionnée |
| Notifications | notification du service de diffusion sur Android 13 et plus |

Le refus de la caméra désactive son widget. Le refus du microphone empêche le démarrage si ce dernier est activé. Lorsque le microphone est désactivé dans la scène, une piste AAC silencieuse est utilisée et l’autorisation microphone n’est pas nécessaire.

## Mettre à jour l’application

Installez le nouvel APK signé par-dessus la version existante. Les scènes sont conservées dans les données locales de l’application. Une désinstallation efface normalement ces données ainsi que les images et vidéos importées.

## Vérifier la version

La version publiée correspond au contenu du fichier `version` à la racine du dépôt et au tag GitHub associé. Cette page documente la version **0.9.0**.

## Voir aussi

- [Prise en main](Prise-en-main)
- [Compatibilité Android et DeX](Compatibilité-Android-et-DeX)
- [Compilation et releases](Compilation-et-releases)
