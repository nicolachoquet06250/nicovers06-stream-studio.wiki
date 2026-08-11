# Dépannage

## Le choix d’une application n’apparaît pas

Le partage d’une application unique nécessite Android 14/API 34 ou plus. Android 7 à 13 proposent uniquement l’écran complet. Le fabricant et One UI peuvent également modifier le sélecteur affiché.

## L’aperçu du partage d’écran reste noir

- sélectionnez à nouveau la source ;
- testez avec l’écran d’accueil ou une application non protégée ;
- vérifiez que le statut indique que l’aperçu est prêt ;
- désactivez temporairement l’optimisation de batterie pour l’application ;
- rappelez-vous que les contenus protégés peuvent volontairement apparaître noirs.

## Le stream demande de sélectionner à nouveau l’écran

Une autorisation MediaProjection est liée à une session Android. Après l’arrêt de la capture, du stream ou une révocation système, l’application doit ouvrir à nouveau le sélecteur.

## La caméra ne s’affiche pas

- vérifiez l’autorisation caméra dans les paramètres Android ;
- désactivez puis réactivez le widget ;
- testez la caméra avant et la caméra arrière ;
- fermez les autres applications utilisant la caméra ;
- redémarrez l’application si CameraX n’a plus accès au capteur.

## « Autorisation caméra manquante » apparaît alors que la caméra fonctionne

Ce faux avertissement au démarrage a été corrigé dans la version 0.7.6. Utilisez la version 0.7.6 ou plus récente. Dans la version actuelle, l’Activity attend le résultat de la permission avant de demander au service d’ouvrir la caméra.

Si le message persiste en 0.9.0, vérifiez l’autorisation dans les paramètres Android puis joignez un logcat au rapport.

## La caméra est tournée ou à l’envers

La version 0.6.2 tient compte des rotations à 90° et 180°. Si le problème persiste, notez le modèle exact, la version Android, la version One UI, la caméra utilisée et l’orientation physique avant d’ouvrir un rapport.

## Le flou du décor ne fonctionne pas

ML Kit ou le traitement de bitmap peut être indisponible ou trop coûteux sur certains appareils. Désactivez le flou pour vérifier que la caméra brute fonctionne. Le pipeline doit continuer sans flou lorsqu’un fallback est possible.

## L’application se ferme pendant un redimensionnement

Les protections introduites à partir de la version 0.6.1 invalident les anciennes surfaces et les callbacks tardifs. Vérifiez que vous utilisez au moins la version 0.6.1, puis reproduisez le problème en notant si la caméra, le flou ou le partage d’écran étaient actifs.

## Les barres Android recouvrent l’interface

La version 0.6.2 active le mode immersif et applique les insets de sécurité. En fenêtre DeX, la barre de titre peut rester imposée par le système ; l’application doit réduire sa zone utile au lieu de passer dessous.

## Le média est importé mais ne peut pas être préparé

- vérifiez que le fichier est une vidéo locale lisible et ne dépasse pas 512 Mio ;
- testez sa lecture dans une application vidéo Android sur le même appareil ;
- rappelez-vous que l’extension `.mp4` ne garantit pas la présence de codecs compatibles ;
- réencodez de préférence la vidéo en MP4 avec vidéo H.264/AVC et audio AAC ;
- supprimez le widget, ajoutez-le à nouveau puis réimportez le fichier.

La préparation et la détection des métadonnées ont été renforcées à partir de la version 0.7.1.

## La vidéo du widget Média est tournée ou à l’envers

La rotation déclarée dans les métadonnées est prise en compte depuis la version 0.7.4. Vérifiez que vous utilisez une version récente, puis testez le fichier dans les deux orientations de l’appareil. Si le défaut persiste, indiquez le codec, les dimensions et la rotation du fichier.

## La vidéo se déforme lorsque « Garder le ratio » est désactivé

Depuis la version 0.7.3, l’image du média est toujours croppée en `cover` et ne doit jamais être étirée. Désactiver **Garder le ratio** libère uniquement le ratio du cadre. Mettez l’application à jour si la vidéo se déforme encore.

## Le widget Média n’a pas de son

- en aperçu, vérifiez le volume multimédia Android et la sortie active — haut-parleur, casque, Bluetooth ou DeX ;
- pendant le stream, le son local est volontairement coupé et la piste du fichier est mélangée dans l’AAC du direct ;
- vérifiez que le fichier contient bien une piste audio lisible ;
- essayez un MP4 H.264 avec audio AAC si un avertissement de décodage apparaît.

Le routage aperçu/stream est disponible depuis la version 0.7.5. Si le décodage audio échoue, le direct continue avec le microphone ou une piste silencieuse.

## La connexion RTMP échoue

- vérifiez que l’URL commence par `rtmp://` ou `rtmps://` ;
- recopiez la clé depuis le tableau de bord de la plateforme ;
- vérifiez qu’aucun espace n’a été ajouté ;
- testez le serveur recommandé par la plateforme ;
- vérifiez le réseau, le VPN et les restrictions de pare-feu ;
- régénérez la clé si elle a pu être exposée.

## Le chat Twitch ne se connecte pas

- vérifiez le nom de la chaîne ;
- commencez par le mode anonyme sans jeton ;
- en mode authentifié, utilisez le login du propriétaire du jeton ;
- vérifiez que le jeton possède le scope `chat:read`.

## Le chat YouTube reste vide

- vérifiez que la vidéo est réellement en direct ;
- vérifiez l’ID ou l’URL de la vidéo ;
- utilisez un jeton avec `youtube.readonly` ou `youtube.force-ssl` ;
- vérifiez que le live possède un chat actif.

## Collecter un logcat

```bash
adb logcat -c
adb logcat | grep -i "streamstudio\|AndroidRuntime"
```

Reproduisez le problème puis interrompez la commande. Avant de partager le fichier, supprimez toute clé, tout token, toute URL RTMP complète et toute donnée personnelle.

## Voir aussi

- [Compatibilité Android et DeX](Compatibilité-Android-et-DeX)
- [Widget Média](Widget-Média)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
- [Contribution](Contribution)
