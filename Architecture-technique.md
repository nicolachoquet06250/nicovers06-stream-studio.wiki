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

## Vue d’ensemble de la composition

```mermaid
flowchart LR
    UI["MainActivity<br/>scènes, permissions et contrôles"] --> SERVICE["StreamService<br/>cycle de vie et orchestration"]

    SCREEN["Écran ou application<br/>MediaProjection"] --> SCREEN_PIPE[ScreenOverlayPipeline]
    CAMERA["Caméra<br/>CameraX et ML Kit"] --> CAMERA_PIPE[CameraOverlayPipeline]
    CHAT["Chat<br/>aperçu, Twitch ou YouTube"] --> CHAT_RENDER[ChatOverlayRenderer]
    IMAGE["Images<br/>stockage interne"] --> IMAGE_RENDER[ImageOverlayRenderer]

    SERVICE --> SCREEN_PIPE
    SERVICE --> CAMERA_PIPE
    SERVICE --> CHAT_RENDER
    SERVICE --> IMAGE_RENDER

    SCREEN_PIPE --> SCREEN_FILTER["SurfaceFilterRender<br/>écran"]
    CAMERA_PIPE --> CAMERA_FILTER["SurfaceFilterRender<br/>caméra"]
    CHAT_RENDER --> CHAT_FILTER["SurfaceFilterRender<br/>chat"]
    IMAGE_RENDER --> IMAGE_FILTER["SurfaceFilterRender<br/>image"]

    SCREEN_FILTER --> GL["Composition OpenGL<br/>ordre avant vers arrière"]
    CAMERA_FILTER --> GL
    CHAT_FILTER --> GL
    IMAGE_FILTER --> GL

    MIC[MicrophoneSource] --> ENGINE["GenericStream / RootEncoder"]
    SILENT[SilenceAudioSource] --> ENGINE
    GL --> ENGINE
    ENGINE --> ENCODE["H.264 720p + AAC"]
    ENCODE --> DEST["Twitch, YouTube<br/>ou serveur RTMP(S)"]
```

Chaque source visuelle alimente un `SurfaceFilterRender`. Le service applique ensuite les transformations issues des rectangles normalisés et installe les filtres selon l’ordre avant-vers-arrière de la scène.

## De la prévisualisation au direct

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant A as MainActivity
    participant M as MediaProjection
    participant S as StreamService
    participant G as GenericStream
    participant P as Plateforme RTMP(S)

    U->>A: Choisir l’écran ou l’application
    A->>M: Ouvrir le sélecteur système
    M-->>A: Autorisation et source sélectionnée
    A->>S: ACTION_PREPARE_SCREEN + scène
    S->>G: Créer les filtres et attacher la TextureView
    G-->>A: Aperçu composé

    U->>A: Lancer le stream
    A->>S: ACTION_START + destination + scène
    S->>G: Configurer les sources audio et vidéo
    G->>P: Ouvrir la connexion RTMP(S)
    P-->>G: Connexion acceptée
    G-->>S: onConnectionSuccess
    S-->>A: Statut EN DIRECT

    U->>A: Arrêter le stream
    A->>S: ACTION_STOP
    S->>G: Arrêter et libérer les sources
    S-->>A: Statut PRÊT
```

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
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
