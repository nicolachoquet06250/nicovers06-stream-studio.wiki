# Partage d’écran

Le widget de partage d’écran utilise l’API Android `MediaProjection`. La source sélectionnée est affichée immédiatement dans le cadre **ÉCRAN** de la scène avant le lancement du stream.

## Sélectionner une source

1. Activez le widget **Partage d’écran**.
2. Appuyez sur **Choisir l’écran ou l’application**.
3. Validez la source dans le sélecteur système Android.
4. Attendez le statut **Aperçu actif dans la scène · prêt à diffuser**.
5. Vérifiez visuellement le contenu dans le cadre ÉCRAN.

La même session de capture alimente l’aperçu puis le stream. L’application ne redemande donc pas l’autorisation entre ces deux étapes tant que la session reste valide.

## Écran complet ou application unique

| Version Android | Choix disponible |
|---|---|
| Android 7 à 13 | écran complet uniquement |
| Android 14 et plus | écran complet ou application unique, selon le sélecteur système |

Samsung et les autres fabricants peuvent personnaliser le sélecteur. En particulier, le mode DeX ou la version de One UI peut modifier les choix proposés sans que l’application puisse les forcer.

## Modifier la source

Lorsque l’aperçu est prêt et que le stream est arrêté, le bouton devient **Modifier la source partagée**. Une nouvelle sélection remplace la session précédente.

La source ne peut pas être modifiée pendant une diffusion active. Après l’arrêt de la capture ou du stream, Android peut exiger une nouvelle autorisation.

## Contenus protégés

Certaines applications bloquent volontairement la capture vidéo avec les mécanismes de sécurité Android. Leur contenu peut apparaître noir dans l’aperçu et le stream. Nicovers06 Stream Studio ne contourne pas cette protection.

## En cas d’écran noir

1. Vérifiez que le statut indique que l’aperçu est prêt.
2. Revenez dans le sélecteur et choisissez à nouveau la source.
3. Testez avec l’écran d’accueil ou une application non protégée.
4. Vérifiez que l’application n’a pas été fermée par l’optimisation de batterie.
5. Arrêtez puis relancez le stream si la session Android a été révoquée.

## Voir aussi

- [Compatibilité Android et DeX](Compatibilite-Android-et-DeX)
- [Diffusion RTMP](Diffusion-RTMP)
- [Dépannage](Depannage)
