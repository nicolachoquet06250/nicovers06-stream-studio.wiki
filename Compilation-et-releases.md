# Compilation et releases

Cette page décrit la compilation locale et le workflow GitHub Actions de Nicovers06 Stream Studio.

## Prérequis

- JDK 17 complet ;
- Android SDK 36 ;
- Android Build Tools 36 ;
- accès à Google Maven, Maven Central et JitPack ;
- environnement Linux, macOS ou Windows capable d’exécuter Gradle.

## Versions principales

| Élément | Version |
|---|---|
| Gradle | 9.5.0 |
| Android Gradle Plugin | 9.3.1 |
| compileSdk / targetSdk | 36 / 36 |
| minSdk | 24 |
| Java | 17 |

Le wrapper Gradle officiel (`gradlew`, `gradlew.bat` et `gradle/wrapper/*`) est versionné dans le dépôt. Il doit rester présent : GitHub Actions et l’autobuild CodeQL l’utilisent directement.

## Compiler l’APK debug

Sous Linux ou macOS :

```bash
chmod +x gradlew
./gradlew :app:assembleDebug
```

Sous Windows PowerShell :

```powershell
.\gradlew.bat :app:assembleDebug
```

Résultat :

```text
app/build/outputs/apk/debug/app-debug.apk
```

La commande suivante est également disponible :

```bash
make install
```

Malgré son nom, cette cible construit l’APK debug ; elle ne l’installe pas automatiquement sur un appareil.

## Tests et lint

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
```

Les tests actuels couvrent notamment :

- les seuils de compatibilité Android ;
- les gardes de cycle de vie utilisées lors des redimensionnements ;
- les limites d’instances, l’ordre de l’arrière-plan et la suppression/réintégration des widgets ;
- le cadrage `crop/cover`, le ratio et l’orientation des médias ;
- la conversion, le rééchantillonnage et le mélange PCM du son des médias.

## Compiler l’APK release

```bash
./gradlew :app:assembleRelease
```

Le résultat Gradle initial est non signé :

```text
app/build/outputs/apk/release/app-release-unsigned.apk
```

La signature de production est effectuée par GitHub Actions avec un keystore reconstruit depuis les secrets du dépôt. Ne placez jamais le keystore ou ses mots de passe dans le code source.

## Gestion de version

Le fichier `version` à la racine contient uniquement la version, par exemple :

```text
0.9.0
```

Le workflow compare cette valeur au tag Git le plus récent. Si les deux sont identiques, les builds d’APK et la création de release sont ignorés, tandis que les tests unitaires continuent de s’exécuter.

## GitHub Actions

Le workflow `.github/workflows/android-ci.yml` réalise :

1. les tests unitaires ;
2. sur un push contenant une nouvelle version, les builds debug et production en parallèle ;
3. sur `main`, la création d’une release GitHub brouillon ;
4. l’envoi séparé de `app-debug.apk` et `app-production.apk` ;
5. la publication finale de la release.

Secrets attendus pour la signature :

- `KEYSTORE_BASE64_FILE` ;
- `KEYSTORE_ALIAS` ;
- `KEYSTORE_PASS` ;
- `KEY_PASS`.

## Analyse CodeQL

Le workflow `.github/workflows/codeql.yml` analyse :

- les workflows GitHub Actions en mode sans build ;
- le code Java/Kotlin avec l’autobuild CodeQL.

Il s’exécute sur les pushes et pull requests visant `main`, ainsi que chaque mercredi à `09:24` UTC. Le job requiert le wrapper Gradle officiel pour reconstruire le projet Kotlin ; supprimer `gradle/wrapper/gradle-wrapper.properties` ferait échouer l’autobuild.

## Voir aussi

- [Architecture technique](Architecture-technique)
- [Contribution](Contribution)
- [Sécurité et confidentialité](Sécurité-et-confidentialité)
