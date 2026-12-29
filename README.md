# Slimvio : versions à télécharger

Slimvio (anciennement Slim IPTV) est un lecteur IPTV simple pour la TV (Android TV), le PC (Windows), le Mac, l’iPhone et l’iPad.
**Aucune chaîne n’est incluse** : tu ajoutes ta propre playlist (compte Xtream ou lien M3U)
fournie par ton fournisseur.

Ce dépôt sert uniquement à distribuer les fichiers d’installation et les mises à jour.
Chaque version est dans l’onglet [Releases](https://github.com/Freezaaaa/slim-iptv-releases/releases).

## Télécharger

Depuis la 6.0.0, toutes les plateformes ont le même numéro de version. La 6.7.0 arrive plus tard sur PC.
L’appli a changé de nom avec la 6.5.0 ; les fichiers gardent l’ancien, pour que les mises à jour continuent de marcher.

| Appareil | Version actuelle | Fichier à prendre |
| --- | --- | --- |
| **TV Android / boîtier / téléphone Android** | 6.7.0 | [SlimIPTV-6.7.0.apk](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/android-v6.7.0/SlimIPTV-6.7.0.apk) |
| **PC Windows** (installé, conseillé) | 6.0.1 | [Slim-IPTV-Setup-6.0.1-desktop.1.exe](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/desktop-v6.0.1/Slim-IPTV-Setup-6.0.1-desktop.1.exe) |
| **PC Windows** (portable, sans installation) | 6.0.1 | [Slim-IPTV-Portable-6.0.1-desktop.1.exe](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/desktop-v6.0.1/Slim-IPTV-Portable-6.0.1-desktop.1.exe) |
| **Mac avec puce Apple** (M1, M2, M3, M4…) | 6.7.0 | [Slim-IPTV-Mac-6.7.0-macos.1-arm64.dmg](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/macos-v6.7.0/Slim-IPTV-Mac-6.7.0-macos.1-arm64.dmg) |
| **Mac Intel** | 6.0.0 | [Slim-IPTV-Mac-6.0.0-macos.1-x64.dmg](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/macos-v6.0.0/Slim-IPTV-Mac-6.0.0-macos.1-x64.dmg) |
| **iPhone et iPad**, appli Swift (iOS et iPadOS 26 ou plus) | 6.7.1 | [Slimvio-Swift-6.7.1.ipa](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/ios-swift-v6.7.1/Slimvio-Swift-6.7.1.ipa) |
| **iPhone et iPad**, première appli | 6.7.0 | [SlimIPTV-6.7.0.ipa](https://github.com/Freezaaaa/slim-iptv-releases/releases/download/ios-v6.7.0/SlimIPTV-6.7.0.ipa) |

Ce tableau est mis à jour à la main. En cas de doute, la version la plus récente de chaque
appareil est celle qui porte le plus grand numéro dans [Releases](https://github.com/Freezaaaa/slim-iptv-releases/releases) :
`android-v…` pour la TV, `desktop-v…` pour Windows, `macos-v…` pour le Mac, `ios-swift-v…` et `ios-v…` pour l’iPhone et l’iPad.

Pas sûr de ton Mac ? Menu  › **À propos de ce Mac** : « Puce Apple M… » = arm64, « Processeur Intel » = Intel.

## Installer

### TV Android et téléphone Android

Il faut Android 8.0 ou plus récent (par exemple Mi TV Stick, Chromecast avec Google TV, la plupart des boîtiers Android TV).

1. Sur la TV, installe une appli qui sait télécharger un fichier, par exemple **Downloader**
   (dans le Play Store de la TV), ou copie l’APK sur une clé USB.
2. Ouvre le lien de l’APK ci-dessus avec cette appli.
3. Android demande d’autoriser l’installation depuis cette appli (« sources inconnues ») :
   accepte pour cette appli seulement.
4. Lance **Slimvio**, crée ton compte ou connecte-toi, puis ajoute ta playlist.

L’APK n’est pas sur le Play Store : c’est normal qu’Android pose la question.

### PC Windows

Il faut Windows 10 ou 11, 64 bits.

- **Setup** (conseillé) : s’installe pour ton compte Windows, sans droits administrateur,
  et se met à jour tout seul depuis l’appli.
- **Portable** : se lance sans rien installer (pratique sur une clé USB), mais ne se met
  pas à jour tout seul : il faut retélécharger la nouvelle version Portable ici.

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur ».
Clique sur **Informations complémentaires**, puis **Exécuter quand même**.
Ce message vient du fait que l’appli n’a pas de certificat payant de Microsoft, pas d’un problème du fichier.
Tu peux vérifier le fichier avant (voir plus bas).

### Mac

Il faut macOS 13 (Ventura) ou plus récent.

1. Ouvre le fichier `.dmg` et glisse **Slimvio** (ou **Slim IPTV Desktop**, selon ton Mac) dans **Applications**.
2. L’appli n’est pas notarisée par Apple, donc le Mac la bloque à la première ouverture :
   - **macOS 13 ou 14** : dans Applications, clic droit sur l’appli › **Ouvrir**, puis **Ouvrir** encore.
   - **macOS 15 ou plus récent** : essaie de l’ouvrir une fois, puis va dans **Réglages Système ›
     Confidentialité et sécurité**, descends jusqu’au message sur l’appli et clique **Ouvrir quand même**.
3. Les fois suivantes, elle s’ouvre normalement.

### iPhone et iPad

Les fichiers `.ipa` ne sont pas signés : une appli comme [siboot](https://github.com/FrizzleM/siboot) les signe et les installe
avec un compte Apple gratuit, à renouveler chaque semaine. Pour l’appli Swift, ajoute cette source dans siboot (**Tools › Sources**),
elle montre chaque nouvelle version :

```
https://raw.githubusercontent.com/Freezaaaa/slim-iptv-releases/main/slimvio.json
```

## Mettre à jour

Sur toutes les versions installées (TV, PC Setup, Mac) : **Réglages › Mise à jour ›
Rechercher une mise à jour › Vérifier** (avant la 6.5.0 : dans Réglages › À propos). L’appli télécharge la nouvelle version depuis
ce dépôt, la vérifie, puis s’installe.

Tes playlists, réglages, favoris et téléchargements sont gardés.

À savoir :

- Sur la TV, Android te demande de confirmer l’installation : c’est normal.
- Si ton Mac a une version plus ancienne que 5.0.2, ou ton PC une version plus ancienne
  que 5.0.1, installe la version actuelle une fois à la main. Après, les mises à jour se
  font dans l’appli.

## Revenir à la version précédente

Si une nouvelle version pose problème : **Réglages › Mise à jour › Revenir à la version
précédente** (avant la 6.5.0 : dans Réglages › À propos). Tes données sont gardées. Pour remettre la nouvelle version ensuite,
utilise simplement « Rechercher une mise à jour ».

Disponible sur la TV depuis la 4.9.11, sur le PC depuis la 5.0.6 et sur le Mac depuis la 5.0.5.

## Sécurité des mises à jour

- Chaque version publie un petit fichier de description (`update.json`, ou `update-mac-arm64.json` /
  `update-mac-x64.json` pour le Mac) qui donne le nom, la taille et l’empreinte SHA-256 du fichier.
- Ce fichier est **signé** (`.sig`, ECDSA P-256). La clé privée n’existe que dans le système
  de publication automatique ; personne n’en garde de copie.
- L’appli refuse toute mise à jour dont la signature, la taille ou l’empreinte ne correspondent pas.
  Sur la TV, Android vérifie en plus que l’APK est signé par la même clé que l’appli déjà installée.

La clé publique qui sert à vérifier est dans [`cle-publique-mises-a-jour.pem`](cle-publique-mises-a-jour.pem).

## Vérifier un fichier toi-même (facultatif)

Chaque version contient `SHA256SUMS.txt`, la liste des empreintes de ses fichiers.
Calcule l’empreinte du fichier téléchargé et compare-la à la ligne correspondante :

- **Windows** (PowerShell) : `Get-FileHash .\Slim-IPTV-Setup-6.0.1-desktop.1.exe -Algorithm SHA256`
- **Mac** (Terminal) : `shasum -a 256 Slim-IPTV-Mac-6.7.0-macos.1-arm64.dmg`
- **Linux** : `sha256sum SlimIPTV-6.7.0.apk`

Les majuscules et minuscules ne comptent pas. Si les empreintes sont différentes, ne lance pas le fichier.

Pour aller plus loin, tu peux vérifier la signature du fichier de description avec OpenSSL :

```sh
openssl dgst -sha256 -verify cle-publique-mises-a-jour.pem -signature update.json.sig update.json
```

La réponse doit être `Verified OK`.

## Ce que contient chaque version

| Fichier | À quoi il sert |
| --- | --- |
| `SlimIPTV-<version>.apk` | Appli TV / Android |
| `Slim-IPTV-Setup-…exe` / `Slim-IPTV-Portable-…exe` | Appli Windows installée / portable |
| `Slim-IPTV-Mac-…-arm64.dmg` / `…-x64.dmg` | Appli Mac puce Apple / Intel |
| `Slimvio-Swift-<version>.ipa` / `SlimIPTV-<version>.ipa` | Appli iPhone et iPad, Swift / première appli |
| `SHA256SUMS.txt` | Empreintes de tous les fichiers de la version |
| `update.json` + `update.json.sig` | Description signée, lue par la mise à jour intégrée (TV et Windows) |
| `update-mac-arm64.json`, `update-mac-x64.json` + `.sig` | Pareil pour le Mac |
| `SlimIPTV-rollback-<version>.apk` + `rollback.json` + `.sig` | Version précédente de la TV, pour « Revenir à la version précédente » |

## Tes données

- Slimvio ne contient ni chaîne, ni film, ni série. Il lit seulement ce que ta playlist donne.
- Le compte Slimvio (demandé à l’ouverture depuis la 6.5.2) sert à retrouver tes playlists et réglages sur tous tes appareils.
  Ces données sont **chiffrées sur ton appareil** avant d’être envoyées : le serveur ne voit ni
  les adresses de playlist, ni les identifiants ou mots de passe IPTV, ni ce que tu regardes.
- « Signaler un problème » envoie ton message et quelques détails techniques (appareil, version, derniers
  événements), sans mot de passe, sans identifiant et sans adresse de playlist. Rien n’est envoyé sans que
  tu appuies toi-même sur Envoyer.
- À l’ouverture, l’appli demande au serveur s’il y a un message de l’équipe. Sans compte connecté, cette
  demande ne dit rien sur toi. Ces messages ne sont pas chiffrés comme tes playlists.

## Un problème ?

Dans l’appli : **Réglages › Aide et mentions › Signaler un problème** (avant la 6.5.0 : dans Réglages › À propos). Sinon, écris à
**slimiptvv@gmail.com** en indiquant l’appareil, la version (Réglages › Mise à jour) et ce qui s’est passé.

## Nouveautés récentes

- **6.7.1 de l’appli Swift, iPhone et iPad** (28 décembre 2026) : pendant un épisode, « Épisodes » ouvre les saisons et les
  épisodes en grandes images par-dessus la vidéo ; l’onglet TV montre en entier l’image du programme en cours.
- **6.7.0 sur TV, Mac à puce Apple, iPhone et iPad** (28 décembre 2026) : la recherche pardonne les fautes et propose les titres
  proches ; dans l’onglet TV, une grande carte montre l’émission en cours et ce qui passe ensuite ; une affiche ou une bannière
  qui manque est cherchée ailleurs et réessayée ; décodage vidéo « Automatique » ; réglages plus fluides ; un message important
  de l’équipe peut rester en haut de l’accueil. Première version publique de l’appli **Swift** pour iPhone et iPad.
- **6.5.2 sur TV et Mac à puce Apple** (25 décembre 2026) : se déconnecter remet l’appli comme après l’installation, sans rien
  de l’ancien compte ; les vidéos téléchargées reviennent avec lui. L’appli s’ouvre avec un compte Slimvio. Un message déjà lu
  ne revient plus, et se déconnecter d’un appareil ne coupe plus la synchro des autres.
- **6.5.1 sur TV et Mac à puce Apple** (25 décembre 2026) : une photo de profil mise ou changée sur un autre appareil
  apparaît tout de suite, et une lecture en cours ailleurs ne l’efface plus. Sur Mac, le petit trait de la grande affiche
  se remplit jusqu’à la suivante.
- **6.5.0 sur TV et Mac à puce Apple** (25 décembre 2026) : l’appli s’appelle maintenant **Slimvio**, rien à réinstaller, comptes,
  playlists et réglages sont gardés. Films, Séries, Animés et Accueil ont une grande affiche plein écran, avec six titres par
  jour, et un titre n’apparaît qu’une fois par page. Les réglages sont réorganisés, avec une colonne à gauche.
- **6.0.5 sur TV et Mac à puce Apple** (24 décembre 2026) : messages de l’équipe Slim IPTV, affichés une fois à
  l’ouverture et jamais pendant une vidéo. Au lancement, une réponse vide, coupée ou refusée du fournisseur
  n’affiche plus « 0 film, 0 série » : la liste gardée reste à l’écran et l’appli redemande toute seule.
  Sur TV, « Tout supprimer » efface aussi les fichiers téléchargés.
- **6.0.2 sur TV et Mac à puce Apple** (24 décembre 2026) : nouvel écran de chargement avec le nombre de chaînes, de films et de
  séries ; catégories aux noms clairs, regroupées ; un film en plusieurs langues n’apparaît qu’une fois ;
  l’accueil n’est plus vide au lancement ; sur TV, Retour pendant une chaîne revient au menu.
- **6.0.1** (8 décembre 2026) : « Signaler un problème » se tape normalement (sur PC et Mac, Effacer et
  certaines lettres pilotaient l’appli) ; sur la TV, le clavier s’ouvre sur plusieurs lignes.
- **6.0.0 sur PC, Mac et TV** (8 décembre 2026) : même numéro de version partout. Playlist M3U plus
  stable (elle ne retombe plus à 0 chaîne quand on passe d’un appareil à l’autre, s’ouvre tout de suite,
  très grosses listes acceptées) ; « Signaler un problème » devient un formulaire envoyé directement
  depuis l’appli (sur la TV, le téléphone peut servir de clavier) ; réglages épurés ; un épisode oublié
  avant celui qu’on vient de finir est marqué vu automatiquement ; sur l’Accueil, Retour remonte
  directement sur la grande affiche.
- **PC 5.0.6, Mac 5.0.5, TV 4.9.14** (7 décembre 2026) : retour à la version précédente sur PC et Mac,
  synchronisation instantanée entre appareils, bouton « Signaler un problème ».
- **PC 5.0.5, Mac 5.0.4, TV 4.9.13** (7 décembre 2026) : l’écran ne se met plus en veille pendant
  la lecture (PC, Mac), le curseur se cache avec les contrôles, synchronisation toutes les 15 secondes.
- **TV 4.9.12** (2 décembre 2026) : interface plus fluide, choix de la résolution de l’interface
  (1080p ou 720p), fiches plus rapides.
- **TV 4.9.11** (1er décembre 2026) : nouveau clavier de recherche, ajout d’une playlist depuis le
  téléphone avec un QR code, retour à la version précédente.

Le détail de chaque version est dans sa page [Releases](https://github.com/Freezaaaa/slim-iptv-releases/releases).
