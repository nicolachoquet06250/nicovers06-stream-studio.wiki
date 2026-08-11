# Contribution

Cette page résume les règles techniques à respecter pour contribuer à Nicovers06 Stream Studio.

## Préparer le dépôt

```bash
git clone https://github.com/nicolachoquet06250/nicovers06-stream-studio.git
cd nicovers06-stream-studio
git switch main
git pull --ff-only
git switch -c agent/description-du-changement
```

Travaillez toujours depuis le dernier `main` et gardez les changements fonctionnels isolés dans une branche dédiée.

## Source de vérité

Le module actif est `:app`. Le code à modifier se trouve sous :

```text
app/src/main/kotlin/fr/nicovers06/streamstudio
app/src/main/res
```

Le dossier `src` situé à la racine est un miroir historique et ne doit pas être traité comme la source principale.

## Conventions

- Kotlin idiomatique et View Binding ;
- interface utilisateur en français ;
- pas d’introduction de Compose ou d’un framework d’injection sans décision explicite ;
- coordonnées de scène normalisées entre `0` et `1` ;
- sérialisation JSON rétrocompatible ;
- callbacks UI exécutés sur le thread principal ;
- stratégie caméra `KEEP_ONLY_LATEST` ;
- aucun secret, token ou keystore dans le dépôt.

## Ajouter un widget

Une nouvelle source doit généralement intégrer :

1. un type et un module dans le catalogue `WidgetModules` ;
2. son modèle et sa sérialisation dans `StreamScene` ;
3. les contrôles View/XML dans `MainActivity` ou `NativeWidgetControlView` ;
4. son cadre normalisé s’il est visuel ;
5. un renderer Canvas ou un pipeline de surface dans `stream` ;
6. son filtre dans l’ordre de composition du `StreamService` ;
7. sa suppression, le nettoyage des fichiers internes éventuels et son retour dans le catalogue ;
8. les fallbacks pour les scènes enregistrées avec une ancienne version.

Le paramètre **Garder le ratio** doit suivre le contrat `crop/cover` documenté dans [Scènes et widgets](Scènes-et-Widgets). Pour Image et Média, le contenu reste toujours croppé sans déformation ; le switch ne contrôle que le ratio du cadre.

L’arrière-plan doit rester le dernier élément de l’ordre avant-vers-arrière. Pour les widgets historiques, ne confondez pas l’état de présence avec l’état activé : un widget désactivé reste dans la scène, tandis qu’un widget supprimé redevient ajoutable.

## Validation locale

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
./gradlew :app:lintDebug
```

Testez également sur un appareil réel lorsque le changement concerne CameraX, MediaProjection, l’encodage H.264, les permissions ou Samsung DeX.

Le workflow CodeQL analyse également Java/Kotlin et les workflows GitHub Actions. Toute modification du build doit conserver le wrapper Gradle officiel fonctionnel pour l’autobuild.

## Version et release

Incrémentez le fichier `version` conformément au changelog avant une release :

- patch pour une correction rétrocompatible ;
- mineure pour une nouvelle fonctionnalité rétrocompatible ;
- majeure pour une rupture importante.

Le workflow ignore les builds de release si cette version correspond déjà au dernier tag.

## Checklist avant pull request

- [ ] branche créée depuis le dernier `main` ;
- [ ] diff limité au besoin ;
- [ ] tests unitaires réussis ;
- [ ] APK debug compilé ;
- [ ] aucun secret ou fichier machine locale ajouté ;
- [ ] comportement vérifié sur les versions Android concernées ;
- [ ] README ou wiki mis à jour si le comportement utilisateur change ;
- [ ] CI GitHub verte.

## Voir aussi

- [Architecture technique](Architecture-technique)
- [Widget Média](Widget-Média)
- [Compilation et releases](Compilation-et-releases)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
