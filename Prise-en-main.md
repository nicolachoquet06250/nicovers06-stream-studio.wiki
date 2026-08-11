# Prise en main

Cette page décrit le parcours complet depuis l’ouverture de l’application jusqu’au lancement d’un stream.

## 1. Ouvrir le studio

Au lancement, l’application active le mode immersif et masque les barres d’état et de navigation lorsque le système l’autorise. Un glissement depuis le bord de l’écran peut les afficher temporairement.

Une scène principale est créée automatiquement lors du premier lancement. Les scènes suivantes sont enregistrées localement et restaurées à la prochaine ouverture.

## 2. Préparer la scène

Utilisez le sélecteur supérieur pour changer de scène. Vous pouvez ensuite :

- créer une nouvelle scène avec le bouton `+` ;
- supprimer la scène active avec le bouton `×` ;
- ajouter un widget depuis le menu **Ajouter un widget** ;
- désactiver temporairement un widget avec son interrupteur ou le retirer avec **Supprimer ce widget** ;
- déplacer ou redimensionner les cadres directement dans l’aperçu 16:9 ;
- réordonner les widgets avec leur poignée dans le panneau latéral.

Un widget supprimé disparaît de la scène et redevient disponible dans le menu d’ajout. L’application conserve toujours au moins une scène.

## 3. Configurer les sources

- **Partage d’écran** : activez le widget, sélectionnez l’écran ou l’application puis attendez que l’aperçu apparaisse dans la scène.
- **Caméra** : choisissez la caméra avant ou arrière et activez éventuellement le flou du décor.
- **Microphone** : activez-le pour diffuser le son capté ou désactivez-le pour envoyer une piste silencieuse.
- **Chat** : utilisez des messages de prévisualisation ou connectez le chat Twitch/YouTube.
- **Image** : importez un fichier depuis le sélecteur Android puis placez-le dans la composition.
- **Média** : importez une vidéo locale, choisissez la lecture en boucle si nécessaire et utilisez Lecture/Pause.
- **Widgets natifs** : configurez un minuteur, une forme, un arrière-plan, un bandeau, une alerte, un sondage/question ou un texte/lower third selon le besoin.

## 4. Choisir la destination

Trois modes sont proposés :

- **Twitch** : serveur prérempli avec `rtmp://live.twitch.tv/app` ;
- **YouTube** : serveur prérempli avec `rtmps://a.rtmps.youtube.com/live2` ;
- **Personnalisé** : saisissez l’URL RTMP ou RTMPS fournie par votre plateforme.

Collez ensuite la clé de stream dans le champ dédié. L’application concatène l’URL du serveur et la clé au moment du démarrage.

## 5. Lancer le stream

Avant le démarrage, l’application vérifie :

- qu’au moins une source visuelle est active ;
- que le partage d’écran a été préparé lorsqu’il est activé ;
- que l’URL commence par `rtmp://` ou `rtmps://` ;
- que la clé de stream n’est pas vide ;
- que les autorisations caméra et microphone nécessaires sont accordées.

Appuyez sur **Lancer le stream**. Le statut passe successivement par `CONNEXION…` puis `EN DIRECT` lorsque le serveur accepte la connexion. Le débit montant est affiché pendant la diffusion.

Les modifications structurelles de la scène sont verrouillées pendant le stream afin d’éviter une modification incohérente du pipeline actif. Les contrôles d’exécution du minuteur et des alertes, ainsi que Lecture/Pause du widget Média, restent disponibles pendant le direct.

## 6. Arrêter le stream

Appuyez sur **Arrêter le stream**. La capture, l’encodage et la notification de premier plan sont arrêtés. Une nouvelle autorisation de partage d’écran peut être nécessaire avant la diffusion suivante.

## Voir aussi

- [Scènes et widgets](Scènes-et-Widgets)
- [Widget Média](Widget-Média)
- [Partage d’écran](Partage-d'écran)
- [Diffusion RTMP](Diffusion-RTMP)
- [Dépannage](Dépannage)
