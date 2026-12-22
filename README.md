# RIPTV

RIPTV permet de regarder la TV en direct, des films et des séries à partir d'un abonnement
IPTV compatible **Xtream Codes**, sur téléphone et tablette Android, **Android TV / Fire TV**
(à la télécommande), **Linux**, **Windows** et **macOS**. Gratuit, sans publicité ni fonctionnalité
payante.

> ⚠️ **RIPTV ne fournit aucun contenu** : aucune chaîne, aucun film ni aucune série n'est
> inclus ou vendu. Vous devez disposer de votre propre abonnement, souscrit légalement auprès
> d'un fournisseur autorisé dans votre pays (voir **Paramètres → Conditions d'utilisation**).

Ce dépôt ne contient que les versions publiées de l'application (page
[Releases](https://github.com/romainplique/riptv_releases/releases)) et ce guide.

## Sommaire

- [Installation](#installation)
- [Mises à jour](#mises-à-jour)
- [Connexion](#connexion)
- [Naviguer dans l'application](#naviguer-dans-lapplication)
- [Accueil](#accueil)
- [TV en direct](#tv-en-direct)
- [Films](#films)
- [Séries](#séries)
- [Le lecteur vidéo](#le-lecteur-vidéo)
- [Lecture dans une application externe](#lecture-dans-une-application-externe)
- [Favoris et historique](#favoris-et-historique)
- [Options d'un média (appui long)](#options-dun-média-appui-long)
- [Téléchargements](#téléchargements)
- [Paramètres](#paramètres)
- [Compte de synchronisation et profils](#compte-de-synchronisation-et-profils)
- [Questions fréquentes](#questions-fréquentes)
- [Confidentialité et mentions légales](#confidentialité-et-mentions-légales)
- [Soutenir le projet](#soutenir-le-projet)
- [Bibliothèques tierces (LGPL)](#bibliothèques-tierces-lgpl)

## Installation

Les liens ci-dessous pointent toujours vers la **dernière version**. Les versions précédentes
restent disponibles dans [Releases](https://github.com/romainplique/riptv_releases/releases)
(fichiers `riptv-vX.Y.Z…`).

### Android TV / Fire TV (application Downloader)

1. Installez **Downloader** (AFTVnews) depuis le Play Store de la TV ou l'Amazon Appstore.
2. Autorisez Downloader à installer des applications inconnues : Paramètres de la TV →
   Applications (ou Sécurité et restrictions) → **Sources inconnues** → Downloader.
3. Ouvrez Downloader et saisissez l'adresse :

   ```
   https://github.com/romainplique/riptv_releases/releases/latest/download/riptv.apk
   ```

4. Une fois le téléchargement terminé, appuyez sur **Installer**, puis **Ouvrir**. RIPTV
   apparaît ensuite dans la liste des applications de la TV. Vous pouvez supprimer le fichier
   téléchargé proposé par Downloader pour libérer de la place.

### Téléphone et tablette Android

Téléchargez
[riptv.apk](https://github.com/romainplique/riptv_releases/releases/latest/download/riptv.apk)
depuis le navigateur du téléphone et ouvrez-le. Android vous demande d'autoriser l'installation
d'applications provenant de cette source (navigateur, gestionnaire de fichiers…).

### Linux

Téléchargez
[riptv-linux-x86_64.AppImage](https://github.com/romainplique/riptv_releases/releases/latest/download/riptv-linux-x86_64.AppImage),
rendez-le exécutable (clic droit → Propriétés → Permissions → « Autoriser l'exécution du
fichier comme un programme », ou `chmod +x riptv-linux-x86_64.AppImage` dans un terminal),
puis double-cliquez dessus. Fonctionne sur les PC 64 bits (x86_64) avec Ubuntu 22.04,
Zorin OS 17, Linux Mint 21, Debian 12, Fedora, Arch… ou plus récents.

La lecture vidéo utilise la bibliothèque **libmpv** de votre distribution : si elle n'est pas
installée, l'application propose de l'installer au premier lancement (mot de passe
administrateur demandé). Vous pouvez aussi l'installer vous-même :

| Distribution | Commande |
|---|---|
| Ubuntu 24.04+, Debian 12+, Mint 22+ | `sudo apt install libmpv2` |
| Ubuntu 22.04, Zorin OS 17, Mint 21 | `sudo apt install libmpv1` |
| Fedora (dépôt RPM Fusion) | `sudo dnf install mpv-libs` |
| Arch, Manjaro | `sudo pacman -S mpv` |
| openSUSE | `sudo zypper install libmpv2` |

Si rien ne se passe au double-clic, lancez le fichier depuis un terminal pour voir le message
d'erreur. Gardez l'AppImage dans un dossier où vous pouvez écrire (par exemple
`~/Applications`) : la mise à jour intégrée remplace ce fichier.

### Windows

Téléchargez
[riptv-windows-x64-setup.exe](https://github.com/romainplique/riptv_releases/releases/latest/download/riptv-windows-x64-setup.exe)
et lancez-le. L'installateur n'est pas signé : Windows SmartScreen affiche un avertissement
(« Informations complémentaires » → « Exécuter quand même »). RIPTV s'installe ensuite dans
le menu Démarrer (raccourci sur le bureau en option).

### macOS

Téléchargez
[riptv-macos-universal.dmg](https://github.com/romainplique/riptv_releases/releases/latest/download/riptv-macos-universal.dmg)
(Mac Apple Silicon et Intel, macOS 12 ou plus récent), ouvrez-le et glissez **riptv** dans
**Applications**. L'application n'est pas signée par Apple : au premier lancement, macOS refuse
de l'ouvrir. Allez dans **Réglages Système → Confidentialité et sécurité**, cliquez sur
**Ouvrir quand même** en face de riptv, puis confirmez (mot de passe du Mac). Les lancements
suivants se font normalement.

## Mises à jour

À chaque lancement, l'application vérifie si une nouvelle version est disponible et vous
propose **Mettre à jour** (aussi dans **Paramètres → Rechercher des mises à jour**). Dépliez
**Nouveautés de cette version** pour voir un court résumé des modifications (celui de toutes
les versions publiées : **Paramètres → Historique des versions**). Elle la
télécharge puis l'installe, sans perdre vos données :

- **Android / Android TV** : la première fois, Android demande d'autoriser RIPTV à installer
  des applications inconnues (activez-la puis revenez dans l'application et appuyez sur
  **Réessayer**), puis de confirmer l'installation ; l'application redémarre ensuite
  d'elle-même jusqu'à Android 13, et doit être rouverte à partir d'Android 14 ;
- **Linux (AppImage)** : le fichier est remplacé et l'application redémarre ;
- **Windows** : l'installation se fait toute seule (Windows demande l'autorisation
  administrateur), puis l'application redémarre.

Si la mise à jour échoue, la cause est indiquée (connexion interrompue, espace de stockage
insuffisant, fichier endommagé...) avec un détail technique à joindre à un signalement de bug.
Sur Android, il faut environ deux fois la taille de l'application en espace libre pendant
l'installation ; à défaut, installez la nouvelle version depuis la page des releases.

Sur **macOS**, pas de mise à jour automatique : installez la nouvelle version
comme la première fois (sur Mac, elle remplace l'ancienne dans Applications).

> **Versions 0.0.68 et 0.0.69 sur Android 14 et plus** : la mise à jour peut se télécharger sans
> que la demande d'installation s'affiche. Installez une fois la nouvelle version depuis le
> navigateur ([riptv.apk](https://github.com/romainplique/riptv_releases/releases/latest/download/riptv.apk)),
> sans désinstaller l'application ; les mises à jour suivantes se feront normalement.

Vous pouvez aussi refaire l'installation ci-dessus avec la nouvelle version : elle s'installe
par-dessus l'ancienne, sans perdre vos données.

## Connexion

Au tout premier lancement, l'application affiche ses **conditions d'utilisation** : lisez-les
puis appuyez sur **J'accepte** (la **Politique de confidentialité** est accessible depuis le
même écran). Cet écran ne réapparaît qu'en cas de changement important des conditions.

Ensuite, renseignez les identifiants fournis par votre fournisseur IPTV :

- **Nom de l'abonnement (facultatif)** : le nom sous lequel il apparaît dans la liste de vos
  abonnements (ex. « Salon ») ; laissé vide, l'adresse du serveur est utilisée. Il reste
  modifiable ensuite ;
- **Login** et **Mot de passe** de votre abonnement ;
- **Serveur** : l'adresse du serveur Xtream (ex. `http://exemple.com:8080`).

Appuyez sur **Connexion**. L'abonnement est mémorisé sur l'appareil : vous n'aurez pas à vous
reconnecter au prochain lancement.

### Plusieurs abonnements IPTV

Si vous avez plusieurs abonnements (par exemple chez deux fournisseurs), enregistrez-les tous
pour passer de l'un à l'autre sans ressaisir vos identifiants. Ils restent uniquement sur
l'appareil : ils ne sont jamais envoyés au compte de synchronisation.

- **Ajouter un abonnement** : **Paramètres → Changer d'abonnement → Ajouter un abonnement**,
  puis renseignez ses identifiants comme au premier lancement.
- **Changer d'abonnement** : **Paramètres → Changer d'abonnement**, puis choisissez-en un.
- **Au lancement**, avec plusieurs abonnements, l'écran **Choisissez un abonnement** les liste
  (avec leur date d'expiration). Sélectionnez-en un pour vous connecter ; les icônes à droite
  permettent de le modifier (nom, serveur, login, mot de passe) ou de le retirer de l'appareil. **Mes abonnements** ramène à cette
  liste depuis le formulaire de connexion.
- À la première connexion avec plusieurs abonnements, l'application demande s'il faut
  **Toujours utiliser le dernier abonnement** ou **Me demander à chaque lancement**. Ce choix
  se modifie à tout moment dans **Paramètres → Abonnement au démarrage**.
- **Paramètres → Supprimer l'abonnement** retire l'abonnement connecté de l'appareil.

Vos favoris, votre historique, votre progression et vos rappels sont partagés entre vos
abonnements :
l'application retrouve chez chaque fournisseur les contenus qu'il propose, une seule fois, puis
s'en souvient. Passer d'un abonnement à l'autre est donc immédiat, sans doublon, y compris si
deux appareils synchronisés utilisent chacun un abonnement différent.

## Naviguer dans l'application

L'application est organisée en sections, accessibles depuis :

- **un rail vertical à gauche** sur TV, tablette en paysage et ordinateur ;
- **une barre en bas de l'écran** sur téléphone.

Les sections sont : **Accueil**, **Favoris**, **Historique**, **Téléchargements** et
**Paramètres**. La TV, les Films et les Séries s'ouvrent depuis l'Accueil.

### À la télécommande (Android TV)

| Touche | Action |
|---|---|
| Flèches | Déplacer la sélection (l'élément sélectionné est agrandi et entouré) |
| OK | Ouvrir / lire l'élément sélectionné |
| OK maintenu | Ouvrir les options de l'élément (voir [Options d'un média](#options-dun-média-appui-long)) |
| Retour | Revenir à l'écran précédent ; depuis une section principale, appuyer deux fois pour quitter l'application |
| Lecture/Pause, ⏪, ⏩ | Contrôler la lecture dans le lecteur |

Depuis le contenu d'une section, la flèche **gauche** ramène sur le rail de navigation.

### Au tactile et à la souris

Un tap (ou un clic) ouvre l'élément ; un **appui long** ouvre ses options.

## Accueil

- **Sur TV et ordinateur** : trois tuiles **TV**, **Films** et **Séries** (grandes sur TV,
  plus compactes sur ordinateur), suivies des rangées **Reprendre un film** et **Continuer une
  série**, l'une sous l'autre (l'écran défile en descendant sur la seconde). Pendant leur
  chargement, des cartes grisées animées tiennent leur place.
- **Sur téléphone** : une grande carte pour reprendre le dernier contenu regardé, puis les
  rangées **Reprendre un film** et **Continuer une série** et une carte qui indique la date de
  dernière mise à jour des contenus avec un bouton **Actualiser** pour recharger chaînes, films
  et séries. L'écran défile s'il manque de place. La date d'expiration de l'abonnement est
  affichée en haut de l'écran.

La rangée **Reprendre un film** regroupe les films commencés. La rangée **Continuer une série**
propose, pour chaque série en cours, l'épisode à reprendre ou l'épisode suivant si le dernier
regardé est terminé (saison et épisode indiqués sous la série). Une série dont le dernier
épisode est terminé n'y apparaît plus. Sélectionnez une carte pour reprendre la lecture là où
vous l'aviez laissée. Une rangée vide n'est pas affichée.

## TV en direct

1. Depuis l'Accueil, ouvrez **TV**.
2. Choisissez une **catégorie** de chaînes.
3. Sélectionnez une **chaîne** pour la lire. Le programme en cours est indiqué sous chaque
   chaîne.

**Chaînes favorites** : un appui long sur une chaîne (OK maintenu à la télécommande, appui
long au tactile ou clic long) l'ajoute aux favoris, un nouvel appui long l'en retire (message
**… ajoutée aux chaînes favorites** / **… retirée des chaînes favorites**). Sur téléphone,
tablette et ordinateur, l'étoile à droite de chaque chaîne fait de même ; sur la TV, une étoile
jaune signale les chaînes favorites. Dans le lecteur, le bouton étoile (**Ajouter aux chaînes
favorites** / **Retirer des chaînes favorites**, en haut à droite) agit sur la chaîne en cours.
Les chaînes favorites sont regroupées dans la catégorie **★ Favoris**, en tête des catégories,
ouverte d'office à l'arrivée sur la TV. Avec un
[compte de synchronisation](#compte-de-synchronisation-et-profils), elles suivent le profil sur
tous vos appareils, et sont retrouvées chez un nouveau fournisseur IPTV si vous en changez.

**Zapping** (télécommande ou clavier, quand le lecteur a le focus, et en plein écran) :

- **CH+ / CH−** (ou **Page suivante / Page précédente** au clavier) : chaîne suivante ou
  précédente de la catégorie affichée (y compris **Favoris**) ;
- en **plein écran sur Android TV**, contrôles masqués : **↓** chaîne suivante, **↑** chaîne
  précédente (OK ou ←/→ affichent les contrôles) ;
- **chiffres** : tapez le numéro d'une chaîne, elle s'ouvre une seconde et demie après le
  dernier chiffre (**Aucune chaîne n°…** si le numéro n'existe pas chez votre fournisseur) ;
- **0** tapé seul, ou la touche « dernière chaîne » de la télécommande : retour à la chaîne
  regardée juste avant.

À chaque changement, le numéro et le nom de la chaîne s'affichent quelques secondes en haut à
gauche.

En haut de la liste :

- la **loupe** permet de rechercher une chaîne par son nom ;
- le bouton **Guide TV** affiche la grille des programmes des chaînes de la catégorie. Dans le
  guide, OK (ou un appui long / la touche Info) sur un programme affiche son résumé et,
  selon le cas, **Regarder le direct**, **Regarder depuis le début** (programme en cours) ou
  **Revoir** (programme passé). Ces deux dernières options ne sont proposées que si votre
  fournisseur enregistre la chaîne (replay / catch-up). Si la lecture d'un programme revu
  s'interrompt (problème de chargement), elle reprend automatiquement à l'endroit où elle
  s'est arrêtée (message **Problème de chargement, reprise à la même position...**). À la
  fin d'un programme revu, la lecture continue sur les programmes suivants de la chaîne,
  jusqu'à rattraper le direct. Pendant la relecture, le bouton **Programmes** du lecteur
  (à côté de **Retour au direct**) liste ces programmes, du premier revu jusqu'à celui
  **En cours** : OK sur l'un d'eux le revoit depuis son début, **Retour au direct** en bas de
  la liste reprend le direct. Les programmes de toutes les chaînes
  sont téléchargés en une fois et gardés quelques heures sur l'appareil : la toute première
  ouverture du guide peut prendre une à deux minutes, les suivantes sont immédiates. Les
  chaînes absentes de ce programme complet sont complétées une à une, plus lentement.
- **Rappel de programme** : sur un programme à venir du guide, **Me le rappeler** programme un
  rappel (une cloche s'affiche alors sur sa case ; **Annuler le rappel** le supprime). Une
  minute avant le début, une fenêtre **Rappel de programme** s'affiche par-dessus l'écran en
  cours, même pendant un film : **Regarder** bascule directement sur la chaîne en direct,
  **Me le rappeler dans 5 minutes** reporte le rappel (pratique pour finir ce que vous
  regardez : la fenêtre revient 5 minutes plus tard tant que le programme est à l'antenne),
  **Fermer** ignore le rappel. Un rappel manqué parce que l'application était fermée est
  présenté à l'ouverture tant que le programme est encore à l'antenne. Sur téléphone et
  tablette, une **notification** prévient en plus, même application fermée (l'autorisation
  d'afficher des notifications est demandée au premier rappel) ; la toucher ouvre
  l'application sur la fenêtre du rappel. Sur Android, pour que la notification arrive à
  l'heure exacte, l'application demande au premier rappel l'autorisation **Alarmes et
  rappels** (fenêtre **Rappels à l'heure exacte** : **Autoriser** ouvre l'écran d'Android, où
  il suffit d'activer RIPTV). Sans elle, Android peut retarder la notification jusqu'à une
  heure ; elle peut aussi être accordée plus tard dans les paramètres du téléphone. Avec un
  [compte de synchronisation](#compte-de-synchronisation-et-profils), les rappels suivent le profil sur
  tous vos appareils ; un rappel présenté sur l'un d'eux n'est plus présenté sur les autres.
- le bouton **Rappels** (icône cloche, juste après le Guide TV) liste tous les rappels
  programmés, par jour ; OK sur un rappel permet de l'annuler. La même liste est accessible
  dans **Paramètres → Rappels de programmes**.

Pendant la lecture d'une chaîne, le bouton **Reprendre au début** (en haut à droite du lecteur)
relit le programme en cours depuis son début, si la chaîne dispose du replay. Le bouton
**Retour au direct** permet ensuite de revenir au direct.

Pendant la relecture d'un programme **déjà terminé** (guide TV → **Revoir**), le bouton
**Télécharger le programme** (icône de téléchargement en haut à droite du lecteur, entre
**Lecture externe** et les paramètres) enregistre le programme entier dans le dossier de votre
choix, au format `.ts`. Il apparaît ensuite dans la section
[Téléchargements](#téléchargements) ; un nouvel appui pendant le téléchargement y mène
directement. Le bouton n'est pas proposé tant que le programme n'est pas terminé.

Quand le guide des programmes connaît le programme en cours (sur toutes les plateformes) :

- la **barre de progression** couvre tout le programme, de son heure de début (à gauche) à son
  heure de fin (à droite). L'**heure actuelle** est affichée au-dessus de la barre (icône
  d'horloge), ainsi que, pendant une relecture ou une recherche, l'heure d'antenne du moment
  regardé (icône ▶). La partie **grise** indique le moment du direct : impossible d'aller
  au-delà ;
- si la chaîne dispose du replay, **reculer** dans la barre (en la faisant glisser, ou sur
  Android TV avec les boutons ±30 s et les touches ⏪/⏩) relance le programme à cet endroit. Pendant cette relecture, la progression
  en couleur indique le moment regardé et la partie grise le moment du direct ; revenir
  jusqu'au moment du direct reprend le direct ;
- sur Android TV, en **plein écran**, la chaîne et le programme en cours (horaires et titre)
  sont rappelés en haut à gauche avec les contrôles (la chaîne seule si aucun programme n'est connu).

Le bouton **Lecture externe** (icône ↗ en haut à droite du lecteur) continue la
lecture dans une [application externe](#lecture-dans-une-application-externe) : le direct, ou
le programme repris depuis le début à l'endroit où vous en êtes (à la minute près).

## Films

1. Depuis l'Accueil, ouvrez **Films**.
2. Choisissez une catégorie, ou **Tous les films**.
3. Sélectionnez un film pour ouvrir sa **fiche** : affiche, durée, note globale, synopsis, acteurs.

La **note globale** (sur 10) est affichée dans une pastille ★ en haut à gauche de chaque
affiche de la liste, et à côté de la date sur la fiche. Elle n'apparaît pas si le serveur n'en
fournit aucune.

Les fiches des films et des séries s'affichent sur un fond flou tiré de leur image. Elles
indiquent les **genres**, la **réalisation** et le casting (**Avec**). Un genre ou un nom mis en
évidence (pastille encadrée) est cliquable : il ouvre la liste des autres films et séries du
catalogue correspondants. Quand il y a des deux, les onglets **Films (n)** et **Séries (n)**
permettent de passer de l'un à l'autre ; l'onglet ouvert d'abord est celui du type de la fiche
(films depuis un film, séries depuis une série). Un genre retrouve aussi les films et séries
des catégories du serveur qui portent son nom (ex. « Action »). Un acteur ou un réalisateur
est toujours cliquable : il retrouve sa filmographie présente dans votre catalogue, d'après la
base libre **Wikidata** (connexion Internet nécessaire, aucun réglage ni compte ; « Recherche
des films et séries avec … » s'affiche pendant la recherche, une à deux secondes, et le bouton
retour l'annule) ; si aucun autre contenu n'est trouvé, un message l'indique. Wikidata est surtout complet pour les films et les
rôles principaux : une série ou un second rôle peut manquer. Un genre affiché en simple texte n'a
pas d'autre contenu associé.
Sur Android TV, les flèches de la télécommande vont toujours au bouton ou à la pastille le plus
proche dans la direction appuyée.

Dans la liste des catégories, le bouton 🔍 recherche un film dans tout le catalogue. Dans la
liste des films d'une catégorie, le bouton 🔍 (en haut à droite) affiche un champ **Rechercher
dans cette liste** : seuls les films affichés (catégorie, filtres et tri en cours) dont le titre
contient le texte saisi restent visibles, sans tenir compte des accents ni des majuscules. Le
bouton ✕ ou le retour ferme la recherche et réaffiche toute la liste ; elle est aussi remise à
zéro en changeant de catégorie. Les films peuvent aussi être **triés** (alphabétique, note,
ajout récent ou ancien, date de sortie). La liste des séries d'une catégorie a le même bouton
de recherche.

Le bouton **Filtres** (entonnoir) de la liste des films et de la liste des séries permet de
n'afficher que les contenus d'un **genre**, d'une **décennie** (« Années 1990 »...) ou ayant
une **note minimale** (★ 5 à 8 et plus). Les critères se cumulent ; ils sont rappelés à côté du
nom de la catégorie et le bouton indique leur nombre. **Réinitialiser les filtres** les retire
tous, et ils sont aussi remis à zéro en changeant de catégorie. Le genre n'est proposé que si le
serveur le fournit dans la liste (souvent pour les séries, plus rarement pour les films) ;
l'année vient de la date de sortie ou, à défaut, de l'année indiquée dans le titre.

Depuis la fiche du film :

- **Lire** le film dans l'application (reprise automatique là où vous vous êtes arrêté) ;
- le lire dans une **application externe** ;
- voir la **bande-annonce** ;
- le **télécharger** ;
- l'**ajouter aux favoris**.

## Séries

1. Depuis l'Accueil, ouvrez **Séries**, puis choisissez une catégorie.
2. Sélectionnez une série : sa fiche affiche sa note globale, le synopsis et la liste des
   **saisons**, avec le nombre d'épisodes de chacune. Comme pour les films, la note globale
   apparaît aussi dans une pastille ★ sur chaque affiche de la liste des séries.
3. Sélectionnez une saison pour voir ses **épisodes** (sur le même fond flou que la fiche de la
   série).

Sur Android TV, la fiche s'ouvre avec le focus sur le premier **genre** ; la flèche bas passe
ensuite à la **réalisation**, au casting, puis aux saisons, dans cet ordre, sans faire disparaître
le haut de la fiche.

Pour chaque épisode, vous pouvez le lire, le lire dans une application externe, le télécharger
ou l'ajouter aux favoris. Une série entière ou une saison peut aussi être ajoutée aux favoris.

Chaque carte de saison indique combien de ses épisodes vous avez vus ; une pastille verte ✓ sur
son affiche signale une saison entièrement vue. Un synopsis de saison trop long se lit en entier
avec **Voir plus**, ou sur Android TV défile tout seul quand la saison a le focus. Un appui long sur une saison (ou **OK** maintenu sur la télécommande), ou le
bouton **Épisodes vus** en haut de la liste des épisodes, permet de :

- **Marquer la saison comme vue** ;
- **Marquer la saison comme non vue** ;
- **Marquer les saisons précédentes comme vues**, pratique pour reprendre une série déjà
  commencée ailleurs.

Les épisodes s'enchaînent automatiquement, y compris d'une saison à la suivante. Dans le
lecteur, le bouton **File de lecture** affiche tous les épisodes de la série — les précédents
comme les suivants, en s'ouvrant sur l'épisode en cours — et permet de passer directement à
l'un d'eux.

Pendant les dernières minutes d'un épisode (2 par défaut, réglable — ou désactivable — dans
**Paramètres → Bouton « Épisode suivant »**), un bouton **Épisode suivant**
permet de lancer
tout de suite l'épisode suivant, sans attendre la fin. Il apparaît seul en bas à droite de la
vidéo pendant 10 secondes, puis reste accessible avec les autres boutons du lecteur chaque fois
qu'ils sont affichés. Sur Android TV, il reçoit directement le focus pendant ces 10 secondes
(un appui sur **OK** suffit) ; ensuite, on l'atteint avec les flèches comme les autres boutons
(→ ou ↓ depuis le bouton d'avance de 30 secondes, ↑ depuis la barre de progression). Il ne
prend la couleur d'accent que lorsqu'il a le focus.

Le bouton en forme de dé (en haut de la liste des saisons et des épisodes) lance tous les
épisodes de la série dans un **ordre aléatoire**. Sur Android, un appui long (ou **OK**
maintenu sur la télécommande) propose de les **Lire dans l'application** ou de les **Lire dans
une application externe**.

## Le lecteur vidéo

- **Chargement** : pendant le démarrage d'un film ou d'un épisode, l'écran affiche son image,
  son titre (pour un épisode : la série, « Saison · Épisode » et le titre de l'épisode), l'année
  et la durée, et « Reprise à ... » quand la lecture reprend là où vous l'aviez laissée. Pour une
  chaîne, son logo et son nom.
- **Titre** : le titre du film (pour un épisode : la série, « Saison · Épisode » et le titre de
  l'épisode) est rappelé en haut à gauche avec les contrôles, y compris en plein écran.
- **Lecture / pause** : bouton central, ou touche Lecture/Pause de la télécommande.
- **Avancer / reculer** : boutons ±30 s, ou sur la télécommande les flèches gauche/droite sur
  la barre de progression et les touches ⏪/⏩. Le pas augmente si vous appuyez plusieurs fois
  de suite (10 s, puis 30 s, 1 min, 5 min).
- **Partie chargée** (Android TV) : pour un film ou un épisode, la partie grise de la barre de
  progression indique ce qui est déjà chargé.
- **Paramètres du lecteur** (icône en haut à droite) : choix de la piste **audio**, de la piste
  **vidéo** et des **sous-titres** — chaque piste est présentée par sa langue en toutes lettres
  (ex. « Français · VFF », « Anglais ») suivie de son format et de ses canaux ; en
  **Automatique**, la piste réellement utilisée est indiquée (« En cours : ... ») ; par défaut,
  **Aucun sous-titre** est sélectionné —, puis les options suivantes :
  - **Image** : **Format d'image** (Ajusté au mieux, Ajusté à l'écran (zoom), Étiré, 16:9,
    4:3, 21:9) et **Désentrelacement** (Automatique (images entrelacées), Toujours, Désactivé)
    — le mode automatique supprime les stries des chaînes TV diffusées en entrelacé.
  - **Synchronisation** : **Délai audio** et **Délai des sous-titres**, par pas de 50 ms avec
    les boutons −/+ ; appuyez sur la ligne pour revenir à 0.
  - **Lecture** : **Vitesse de lecture** (films et épisodes), **Taille des sous-titres** et
    **Minuteur de mise en veille** (met la lecture en pause après la durée choisie).
  - **Avancé** : **Accélération matérielle** (Automatique, Complète (décodage matériel direct)
    sur Android, Désactivée (décodage logiciel)) — pris en compte au prochain lancement de
    l'application — et **Mise en cache réseau** (durée mise en mémoire tampon avant de
    démarrer et après une coupure, utile sur une connexion instable).

  Le format d'image, le désentrelacement, la taille des sous-titres, l'accélération matérielle
  et la mise en cache sont mémorisés. Les délais, la vitesse et le minuteur sont remis à zéro
  en quittant le lecteur.

  Pour une série, la piste **audio** et les **sous-titres** choisis (y compris « Aucun
  sous-titre ») sont mémorisés pour cette série et réappliqués automatiquement aux épisodes
  suivants, même lors d'une prochaine séance, en retrouvant la même langue (par exemple la VF
  plutôt que la VO). Chaque profil a ses propres choix.
- Sur Android, quitter l'application (bouton Accueil) pendant un film, un épisode ou une
  chaîne en direct le fait passer en **image dans l'image** (petite fenêtre). Quitter le
  lecteur avec le bouton retour arrête au contraire la lecture, sans réduire l'application.

Sur TV, les contrôles apparaissent dès que vous appuyez sur une touche et disparaissent seuls
après quelques secondes. Votre progression est enregistrée automatiquement : un film ou un
épisode interrompu reprend là où vous l'avez laissé.

## Lecture dans une application externe

Si un flux ne s'affiche pas correctement dans le lecteur intégré (ex. certains flux 4K sur
Android TV), vous pouvez le lire avec une autre application installée : n'importe quel lecteur
vidéo sur Android (VLC…), **VLC, mpv, mpv.net,
MPC-HC, MPC-BE, PotPlayer ou SMPlayer** sur Windows, **VLC, mpv, Celluloid, SMPlayer ou
Haruna** sur Linux (y compris installés en Flatpak). Sur ordinateur, **Choisir un programme…**
permet aussi d'utiliser n'importe quel autre lecteur, en désignant son programme :

- **chaîne** : bouton **Lecture externe** (icône ↗ en haut à droite du lecteur, pendant la
  lecture de la chaîne) ;
- **film** : bouton dédié sur la fiche du film ;
- **épisode** : bouton dédié dans la liste des épisodes ;
- **épisodes aléatoires** : appui long sur le bouton en forme de dé, puis **Lire dans une
  application externe** ;
- **depuis Reprendre un film, Continuer une série, l'Historique ou les Favoris** : appui long,
  puis **Ouvrir dans un lecteur externe**.

L'application utilisée se choisit dans **Paramètres → Lecteur externe** :

- **Demander à chaque fois** (par défaut) : la liste des lecteurs installés est proposée à
  chaque lecture ;
- ou une application précise, utilisée ensuite automatiquement. Son nom est affiché sous
  l'option ;
- sur ordinateur, **Choisir un programme…** : n'importe quel lecteur, désigné par son
  programme (ex. `vlc.exe`), retenu ensuite comme lecteur externe.

Le nom du film, de l'épisode, de la chaîne ou du programme est transmis à l'application externe,
qui l'affiche (par exemple en pause dans VLC) à la place de l'identifiant du flux.
Un film ou un épisode déjà entamé reprend dans VLC là où vous l'aviez laissé dans
l'application (aussi dans mpv, MPC-HC, MPC-BE et PotPlayer sur ordinateur). À l'inverse, en
quittant VLC (ou MX Player, Just Player) sur Android, ou mpv sur ordinateur, l'endroit atteint
est enregistré comme avec le lecteur intégré : progression, sections **Reprendre un film** et
**Continuer une série**, état « vu » sont mis à jour et synchronisés avec votre profil.

Pour un épisode, les épisodes suivants (ou les épisodes tirés au hasard) sont aussi envoyés à
l'application externe pour s'enchaîner, comme dans le lecteur intégré : c'est le cas avec VLC
et MX Player (et sur ordinateur VLC, mpv, mpv.net, MPC-HC, MPC-BE, SMPlayer, Celluloid et
Haruna), les autres applications ne lisent que le premier épisode.

Le lecteur intégré est arrêté avant d'ouvrir l'application externe : si votre abonnement
n'autorise qu'une connexion à la fois, le flux reste ainsi disponible pour l'autre
application.

## Favoris et historique

- **Favoris** : films, séries, saisons et épisodes ajoutés aux favoris (bouton cœur sur les
  fiches). Sélectionner un favori ouvre la fiche du film ou de la série, la saison, ou lance
  directement l'épisode.
- **Historique** : tout ce que vous avez regardé, avec une icône de progression (jaune :
  en cours, verte : terminé). Sélectionner une entrée reprend directement sa lecture.

Chaque entrée peut être supprimée avec l'icône corbeille à sa droite ; l'icône en haut de la
section vide toute la liste.

Un titre trop long pour tenir sur la ligne défile pour laisser lire sa fin : en permanence sur
téléphone et tablette, quand l'entrée est sélectionnée sur la TV ou l'ordinateur. Il en va de
même dans la section **Téléchargements**.

## Options d'un média (appui long)

Un **appui long** (ou **OK maintenu** sur la télécommande) sur une carte **Reprendre un film**
ou **Continuer une série**, une entrée de l'**Historique** ou un **Favori** ouvre un menu
d'options :

- **Ouvrir dans un lecteur externe** (film ou épisode) ;
- **Voir la fiche du film** / **Voir la fiche de la série** ;
- **Marquer comme vu** : le film disparaît de « Reprendre un film » (pour un épisode,
  « Continuer une série » propose le suivant) ;
- **Retirer de « Reprendre un film »** / **Retirer de « Continuer une série »** (en cours) ou
  **Marquer comme non vu** (déjà vu) : efface la progression, la prochaine lecture repart du
  début ;
- **Ajouter aux favoris** / **Retirer des favoris**.

Pour une série entière ou une saison en favori, seules la fiche de la série et l'option des
favoris sont proposées.

## Téléchargements

Les films et épisodes peuvent être téléchargés depuis leur fiche pour être regardés sans
connexion. La section **Téléchargements** affiche la progression (pause / reprise possibles)
et les fichiers terminés. À la lecture d'un fichier téléchargé, l'application demande si vous
voulez le lire dans l'application ou dans une application externe, puis propose de **Mémoriser ce choix ?**
(réponse **Non** sélectionnée par défaut).

Pendant un téléchargement, le bouton de téléchargement de la fiche du film ou de l'épisode
affiche le pourcentage d'avancement au centre d'un anneau de progression ; il ouvre la section
**Téléchargements** directement sur ce téléchargement.

Au tout premier téléchargement, l'avertissement **Téléchargements sous votre responsabilité**
s'affiche : un téléchargement enregistre sur l'appareil un contenu fourni par votre propre
fournisseur, et c'est à vous de vérifier que votre abonnement et la loi de votre pays vous y
autorisent. Choisissez **J'ai compris** pour continuer ; il ne sera plus affiché ensuite.

Pour supprimer un téléchargement, utilisez l'icône corbeille de sa ligne. Si le fichier est
encore présent sur l'appareil, l'application propose **Supprimer le fichier** (le retire aussi
de l'appareil) ou **Retirer de la liste uniquement** (le fichier est conservé).

### Choisir le dossier de téléchargement (Android et Android TV)

À chaque téléchargement, l'écran **Dossier de téléchargement** s'ouvre sur le dernier dossier
utilisé :

- **Dossiers Téléchargements** (recommandé) : le dossier **Téléchargements — <stockage>** de
  chaque stockage (interne, carte SD, disque ou clé USB). Utilisables sans aucune autorisation,
  et les fichiers y restent si l'application est désinstallée.
- **Emplacements** : le stockage interne et les stockages externes branchés, avec leur espace
  libre. Sélectionnez-en un pour parcourir ses dossiers.
- **Choisir ce dossier** enregistre le fichier dans le dossier affiché ; **Nouveau dossier** en
  crée un. Le bouton est grisé si l'application ne peut pas écrire dans le dossier.
- Pour enregistrer dans un autre dossier, sélectionnez **Autoriser l'écriture** : dans la
  fenêtre Android qui s'ouvre, choisissez ce dossier (ou la racine du disque), validez
  **Utiliser ce dossier** puis **Autoriser** ; l'autorisation est conservée pour les
  téléchargements suivants. Si le téléviseur ne propose pas cette fenêtre, le dossier
  Téléchargements du même disque s'ouvre à la place.
- **Dossiers de l'application** : un dossier propre à RIPTV sur chaque stockage, toujours
  utilisable en dernier recours. Son contenu est supprimé si l'application est désinstallée.
- Android 10 et versions antérieures : **Autoriser l'accès** demande la permission de stockage.

La touche retour remonte au dossier parent, puis aux emplacements.

## Paramètres

| Rubrique | Option | Rôle |
|---|---|---|
| Apparence | Thème | Thème clair ou sombre |
| | Langue | Français ou anglais (langue de l'appareil par défaut) |
| | Lecteur externe | Application utilisée pour la lecture externe (Android, Windows et Linux) |
| Lecture | Bouton « Épisode suivant » | Minutes avant la fin d'un épisode à partir desquelles le bouton apparaît (1, 2, 3 ou 5 min avant la fin), ou Désactivé |
| | Rappels de programmes | Liste des rappels programmés depuis le guide TV, par jour ; OK sur un rappel pour l'annuler |
| Abonnements IPTV | Changer d'abonnement | Passer à un autre abonnement enregistré, ou en ajouter un |
| Abonnements IPTV | Modifier l'abonnement | Nom affiché (par défaut, l'adresse du serveur), adresse du serveur, login et mot de passe de l'abonnement connecté. Les nouveaux identifiants sont vérifiés auprès du serveur avant d'être enregistrés ; s'ils changent, l'application se reconnecte et recharge toutes les données (chaînes, films, séries, guide TV) |
| Abonnements IPTV | Abonnement au démarrage | **Toujours utiliser le dernier abonnement** (connexion directe au lancement) ou **Me demander à chaque lancement** (écran de choix des abonnements) |
| Abonnements IPTV | URL de contrôle du serveur | Adresse consultée avant chaque connexion à cet abonnement pour mettre à jour automatiquement l'adresse du serveur si votre fournisseur en change |
| Abonnements IPTV | Supprimer l'abonnement | Retirer l'abonnement connecté de l'appareil (identifiants et données gardées en cache) |
| Synchronisation | Compte de synchronisation | Connexion / création du compte de synchronisation, **Mot de passe oublié ?** |
| | Profils | Choisir, créer, modifier ou supprimer un profil |
| | Synchroniser maintenant | Forcer la synchronisation du profil actif |
| | Modifier le mot de passe | Mot de passe du compte de synchronisation |
| RGPD | Exporter mes données | Enregistrer dans un dossier de votre choix un fichier JSON contenant toutes les données de votre compte de synchronisation conservées sur le serveur |
| | Supprimer le compte | Supprimer définitivement le compte de synchronisation, ses profils et leurs données (mot de passe demandé), en gardant ou non les données sur l'appareil |
| Informations | Conditions d'utilisation | Conditions d'utilisation de l'application (elle ne fournit aucune chaîne ni aucun contenu) |
| | Politique de confidentialité | Données enregistrées par l'application, durée de conservation et vos droits (connexion Internet nécessaire à la première consultation) |
| | Signaler un bug ou proposer une idée | Envoyer un message au développeur, avec ou sans compte : type (**Bug**, **Idée** ou **Autre**), message et, si vous souhaitez une réponse, votre adresse e-mail (pré-remplie avec celle du compte de synchronisation). La version de l'application, le type d'appareil, son système et la langue sont joints pour aider à corriger ; sur Android/Android TV, si l'application s'est arrêtée brutalement, un rapport de cet arrêt est affiché et peut être joint (**Joindre le rapport du dernier arrêt inattendu**) ; n'indiquez jamais vos identifiants IPTV |
| | Soutenir le projet | Faire un don, libre et sans contrepartie : page de dons et QR code à scanner avec votre téléphone (version GitHub sur Android/Android TV, Linux et Windows ; absent des versions Google Play et App Store) |
| | Rechercher des mises à jour | Vérifie si une nouvelle version est disponible, puis la télécharge et l'installe (version GitHub sur Android/Android TV, Linux et Windows). L'application le vérifie aussi toute seule à chaque lancement et vous propose la mise à jour |
| | Historique des versions | Liste de toutes les versions publiées, avec pour chacune un court résumé des nouveautés et corrections ; la version installée est signalée (Android/Android TV, Linux et Windows) |
| | À propos | Logo, version installée, auteur, contact, soutien au projet et licences open source |

## Compte de synchronisation et profils

Sans compte de synchronisation, vos favoris, vos chaînes favorites, votre historique, votre
progression et vos rappels de programmes restent enregistrés **uniquement sur l'appareil**.

Avec un compte (**Paramètres → Compte de synchronisation**, indépendant de votre abonnement
IPTV), ces données sont partagées entre tous vos appareils, comme sur Netflix :

- après la connexion, créez ou choisissez un **profil** (5 maximum par compte). Chaque profil
  a ses propres favoris, chaînes favorites, historique, progression et rappels de programmes ;
- chaque profil a un **nom**, une **couleur** (16 au choix) et un **avatar** (une icône parmi
  32 : visage, animal, étoile, fusée, manette, pizza...), choisis à sa création et modifiables
  ensuite (crayon à côté du profil). Sur mobile, les couleurs et les avatars s'affichent l'un
  sous l'autre ; sur Android TV et ordinateur, côte à côte. L'avatar du profil actif est rappelé dans **Paramètres → Profils** ;
- le dernier profil utilisé est retenu : pas besoin de le choisir à chaque lancement ;
- la synchronisation se fait automatiquement en arrière-plan. **Synchroniser maintenant**
  la lance à la demande et affiche un résumé (éléments récupérés et envoyés).

Le mot de passe du compte doit contenir **au moins 8 caractères**. **Modifier le mot de
passe** déconnecte le compte de vos autres appareils : reconnectez-vous-y avec le nouveau mot
de passe.

**Mot de passe oublié ?** (dans la fenêtre de connexion) : saisissez l'adresse e-mail du
compte puis **Envoyer la demande**. Le développeur reçoit la demande et vous envoie à cette
adresse un **mot de passe temporaire** (rien n'est envoyé automatiquement : comptez quelques
heures, voire un jour). Connectez-vous avec : la fenêtre **Choisissez un mot de passe**
s'affiche aussitôt, choisissez votre nouveau mot de passe puis **Enregistrer** (ou **Déconnexion**). Le mot de
passe temporaire expire au bout de 7 jours s'il n'est pas utilisé ; une fois expiré, faites
une nouvelle demande. Vos profils et vos données sont conservés ; la réinitialisation
déconnecte le compte de vos appareils.

**Paramètres → Exporter mes données** (rubrique RGPD) enregistre une copie de toutes les données
de votre compte conservées sur le serveur (compte, connexions, profils, favoris, historique,
progression, rappels), dans le dossier de votre choix.

**Paramètres → Supprimer le compte** (rubrique RGPD), après saisie du mot de passe, efface
immédiatement et définitivement du serveur le compte, tous ses profils et leurs données.
L'application demande ensuite si les données du profil actif doivent rester sur l'appareil :
**Garder sur l'appareil** les conserve (sans synchronisation), **Tout effacer** les supprime
aussi de l'appareil. Sans accès à l'application, la suppression se fait sur
https://api.sync.romainplique.fr/account/delete ou par e-mail (adresse indiquée dans
**À propos** → **Contact**). Un compte utilisé depuis aucun appareil
pendant 3 ans est supprimé automatiquement, avec toutes ses données.

Si le message « Session de synchronisation expirée » apparaît, reconnectez-vous au compte de
synchronisation dans les Paramètres.

## Questions fréquentes

**L'application fournit-elle des chaînes, des films ou des séries ?**
Non. RIPTV est uniquement un lecteur : il ne fournit, n'héberge et ne vend aucun contenu. Les
chaînes, films et séries affichés proviennent exclusivement de l'abonnement IPTV que vous avez
souscrit auprès d'un fournisseur et dont vous saisissez vous-même les identifiants (voir
**Paramètres → Conditions d'utilisation**).

**Quelle version de l'application est installée ?**
**Paramètres → À propos** affiche la version installée.

**Comment signaler un bug ou proposer une idée ?**
**Paramètres → Signaler un bug ou proposer une idée** (rubrique Informations) : choisissez le
type, décrivez le problème (ce que vous faisiez, ce qui s'est passé) ou votre idée, et indiquez
votre adresse e-mail si vous souhaitez une réponse. Aucun compte n'est nécessaire.

**L'application se ferme toute seule (Android/Android TV).**
Relancez-la, puis ouvrez **Paramètres → Signaler un bug ou proposer une idée** : le rapport du
dernier arrêt inattendu y est affiché et joint à votre message (option désactivable). Il n'est
jamais envoyé sans votre action et ne contient ni vos identifiants IPTV ni ce que vous regardiez.

**Une chaîne ou un film n'affiche pas d'image.**
Essayez la [lecture dans une application externe](#lecture-dans-une-application-externe).

**L'affiche d'un film, d'une série ou d'une saison est remplacée par une autre image ou par
une icône grise.**
Quand l'affiche principale est absente ou introuvable sur le serveur, l'application essaie les
autres images disponibles (couverture, image de fond, affiche de la série pour une saison...).
L'icône grise n'apparaît que si aucune image n'est disponible.

**Les vidéos 4K saccadent sur mon ordinateur.**
La 4K (souvent en HEVC) doit être décodée par la carte graphique : sur Windows et Linux,
l'application l'utilise automatiquement (**Accélération matérielle** sur **Automatique** dans
les options du lecteur). Sous Linux, il faut les pilotes VA-API (Intel : paquet
`intel-media-va-driver` ou `i965-va-driver` ; AMD : `mesa-va-drivers`) ou le pilote Nvidia
propriétaire. Si la carte graphique est trop ancienne pour décoder ce format (avant 2015-2016
environ), aucun lecteur ne pourra la lire de façon fluide : choisissez la version FHD/HD de la
chaîne ou du film.

**L'application externe se ferme aussitôt et je reviens sur RIPTV.**
Choisissez une autre application dans **Paramètres → Lecteur externe**. Si votre abonnement
n'autorise qu'une connexion, vérifiez qu'aucun autre appareil ne lit un flux au même moment.

**Les nouveaux films ou épisodes n'apparaissent pas.**
Pour ménager votre fournisseur, l'application garde les listes de chaînes, films et séries sur
l'appareil et ne les recharge d'elle-même que toutes les 12 heures (les fiches de films et de
séries : toutes les heures). Actualisez les contenus depuis l'Accueil (carte de mise à jour sur
téléphone) pour les recharger tout de suite.

**Le message « Le fournisseur IPTV limite temporairement les requêtes » s'affiche.**
Votre fournisseur bloque temporairement les comptes qui l'interrogent trop souvent. Les
chargements reprennent automatiquement à l'heure indiquée dans le message : évitez d'ici là de
relancer l'application ou de vous reconnecter, chaque essai pouvant prolonger le blocage. Le
blocage est mémorisé même si vous relancez l'application. En attendant, l'application démarre
avec les dernières listes enregistrées sur l'appareil, et la lecture des chaînes et des vidéos
reste en général possible.

**J'ai changé de fournisseur IPTV : mes favoris, mon historique ou mes rappels ne fonctionnent plus.**
Chaque fournisseur numérote ses films et séries à sa façon. Au chargement des contenus,
l'application retrouve automatiquement chez le nouveau fournisseur les films et séries de vos
favoris, de votre historique et de « Reprendre » (épisodes et saisons compris), ainsi que la
chaîne de vos rappels de programmes à venir et de vos chaînes favorites, et un message indique combien ont été retrouvés
(sauf si vous venez vous-même de changer d'abonnement). Un favori, une entrée d'historique ou un rappel
que le nouveau fournisseur ne propose pas reste dans vos listes avec la mention
**Indisponible chez votre fournisseur actuel** ; il redevient utilisable si vous revenez à un
abonnement qui le propose. Une chaîne favorite introuvable n'apparaît simplement plus dans la
catégorie **Favoris**, et y revient avec un abonnement qui la propose. Un contenu que le nouveau fournisseur ne propose pas, ou qui
porte le même titre qu'un autre contenu de la même année, reste dans vos listes tel quel :
l'application réessaie à chaque chargement.

**Mon fournisseur a changé l'adresse de son serveur.**
Renseignez l'**URL de contrôle du serveur** dans les Paramètres si votre fournisseur en
propose une, sinon déconnectez-vous puis reconnectez-vous avec la nouvelle adresse.

## Confidentialité et mentions légales

- **Conditions d'utilisation** : affichées au premier lancement (à accepter avant d'utiliser
  l'application), puis dans **Paramètres → Conditions d'utilisation**.
- **Politique de confidentialité** : **Paramètres → Politique de confidentialité** (connexion
  Internet nécessaire à la première consultation), ou en ligne sur
  https://api.sync.romainplique.fr/api/legal/privacy (en anglais : ajoutez `?lang=en`). Vos
  identifiants IPTV restent sur votre appareil ; l'application ne contient ni publicité, ni
  outil de mesure d'audience, ni traceur.
- **Vos données du compte de synchronisation** : export et suppression dans les Paramètres
  (voir [Compte de synchronisation et profils](#compte-de-synchronisation-et-profils)), ou
  suppression sans l'application sur https://api.sync.romainplique.fr/account/delete.
- **À propos** (**Paramètres → À propos**) : version installée, auteur, contact et licences
  open source des bibliothèques utilisées.

## Soutenir le projet

L'application est gratuite et le restera. Si elle vous plaît, vous pouvez soutenir son
développement par un don libre, sans contrepartie : https://ko-fi.com/romainplique (aussi dans
**Paramètres → Soutenir le projet**, avec un QR code à scanner depuis la TV).

## Bibliothèques tierces (LGPL)

Les versions Android, Windows et macOS embarquent **libmpv** et **FFmpeg**, sous licence LGPL, dans
les versions compilées par le projet [media_kit](https://github.com/media-kit/media-kit).
Leur code source et leurs scripts de compilation sont disponibles ici :

- Android : [media-kit/libmpv-android-video-build](https://github.com/media-kit/libmpv-android-video-build) (version `v1.1.7`)
- Windows : [media-kit/libmpv-win32-video-build](https://github.com/media-kit/libmpv-win32-video-build) (version `2023-09-24`)
- macOS : [media-kit/libmpv-darwin-build](https://github.com/media-kit/libmpv-darwin-build) (version `v0.6.0`)

La version Linux utilise la libmpv installée par votre distribution. Les licences complètes
sont consultables dans l'application : **Paramètres → À propos → Licences open source**.
