# Architecture technique

Nicovers06 Stream Studio est une application Android native écrite en Kotlin. L’interface utilise les Views XML et View Binding ; Jetpack Compose, HTML et WebView ne sont pas utilisés.

## Modules principaux

| Package | Responsabilité |
|---|---|
| `fr.nicovers06.streamstudio` | activité principale, permissions et interaction utilisateur |
| `data` | persistance des scènes et stockage interne des images et vidéos |
| `model` | scènes, catalogue, widgets natifs, rectangles normalisés et sérialisation JSON |
| `platform` | capacités conditionnelles selon la version Android |
| `stream` | service, encodeur, composition OpenGL, rendu Canvas et pipelines audio/vidéo |
| `stream.chat` | clients Twitch IRC et YouTube Live Chat |
| `ui` | cadre 16:9, bounds interactifs, éditeurs natifs et layout responsive |

La source de vérité se trouve sous `app/src`. Le dossier `src` à la racine est un miroir historique qui n’est pas inclus comme module Gradle actif.

## Vue d’ensemble de la composition

```mermaid
flowchart TB
    UI["MainActivity : scènes et contrôles"] --> SERVICE["StreamService : orchestration"]

    subgraph VIDEO["Sources visuelles"]
        SCREEN["Écran / application"] --> SCREEN_PIPE["ScreenOverlayPipeline"]
        CAMERA["Caméra + ML Kit"] --> CAMERA_PIPE["CameraOverlayPipeline"]
        CHAT["Chat"] --> CHAT_RENDER["ChatOverlayRenderer"]
        IMAGE["Images"] --> IMAGE_RENDER["ImageOverlayRenderer"]
        MEDIA["Vidéo locale"] --> MEDIA_PIPE["MediaOverlayPipeline"]
        NATIVE["Widgets Canvas"] --> NATIVE_RENDER["NativeWidgetOverlayRenderer"]
    end

    SERVICE --> VIDEO
    SCREEN_PIPE --> GL["SurfaceFilterRender / composition OpenGL"]
    CAMERA_PIPE --> GL
    CHAT_RENDER --> GL
    IMAGE_RENDER --> GL
    MEDIA_PIPE --> GL
    NATIVE_RENDER --> GL

    subgraph AUDIO["Sources audio"]
        MIC["Microphone"] --> MIX["Mix PCM"]
        SILENCE["Silence"] --> MIX
        MEDIA_AUDIO["Audio du média"] --> RESAMPLE["Conversion 44,1 kHz stéréo"] --> MIX
    end

    GL --> ENGINE["GenericStream / RootEncoder"]
    MIX --> ENGINE
    ENGINE --> ENCODE["H.264 720p + AAC"]
    ENCODE --> DEST["Twitch, YouTube ou RTMP(S)"]
```

Chaque source visuelle alimente un `SurfaceFilterRender`. Le service applique les transformations issues des rectangles normalisés et installe les filtres selon l’ordre de la scène. L’ordre est stocké de l’avant vers l’arrière ; l’arrière-plan est normalisé en dernière position puis installé en premier dans la pile OpenGL afin de rester au fond.

Les formes, minuteurs, bandeaux, alertes, sondages et textes sont dessinés par `NativeWidgetOverlayRenderer` sur un Canvas Android. Le média utilise au contraire `MediaPlayer` et écrit directement dans la surface de son filtre.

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
    A->>S: Préparer la capture et appliquer la scène
    S->>G: Créer les filtres et attacher l’aperçu
    G-->>A: Aperçu composé

    U->>A: Lancer le stream
    A->>S: Destination, scène et autorisations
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

La session MediaProjection préparée pour l’aperçu est réutilisée au démarrage du stream tant qu’Android ne l’a pas révoquée.

## Audio

Sans média actif, le moteur utilise `MicrophoneSource` lorsque le microphone est activé et `SilenceAudioSource` dans le cas contraire. L’encodeur conserve ainsi une piste AAC cohérente dans les deux modes.

En aperçu, `MediaOverlayPipeline` laisse `MediaPlayer` envoyer le son vers la sortie multimédia Android. Au lancement du stream, le volume local du lecteur passe à zéro pour éviter l’écho. `MediaStreamAudioSource` décode alors le fichier avec `AudioFileSource`, convertit le PCM vers le format de sortie grâce à `StreamingPcm16Converter`, puis `Pcm16Mixer` le mélange au micro ou au silence.

Lecture et Pause modifient simultanément l’image et la configuration audio. Si la piste du fichier ne peut pas être décodée pour le stream, le service revient au micro ou au silence et poursuit la diffusion avec un avertissement.

## Cycle de vie

`MainActivity` se lie à `StreamService` pour l’aperçu et lui transmet les modifications de scène. La diffusion et la capture d’écran vivent dans un service de premier plan afin de continuer lorsque l’Activity perd temporairement le focus.

Les protections de cycle de vie empêchent :

- une ancienne Activity de détacher l’aperçu d’une nouvelle instance ;
- un callback OpenGL périmé de modifier une nouvelle génération de surfaces ;
- un renderer de publier un Canvas sur une Surface déjà libérée ;
- l’accumulation de callbacks de layout pendant les redimensionnements rapides.

La demande d’autorisation caméra reste pilotée par l’Activity. Le service reçoit temporairement une scène sans caméra tant que le résultat de permission est en attente, ce qui évite un faux avertissement au démarrage.

## Persistance

Les scènes sont sérialisées en JSON dans les `SharedPreferences` privées `studio_scenes`. Les images sont copiées sous `scene_images` et les vidéos sous `scene_media`.

L’état de présence des widgets historiques — écran, caméra, chat et microphone — est distinct de leur état activé. Les champs disposent de valeurs par défaut pour charger les anciennes scènes. Les autres évolutions, comme `mediaPlaying` ou `mediaKeepAspectRatio`, utilisent également des fallbacks rétrocompatibles.

La clé de stream et les jetons OAuth ne font jamais partie du JSON de scène.

## Dépendances structurantes

| Bibliothèque ou API | Rôle |
|---|---|
| AndroidX Core | compatibilité des API Android et mode immersif |
| AndroidX Lifecycle Service | service de diffusion lié au cycle de vie |
| CameraX | capture caméra |
| ML Kit Selfie Segmentation | détourage du sujet |
| RootEncoder | aperçu, composition OpenGL, audio et RTMP/RTMPS |
| `MediaPlayer` / `MediaMetadataRetriever` | lecture et métadonnées des vidéos locales |
| OkHttp | Twitch WebSocket et appels YouTube |

## Voir aussi

- [Widget Média](Widget-Média)
- [Compilation et releases](Compilation-et-releases)
- [Contribution](Contribution)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
