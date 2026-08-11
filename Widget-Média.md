# Widget Média

Le widget **Média** lit une vidéo locale directement dans la scène avec les API Android natives. Il utilise `MediaPlayer`, une surface OpenGL et le pipeline audio RootEncoder ; aucun HTML et aucune WebView ne sont impliqués.

Une seule instance peut être ajoutée par scène.

## Importer une vidéo

1. Choisissez **Média** dans **Ajouter un widget**.
2. Sélectionnez une vidéo avec le sélecteur Android.
3. Attendez le message confirmant l’import.
4. Vérifiez l’image et le son dans l’aperçu.

Le fichier est copié dans le stockage privé `scene_media`. Sa taille ne peut pas dépasser 512 Mio. Le format réellement lisible dépend des conteneurs et codecs vidéo/audio pris en charge par l’appareil : une extension `.mp4` ne garantit pas à elle seule la compatibilité.

Lors du remplacement ou de la suppression du widget, l’ancien fichier interne est supprimé lorsqu’il n’est plus utilisé.

## Cadre, ratio et orientation

Après l’import, l’application lit les métadonnées de dimensions et de rotation :

- la hauteur actuelle du cadre est conservée ;
- la largeur est adaptée au ratio d’affichage de la vidéo ;
- une rotation de 90° ou 270° échange correctement largeur et hauteur ;
- l’image n’est pas retournée ni affichée à l’envers par le filtre de cadrage.

Le contenu du média est toujours rendu en `crop/cover` pour remplir le cadre sans déformation. Si **Garder le ratio** est activé, le ratio du cadre est verrouillé pendant le redimensionnement. Si l’option est désactivée, le cadre peut prendre une forme libre mais la vidéo reste croppée, jamais étirée.

## Lecture, pause et boucle

- **Lecture** reprend la vidéo depuis sa position actuelle ;
- **Pause** fige la lecture à la position actuelle ;
- **Lecture en boucle** redémarre la vidéo lorsqu’elle atteint sa fin.

Lecture et Pause restent disponibles pendant un direct. Elles pilotent ensemble l’image et la piste audio injectée dans le stream.

## Routage du son

### En aperçu

Le son utilise la sortie multimédia normale de l’appareil : haut-parleurs, casque, Bluetooth ou sortie DeX selon la configuration Android.

### Pendant le stream

La sortie locale du lecteur est rendue muette pour éviter l’écho. La piste audio du fichier est décodée séparément, convertie en PCM stéréo 44,1 kHz puis mélangée :

- avec le microphone lorsqu’il est actif ;
- avec une source silencieuse lorsque le microphone est désactivé.

Le résultat est encodé dans l’unique piste AAC du stream. Une pause retire temporairement le son du média sans interrompre le microphone ; la reprise repart depuis la position courante de la vidéo.

Si l’appareil peut lire l’image mais ne peut pas décoder la piste audio pour RootEncoder, le stream continue avec le microphone ou la piste silencieuse et affiche un avertissement.

## Compatibilité recommandée

Pour maximiser la compatibilité entre appareils Android, utilisez de préférence un fichier MP4 avec vidéo H.264/AVC et audio AAC. Si un fichier téléchargé ou réencapsulé ne peut pas être préparé, réencodez-le avec ces codecs puis importez le nouveau fichier.

## Voir aussi

- [Scènes et widgets](Scènes-et-Widgets)
- [Diffusion RTMP](Diffusion-RTMP)
- [Dépannage](Dépannage)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
