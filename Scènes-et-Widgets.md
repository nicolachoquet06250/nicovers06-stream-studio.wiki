# Scènes et widgets

Une scène représente la composition complète envoyée à l’encodeur : sources visuelles, microphone, positions, dimensions, réglages et ordre de superposition.

## Gestion des scènes

- une scène principale est créée automatiquement si aucune donnée n’existe ;
- chaque scène possède un identifiant unique et un nom ;
- les scènes sont enregistrées dans les préférences privées de l’application ;
- la scène sélectionnée est restaurée après une recréation de l’interface ;
- il est impossible de supprimer la dernière scène restante.

## Catalogue des widgets

Tous les widgets sont natifs Android : aucun HTML et aucune WebView ne sont utilisés.

| Widget | Maximum par scène | Visuel | Fonction principale |
|---|---:|:---:|---|
| Partage d’écran | 1 | oui | écran complet ou application via MediaProjection |
| Caméra | 1 | oui | caméra avant/arrière et flou du décor |
| Chat | 1 | oui | aperçu, Twitch IRC ou YouTube Live Chat |
| Image | 10 | oui | image locale toujours rendue en `crop/cover` |
| Minuteur | 1 | oui | compte à rebours ou chronomètre |
| Forme | 10 | oui | rectangle, ellipse ou ligne |
| Arrière-plan | 1 | oui | couleur unie ou dégradé, toujours au fond |
| Bandeau défilant | 2 | oui | texte, couleurs et vitesse configurables |
| Média | 1 | oui | vidéo locale, boucle, Lecture/Pause et audio |
| Alerte | illimité | oui | animation déclenchable depuis l’éditeur |
| Sondage / Question | 1 | oui | réponses et résultats manuels |
| Texte / Lower third | illimité | oui | texte libre ou cartouche de présentation |
| Microphone | 1 | non | source audio du direct |

Le menu **Ajouter un widget** affiche uniquement les types dont la limite n’est pas atteinte. Pour les types illimités, aucune limite applicative n’est imposée ; les performances de l’appareil restent la limite pratique.

## Activer, désactiver ou supprimer

L’interrupteur active ou désactive temporairement un widget sans perdre sa configuration. Le bouton **Supprimer ce widget** le retire réellement de la scène et le rend de nouveau disponible dans le menu d’ajout.

Cette distinction s’applique aussi aux quatre widgets historiques : partage d’écran, caméra, chat et microphone. La présence du widget est enregistrée séparément de son état activé afin que les scènes existantes restent compatibles.

La structure de la scène ne peut pas être modifiée pendant un stream. Les actions prévues pour le direct restent utilisables : démarrage/pause/réinitialisation du minuteur, déclenchement d’une alerte et Lecture/Pause du média.

## Position et dimensions

Les cadres utilisent des coordonnées normalisées comprises entre `0` et `1`. Leur position reste proportionnelle lorsque la fenêtre, l’orientation de l’appareil ou une fenêtre Samsung DeX change de taille. Une taille minimale évite qu’un widget devienne impossible à sélectionner.

Pour déplacer un widget, faites glisser son cadre dans l’aperçu. Pour le redimensionner, utilisez sa poignée. Les limites de la scène empêchent le cadre de sortir de la composition 16:9.

## Garder le ratio

Le comportement dépend du widget :

- **Écran et caméra** : l’option verrouille le ratio du cadre pendant le redimensionnement. Le contenu remplit alors le cadre en `crop/cover`, sans déformation. Si l’option est désactivée, l’étirement est autorisé.
- **Image et média** : le contenu est toujours rendu en `crop/cover`, que l’option soit cochée ou non. L’option contrôle uniquement le verrouillage du ratio du cadre.
- **Média à l’import** : la hauteur actuelle du cadre est conservée et sa largeur est adaptée au ratio d’affichage de la vidéo, rotation incluse.

## Ordre de superposition

La liste du panneau latéral est ordonnée de l’avant vers l’arrière : le widget placé le plus haut apparaît devant les suivants. Faites glisser sa poignée pour modifier cet ordre.

Le microphone figure dans la liste mais ne crée aucun calque visuel. Les nouvelles images et instances sont ajoutées devant les autres sources. L’arrière-plan constitue l’unique exception : il ne peut pas être déplacé et reste systématiquement le dernier élément de l’ordre, donc sous tous les autres calques dans l’aperçu comme dans le stream.

## Persistance des fichiers

Les images et vidéos sélectionnées sont copiées dans le stockage interne de l’application, respectivement dans `scene_images` et `scene_media`. La scène conserve le nom de fichier interne et les réglages nécessaires au rendu.

Le remplacement ou la suppression d’un widget Image ou Média supprime son ancien fichier lorsqu’il n’est plus utilisé. Une vidéo importée est limitée à 512 Mio.

## Voir aussi

- [Prise en main](Prise-en-main)
- [Widget Média](Widget-Média)
- [Caméra et flou d’arrière-plan](Caméra-et-flou-d'arrière-plan)
- [Architecture technique](Architecture-technique)
