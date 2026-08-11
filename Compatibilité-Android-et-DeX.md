# Compatibilité Android et DeX

L’application prend en charge Android 7.0 et les versions suivantes. Elle cible Android 16/API 36 et applique des fallbacks conditionnels pour les anciennes API.

## Matrice des capacités

| Capacité | Version minimale |
|---|---|
| Application | Android 7.0, API 24 |
| Canaux de notification | Android 8.0, API 26 |
| Type de service MediaProjection | Android 10, API 29 |
| Types de service caméra/microphone | Android 11, API 30 |
| Permission de notification | Android 13, API 33 |
| Partage d’une application unique | Android 14, API 34 |

Sur Android 7 à 13, le sélecteur de capture propose uniquement l’écran complet. Cette limitation vient de l’API Android et ne peut pas être remplacée par une option interne à l’application.

## Téléphones, tablettes et pliables

La mise en page s’adapte progressivement à la largeur disponible :

- panneaux côte à côte sur une grande largeur ;
- réduction progressive des espacements et des panneaux ;
- empilement vertical en portrait ou dans une fenêtre étroite ;
- scène 16:9 conservée quelle que soit la forme de la fenêtre.

Les coordonnées normalisées des widgets permettent de conserver leur position lors d’une rotation ou d’un redimensionnement.

## Samsung DeX

L’application est déclarée redimensionnable et peut fonctionner dans une fenêtre DeX. Les redimensionnements rapides sont protégés contre les callbacks tardifs de surfaces et les changements de propriétaire de l’aperçu.

Le mode immersif tente de masquer les barres d’état et de navigation. En mode fenêtré, DeX peut conserver une barre de titre ou des contrôles appartenant au système. L’application respecte alors les insets signalés et ne place pas ses contrôles interactifs sous ces zones.

## Mode immersif

Les barres système sont masquées :

- au lancement ;
- lorsque la fenêtre reprend le focus ;
- après un changement de configuration.

Un geste depuis un bord peut les afficher temporairement. Les découpes physiques, les barres encore visibles et le clavier virtuel sont pris en compte dans les marges de sécurité.

## Différences liées aux fabricants

Samsung, Google et les autres fabricants peuvent personnaliser :

- le sélecteur MediaProjection ;
- la disponibilité du partage d’application ;
- la gestion du mode multifenêtre ;
- les optimisations de batterie ;
- les profils caméra et H.264 ;
- les conteneurs et codecs vidéo/audio lisibles par le widget Média.

Un test sur appareil réel reste indispensable, particulièrement pour DeX, le flou du décor, l’encodage matériel et la lecture des médias locaux. En aperçu, le son du média suit la sortie multimédia choisie par Android, y compris un casque, le Bluetooth ou la sortie DeX.

## Voir aussi

- [Partage d’écran](Partage-d'écran)
- [Caméra et flou d’arrière-plan](Caméra-et-flou-d'arrière-plan)
- [Widget Média](Widget-Média)
- [Dépannage](Dépannage)
