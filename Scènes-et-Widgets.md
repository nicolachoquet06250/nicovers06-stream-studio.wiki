# Scènes et widgets

Une scène représente la composition complète envoyée à l’encodeur : sources visuelles, microphone, positions, dimensions et ordre de superposition.

## Gestion des scènes

- une scène principale est créée automatiquement si aucune donnée n’existe ;
- chaque scène possède un identifiant unique et un nom ;
- les scènes sont enregistrées dans les préférences privées de l’application ;
- la scène sélectionnée est restaurée après une recréation de l’interface ;
- il est impossible de supprimer la dernière scène restante.

## Catalogue des widgets

| Widget | Maximum par scène | Visuel |
|---|---:|---|
| Partage d’écran | 1 | oui |
| Caméra | 1 | oui |
| Chat | 1 | oui |
| Image | 10 | oui |
| Microphone | 1 | non |

Le menu **Ajouter un widget** affiche uniquement les types dont la limite n’est pas encore atteinte.

## Position et dimensions

Les cadres utilisent des coordonnées normalisées comprises entre `0` et `1`. Leur position reste donc proportionnelle lorsque la fenêtre ou l’appareil change de taille. Une taille minimale évite qu’un widget devienne impossible à sélectionner.

Pour déplacer un widget, faites glisser son cadre dans l’aperçu. Pour le redimensionner, utilisez sa poignée. Les limites de la scène empêchent le cadre de sortir de la composition 16:9.

## Garder le ratio

Le comportement dépend du widget :

- **Écran et caméra** : l’option verrouille le ratio du cadre pendant le redimensionnement. Le contenu remplit alors le cadre avec un rendu `crop/cover`, sans déformation. Si l’option est désactivée, l’étirement est autorisé.
- **Image** : le contenu est toujours rendu en `crop/cover` et n’est jamais déformé. L’option contrôle uniquement le ratio du cadre pendant son redimensionnement.

## Ordre de superposition

La liste du panneau latéral est ordonnée de l’avant vers l’arrière : le widget placé le plus haut apparaît devant les suivants. Faites glisser sa poignée pour modifier cet ordre.

Le microphone figure dans la liste mais ne crée aucun calque visuel. Les nouvelles images sont ajoutées devant les autres sources.

## Persistance des images

Une image sélectionnée est copiée dans le stockage interne de l’application. La scène ne conserve que son nom de fichier interne et son libellé d’affichage. Le remplacement ou la suppression du widget supprime l’ancien fichier associé lorsqu’il n’est plus utilisé.

## Voir aussi

- [Prise en main](Prise-en-main)
- [Caméra et flou d’arrière-plan](Caméra-et-flou-d'arrière-plan)
- [Architecture technique](Architecture-technique)
