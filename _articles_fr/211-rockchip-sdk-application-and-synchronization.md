---
title: Guide d'application et de synchronisation de Rockchip SDK
description: Guide d'application et de synchronisation de Rockchip SDK — V1.1.8
excerpt: Guide d'application et de synchronisation de Rockchip SDK
translation_key: 211-rockchip-sdk-application-and-synchronization
slug: 211-rockchip-sdk-application-and-synchronization
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: development
products: []
tags:
- ArmSoM
- Rockchip
- SDK
- Git
- Repo
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide d'application et de synchronisation de Rockchip SDK

Basé sur les sources RK-YH-YF-801 V1.1.8 chinois et anglais (2025-10-24), en conservant l'application technique complète, l'autorisation, la synchronisation, la version SDK, l'outil et le contenu de dépannage. Le chapitre 4 original ne contient que des renseignements sur les contacts et les plaintes et est supprimé, ainsi que des pages de couverture juridique, d'audience et de révision; les autres numéros de chapitre demeurent inchangés. La matrice SDK de 143 lignes et les étoiles de recommandation sont des enregistrements de sources historiques, et non pas un état de maintenance actuel ou un engagement de soutien de la carte ArmSoM. Aucune application de compte, téléchargement, changement de clé, suppression du dépôt ou test matériel n'a été effectué.

Sécurité : soumettre uniquement la clé publique .pub, jamais les clés privées, les clés de crédit ou les jetons d'autorisation. La commande source -.ssh , qui permet d'archiver toutes les données ~/.ssh, peut inclure des clés privées; chiffrer et restreindre l'accès à cette sauvegarde. Clés sans mot de passe, StrictHostKeyLa vérification de non et l'acceptation d'hôtes inconnus dans la source ne sont pas des recommandations générales de sécurité : vérifier les empreintes digitales de l'hôte indépendamment et suivre les règles de protection des clés de votre organisation. Suppression du dépôt, --force-sync et opérations d'écrasement peuvent perdre des changements locaux; sauvegarder et vérifier les cibles exactes d'abord.

Différences de source : L'anglais dit trois fichiers d'autorisation mais ne liste que deux; le nombre chinois de deux est utilisé. Les outils Linux suivent les outils chinois plutôt que les outils anglais. Anglais 1.2.2 dit incorrectement les paquets de base ; son titre suit la synchronisation directe du serveur chinois. RK1808 est ajouté à la liste anglaise ToyBrick. La sous-section anglaise à clé publique affiche en fait un courriel d'activation du compte Redmine; cette capture d'écran originale est conservée avec cette clarification. La plupart des images d'interface sont chinoises/bilingues. Seules les images examinées sont utilisées, les pied de page de contact recadrés et les captures d'écran de contact seulement omises. Les commandes de la capture d'écran de la note de sortie sont tronquées horizontalement et ne doivent pas être traitées comme des commandes exécutables complètes.

Le code source est conservé littéralement et n'est pas exécutable garanti : le courriel ssh-keygen anglais contient la syntaxe de Markdown link, certaines options -p utilisent le dash –p, gitconfig inclut • puces, et le nom de fichier de sauvegarde est id_ras_backup.tag.gz. Vérifiez la syntaxe de commande réelle avant l'utilisation; ces problèmes de formatage et d'orthographe des sources ne sont pas corrigés silencieusement.

<!-- source:en p5 unit:38 -->

## 1. Manuel d'utilisation {#1-operating-manual}

<!-- source:en p5 unit:39 -->

Ce chapitre présente le processus de demande de Rockchip SDK, y compris la clé publique, le formulaire de demande de SDK et la fenêtre de réception des données.

<!-- source:en p5 unit:40 -->

### 1.1 Processus et étapes pour obtenir un SDK {#11-process-and-steps-for-obtaining-a-sdk}

<!-- source:en p5 unit:41 -->

Pour obtenir un SDK Rockchip, faites ce qui suit :

<!-- source:en p5 unit:42 -->

#### 1.1.1 Processus d'exploitation {#111-operating-process}

<!-- source:en p5 unit:43 -->

Le processus de demande pour le SDK Rockchip, y compris tous les matériaux logiciels libérés, est montré ci-dessous.

<!-- source:en p5 unit:43f -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p005-application-flow.webp)

<!-- source:en p5 unit:44 -->

#### 1.1.2 Remplir le formulaire d'enregistrement des renseignements {#112-fill-out-the-information-registration-form}

<!-- source:en p5 unit:45 -->

Si vous êtes un nouvel utilisateur qui établit pour la première fois une coopération avec Rockchip, après avoir signé l'accord d'affaires pertinent entre les deux parties, le système poussera le courriel de notification "Rockchip Customer Information Form" et remplira les informations d'inscription de votre entreprise comme suit:

<!-- source:en p6 unit:46 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p006-figure-01.webp)

<!-- source:en p6 unit:47 -->

Après avoir cliqué sur le lien « Remplir le formulaire d'information », les renseignements d'inscription sont les suivants :

<!-- source:en p7 unit:48 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p007-figure-01.webp)

<!-- source:en p7 unit:49 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p007-figure-02.webp)

<!-- source:en p8 unit:50 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p008-figure-01.webp)

<!-- source:en p8 unit:51 -->

#### 1.1.3 Fournir une fenêtre de réception des données {#113-provide-data-receiving-window}

<!-- source:en p8 unit:52 -->

La « fenêtre de réception de documents » désigne la personne désignée par votre entreprise pour coordonner avec Rockchip, responsable de la réception des informations de diffusion fournies par nous concernant les logiciels, le matériel et les plateformes. Selon notre politique, chaque entité juridique n'est assignée qu'un seul compte, qui devrait être géré et partagé au sein de votre organisation. Veuillez assurer une sauvegarde adéquate de tous les matériaux. Si le contact désigné change, veuillez en informer votre représentant d'affaires par courriel en temps opportun, afin que nous puissions mettre à jour nos dossiers et que vous ne manquiez pas d'importantes notifications futures. Remarque : Nous recommandons de définir le courriel de contact de la documentation comme adresse courriel partagée pour votre équipe de R-D (p. ex., xxrd@xx.com) afin d'éviter les renseignements manquants en raison des problèmes de transmission par les particuliers, qui pourraient avoir une incidence sur l'avancement du projet ou causer des pertes inutiles.

<!-- source:en p8 unit:53 -->

#### 1.1.4 Fournir un formulaire de demande de SDK {#114-provide-sdk-application-form}

<!-- source:en p8 unit:54 -->

Vous pouvez demander une ou plusieurs versions SDK. Comme Rockchip offre une large gamme de modèles de puces et de versions SDK correspondantes, veuillez consulter la liste suivante pour plus de détails (voir la section 2.1 2.1 Version officielle SDK ou visitez la plateforme Redmine : https://redmine.rock-chips.com/projects/fae/documents pour la liste de versions SDK supportée et les descriptions connexes). Veuillez fournir le numéro de version SDK requis en fonction de vos besoins et envoyer la demande en utilisant votre courriel de travail à votre contact d'affaires désigné Rockchip, afin qu'ils puissent compléter le processus d'inscription interne. Pour présenter une demande, veuillez inclure les renseignements suivants :

<!-- source:en p9 unit:55 -->

| Formulaire de supplémentation SDK Rockchip |  |
| --- | --- |
| NO. | Version du SDK à appliquer pour l'activation |
| 1 |  |
| 2 |  |
| 3 |  |
| 4 |  |
| 5 |  |
| 6 |  |
| 7 |  |

<!-- source:en p9 unit:56 -->

#### 1.1.5 Générer la clé publique {#115-generate-public-key}

<!-- source:en p9 unit:57 -->

Exécutez la commande suivante dans votre répertoire sur Ubuntu OS :

<!-- source:en p9 unit:58 -->

```text
xx@ubuntu:~$ cd ~
xx@ubuntu:~$ ssh-keygen -t rsa -C [user@rock-chips.com](mailto:user@rock-chips.com)
```

<!-- source:en p9 unit:59 -->

Remarque : Pour générer une clé publique, vous n'avez qu'à exécuter la commande ci-dessus, sans entrer un mot de passe. user@rock-chips.com est l'adresse courriel de votre entreprise, au lieu d'un courriel personnel. Après avoir exécuté la commande, le fichier de touche correspondant est généré dans le répertoire suivant :

<!-- source:en p9 unit:60 -->

```text
xx@ubuntu:~$ ls -l .ssh/
total 12
-rw------- 1 rockchip rockchip 1675 Oct 31 2018 id_rsa
-rw-r--r-- 1 rockchip rockchip 403 Oct 31 2018 id_rsa.pub
```

<!-- source:en p9 unit:61 -->

Veuillez conserver le fichier de clé privée id_rsa et le mot de passe correctement. Après que votre entreprise a reçu la notification par courriel de la soumission de clé publique Rockchip-SDK, veuillez soumettre la clé publique id_rsa.pub conformément aux instructions de courriel.Pour plus de détails, voir la section 1.1.6 1.1.6 Fournir des clés publiques.

<!-- source:en p10 unit:62 -->

#### 1.1.6 Fournir la clé publique {#116-provide-public-key}

<!-- source:en p10 unit:63 -->

Une fois que le contact d'affaires Rockchip désigné a terminé les procédures internes, le système enverra le courriel «Rockchip-SDK Public Key Submission» au besoin. Si votre entreprise est déjà stockée dans le système, il n'est pas nécessaire de le soumettre à nouveau, et l'e-mail ne sera plus envoyé. Ce courriel n'est déclenché que lors de la première collaboration entre les deux parties, lorsque votre entreprise , la clé publique n'a pas encore été enregistrée dans le système. Le contenu de l'email est le suivant:

<!-- source:en p10 unit:64 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p010-figure-01.webp)

