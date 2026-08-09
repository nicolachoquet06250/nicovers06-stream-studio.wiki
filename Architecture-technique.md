# Architecture technique

Nicovers06 Stream Studio est une application Android native Ã©crite en Kotlin. Lâ€™interface utilise les Views XML et View Binding ; Jetpack Compose nâ€™est pas utilisÃ©.

## Modules principaux

| Package | ResponsabilitÃ© |
|---|---|
| `fr.nicovers06.streamstudio` | activitÃ© principale, permissions et interaction utilisateur |
| `data` | persistance des scÃ¨nes et stockage interne des images |
| `model` | scÃ¨nes, widgets, rectangles normalisÃ©s et sÃ©rialisation JSON |
| `platform` | capacitÃ©s conditionnelles selon la version Android |
| `stream` | service, encodeur, composition OpenGL et pipelines de sources |
| `stream.chat` | clients Twitch IRC et YouTube Live Chat |
| `ui` | cadre 16:9, bounds interactifs et layout responsive |

La source de vÃ©ritÃ© se trouve sous `app/src`. Le dossier `src` Ã  la racine est un miroir historique qui nâ€™est pas inclus comme module Gradle actif.

## Vue dâ€™ensemble de la composition

```mermaid
flowchart LR
    UI["MainActivity<br/>scÃ¨nes, permissions et contrÃ´les"] --> SERVICE["StreamService<br/>cycle de vie et orchestration"]

    SCREEN["Ã‰cran ou application<br/>MediaProjection"] --> SCREEN_PIPE[ScreenOverlayPipeline]
    CAMERA["CamÃ©ra<br/>CameraX et ML Kit"] --> CAMERA_PIPE[CameraOverlayPipeline]
    CHAT["Chat<br/>aperÃ§u, Twitch ou YouTube"] --> CHAT_RENDER[ChatOverlayRenderer]
    IMAGE["Images<br/>stockage interne"] --> IMAGE_RENDER[ImageOverlayRenderer]

    SERVICE --> SCREEN_PIPE
    SERVICE --> CAMERA_PIPE
    SERVICE --> CHAT_RENDER
    SERVICE --> IMAGE_RENDER

    SCREEN_PIPE --> SCREEN_FILTER["SurfaceFilterRender<br/>Ã©cran"]
    CAMERA_PIPE --> CAMERA_FILTER["SurfaceFilterRender<br/>camÃ©ra"]
    CHAT_RENDER --> CHAT_FILTER["SurfaceFilterRender<br/>chat"]
    IMAGE_RENDER --> IMAGE_FILTER["SurfaceFilterRender<br/>image"]

    SCREEN_FILTER --> GL["Composition OpenGL<br/>ordre avant vers arriÃ¨re"]
    CAMERA_FILTER --> GL
    CHAT_FILTER --> GL
    IMAGE_FILTER --> GL

    MIC[MicrophoneSource] --> ENGINE["GenericStream / RootEncoder"]
    SILENT[SilenceAudioSource] --> ENGINE
    GL --> ENGINE
    ENGINE --> ENCODE["H.264 720p + AAC"]
    ENCODE --> DEST["Twitch, YouTube<br/>ou serveur RTMP(S)"]
```

Chaque source visuelle alimente un `SurfaceFilterRender`. Le service applique ensuite les transformations issues des rectangles normalisÃ©s et installe les filtres selon lâ€™ordre avant-vers-arriÃ¨re de la scÃ¨ne.

## De la prÃ©visualisation au direct

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant A as MainActivity
    participant M as MediaProjection
    participant S as StreamService
    participant G as GenericStream
    participant P as Plateforme RTMP(S)

    U->>A: Choisir lâ€™Ã©cran ou lâ€™application
    A->>M: Ouvrir le sÃ©lecteur systÃ¨me
    M-->>A: Autorisation et source sÃ©lectionnÃ©e
    A->>S: ACTION_PREPARE_SCREEN + scÃ¨ne
    S->>G: CrÃ©er les filtres et attacher la TextureView
    G-->>A: AperÃ§u composÃ©

    U->>A: Lancer le stream
    A->>S: ACTION_START + destination + scÃ¨ne
    S->>G: Configurer les sources audio et vidÃ©o
    G->>P: Ouvrir la connexion RTMP(S)
    P-->>G: Connexion acceptÃ©e
    G-->>S: onConnectionSuccess
    S-->>A: Statut EN DIRECT

    U->>A: ArrÃªter le stream
    A->>S: ACTION_STOP
    S->>G: ArrÃªter et libÃ©rer les sources
    S-->>A: Statut PRÃŠT
```

## Audio

Le moteur utilise `MicrophoneSource` lorsque le microphone est actif et `SilenceAudioSource` dans le cas contraire. Lâ€™encodeur conserve ainsi une piste AAC cohÃ©rente dans les deux modes.

## Cycle de vie

`MainActivity` se lie Ã  `StreamService` pour lâ€™aperÃ§u et lui transmet les modifications de scÃ¨ne. La diffusion et la capture dâ€™Ã©cran vivent dans un service de premier plan afin de continuer lorsque lâ€™Activity perd temporairement le focus.

Les protections de cycle de vie empÃªchent :

- une ancienne Activity de dÃ©tacher lâ€™aperÃ§u dâ€™une nouvelle instance ;
- un callback OpenGL pÃ©rimÃ© de modifier une nouvelle gÃ©nÃ©ration de surfaces ;
- un renderer de publier un Canvas sur une Surface dÃ©jÃ  libÃ©rÃ©e ;
- lâ€™accumulation de callbacks de layout pendant les redimensionnements rapides.

## Persistance

Les scÃ¨nes sont sÃ©rialisÃ©es en JSON dans les `SharedPreferences` privÃ©es `studio_scenes`. Les images sont copiÃ©es sous le rÃ©pertoire interne `scene_images`. Les champs historiques, comme `screenEnabled`, disposent dâ€™un fallback de lecture.

La clÃ© de stream et les jetons OAuth ne font jamais partie du JSON de scÃ¨ne.

## DÃ©pendances structurantes

| BibliothÃ¨que | RÃ´le |
|---|---|
| AndroidX Core | compatibilitÃ© des API Android et mode immersif |
| AndroidX Lifecycle Service | service de diffusion liÃ© au cycle de vie |
| CameraX | capture camÃ©ra |
| ML Kit Selfie Segmentation | dÃ©tourage du sujet |
| RootEncoder | aperÃ§u, composition OpenGL et RTMP/RTMPS |
| OkHttp | Twitch WebSocket et appels YouTube |

## Voir aussi

- [Compilation et releases](Compilation-et-releases)
- [Contribution](Contribution)
- [SÃ©curitÃ© et confidentialitÃ©](Securite-et-confidentialite)