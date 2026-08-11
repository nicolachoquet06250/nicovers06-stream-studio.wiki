# Diffusion RTMP

Nicovers06 Stream Studio encode la scène en H.264/AAC puis l’envoie vers une URL RTMP ou RTMPS.

## Destinations proposées

| Plateforme | Serveur prérempli |
|---|---|
| Twitch | `rtmp://live.twitch.tv/app` |
| YouTube | `rtmps://a.rtmps.youtube.com/live2` |
| Personnalisé | URL à saisir |

L’URL fournie par le tableau de bord de la plateforme reste toujours la référence, car elle peut varier selon le compte, la région ou l’infrastructure utilisée.

## Paramètres d’encodage

| Paramètre | Valeur |
|---|---|
| Résolution | 1280 × 720 |
| Fréquence | 30 FPS |
| Codec vidéo | H.264 |
| Débit vidéo | 4 500 000 bit/s |
| Intervalle d’image clé | 2 secondes |
| Codec audio | AAC stéréo |
| Fréquence audio | 44 100 Hz |
| Débit audio | 128 000 bit/s |

Ces paramètres sont fixes dans la version 0.9.0. Il n’existe pas encore de profils 480p, 1080p ou de débit adaptatif.

## Préparer la connexion

1. Choisissez la plateforme.
2. Vérifiez ou saisissez l’URL du serveur.
3. Collez la clé de stream.
4. Préparez le partage d’écran s’il est actif.
5. Vérifiez les widgets et le chat.
6. Appuyez sur **Lancer le stream**.

L’URL doit commencer par `rtmp://` ou `rtmps://`. La clé ne doit pas être vide.

## Audio

Lorsque le microphone est actif, le pipeline utilise la source audio du microphone avec suppression du bruit et annulation d’écho lorsque le matériel le permet.

Lorsque le microphone est désactivé, une vraie piste AAC silencieuse est envoyée. Cette stratégie évite les incompatibilités de certains serveurs qui attendent toujours une piste audio.

Lorsqu’un widget Média est en lecture, sa piste est décodée, convertie en PCM stéréo 44,1 kHz puis mélangée au microphone ou à la piste silencieuse avant l’encodage AAC. La sortie locale du lecteur est coupée pendant le direct afin d’éviter l’écho. Lecture et Pause restent disponibles pendant le stream et n’interrompent pas le microphone.

Si la piste audio du fichier ne peut pas être décodée sur l’appareil, un avertissement est affiché et le stream continue avec le microphone ou le silence.

## États de diffusion

- `PRÊT` : aucune diffusion active ;
- `CONNEXION…` : initialisation et connexion au serveur ;
- `EN DIRECT` : serveur connecté et flux actif ;
- `ERREUR…` : échec de préparation, de permission ou de connexion.

Le débit montant est affiché en Mbit/s pendant le direct.

## Arrêt et notification

La diffusion fonctionne dans un service Android de premier plan. Une notification persistante permet de revenir dans l’application ou d’arrêter le service. L’arrêt libère les sources caméra, microphone et capture d’écran ainsi que les surfaces de composition.

## Voir aussi

- [Prise en main](Prise-en-main)
- [Partage d’écran](Partage-d'écran)
- [Widget Média](Widget-Média)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
- [Dépannage](Dépannage)