<!-- source:en p10 unit:65 -->

Lorsque vous cliquez sur « Soumission de kit SDK », la page suivante apparaîtra :

<!-- source:en p11 unit:66 -->

![SDK](/assets/localized/figures/en/b01373c8a99501c979da.webp)

<!-- source:en p11 unit:67 -->

Veuillez copier et coller le contenu du fichier à clé publique de votre entreprise (`*.pub ) directement dans le champ désigné et le soumettre. Voir le chapitre 1.1.5 1.1.5 Générer la clé publique pour plus de détails. Le lien de soumission fourni par Rockchip pour la clé publique est valide pendant 7 jours. Si la soumission n'est pas terminée pendant cette période, le système enverra un courriel de rappel de la soumission -Rockchip-SDK, ainsi qu'une possibilité de prolongation de 24 heures. Si la soumission n'est toujours pas terminée après l'extension, vous devrez réappliquer et activer un nouveau lien de soumission.

<!-- source:en p12 unit:68 -->

![SDK](/assets/localized/figures/en/372deb2e5daaea81227c.webp)

<!-- source:en p12 unit:69 -->

#### 1.1.7 Sauvegarde de la clé publique {#117-backup-public-key}

<!-- source:en p12 unit:70 -->

Veuillez sauvegarder correctement la clé publique de votre entreprise pour éviter la perte et l'échec de synchroniser le code avec le serveur Rockchip.

<!-- source:en p12 unit:71 -->

```text
xx@ubuntu:~$ tar zcvf id_ras_backup.tag.gz ~/.ssh
```

<!-- source:en p12 unit:72 -->

#### 1.1.8 Changer la clé publique {#118-change-the-public-key}

<!-- source:en p12 unit:73 -->

Veuillez garder la paire de clés publique-privée générée en toute sécurité. Cette clé est indépendante des remplacements de serveur ou d'autres changements de système, et n'a pas besoin d'être mise à jour fréquemment. Il n'affectera pas la synchronisation SDK. Si la paire de clés est perdue ou doit être remplacée en raison de circonstances particulières, veuillez communiquer avec le représentant d'affaires Rockchip approprié par courriel. Une fois le processus d'examen et d'approbation interne terminé, le système renverra le lien de présentation à clé publique vers vous. Le contenu du courriel connexe est le suivant :

<!-- source:en p13 unit:74 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p013-figure-01.webp)

<!-- source:en p13 unit:75 -->

Ce lien est valable 7 jours, si la date limite est dépassée, le lien expirera et une nouvelle demande sera nécessaire. Dès réception de la notification, veuillez soumettre une nouvelle clé publique dès que possible. Après la soumission réussie, le système redirigera vers la page suivante :

<!-- source:en p14 unit:76 -->

![SDK](/assets/localized/figures/en/5cb7fba3a36dbf336a27.webp)

<!-- source:en p14 unit:77 -->

Une fois que le processus de mise à jour de la clé publique a été archivé et activé par Rockchip, vous recevrez un courriel de notification généré par le système intitulé « Rockchip - Public Key Update Success », indiquant que la clé publique est maintenant officiellement en vigueur. Le contenu de l'email est le suivant:

<!-- source:en p15 unit:78 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p015-figure-01.webp)

<!-- source:en p15 unit:79 -->

### 1.2 Comment accéder au SDK {#12-how-to-get-access-to-the-sdk}

<!-- source:en p15 unit:80 -->

Lorsque le processus interne de Rockchip continue à l'étape suivante, vous recevrez ensuite une notification par courriel « Rockchip-SDK a été activé » envoyée par le système :

<!-- source:en p16 unit:81 -->

![SDK](/assets/localized/figures/en/2e32e201be1483826052.webp)

<!-- source:en p16 unit:82 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p016-figure-02.webp)

<!-- source:en p17 unit:83 -->

À mesure que les versions du SDK évoluent, les fonctionnalités sont améliorées et les niveaux de sécurité sont progressivement améliorés, ce qui entraîne une augmentation du nombre de codes dans le SDK. Actuellement, il y a deux façons d'obtenir le SDK : Synchroniser directement avec le serveur pour télécharger le code source complet avec le paquet de base SDK. Téléchargez le paquet SDK de base d'abord, puis effectuez la synchronisation pour récupérer le code source complet.

<!-- source:en p17 unit:84 -->

#### 1.2.1 Mode d'authentification et d'autorisation (obligatoire) {#121-authentication-and-authorization-mode-mandatory}

<!-- source:en p17 unit:85 -->

Afin de maintenir la sécurité du serveur de code, nous avons augmenté la vérification secondaire requise de la permission de téléchargement. Obtenez le script d'autorisation de téléchargement en utilisant la méthode git clone, cette méthode vous oblige à entrer manuellement votre compte Gerrit, l'adresse électronique de contact de documentation désignée et le nom de votre fichier clé privé. Les étapes détaillées sont les suivantes : a. Obtenir le script

<!-- source:en p17 unit:86 -->

```text
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/script
```

<!-- source:en p17 unit:87 -->

b. Lance le script

<!-- source:en p17 unit:88 -->

```text
xx@ubuntu:~$ ./Generate-Credential.x
```

<!-- source:en p17 unit:89 -->

Passez au répertoire où le script est situé et lancez-le. Entrez votre compte Gerrit, le contact de documentation et le nom du fichier clé privé. Après la vérification de la clé et du compte, vous obtiendrez l'autorisation de téléchargement et de synchronisation.

<!-- source:en p17 unit:90 -->

```text
└── script
├── Generate-Credential.x
└── README.md
```

<!-- source:en p17 unit:91 -->

c. Exemple de l'exécution du script

<!-- source:en p17 unit:92 -->

```text
Please input your username (make sure to use the username exactly the same as the one in RK
email!!): Gerrit_Account
Please input your email (make sure to use the company email address!!): data_owner_email
Please input your SSH private key filename (e.g. id_rsa): id_rsa
```

<!-- source:en p17 unit:93 -->

Si les informations suivantes sont affichées, le script est exécuté avec succès.

<!-- source:en p18 unit:94 -->

```text
Your Credential check has passed
New git credential will be added into your history!!
You are All Set!!
```

<!-- source:en p18 unit:95 -->

Lorsque la sortie finale affiche l'invite suivante, elle indique que l'exécution du script a échoué. Veuillez consulter la section 5.1 Q & A pour vérifier si le problème est causé par des problèmes de configuration, ou pour vérifier si les dispositifs de sécurité locaux de votre entreprise bloquent la communication du protocole de téléchargement (SSH).

<!-- source:en p18 unit:96 -->

```text
Credential mismatch issue, please refer to the instruction documents attached to the
Rockchip-SDK Ready email to correctly configure the gerrit account and ssh key.
Do you want to retry (y/n)?
```

<!-- source:en p18 unit:97 -->

L'exécution réussie du script d'autorisation générera également les deux fichiers suivants

<!-- source:en p18 unit:98 -->

```text
└──~/.gitconfig # Contains Gerrit account information and configuration
└──~/.git-credentials # Contains the Gerrit account corresponding to the HTTPS download
authorization
```

<!-- source:en p18 unit:99 -->

Remarque : Après avoir reçu le compte, veuillez vous assurer d'utiliser la clé privée correspondant à la clé publique que vous avez soumise plus tôt (le fichier de clé privée devrait avoir la permission 600, et le nom du fichier de clé privée devrait être id_rsa ) pour exécuter le script. Une fois que le périphérique local est lié, vous pourrez télécharger les données normalement. L'autorisation de téléchargement est liée au compte système local qui exécute le script d'autorisation et est enregistrée dans le répertoire Accueil de ce compte. Si vous copiez les fichiers ~/.gitconfig et ~/.git-credentials dans le répertoire Home d'un autre périphérique ou compte utilisateur, vous pouvez également effectuer des téléchargements directement via le protocole HTTPS. Par conséquent, avant de commencer un téléchargement, veuillez vous assurer que les fichiers d'autorisation requis existent dans le répertoire Home du compte système local. L'exécution de ce script de réautorisation générera une nouvelle autorisation, et l'ancienne autorisation de téléchargement deviendra automatiquement invalide.

<!-- source:en p18 unit:100 -->

#### 1.2.2 Téléchargement direct et synchronisation depuis le serveur {#122-direct-download-and-synchronization-from-the-server}

<!-- source:en p18 unit:101 -->

Dans le « SDK Notification Email », vous trouverez le document de notes de sortie SDK correspondant, qui comprend l'adresse de téléchargement (repo) et la méthode de synchronisation du code téléchargé. L'exemple suivant utilise "Rockchip_Android13_SDK_Developer_Guide_CN.pdf" :

<!-- source:en p19 unit:102 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p019-figure-01.webp)

<!-- source:en p19 unit:103 -->

Pour plus de détails, voir la section 1.2.1 1.2.1 Vérification de l'autorisation.

<!-- source:en p19 unit:104 -->

#### 1.2.3 fournit des méthodes pour télécharger le paquet de base {#123-provides-methods-for-downloading-the-base-package}

<!-- source:en p19 unit:105 -->

Le paquet de base que nous fournissons comprend le code fonctionnel initial, les outils de développement, la documentation et les enregistrements de version de chaque dépôt. Comme certaines versions SDK dépassent 100GB, le temps de téléchargement (sync) peut être imprévisible en raison des limitations de vitesse du réseau. Pour gagner du temps, vous pouvez d'abord copier le paquet SDK de base et ensuite effectuer la synchronisation, ce qui permet de réduire le temps nécessaire pour télécharger l'ensemble du code du projet. Veuillez noter que ce paquet de base n'est que la version initiale. Rockchip offre trois méthodes de téléchargement pour votre commodité, comme indiqué ci-dessous : Important Note : Ce paquet de base ne contient pas le code source SDK complet. Vous devez effectuer la synchronisation (sync) avec le serveur de Rockchip pour obtenir la version complète et assurer la stabilité et la fiabilité du système. a. Téléchargement FTP Comme indiqué ci-dessus, la méthode de téléchargement FTP fournie comprend des informations spécifiques à votre entreprise : adresse FTP, méthode de connexion, numéro de port, compte FTP et mot de passe. Puisque la vitesse de téléchargement FTP peut être instable et que le SDK Android est lui-même grand, nous vous recommandons d'envisager les deux méthodes de téléchargement alternatives suivantes: b. Télécharger sur place

<!-- source:en p20 unit:106 -->

Le lien de réservation sur place est valable 7 jours. Après l'expiration, vous devrez présenter une nouvelle demande. Rockchip fournit des services de copie SDK sur place dans trois bureaux : Fuzhou, Shenzhen et Shanghai. Vous pouvez choisir l'endroit le plus proche pour le rendez-vous. Après avoir cliqué sur "Reservation de téléchargement sur place", une fenêtre apparaîtra comme indiqué ci-dessous:

<!-- source:en p20 unit:107 -->

![SDK](/assets/localized/figures/en/f993d702b6785c81b4d5.webp)

<!-- source:en p20 unit:108 -->

Veuillez indiquer le nom, le numéro de téléphone, l'adresse électronique de la personne-ressource, l'emplacement du bureau Rockchip (Fuzhou, Shenzhen ou Shanghai) et le temps de visite prévu selon les instructions ci-dessus. Une fois soumis avec succès, le message de confirmation suivant s'affiche :

<!-- source:en p21 unit:109 -->

![SDK](/assets/localized/figures/en/5cb7fba3a36dbf336a27.webp)

<!-- source:en p21 unit:110 -->

Après une réservation réussie, la personne-ressource recevra un courriel du système Rockchip intitulé «Rockchip-SDK On-site Download Reservation Information». Le contenu de l'email est le suivant:

<!-- source:en p22 unit:111 -->

![SDK](/assets/localized/figures/en/3bc3cdd8c0109fbcad5b.webp)

<!-- source:en p23 unit:113 -->

Après avoir reçu la notification par e-mail, veuillez arriver à l'emplacement sélectionné à temps selon votre réservation, en apportant un disque dur externe haute capacité ou un autre périphérique de stockage qui prend en charge une interface USB 3.0 pour assurer la compatibilité avec les systèmes hôtes Rockchip. Si vous avez besoin de plusieurs versions SDK, il est recommandé que votre périphérique de stockage dispose d'au moins 512GB d'espace disponible pour éviter tout retard en raison de la capacité insuffisante. Si vous avez des changements à votre visite prévue, veuillez en informer la personne-ressource désignée le plus tôt possible afin d'éviter d'affecter la coordination et le calendrier de votre projet. c. Livraison de disque Comme indiqué dans la figure ci-dessus sous -Mailing Hardware Method, , s'il vous plaît envoyer votre disque dur externe haute capacité ou autre périphérique de stockage (doit soutenir USB 3.0 pour la compatibilité avec les hôtes Rockchip). Si plusieurs versions SDK sont nécessaires, il est recommandé de réserver au moins 512GB d'espace libre sur l'appareil. Une fois que nous aurons reçu votre colis, Rockchip fera en sorte que SF Express le retourne dans un délai d'un jour ouvrable.

<!-- source:en p23 unit:114 -->

### 1.3 Mode de téléchargement synchronisé par le serveur {#13-download-mode-synchronized-by-the-server}

<!-- source:en p23 unit:115 -->

Le SDK obtenu de Rockchip par copie sur place ou téléchargement FTP n'est qu'un paquet de base. Pour obtenir la version complète, vous devez effectuer une mise à jour de synchronisation sur le réseau en fonction de ce paquet. Pour les instructions et procédures détaillées de synchronisation, veuillez consulter le Rockchip_Android13_SDK_Developer_Guide_EN.pdf . On trouvera ci-après un aperçu de la situation :

<!-- source:en p23 unit:116 -->

#### 1.3.1 Vérifier l'intégrité du fichier {#131-check-file-integrity}

<!-- source:en p23 unit:117 -->

Les paquets SDK compressés obtenus par FTP, copie sur place ou livraison sur disque peuvent rencontrer des erreurs pendant le processus de transfert. Après avoir copié les fichiers dans votre environnement de développement, il est nécessaire de vérifier leur intégrité. Par exemple, prenez le fichier Rockchip_Android13.0_SDK_RELEASE.tar.gz . Une valeur de somme de contrôle MD5 pour ce fichier est fournie dans un fichier séparé à côté du paquet *.tar.gz. D'autres versions SDK auront également leurs valeurs correspondantes MD5 fournies de la même manière.

<!-- source:en p23 unit:118 -->

```text
xx@ubuntu:~$ md5sum Rockchip_Android13.0_SDK_RELEASE.tar.gz*
cb37437acfdd4d10cbae1809ee37c91d  Rockchip_Android13.0_SDK_RELEASE.tar.gz00
7a446207302810dfe08e386c9018faed  Rockchip_Android13.0_SDK_RELEASE.tar.gz01
68a68fe3127f0a9b8a97727b2fd27106  Rockchip_Android13.0_SDK_RELEASE.tar.gz02
4a6b06b48709eb0357e3aa5b18ba63d4  Rockchip_Android13.0_SDK_RELEASE.tar.gz03
b24083f7c4d36bba730e421d2c0a444b  Rockchip_Android13.0_SDK_RELEASE.tar.gz04
362641e26f93c600f12ea21bd178dac9  Rockchip_Android13.0_SDK_RELEASE.tar.gz05
97d0ab6b7d9d523496544605eaedf6f2  Rockchip_Android13.0_SDK_RELEASE.tar.gz06
d8958db52f86982490b66732e6daf0ea  Rockchip_Android13.0_SDK_RELEASE.tar.gz07
7f65e490ef4541997dd21c559262ca1e  Rockchip_Android13.0_SDK_RELEASE.tar.gz08
942f811b75b58aacb73628a6e3a304a5  Rockchip_Android13.0_SDK_RELEASE.tar.gz09
8f742ea39960725d7f6d8660e6974b48  Rockchip_Android13.0_SDK_RELEASE.tar.gz10
4d4342750dc746dbe5e2b9fc93254eb7  Rockchip_Android13.0_SDK_RELEASE.tar.gz11
0c15e71f234fb242b0b494cf25382672  Rockchip_Android13.0_SDK_RELEASE.tar.gz12
921b93b045f9d1d71f308d8d9df4e3ca  Rockchip_Android13.0_SDK_RELEASE.tar.gz13
22c9261fa4e3700287c525ec25075691  Rockchip_Android13.0_SDK_RELEASE.tar.gz14
```

<!-- source:en p24 unit:119 -->

Après avoir exécuté la commande md5sum, comparez la valeur de sortie MD5 avec celle fournie par Rockchip. Si les deux valeurs correspondent exactement, cela signifie que le fichier compressé est complet et intact. Si elles diffèrent, le fichier est corrompu et doit être copié ou téléchargé à nouveau.

<!-- source:en p24 unit:120 -->

#### 1.3.2 Mettre à jour la méthode SDK {#132-update-the-sdk-method}

<!-- source:en p24 unit:121 -->

Le Rockchip SDK ne sera officiellement publié qu'après avoir passé les normes d'essai et d'acceptation internes. Comme la stabilité et la maturité du SDK sont progressivement améliorées par de multiples itérations et mises à jour, vous devez régulièrement synchroniser avec le serveur Rockchip pour maintenir le code à jour, vous permettant de découvrir de nouvelles fonctionnalités de la plate-forme et la robustesse du système. Pour des informations détaillées sur la version SDK, veuillez consulter les notes de publication (comme le « Rockchip_Android13_SDK_Developer_Guide_CN.pdf »). Pour les méthodes de synchronisation SDK et le dépannage, veuillez consulter la section 5.4 5.4 Gestion des exceptions de synchronisation SDK.

<!-- source:en p24 unit:122 -->

### 1.4 Processus et méthode d'obtention des données matérielles {#14-process-and-method-of-obtaining-hardware-data}

<!-- source:en p24 unit:123 -->

La documentation matérielle Rockchip et SDK KIT sont fournies séparément. Le processus d'application de documentation matérielle est montré ci-dessous.

<!-- source:en p24 unit:123f -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p024-hardware-flow.webp)

<!-- source:en p24 unit:125 -->

La documentation matérielle de Rockchip est catégorisée par plateforme de puces, et vous pouvez demander des ressources pour une ou plusieurs plateformes à la fois. La documentation comprend principalement des conceptions de référence matérielle de la plate-forme, comme des solutions d'alimentation, des modèles de DDR, des lignes directrices sur la conception matérielle et des références de conception pour les caractéristiques clés. Lors de la conception du matériel produit, vous devez prêter attention aux points suivants : a. La solution de gestion de l'énergie doit utiliser la solution fournie dans la conception de référence. b. Le modèle de DDR doit être utilisé directement à partir du modèle correspondant dans le modèle de référence, sans modification. c. Les composants clés doivent utiliser la liste des composants clés fournie par Rockchip (tels que DDR, eMMC, Flash, WiFi/BT, Caméra, etc.). d. La documentation doit être tenue à jour, car Rockchip continuera à l'optimiser. Si vous n'avez pas l'intention de suivre les directives ci-dessus dans votre conception matérielle, veuillez confirmer à l'avance avec le contact d'affaires Rockchip correspondant. Sinon, l'équipe technique Rockchip ne pourra peut-être pas fournir un soutien technique stable et efficace, ce qui pourrait nuire à votre calendrier de projet.

<!-- source:en p25 unit:126 -->

Vous pouvez également vérifier l'état de mise à jour de la documentation matérielle Rockchip ici: https://redmine.rock-chips.com/projects/fae/documents (Hardware reference design version list). Si la version de la documentation que vous avez reçue est inférieure à celle de cette liste, veuillez contacter le contact de documentation Rockchip pour obtenir la dernière version et améliorer l'efficacité du développement du projet.

<!-- source:en p25 unit:127 -->

## 2. Version SDK {#2-sdk-version}

<!-- source:en p25 unit:128 -->

Cette section présente principalement les méthodes d'obtention du SDK Rockchip. Actuellement, le fonctionnaire offre trois canaux : a. Serveur interne Rockchip : Cette méthode nécessite de suivre le processus d'application officiel SDK pour obtenir le SDK. b. Dépôt GitHub Open-source : Le SDK est disponible au public pour téléchargement, et aucun processus d'application n'est nécessaire. c. Toybrick Open-source Community: fournit des téléchargements SDK pour certaines plateformes, également sans nécessiter un processus d'application.

<!-- source:en p25 unit:129 -->

### 2.1 Version officielle du SDK {#21-official-sdk-version}

<!-- source:en p25 unit:130 -->

Voici les versions Android OS et Linux OS prises en charge par les puces Rockchip, ainsi que des informations détaillées sur les types de produits pris en charge par chaque version et le niveau actuel de support technique: Note: a. Pour des informations détaillées sur toutes les versions SDK, veuillez consulter la liste et l'explication des versions supportées par SDK : https://redmine.rock-chips.com/documents/54 b. L'indice de recommandation reflète l'orientation actuelle de maintenance des principales versions SDK de Rockchip. Lors de la sélection d'une version SDK pour votre projet, veuillez vous référer à ce paramètre. c. Les deux versions Android SDK actuellement en maintenance à long terme pour les produits industriels sont: RK3399_ANDROID7.1-Industrie-SDK_V1.0 RK3288_ANDROID7.1_TABLET-SDK_V1.00_20170629 d. La version Android Express comprend le paquet GMS et est destinée aux utilisateurs qui sont certifiés par Google et qui ont des identifiants MADA. Si vous avez besoin de cette version, veuillez demander la version express; la version Android standard ne comprend pas le paquet GMS. e. Pour des explications concernant les lettres suffixes de puces, veuillez consulter la fiche technique correspondante. S--> Indique le modèle de version de paquet de petite taille; M--> Indique le modèle qui est conforme à la version de réglementation du véhicule; J--> Indique le modèle qui est conforme à la version de réglementation de l'industrie; K--> Indique le modèle qui est conforme à la plus large gamme de versions de température (p. ex. -20°C ~ 85°C ou -40°C~85°C, etc. Pour plus de détails, veuillez consulter la fiche technique correspondante;

<!-- source:en p26 unit:131 -->

-S-->Indique la galette pour SMIC. f. Les versions SDK pour les formulaires de produits tels que NAS, NVR, contrôleurs d'affichage, tableaux SoC, boîtes de calcul de bord, et PCIe interconnects: RK3588_Rockchip_Linux_SDK-SmartHub RK3576_Rockchip_Linux_SDK-SmartHub RK3568_Rockchip_Linux_SDK-SmartHub

<!-- source:en p27 unit:132 -->

| Puce | Version SDK (identificateur de source) | Recommandation |
| --- | --- | --- |
| RK3588(S/J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3588(S/J/M) | <code>RK3588_Rockchip_Android15.0(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_Rockchip_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3588(S/J/M) | <code>RK3588_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_Android12_SDK_Release-Car</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_RKTTS_SDK</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_IPC_SDK_202205</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_QNX_AAOS12_SDK</code> | <code>**</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX6.1_SDK_RELEASE</code> | <code>*****</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX_EDGE_SDK_202206</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_Rockchip_Linux_SDK-SmartHub</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX_NVR_SDK_Release_V1.0.0_20220304</code> | <code>*</code> |
| RK3576(S/J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3576(S/J/M) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576M_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576M_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576_Android11_CloudDesk_SDK</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_Android9.0_SDK_Release</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_NVR_SDK</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rk3576_RKTTS_SDK</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_LINUX6.1_SDK</code> | <code>*****</code> |
| RK3576(S/J/M) | <code>RK3576_Rockchip_Linux_SDK-SmartHub</code> | <code>**</code> |
| RK3568/6(J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3568/6(J/M) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3568/6(J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3568/6(J/M) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568(6)_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568(6)_ANDROID11.0_SDK_RELEASE_V1.0.0_20210106</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3566_ANDROID11.0_EBOOK_SDK_RELEASE_V1.0.0_20210126</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_ANDROID11_CLOUDDESK_SDK_202307</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_AMP_SDK_RELEASE</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_NVR_SDK_V1.4.0_20220611</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568_RK3566_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3568/6(J/M) | <code>RK3568_Rockchip_Linux_SDK-SmartHub</code> | <code>**</code> |
| RK3568/6(J/M) | <code>RK356X_STANDALONE_SDK_RELEASE_V1.0.0_20210713</code> | <code>*</code> |
| RK3562(J) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3562(J) | <code>RK3562_Android15.0(express version)</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Android14.0(express version)</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>**</code> |
| RK3562(J) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3562(J) | <code>RK3528_ANDROID9.0-Box_ALPHA_V0.0.1_20221202</code> | <code>*</code> |
| RK3562(J) | <code>RK3562_RKTTS_SDK</code> | <code>*</code> |
| RK3562(J) | <code>RK3562_LINUX5.10_SDK_V1.0.0_20230620</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3528(J/A) | <code>RK3528_Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>*****</code> |
| RK3528(J/A) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3528(J/A) | <code>RK3528_ANDROID9.0-Box_ALPHA_V0.0.1_20221202</code> | <code>*</code> |
| RK3528(J/A) | <code>Rockchip_RK3528_Linux_SDK_20230410</code> | <code>*****</code> |
| RK3506(J) | <code>RK3506_Linux6.1_SDK</code> | <code>*****</code> |
| RK3506(J) | <code>RK3506_RT-Thread_SDK_Release</code> | <code>**</code> |
| RK3399(K) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3399(K) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3399(K) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3399(K) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>**</code> |
| RK3399(K) | <code>RK3399_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_ANDROID11.0_SDK_RELEASE_V1.0.0_20210106</code> | <code>*</code> |
| RK3399(K) | <code>Rockchip_Android10.0_SDK_Release_20191211</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_Android9.0_SDK_V1.0_20190104</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_Android8.1_SDK_V1.00_20180517</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_ANDROID7.1-Industry-SDK_V1.0</code> | <code>***</code> |
| RK3399(K) | <code>RK3399_LINUX6.1_SDK_RELEASE</code> | <code>*****</code> |
| RK3399(K) | <code>RK3399_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3399PRO | <code>RK3399Pro_Android9.0_SDK_V1.00_20190806</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID12.0_SDK_RELEASE</code> | <code>*****</code> |
| RK3328 | <code>RK3328_ANDROID11.0_BOX_SDK_V1.0.1_20201030</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID10.0-BOX_V1.0_20191125</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID9.0-BOX-SDK_V1.0_20181206</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID8.1-BOX-SDK_V1.0_20180319</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID7.1_BOX-SDK_v1.00_20170223</code> | <code>*</code> |
| RK3328 | <code>RK3328_linux_v1.00_20170419</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_Android15.0_SDK(express version)</code> | <code>**</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_Android14.0_SDK(express version)</code> | <code>**</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID11.0_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID10.0_SDK_20191211</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID9.0_SDK_20180925</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID8.1-TABLET-SDK_V1.0.0_20180505</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>PX30_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>PX30_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_RK3326_Linux6.1</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3358_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3358_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3308(J/M) | <code>RK3308_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3308(J/M) | <code>RK3308_LINUX5.10_SDK_RELEASE</code> | <code>**</code> |
| RK3308(J/M) | <code>RK3308_Linux_PartyBox_SDK</code> | <code>**</code> |
| RK3288(W/K) | <code>RK3288W_ANDROID12.0_SDK_RELEASE</code> | <code>*****</code> |
| RK3288(W/K) | <code>RK3288(W_Version)_ANDROID11.0_SDK_RELEASE</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_ANDROID10.0_SDK_Release</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288(W-Version)_Android9.0_SDK_V1.0_20190410</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288W_ANDROID8.1_SDK_V1.0_20180508</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_ANDROID7.1_TABLET-SDK_V1.00_20170629</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_LINUX5.10_SDK</code> | <code>**</code> |
| RK3229 | <code>RK3229_ANDROID10.0_BOX_SDK_V1.0_20200109</code> | <code>***</code> |
| RK3229 | <code>RK3229_ANDROID9.0_BOX_SDK_V1.0_2019012</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID8.1-BOX-SDK_V1.0_20180423</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID7.1_BOX-SDK_V1.00_20170831</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID6.0-RBOX-SDK_V1.00_20160831</code> | <code>*</code> |
| RK3229 | <code>RK3229_wireless_dongle_v1.00_20161130</code> | <code>**</code> |
| RK182X | <code>RK182X_AI_COPROCESSOR_SDK</code> | <code>*****</code> |
| RK182X | <code>RK182X_RT-THREAD_SDK</code> | <code>*****</code> |
| PX3SE | <code>PX3SE_LINUX_SDK_V0.2</code> | <code>**</code> |
| PX3SE | <code>PX3SE_ANDROID7.1_SDK_V1.00_20170719/td&gt;</code> | <code>**</code> |
| RK3128(H) | <code>RK3128H_ANDROID8.1-BOX-SDK_V1.0_20180601</code> | <code>***</code> |
| RK3128(H) | <code>RK312X_ANDROID7.1-TABLET-SDK_V1.00_20170519</code> | <code>*</code> |
| RK3128(H) | <code>RK3128_ANDROID7.1-BOX-SDK_V1.00_20170823</code> | <code>*</code> |
| RK3128(H) | <code>RK312X_LINUX5.10_SDK_RELEASE_202304</code> | <code>*</code> |
| RK3126(C) | <code>Rockchip_Android10.0_SDK_Release_20191211</code> | <code>****</code> |
| RK3126(C) | <code>RK3126C_ANDROID9.0_SDK_V1.0_20190103</code> | <code>*</code> |
| RK3126(C) | <code>RK3126C_ANDROID8.1-SDK_V1.00_20180105</code> | <code>*</code> |
| RK3126(C) | <code>RK312X_ANDROID7.1-TABLET-SDK_V1.00_20170519</code> | <code>*</code> |
| RK3126(C) | <code>RK312X_LINUX5.10_SDK_RELEASE</code> | <code>**</code> |
| RK3066 | <code>RK3066_ANDROID4.4.2-SDK_V1.00_2014.02.12</code> | <code>*</code> |
| RK3036 | <code>RK3036_wireless_dongle_v1.00_20161130</code> | <code>*</code> |
| RK3036 | <code>RK3036_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK2118(M) | <code>RK2118_RT-Thread_SDK</code> | <code>*****</code> |
| RK2116(M) | <code>RK2116_RT-Thread_SDK</code> | <code>*****</code> |
| RK2108 | <code>RK2108_RT-THEAD_SDK_V1.0.0_20200812</code> | <code>*</code> |
| RK2106 | <code>RK2106_FreeRTOS_BETA_V0.1_20181229</code> | <code>**</code> |
| RV1126B(P) | <code>RV1126B_Linux6.1_SDK</code> | <code>*****</code> |
| RV1126B(P) | <code>RV1126B_Linux_IPC_SDK-IPC, CVR</code> | <code>*****</code> |
| RV(K)1108 | <code>RV1108_LINUX_SDK_V2.1_20190329</code> | <code>*</code> |
| RV(K)1108 | <code>RV1108_CVR_V1.4_20180604</code> | <code>*</code> |
| RV(K)1108 | <code>RV110X_LINUX_IPC_SDK_V1.2_20170607</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_IPC_LINUX_SDK</code> | <code>*****</code> |
| RV1106/3(B) | <code>RV1106B_RV1103B_LINUX_IPC_SDK</code> | <code>*****</code> |
| RV1106/3(B) | <code>RV1106_RV1103_Linux_CVR_SDK-CVR</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_SMART_DOOR_LINUX_SDK</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1103_SCANER_LINUX_SDK_V0.0.1_20220915</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_Linux_Battery_IPC_Doorbell-电池IPC和⻔铃</code> | <code>*</code> |
| RKNanoD | <code>RKNANOD_MP3_SDK_V1.3_20161102</code> | <code>***</code> |
| RKNanoD | <code>RKNANOD_WIRELESS_AUDIO_SDK_V1.6_201611149</code> | <code>*</code> |
| RK628 | <code>RK628(Third party)</code> | <code>**</code> |
| SOFIA3GR | <code>SOFIA3GR_Android6.0-SDK_20160428</code> | <code>*</code> |
| SOFIA3GR | <code>SoFIA_3G-R_ANDROID5.1-SDK行⻋记录仪</code> | <code>*</code> |
| XMM6321 | <code>XMM6321_Phone_Android4.4-SDK(stop updating)</code> | <code>*</code> |
| XMM6321 | <code>XMM6321_Watch_Android4.4-SDK_20151015(stop updating)</code> | <code>*</code> |

<!-- source:en p32 unit:142 -->

### 2.2 Ouvrir un fichier source {#22-open-source-file}

<!-- source:en p32 unit:143 -->

Rockchip a une documentation détaillée en open-source, disponible sur https://opensource.rock-chips.com/wiki_Main_Page. Actuellement, les plateformes prises en charge incluent RK3568, RK3399, RK3288, RK3328 et PX30.

<!-- source:en p33 unit:144 -->

### 2.3 Communauté ouverte {#23-open-source-community}

<!-- source:en p33 unit:145 -->

Rockchip a officiellement lancé la communauté de ToyBrick open-source, axée sur le développement de l'IA. Cette plateforme vise à fournir aux développeurs un environnement de développement efficace, pratique et stable, en aidant à l'adoption rapide des applications d'IA et en accélérant le déploiement des produits de l'industrie de l'IA, en fin de compte en améliorant l'écosystème d'application de l'industrie. La plateforme prend en charge plusieurs solutions de base, dont RK3588, RK3399PRO, RK1808, RK3568, et plus encore. Il offre les ressources suivantes: méthodes d'achat pour les tableaux de développement de plateforme correspondants, téléchargements SDK pour Android OS et Linux OS, documentation matérielle complète, documents de développement de logiciels, et support d'outils. Pour plus de détails, veuillez visiter la communauté officielle ToyBrick : http://t.rock-chips.com/forum.php. Remarque : Pour les questions liées aux conseils de développement ToyBrick, veuillez les soumettre directement dans la communauté open-source (https://t.rock-chips.com/forum.php). Ces questions ne seront pas traitées par l'intermédiaire du système de bogues Redmine https://redmine.rock-chips.com..

<!-- source:en p33 unit:146 -->

### 2.4 Libération des lots {#24-patch-release}

<!-- source:en p33 unit:147 -->

Rockchip officiellement lancé lien de sortie du patch plate-forme: https://redmine.rock-chips.com/projects/rockchip_patch/issues. Si ajouter le patch correspondant est décidé en fonction de la situation spécifique du patch et de votre projet.

<!-- source:en p33 unit:148 -->

## 3. Documentation et outils {#3-documentation-and-tools}

<!-- source:en p33 unit:149 -->

Les documents et les outils de développement fournis par Rockchip aux clients sont publiés en synchronisation avec les SDK correspondants. Actuellement, deux systèmes SDK principaux sont pris en charge: Android OS et Linux OS. Les chemins de stockage des documents et des outils dans ces deux SDK diffèrent légèrement, donc veuillez consulter la structure du répertoire dans chaque SDK respectif pour plus de détails.

<!-- source:en p33 unit:150 -->

### 3.1 SDK Android {#31-android-sdk}

<!-- source:en p33 unit:151 -->

Le répertoire suivant est le répertoire pour stocker les documents et outils SDK Android OS : Le chemin pour enregistrer les documents est : dossier RKDocs dans le répertoire racine de SDK. Les outils sont stockés dans le dossier RKTools dans le répertoire racine du SDK.

<!-- source:en p34 unit:152 -->

### 3.2 SDK Linux {#32-linux-sdk}

<!-- source:en p34 unit:153 -->

Voici le chemin de stockage des documents et outils SDK Linux OS : Les documents sont stockés dans le dossier docs sous le répertoire racine SDK. Les outils sont stockés dans le dossier d'outils dans le répertoire racine du SDK. Note : Les documents et outils fournis par Rockchip sont intégrés dans les versions SDK correspondantes avec chaque mise à jour de code. Puisque différentes versions de SDK peuvent inclure différents outils et documents, il est essentiel d'utiliser des outils qui correspondent strictement à la version actuelle de SDK pendant le développement. L'utilisation de codes et d'outils mal adaptés peut entraîner des problèmes tels que des défaillances clignotantes du firmware ou des problèmes de démarrage du système, qui peuvent entraver de façon significative le progrès du développement.

<!-- source:en p34 unit:158 -->

## 5. Q&A {#5-qa}

<!-- source:en p34 unit:159 -->

Cette section résume les problèmes courants que vous pouvez rencontrer pendant l'application ou l'utilisation de Rockchip SDK.

<!-- source:en p35 unit:160 -->

### 5.1 Gestion des SDK {#51-sdk-management}

<!-- source:en p35 unit:161 -->

Chaque paquet de base SDK nécessite une application séparée pour l'autorisation de synchronisation de code. Les comptes non autorisés ne pourront pas synchroniser le code avec le serveur Rockchip via Repo. Veuillez consulter la documentation de diffusion de SDK fournie avec le paquet de base pour la méthode de synchronisation spécifique.

<!-- source:en p35 unit:161cn -->

Ajout de source chinoise : Gardez et gérez le Rockchip SDK soigneusement. Rockchip ne fournit pas automatiquement des copies dupliquées; si des matériaux sont perdus, appliquez à nouveau par le contact d'affaires correspondant.

<!-- source:en p35 unit:162 -->

### 5.2 Mise à jour du code SDK {#52-sdk-code-update}

<!-- source:en p35 unit:163 -->

#### 5.2.1 Synchronisation SDK {#521-sdk-synchronization}

<!-- source:en p35 unit:164 -->

Chaque paquet de base doit demander des droits de synchronisation de code séparément, sinon la repo ne peut pas être synchronisée avec le serveur Rockchip pour mettre à jour le code. Pour les méthodes de synchronisation, reportez-vous aux notes de sortie SDK correspondantes (fournies aux clients avec le paquet de base).

<!-- source:en p35 unit:165 -->

#### 5.2.2 Applications SDK pour les plateformes multiples {#522-sdk-applications-for-multiple-platforms}

<!-- source:en p35 unit:166 -->

Les SDK pour différentes plateformes de puces Rockchip doivent être appliqués séparément. Par exemple, si votre entreprise a obtenu l'accès au SDK de la plateforme RK3288 et a besoin du SDK de RK3399, vous devrez contacter le contact d'affaires correspondant pour obtenir de l'aide pour postuler au SDK de la nouvelle plateforme. Une fois approuvée, l'équipe technique donnera accès aux documents connexes.

<!-- source:en p35 unit:167 -->

### 5.3 Contrôleur de version {#53-version-controller}

<!-- source:en p35 unit:168 -->

Rockchip a publié la gestion de code SDK dans la manière de Google repo , ne vous recommandez pas de supprimer les enregistrements de version repo et git SDK. Cela entraînera des travaux supplémentaires pour les mises à jour ultérieures du SDK et le soutien technique de Rockchip. Pour certaines raisons historiques, pour supprimer l'enregistrement de version SDK, créer un git séparé ou svn version controller développement de gestion interne, vous pouvez se référer aux méthodes suivantes.

<!-- source:en p35 unit:169 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p035-version-control.webp)

<!-- source:en p35 unit:170 -->

Il est recommandé de maintenir deux environnements de code distincts : l'un comme « serveur de positionnement » et l'autre pour le développement quotidien. Le rôle du serveur de mise en scène est de synchroniser le code avec le serveur officiel Rockchip et de migrer les différences vers le serveur de développement local. Il sert également de référence pour confirmer la version du code lors de son travail avec Rockchip. Le serveur de développement peut être personnalisé en fonction des besoins de votre projet et des préférences d'utilisation. Cette approche offre les avantages suivants : Elle aide l'équipe technique de Rockchip à identifier avec précision la version de code lors du dépannage.

<!-- source:en p36 unit:171 -->

Il résout les problèmes où certains serveurs de développement ne peuvent pas synchroniser directement le code en raison des limitations du réseau, assurant la cohérence du code dans l'environnement de développement en migreant les mises à jour via le serveur de mise en scène.

<!-- source:en p36 unit:172 -->

### 5.4 Traitement des exceptions de synchronisation SDK {#54-sdk-synchronization-exception-processing}

<!-- source:en p36 unit:173 -->

#### 5.4.1 Confirmation de la synchronisation SDK {#541-sdk-sync-confirmation}

<!-- source:en p36 unit:174 -->

Avant de commencer la synchronisation du code, assurez-vous de bien effectuer les étapes de vérification suivantes pour s'assurer que l'environnement est correctement configuré : a. Confirmation de fichier clé SSH Assurez-vous que les fichiers suivants sont présents dans le répertoire ~/.ssh/ : id_rsa (clé privée) id_rsa.pub (clé publique) known_hosts (générée automatiquement lors de la première connexion SSH) Vous pouvez vérifier ces fichiers en utilisant la commande suivante :

<!-- source:en p36 unit:175 -->

```text
xx@ubuntu:~$ ls -l ~/.ssh/
-rw------- 1 xx xx  1675 Apr 9 08:40 id_rsa
-rw-r--r-- 1 xx xx 400 Apr 9 08:40 id_rsa.pub
-rw-r--r-- 1 xx xx  2220 Apr 9 08:40 known_hosts
```

<!-- source:en p36 unit:176 -->

b. Limite de fichier de clé privée Il ne devrait y avoir plus d'un fichier de clé dans le répertoire .ssh. Si plusieurs clés sont nécessaires, veuillez les gérer en utilisant la chaîne de clés conformément aux instructions de sortie SDK. c. Paramètres de permission de clé privée Assurez-vous que le fichier id_rsa possède 600 permissions. Sinon, veuillez exécuter la commande suivante :

<!-- source:en p36 unit:177 -->

```text
xx@ubuntu:~$ chmod 600  ~/.ssh/id_rsa
```

<!-- source:en p36 unit:178 -->

d. Confirmation de connexion réseau (page et disponibilité du port):

<!-- source:en p36 unit:179 -->

```text
`Non-chinese mainland customers`
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8443
Trying 54.151.98.191...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8222
```

<!-- source:en p37 unit:180 -->

```text
Trying 54.151.98.191...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.

`Chinese mainland customers`
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8443
Trying 58.22.7.114...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8222
Trying 58.22.7.114...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
```

<!-- source:en p37 unit:181 -->

S'il n'y a pas de réponse, elle indique que le port d'accès est restreint. Veuillez contacter le service informatique de votre entreprise pour enquêter sur le blocage potentiel du réseau. e. Clé publique et correspondance de clé privée Utilisez la commande suivante pour générer la clé publique pour la comparaison :

<!-- source:en p37 unit:182 -->

```text
xx@ubuntu:~$ ssh-keygen -y -f id_rsa > id_rsa.pub.tobecompared
```

<!-- source:en p37 unit:183 -->

Ensuite, comparez le contenu de id_rsa.pub.tobecomare avec id_rsa.pub (ignorez la partie email à la fin). S'ils ne correspondent pas, il indique que les clés ne sont pas compatibles, et vous devriez les régénérer. f. Test de connexion SSH Consultez la documentation de diffusion SDK pour obtenir l'adresse de téléchargement SDK. Si elle inclut repo init -- repo-url https://gerrit.rock-chips.com , utilisez la commande ssh suivante pour tester :

<!-- source:en p37 unit:184 -->

```text
xx@ubuntu:~$ ssh -vT Gerrit_account@gerrit.rock-chips.com –p 8222
```

<!-- source:en p37 unit:185 -->

La commande de test suivante :

<!-- source:en p37 unit:186 -->

```text
xx@ubuntu:~$ ssh -vT xxx@gerrit.rock-chips.com -p 8222
OpenssH_7.4p1, OpenSSL 1.0.2k-fips 26 Jan 2017
debug1: Reading configuration data /home/gerrit/ .ssh/config
debug1: /home/gerrit/.ssh/config line 11: Applying options for gerrit.rock-chips.com
debug1: Reading configuration data /etc/ssh/ssh_config
debug1 /etc/ssh/ssh_config line 58: Applying options for *
debug1: Connecting to gerrit.rock-chips.com [***] port 8222
debug1: Connection established.
...
debug1: SSH2_MSG_SERVICE_ACCEPT received
debug1: Authentications that can continue: publickey
```

<!-- source:en p38 unit:187 -->

```text
debug1: Next authentication method: publickey
debug1: Trying private key:/home/gerrit.ssh/id_rsa
debug1: Authentication **
succeeded** (publickey).
Authenticated to gerrit.rock-chips.com_([xxxx]:8222).debugi: channel e: new [client-session]
debug1: Entering interactive session.
debug1: pledge: network debugi: Sending environment.
debug1: Sending env LANG = en_us.UTF-8

   ****welcome to Gerrit code Review****

 Hi xxx, you have **successfully connected** over SSH.
 Unfortunately, interactive shells are disabled.
 To clone a hosted Git repository, use:

 git clone ssh: / /xxx@gerrit.rock-chips.com:29418/REPOSITORY_NANE.git

debug1: channel 0: free: client-session, nchannels 1
Connection to gerrit.rock-chips.com closed by remote host.
Transferred: sent 2484,received 1904 bytes, in 50.0 seconds
Bytes per second: sent 49.6,received 38.0
debugl: Exit status_-l
```

<!-- source:en p38 unit:188 -->

Lors de l'exécution de la commande SSH, si vous voyez l'invite « Êtes-vous sûr de vouloir continuer à vous connecter (oui/non) ? », tapez « oui » et appuyez sur Entrée. Après l'exécution de la commande test, si vous voyez la connexion avec succès, cela signifie que la connexion ssh est réussie. Si la connexion échoue, il pourrait y avoir des problèmes avec les paramètres d'environnement du PC (ou du serveur) ou la communication réseau étant bloquée par des dispositifs de sécurité. Vous pouvez essayer d'utiliser un PC différent (ou un serveur) ou passer à un réseau hotspot pour vérifier. Notez que les machines virtuelles utilisant des réseaux pontés rencontrent souvent des problèmes de connexion ssh. g. Vérification de fichier de configuration SSH ( ~/.ssh/config ) Assurez-vous que le fichier de configuration existe avec le contenu suivant :

<!-- source:en p38 unit:189 -->

```text
xx@ubuntu:~$ cat ~/.ssh/config
Host gerrit.rock-chips.com
 HostName gerrit.rock-chips.com
 User **Gerrit account**
 Port 8222
 IdentityFile ~/.ssh/**private key file name**
 PreferredAuthentications publickey
 StrictHostKeyChecking no
 UserKnownHostsFile ~/.ssh/known_hosts
 PubKeyAcceptedKeyTypes +ssh-rsa
```

<!-- source:en p38 unit:190 -->

Si le fichier n'existe pas, veuillez le créer manuellement et définir les permissions correctes.

<!-- source:en p39 unit:191 -->

```text
xx@ubuntu:~$ ls -l  ~/.ssh/config
-rw-r--r-- 1 xx xx 220 Nov 28 18:43 config
```

<!-- source:en p39 unit:192 -->

Les Après avoir complété la confirmation d'environnement Veuillez suivre le processus décrit dans les notes de publication SDK et commencer la synchronisation du code.

<!-- source:en p39 unit:193 -->

#### 5.4.2 Erreur et solution de synchronisation SDK {#542-sdk-synchronization-error-and-solution}

<!-- source:en p39 unit:194 -->

Voici les erreurs courantes que vous pourriez rencontrer lors de la synchronisation SDK, ainsi que les solutions correspondantes : a. erreur de version python Exemple de journal d'erreur :

<!-- source:en p39 unit:195 -->

```text
Traceback (most recent call last):
File "/root/repo/main.py", line 628, in <module>
_Main(sys.argv[1:])
File "/root/repo/main.py", line 602, in _Main
result = run()
File "/root/repo/main.py", line 595, in <lambda>
run = lambda: repo._Run(name, gopts, argv) or 0
File "/root/repo/main.py", line 264, in _Run
result = cmd.Execute(copts, cargs)
File "/root/repo/subcmds/init.py", line 531, in Execute
self._SyncManifest(opt)
File "/root/repo/subcmds/init.py", line 324, in _SyncManifest
clone_filter=opt.clone_filter):
File "/root/repo/project.py", line 1144, in Sync_NetworkHalf
clone_filter=clone_filter, retry_fetches=retry_fetches):
File "/root/repo/project.py", line 2139, in _RemoteFetch
ret = gitcmd.Wait()
File "/root/repo/git_command.py", line 379, in Wait
rc = self._CaptureOutput()
File "/root/repo/git_command.py", line 407, in _CaptureOutput
s.dest.write(buf)
UnicodeEncodeError: 'ascii' codec can't encode characters in position 8-12: ordinal not in
range(128)
Or
Traceback (most recent call last):Start related error
```

<!-- source:en p39 unit:196 -->

Solution : Veuillez passer à la version recommandée python3.0 (3.10.x ou plus tard, si python 2.0 est utilisé, veuillez utiliser

<!-- source:en p39 unit:197 -->

2.7.11 ou plus tard) et suivre les étapes suivantes pour éviter les problèmes de version causés par l'environnement repo ou python.

<!-- source:en p40 unit:198 -->

```text
xx@ubuntu:~$ ./Gerrit_Account (Gerrit Account naming script).x (Make sure authorization
script has been run and the authorization file has been generated according to the
"Authentication and Authorization Mode (Mandatory)" chapter of this document.)
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo (tag
v2.18)
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c (Call just downloaded repo tool to resynchronize)
```

<!-- source:en p40 unit:199 -->

b. Lorsque la clé est générée, le mot de passe est défini pour contenir les informations suivantes : Exemple de journal d'erreur :

<!-- source:en p40 unit:200 -->

```text
Enter passphrase for key '/home/junyikeji/.ssh/id_rsa':
```

<!-- source:en p40 unit:201 -->

Solution: Il est recommandé d'utiliser l'outil de porte-clés pour une gestion unifiée des clés, ou de réinitialiser le mot de passe de la clé privée pour vider:

<!-- source:en p40 unit:202 -->

```text
xx@ubuntu:~$ ssh-keygen -f ~/.ssh/id_rsa –p
```

<!-- source:en p40 unit:203 -->

c. Problème de permission SDK : contient les informations suivantes : Exemple de journal d'erreur :

<!-- source:en p40 unit:204 -->

```text
Get ssh://git@ww.rockchip.com,cn:2222/Android s/rk3588-manifests.git
fatal: Could not read from remote repos itory.

please make sure you have the correct access rights
and the repository exists.
```

<!-- source:en p40 unit:205 -->

Solution : Veuillez confirmer si les permissions SDK correspondantes ont été demandées. d. git erreur de configuration : contient les informations suivantes du journal : Exemple de journal d'erreur :

<!-- source:en p40 unit:206 -->

```text
Please tell me who you are.
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
to set your account's default identity.
```

<!-- source:en p40 unit:207 -->

Solution : Configurez les informations utilisateur Git global ou créez un fichier .gitconfig :

<!-- source:en p41 unit:208 -->

```text
xx@ubuntu:~$ vi ~/.gitconfig
[color]
•       ui = true
[user]
•       name = xxx(fill in your name)
•       email = yyy(fill in your email)
```

<!-- source:en p41 unit:209 -->

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. La synchronisation du sous-entrepôt a échoué ou la référence est endommagée. Exemple de journal d'erreurs :

<!-- source:en p41 unit:210 -->

```text
From ssh://www.rockchip.com.cn/repo/android/RKTools
[new branch] android-5.1 -> rk/android-5.1
[new branch] remotes/rk/rk3288/mid/android-5.1 -> rk/remotes/rk/rk3288/mid/android-5.1
[new branch] rk3036/wireless_dongle/5.1/develop -> rk/rk3036/wireless_dongle/5.1/develop
error: 'refs/remotes/rk/rk312x' exists; cannot create 'refs/remotes/rk/rk312x/mid/android-
5.1'
! [new branch] rk312x/mid/android-5.1 -> rk/rk312x/mid/android-5.1 (unable to update local
ref)
error: unable to resolve reference refs/remotes/rk/rk322x/box/android-5.1: Not a directory
! [new branch] rk322x/box/android-5.1 -> rk/rk322x/box/android-5.1 (unable to update local
ref)
error: 'refs/remotes/rk/rk3288' exists; cannot create 'refs/remotes/rk/rk3288/mid/android-
5.1'
```

<!-- source:en p41 unit:211 -->

Solution : Supprimer le répertoire de sous-dépôts erronés et resynchroniser :

<!-- source:en p41 unit:212 -->

```text
xx@ubuntu:~$ rm -rf RKTools
xx@ubuntu:~$ .repo/repo/repo sync
```

<!-- source:en p41 unit:213 -->

Sinon, si une erreur de caisse se produit dans le dépôt local, vous devez supprimer les chemins de dépôt miroir et non miroir correspondants aux trois emplacements suivants, puis continuer avec la synchronisation. (Ce type d'échec de synchronisation est souvent causé par l'interruption manuelle de la synchronisation, qui conduit à des données de synchronisation locale corrompues).

<!-- source:en p41 unit:214 -->

```text
xx@ubuntu:~$ rm -rf .repo/project-objects/(sub-repository)
xx@ubuntu:~$ rm -rf .repo/projects/(sub-repository)
xx@ubuntu:~$ rm -rf ./(sub-repository)
```

<!-- source:en p41 unit:215 -->

f. exception de réglage local : Exemple de journal d'erreur :

<!-- source:en p42 unit:216 -->

```text
projects: 50% (235/469) perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
LANGUAGE = (unset),
LC_ALL = (unset),
LC_PAPER = "zh_CN.UTF-8",
LC_ADDRESS = "zh_CN.UTF-8",
LC_MONETARY = "zh_CN.UTF-8",
LC_NUMERIC = "zh_CN.UTF-8",
LC_TELEPHONE = "zh_CN.UTF-8",
LC_IDENTIFICATION = "zh_CN.UTF-8",
LC_MEASUREMENT = "zh_CN.UTF-8",
LC_TIME = "zh_CN.UTF-8",
LC_NAME = "zh_CN.UTF-8",
LANG = "en_US.UTF-8"
are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").
```

<!-- source:en p42 unit:217 -->

Solution : Ajouter le contenu suivant à la fin de .bashrc et charger la configuration :

<!-- source:en p42 unit:218 -->

```text
xx@ubuntu:~$ vi ~/.bashrc
export LC_ALL=C
```

<!-- source:en p42 unit:219 -->

Enregistrer et exécuter & #160;:

<!-- source:en p42 unit:220 -->

```text
xx@ubuntu:~$ source ~/.bashrc
```

<!-- source:en p42 unit:221 -->

g. Erreur GitError (force-sync doit être activé) Exemple de journal d'erreur :

<!-- source:en p42 unit:222 -->

```text
GitError: --force-sync not enabled; cannot overwrite a local work tree. If you're
comfortable with the possibility of losing the work tree's git metadata, use `repo sync --
force-sync frameworks/native` to proceed.
```

<!-- source:en p42 unit:223 -->

Solution : Utilisez la version v2.18 repo et synchronisez à nouveau.

<!-- source:en p42 unit:224 -->

```text
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo (Download
the tag v2.18 repo tool under your local home directory)
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c --force-sync(Call just downloaded repo tool to
resynchronize)
```

<!-- source:en p43 unit:225 -->

h. "fetch" n'a pas exécuté : Exemple de journal d'erreur :

<!-- source:en p43 unit:226 -->

```text
Fetching projects: 99% (477/481) Fetching projectplatform/external/libusb-compat
Fetching project platform/external/libseccomp-helper
error: Cannot fetch android/rk/u-boot
```

<!-- source:en p43 unit:227 -->

Solution : Confirmer l'utilisation de l'outil repo version v2.18 et s'assurer que les permissions d'accès sont correctes.

<!-- source:en p43 unit:228 -->

```text
xx@ubuntu:~$ git clone "https://gerrit.rock-chips.com:8443/repo-release/tools/repo"
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c --force-sync(Call just downloaded repo tool to
resynchronize)
```

<!-- source:en p43 unit:229 -->

Les Erreur lors de l'utilisation du journal d'erreurs de sudo Exemple :

<!-- source:en p43 unit:230 -->

```text
xx@ubuntu:~$ sudo .repo/repo/repo sync -c
xx: Permission dented (publickey).
fatal: could not read from remote repository.
Please make sure you have the correct access rights and the repository exists.
Caborted by user
```

<!-- source:en p43 unit:231 -->

Solution : Veuillez effectuer l'opération de repo en utilisant le même utilisateur qui a lancé le script d'autorisation, et ne pas utiliser sudo .

<!-- source:en p43 unit:232 -->

```text
xx@ubuntu:~$ .repo/repo/repo sync -c
```

<!-- source:en p43 unit:233 -->

j. Erreur de téléchargement https : Exemple de journal d'erreurs :

<!-- source:en p43 unit:234 -->

```text
gnutls_handshake() failed: An unexpected TLS packet was received
Or
gnutls_handshake() failed: Start related error
```

<!-- source:en p43 unit:235 -->

Solution : Parce que : Mettre à jour les modules git , curl et gnutels dans le système.

<!-- source:en p44 unit:236 -->

```text
xx@ubuntu:~$ sudo apt-get update
xx@ubuntu:~$ sudo apt upgrade git -y
xx@ubuntu:~$ sudo apt upgrade curl -y
```

<!-- source:en p44 unit:237 -->

Si le problème persiste après la mise à niveau et la réinstallation des dépendances, veuillez utiliser l'une des méthodes suivantes : Il est recommandé d'utiliser Ubuntu 20 version système ou plus (nécessaire pour compiler à la fois Android SDK et Linux SDK). Vous pouvez également utiliser le protocole 'ssh' pour le téléchargement, comme indiqué dans l'exemple ci-dessous:

<!-- source:en p44 unit:238 -->

```text
xx@ubuntu:~$repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m
Android14.xml

update:

xx@ubuntu:~$ repo init --repo-url ssh://username@gerrit.rock-chips.com:8222/repo-
release/tools/repo
-u ssh://username@gerrit.rock-chips.com:8222/Android_U/manifests -b master -m
Android14.xml
```

<!-- source:en p44 unit:239 -->

Si vous rencontrez des problèmes qui ne sont pas couverts ci-dessus, veuillez les soumettre au système officiel de bug Rockchip (https://redmine.rock-chips.com/), et l'équipe Rockchip vous aideront à résoudre le problème. Pour les défaillances de connexion causées par des problèmes de réseau local, les utilisateurs sont responsables de les traiter indépendamment.

{% endraw %}
