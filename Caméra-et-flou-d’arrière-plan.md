# Caméra et flou d’arrière-plan

Le widget caméra utilise CameraX pour capturer la caméra avant ou arrière et l’intégrer à la composition vidéo.

## Activer la caméra

1. Ajoutez ou activez le widget **Caméra**.
2. Accordez l’autorisation caméra lorsqu’Android la demande.
3. Choisissez **Avant** ou **Arrière**.
4. Positionnez et redimensionnez le cadre dans la scène.

Si l’autorisation est refusée, l’application désactive le widget caméra afin de conserver une scène fonctionnelle.

## Orientation de l’image

L’orientation est recalculée selon le capteur, la caméra sélectionnée et la rotation réelle de l’appareil. L’image suit donc les rotations en portrait, paysage et à 180 degrés sans modifier arbitrairement le ratio du cadre.

La caméra avant peut être affichée comme un miroir dans l’aperçu selon le comportement du pipeline CameraX. Le flux composé conserve l’orientation calculée pour la scène.

## Flou du décor

L’option **Flouter le fond en temps réel** active le traitement suivant :

1. analyse de l’image CameraX ;
2. segmentation du sujet avec ML Kit Selfie Segmentation ;
3. création d’une version floutée de l’image ;
4. mélange du sujet net et du décor flouté à l’aide du masque ;
5. écriture du résultat dans la surface du widget caméra.

Le flux modifié est utilisé à la fois dans l’aperçu et dans la diffusion. La caméra brute n’est pas envoyée à la place du rendu traité.

## Performances et fallback

Le traitement conserve uniquement la dernière image disponible afin d’éviter l’accumulation de retard. Sur un appareil ancien ou peu puissant, le flou peut réduire la fluidité ou être indisponible. Dans ce cas, le pipeline tente de poursuivre avec l’image caméra non floutée au lieu d’arrêter le stream.

Pour améliorer les performances :

- désactivez le flou ;
- fermez les applications lourdes en arrière-plan ;
- évitez le mode économie d’énergie ;
- testez la caméra arrière si la caméra avant est limitée par le matériel.

## Garder le ratio

Lorsque l’option est activée, le cadre conserve son ratio pendant le redimensionnement et l’image est rognée en `crop/cover` pour le remplir sans déformation. Lorsqu’elle est désactivée, le cadre peut être redimensionné librement.

## Voir aussi

- [Scènes et widgets](Scenes-et-widgets)
- [Compatibilité Android et DeX](Compatibilite-Android-et-DeX)
- [Dépannage](Depannage)

