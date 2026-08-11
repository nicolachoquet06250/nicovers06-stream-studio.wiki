# Nicovers06 Stream Studio

Nicovers06 Stream Studio est un studio de streaming conçu exclusivement pour Android. Il permet de composer plusieurs scènes visuelles, de prévisualiser leur rendu puis de les diffuser vers Twitch, YouTube ou un serveur RTMP/RTMPS personnalisé.

Cette documentation décrit la version **0.9.0**.

## Fonctionnalités principales

- création, sélection et suppression de scènes enregistrées localement ;
- composition visuelle au format 16:9 avec widgets déplaçables, redimensionnables, réordonnables, supprimables et réajoutables ;
- partage de l’écran complet ou d’une application selon la version d’Android ;
- caméra avant ou arrière avec orientation automatique et flou du décor en temps réel ;
- microphone ou piste audio AAC silencieuse lorsqu’il est désactivé ;
- images importées depuis le sélecteur Android ;
- widgets 100 % natifs : minuteur, formes, arrière-plan, bandeau défilant, média vidéo, alertes, sondage/question et texte/lower third ;
- widget Média avec cadrage `crop/cover`, orientation respectée, boucle, Lecture/Pause et son routé vers l’appareil en aperçu puis mélangé au stream ;
- arrière-plan maintenu automatiquement sous tous les autres calques ;
- chat de prévisualisation, chat Twitch IRC et chat YouTube Live ;
- diffusion H.264/AAC vers une destination RTMP ou RTMPS ;
- interface responsive adaptée au portrait, au paysage, aux tablettes et aux fenêtres Samsung DeX ;
- mode immersif masquant les barres système lorsque l’appareil l’autorise.

## Démarrage rapide

1. Installez l’APK sur un appareil Android 7.0 ou plus récent.
2. Ouvrez ou créez une scène.
3. Ajoutez et positionnez les widgets nécessaires.
4. Si le partage d’écran est actif, sélectionnez sa source et vérifiez son aperçu.
5. Choisissez Twitch, YouTube ou une destination personnalisée.
6. Saisissez l’URL du serveur et la clé de stream.
7. Appuyez sur **Lancer le stream** et accordez les autorisations demandées.

## Caractéristiques de sortie

| Élément | Valeur |
|---|---|
| Vidéo | H.264, 1280 × 720, 30 FPS |
| Débit vidéo | environ 4,5 Mbit/s |
| Audio | AAC stéréo, 44,1 kHz |
| Débit audio | 128 kbit/s |
| Protocoles | RTMP et RTMPS |
| Version Android minimale | Android 7.0, API 24 |

## Pages du wiki

- [Installation](Installation)
- [Prise en main](Prise-en-main)
- [Scènes et widgets](Scènes-et-Widgets)
- [Widget Média](Widget-Média)
- [Partage d’écran](Partage-d'écran)
- [Caméra et flou d’arrière-plan](Caméra-et-flou-d'arrière-plan)
- [Chat en direct](Chat-en-direct)
- [Diffusion RTMP](Diffusion-RTMP)
- [Compatibilité Android et DeX](Compatibilité-Android-et-DeX)
- [Architecture technique](Architecture-technique)
- [Compilation et releases](Compilation-et-releases)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
- [Dépannage](Dépannage)
- [Contribution](Contribution)

## Limites actuelles

Le flux OAuth n’est pas intégré à l’application : les éventuels jetons Twitch ou YouTube doivent être obtenus séparément puis collés dans les champs prévus. Les alertes et sondages sont pilotés manuellement et ne sont pas encore connectés aux événements Twitch/YouTube. Les transitions de scènes, l’enregistrement local et les profils de qualité multiples ne sont pas encore disponibles.
