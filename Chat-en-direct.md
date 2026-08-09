# Chat en direct

Le widget chat peut afficher des messages de prévisualisation ou récupérer les messages réels d’un live Twitch ou YouTube. Six messages au maximum sont conservés dans le bloc afin de préserver sa lisibilité.

## Messages de prévisualisation

Les messages de test permettent de préparer la scène sans connecter une plateforme :

1. activez le widget **Chat** ;
2. saisissez un pseudo et un message ;
3. appuyez sur le bouton d’ajout ;
4. vérifiez immédiatement le rendu dans la scène.

Ces messages sont enregistrés avec la scène. Ils servent également de secours lorsqu’aucun chat réel n’est connecté.

## Twitch

Le client se connecte à Twitch IRC via WebSocket.

### Lecture anonyme

Indiquez uniquement le nom de la chaîne. L’application utilise un identifiant temporaire `justinfan` et peut lire les messages publics sans jeton OAuth.

### Lecture authentifiée

Renseignez :

- le nom de la chaîne ;
- le login du compte propriétaire du jeton ;
- un jeton OAuth utilisateur possédant le scope `chat:read`.

Le login et le jeton doivent appartenir au même compte. Le préfixe `oauth:` est accepté mais n’est pas obligatoire dans le champ.

## YouTube

Renseignez :

- l’identifiant ou l’URL de la vidéo en direct ;
- un jeton OAuth utilisateur possédant le scope `youtube.readonly` ou `youtube.force-ssl`.

L’application récupère d’abord l’identifiant du chat actif depuis les informations du live, puis interroge `liveChatMessages.list` en respectant l’intervalle de polling renvoyé par YouTube.

Le live doit être actif et exposer un `activeLiveChatId`. Une vidéo programmée mais pas encore démarrée peut ne pas fournir de chat exploitable.

## Connexion et affichage

Appuyez sur **Connecter le chat plateforme** après avoir rempli les champs. Le chat peut fonctionner dès l’aperçu, avant le lancement du stream. Les nouveaux messages remplacent progressivement les plus anciens et sont dessinés directement dans la composition vidéo.

## Confidentialité

Les jetons Twitch et YouTube restent uniquement en mémoire pendant la session. Ils ne sont pas écrits dans les préférences, les fichiers de scène ou les logs. Aucun secret client OAuth n’est embarqué dans l’APK.

## Voir aussi

- [Sécurité et confidentialité](Securite-et-confidentialite)
- [Diffusion RTMP](Diffusion-RTMP)
- [Dépannage](Depannage)

