# Architecture technique

Nicovers06 Stream Studio est une application Android native écrite en Kotlin. L’interface utilise les Views XML et View Binding ; Jetpack Compose n’est pas utilisé.

## Modules principaux

| Package | Responsabilité |
|---|---|
| `fr.nicovers06.streamstudio` | activité principale, permissions et interaction utilisateur |
| `data` | persistance des scènes et stockage interne des images |
| `model` | scènes, widgets, rectangles normalisés et sérialisation JSON |
| `platform` | capacités conditionnelles selon la version Android |
| `stream` | service, encodeur, composition OpenGL et pipelines de sources |
| `stream.chat` | clients Twitch IRC et YouTube Live Chat |
| `ui` | cadre 16:9, bounds interactifs et layout responsive |

La source de vérité se trouve sous `app/src`. Le dossier `src` à la racine est un miroir historique qui n’est pas inclus comme module Gradle actif.

## Pipeline vidéo

```text
Fond noir → Composition OpenGL RootEncoder
        ├── Écran/application → MediaProjection → ScreenOverlayPipeline
        ├── Caméra → CameraX → segmentation/flou → CameraOverlayPipeline
        ├── Chat → ChatOverlayRenderer
        └── Images → ImageOverlayRenderer
        ↓
H.264 1280×720 à 30 FPS
        ↓
RTMP ou RTMPS
```

Chaque source visuelle alimente un `SurfaceFilterRender`. Le service applique ensuite les transformations issues des rectangles normalisés et installe les filtres selon l’ordre avant-vers-arrière de la scène.

## Audio

Le moteur utilise `MicrophoneSource` lorsque le microphone est actif et `SilenceAudioSource` dans le cas contraire. L’encodeur conserve ainsi une piste AAC cohérente dans les deux modes.

## Cycle de vie

`MainActivity` se lie à `StreamService` pour l’aperçu et lui transmet les modifications de scène. La diffusion et la capture d’écran vivent dans un service de premier plan afin de continuer lorsque l’Activity perd temporairement le focus.

Les protections de cycle de vie empêchent :

- une ancienne Activity de détacher l’aperçu d’une nouvelle instance ;
- un callback OpenGL périmé de modifier une nouvelle génération de surfaces ;
- un renderer de publier un Canvas sur une Surface déjà libérée ;
- l’accumulation de callbacks de layout pendant les redimensionnements rapides.

## Persistance

Les scènes sont sérialisées en JSON dans les `SharedPreferences` privées `studio_scenes`. Les images sont copiées sous le répertoire interne `scene_images`. Les champs historiques, comme `screenEnabled`, disposent d’un fallback de lecture.

La clé de stream et les jetons OAuth ne font jamais partie du JSON de scène.

## Dépendances structurantes

| Bibliothèque | Rôle |
|---|---|
| AndroidX Core | compatibilité des API Android et mode immersif |
| AndroidX Lifecycle Service | service de diffusion lié au cycle de vie |
| CameraX | capture caméra |
| ML Kit Selfie Segmentation | détourage du sujet |
| RootEncoder | aperçu, composition OpenGL et RTMP/RTMPS |
| OkHttp | Twitch WebSocket et appels YouTube |

## Voir aussi

- [Compilation et releases](Compilation-et-releases)
- [Contribution](Contribution)
- [Sécurité et confidentialité](Securite-et-confidentialite)

