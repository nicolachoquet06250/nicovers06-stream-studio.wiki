# Sécurité et confidentialité

Nicovers06 Stream Studio traite des données sensibles nécessaires à la diffusion. Le principe principal est de ne conserver aucun secret de streaming ou d’authentification après la session.

## Clé de stream

La clé de stream :

- est saisie dans un champ protégé ;
- reste uniquement en mémoire ;
- n’est pas enregistrée dans les préférences ;
- n’est pas ajoutée au JSON des scènes ;
- ne doit jamais être écrite dans les logs ou un rapport de crash.

L’URL complète utilisée par RootEncoder contient la clé. Les callbacks de connexion évitent donc de la journaliser et nettoient les messages d’erreur susceptibles de contenir une URL RTMP.

## Jetons Twitch et YouTube

Les jetons OAuth du chat restent uniquement en mémoire. Aucun client secret OAuth n’est intégré à l’APK. La version actuelle ne fournit pas de flux OAuth interne : l’utilisateur doit obtenir son jeton séparément.

Ne partagez jamais ces jetons dans une issue, une capture d’écran, un fichier de configuration ou un logcat public.

## Données enregistrées localement

L’application conserve :

- les noms et configurations de scènes ;
- les positions, tailles et options des widgets ;
- les messages de chat de prévisualisation ;
- les images importées dans le stockage interne de l’application ;
- les vidéos importées pour le widget Média, ainsi que leur état de lecture, de boucle et de cadrage.

Ces données ne contiennent ni clé de stream ni jeton OAuth. Une désinstallation supprime normalement les données locales, sous réserve des mécanismes de sauvegarde/restauration configurés par Android et l’appareil.

## Permissions

- La caméra est utilisée uniquement lorsque son widget est actif.
- Le microphone est utilisé uniquement lorsqu’il est actif dans la scène.
- MediaProjection capture uniquement la source validée dans le sélecteur système.
- La notification maintient visible le service de premier plan exigé par Android.

L’application ne tente pas de contourner les contenus protégés contre la capture.

Le son du widget Média est décodé depuis le fichier explicitement sélectionné. L’application ne capture pas globalement le son des autres applications ou du système.

## Réseau

RTMPS est préférable lorsqu’une plateforme le propose. RTMP non chiffré reste accepté pour les serveurs qui l’imposent. Les chats Twitch et YouTube utilisent respectivement un WebSocket TLS et des appels HTTPS.

## Bonnes pratiques pour contribuer

- ne commitez jamais de keystore, token, clé RTMP ou fichier `local.properties` ;
- utilisez les secrets GitHub Actions pour la signature ;
- masquez les endpoints complets dans les erreurs ;
- ne copiez pas d’Intent MediaProjection dans les logs ;
- vérifiez le diff avant chaque commit.

## Voir aussi

- [Chat en direct](Chat-en-direct)
- [Diffusion RTMP](Diffusion-RTMP)
- [Widget Média](Widget-Média)
- [Compilation et releases](Compilation-et-releases)
