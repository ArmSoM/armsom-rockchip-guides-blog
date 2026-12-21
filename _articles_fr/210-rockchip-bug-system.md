---
title: Guide de l'utilisateur du système de bug Rockchip
description: Guide de l'utilisateur du système de bogues Rockchip — V1.1.3
excerpt: Guide de l'utilisateur du système de bug Rockchip
translation_key: 210-rockchip-bug-system
slug: 210-rockchip-bug-system
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- SDK
- Redmine
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de l'utilisateur du système de bug Rockchip

ArmSoM référence développement-travail basé sur les sources chinois/anglais Rockchip Bug System V1.1.3 (24/27 pages). Il s'agit d'un workflow de support SDK et de reporting de problèmes, et non d'une déclaration de capacité de pilote de carte; aucune compatibilité particulière de SoC, SDK ou noyau n'est revendiquée. Les services exigent un compte autorisé, une approbation d'entreprise et un accès SDK. Cet article n'accorde aucun accès. Aucune connexion, modification de compte, soumission de l'émission ou vérification matérielle n'a été effectuée.

Note de sécurité : le mot de passe FTP partagé par la source n'est pas publié; obtenir un accès autorisé par l'intermédiaire de votre contact. Les images de courriels réinitialisés par mot de passe sont des copies expurgées avec l'URL complète portant un jeton; les étapes du texte restent. D'autres captures d'écran conservent leur langue source. Les contacts/canaux de plainte non techniques du chapitre 5 sont supprimés; la numérotation du chapitre 6 reste. Les liens de la caméra diffèrent entre les sources et sont enregistrés ensemble. Le chemin source data/arn/trace.txt et le retour en arrière dans la liste de manifeste Android sont des problèmes de source non résolus, pas corrigés silencieusement. Les URL de service historiques sont des références sources, pas des paramètres de travail vérifiés.

## 1. Manuel d'utilisation {#1-operating-manual}

### 1.1 Processus de demande {#11-application-process}

Le site Web d'accès au système de puces de roche est : Les comptes de puces de roche de https://redmine.rock-chips.com/. seront créés automatiquement par le système de puces de roche, et le processus d'application est le suivant : Processus d'application SDK

![Processus de demande SDK](/docs/rockchip-bug-system/assets/en-p005-flowchart.webp)

En règle générale, un utilisateur ne peut demander qu'un seul compte redmine et plusieurs comptes redmine peuvent être ouverts selon des circonstances particulières. Pour plus de détails, veuillez communiquer avec les entreprises ou les contacts correspondants de Rockchip, demandez-leur de vous aider à présenter votre demande et elle sera ouverte après approbation. Par exemple : vous avez plusieurs projets de plateforme Rockchip, ou votre département est grand et relativement indépendant, ce qui affecte la communication incommode entre nous,etc..

### 1.2 Méthode de connexion {#12-login-method}

Après avoir terminé le processus d'affaires ci-dessus, Rockchip system enverra une notification par courriel "Rockchip Redmine création de compte succès" comme suit:

![Capture d'écran de l'interface source — 6](/docs/rockchip-bug-system/assets/en-p006-figure-01.webp)

Rockchip vous enverra le compte redmine créé, le mot de passe initial et l'adresse e-mail associée par email, puis vous pourrez vous connecter directement à l'adresse redmine.

### 1.3 Activer le compte {#13-activate-account}

Une fois que vous ouvrez le lien redmine, utilisez le nom de connexion et le mot de passe initial fourni par Rockchip pour activer votre compte.

![Capture d'écran de l'interface source — 6](/docs/rockchip-bug-system/assets/en-p006-figure-02.webp)

Vous avez activé et connecté à votre redmine à travers ces étapes, et ensuite vous pouvez commencer votre voyage de redmine.

### 1.4 Soumettre le numéro {#14-submit-issue}

Une fois votre compte activé, vous pouvez vous connecter au système de redmine de Rockchip et soumettre des problèmes. Voici les étapes à suivre pour créer un nouveau problème :

#### 1.4.1 Sélectionner le projet FAE {#141-select-the-fae-project}

Sélectionnez « Projet FAE » dans la liste déroulante en haut de la page suivante, comme indiqué ci-dessous :

![Capture d'écran de l'interface source — 7](/docs/rockchip-bug-system/assets/en-p007-figure-01.webp)

#### 1.4.2 Créer un nouveau numéro {#142-create-new-issue}

a. Dans l'interface suivante, cliquez sur "+" dans la case rouge "Nouvelle question";

![Capture d'écran de l'interface source — 7](/docs/rockchip-bug-system/assets/en-p007-figure-02.webp)

b. Puis une zone de texte "Redmine Notification" apparaît. Veuillez lire attentivement les précautions, qui peuvent améliorer votre efficacité de travail; Après avoir lu, cliquez sur le bouton "确认" pour quitter la zone de texte de notification;

![Capture d'écran de l'interface source — 8](/docs/rockchip-bug-system/assets/en-p008-figure-01.webp)

#### 1.4.3 Remplir le contenu de la question {#143-fill-in-the-content-of-the-issue}

Lorsque vous entrez la page du problème créé, vous devez remplir les détails du problème, afin que le personnel technique pour résoudre le problème ne puisse comprendre les exigences spécifiques du problème que par cette description, qui peut améliorer l'efficacité de travail des deux côtés.

![Capture d'écran de l'interface source — 9](/docs/rockchip-bug-system/assets/en-p009-figure-01.webp)

### 1.5 Attributs Introduction {#15-attributes-introduction}

Suivi : Contient défaut, caractéristique, support et test. Veuillez remplir le champ en fonction de la catégorie de problème réelle. Sujet: Décrivez brièvement le problème. Méthode de désignation: modèle de puce + version SDK + description sommaire du problème. Par exemple, RK3588_Rockchip_Android13.0_SDK xx ne fonctionne pas. Description: Veuillez décrire la question en détail autant que possible: étapes détaillées pour reproduire des problèmes anormaux, données de comparaison détaillées, données cibles, état, résultats préliminaires d'analyse, etc. Veuillez fournir le journal, les captures d'écran, les photos ou vidéos sur place, etc. comme pièces jointes qui ne peuvent pas dépasser 10M. Si elle dépasse 10M, veuillez fournir par d'autres moyens (comme le lien de stockage en nuage, etc.) à Rockchip pour analyse; État : 7 états comprenant les nouveaux, confirmés, feedback, résolus, fermés, en attente et réouverts sont respectivement : Nouveau : Le problème que vous avez créé; Confirmé : Le problème a été assigné à l'ingénieur pour suivre, et l'ingénieur s'occupe du problème. Rétroaction : Les ingénieurs fournissent des suggestions réalistes sur la question, ne sont pas sûrs que vous acceptiez ou non; Résolue : L'ingénieur croit que la question a été résolue et attend votre vérification. Fermé : Le problème est vérifié et résolu. Le problème est clos. Hungup: Il n'y a pas de solution très efficace à la question;

Réouverture : Le problème est résolu et réapparaît plus tard et doit être rouvert. Priorité : Divisé en bas, normal, urgent, immédiat ; Version cible : Veuillez sélectionner le numéro de version SDK utilisé pour ce projet ; Distributeur de puces RK : L'agent/distributeur spécifique, si non clair, veuillez consulter la personne responsable ; Type de produit : Type de produit spécifique ; Component_fae : Sélectionnez un module. Si vous n'êtes pas sûr, sélectionnez d'autres. Gravité : Gravité du problème, y compris Fatal, Serious, Bad et Warning. Type de problème : numéro commun, numéro spécial, numéro général, numéro simple; Nom de la personne-ressource &amp; tel. : Veuillez remplir les coordonnées de l'ingénieur qui a soumis ce problème, afin de communiquer et de confirmer les informations et l'état de la question; Probabilité d'occurrence : probabilité d'occurrence; Après que vous avez soumis le problème, les ingénieurs Rockchip le traiteront. Une fois le problème corrigé, veuillez fermer le problème à temps et changer l'état du problème en « fermé ». Si vous avez trop de problèmes « non résolus » (p. ex., vous n'avez pas mis à jour l'état de la question après la solution fournie par Rockchip), cela affectera la vitesse de traitement de tous les problèmes que vous soumettez au système Redmine.

### 1.6 Fonction de recherche {#16-search-function}

Rockchip a extrait des problèmes communs dans le système Bug, ce qui vous permet de rechercher et d'apprendre de manière autonome des problèmes qui ont déjà été traités par la plateforme Rockchip à tout moment. Le lien est: https://redmin e.rock-chips.com/projects/redmine-issues/issues

### 1.7 Examen du matériel {#17-hardware-review}

Le premier projet que vous avez importé avec la plateforme Rockchip ou le projet clé confirmé par l'entreprise Rockchip, Il est fortement recommandé de fournir le schéma et le diagramme de mise en page PCB de ce projet pour examen par les ingénieurs du matériel Rockchip (ces deux fichiers sont nécessaires pour fournir des dessins originaux, afin que l'ingénieur de la révision puisse améliorer l'efficacité de travail et éviter les omissions) Dans le cas d'aucune exigence particulière du projet, Rockchip ne vérifie qu'une fois en principe (la mise en page schématique et PCB devraient être examinées ensemble). Si vous avez des exigences particulières, veuillez envoyer un courriel à la personne de contact ou à l'entreprise Rockchip correspondante, et leur demander de pousser le personnel correspondant à coopérer. Il est fortement recommandé aux clients d'utiliser le modèle de DDR fourni par Rockchip (copie directe sans aucune modification), le modèle de DDR fourni est simulé, et a été produit par les clients en grandes quantités, pour assurer la stabilité et la fiabilité du système. Tout changement doit être soumis à Rockchip pour confirmation et contacter la simulation des ressources de coordination d'affaires Rockchip, afin de ne pas affecter l'avancement de votre projet

Si vous ne pouvez pas fournir les documents originaux du schéma et de la mise en page des PCB pour des raisons particulières telles que la confidentialité, vous pouvez organiser l'ingénieur pour apporter les dessins au bureau Rockchip pour examen sur place (Ceci nécessite une réservation à l'avance: parce que les ingénieurs qui coopèrent avec l'examen des dessins peuvent être affectés à Shenzhen, Fuzhou ou Shanghai).

## 2. Multi-utilisateur {#2-multi-user}

### 2.1 Présentation succincte {#21-brief-introduction}

Cet article présente les paramètres du compte personnel du système Redmine, comme la définition des informations de base du compte personnel, la langue, l'utilisation simultanée de plusieurs courriels, le statut de notification par courriel, etc. Dans le coin supérieur droit de toute interface Redmine, cliquez sur « Mon compte » ;

![Capture d'écran de l'interface source — 11](/docs/rockchip-bug-system/assets/en-p011-figure-01.webp)

Puis entrez la page de configuration suivante "Mon compte".

![Capture d'écran de l'interface source — 11](/docs/rockchip-bug-system/assets/en-p011-figure-02.webp)

### 2.2 Méthode d'utilisation {#22-usage-method}

#### 2.2.1 Établissement des renseignements de base {#221-setting-basic-information}

Au bas de l'écran « Mon compte », vous pouvez définir votre prénom, votre nom de famille et votre adresse électronique.

![Capture d'écran de l'interface source — 12](/docs/rockchip-bug-system/assets/en-p012-figure-01.webp)

Remarque : Veuillez utiliser votre nom d'entreprise et votre adresse courriel de travail pour faciliter l'identification et la maintenance de Rockchip, afin de ne pas affecter l'utilisation du compte de votre entreprise

#### 2.2.2 Configuration du langage du système {#222-setting-system-language}

a. Au bas de l'écran "Mon compte", cliquez et sélectionnez la "Langue" que vous voulez.

![Capture d'écran de l'interface source — 12](/docs/rockchip-bug-system/assets/en-p012-figure-02.webp)

b. Sélectionnez une langue spécifique dans la liste déroulante « Langue » et cliquez sur « Enregistrer ».

![Capture d'écran de l'interface source — 13](/docs/rockchip-bug-system/assets/en-p013-figure-01.webp)

#### 2.2.3 Établissement de la notification par courriel {#223-setting-email-notification}

Vous pouvez définir le contenu du système Redmine pousser notification de courriel selon vos exigences de projet. a. Sur le côté droit de l'interface "Mon compte", cliquez sur "Avis par courriel" dans la liste déroulante;

![Capture d'écran de l'interface source — 14](/docs/rockchip-bug-system/assets/en-p014-figure-01.webp)

b. Selon vos exigences, sélectionnez la notification de courriel correspondante. Les options suivantes sont disponibles : Pour tout événement sur tous mes projets Pour tout événement sur les projets sélectionnés seulement pour les choses que je regarde ou je suis impliqué Seulement pour les choses que je regarde ou je suis affecté à Seulement pour les choses que je regarde ou je suis le propriétaire de Pas d'événements

![Capture d'écran de l'interface source — 15](/docs/rockchip-bug-system/assets/en-p015-figure-01.webp)

c. Si vous n'avez pas besoin d'être informé de vos propres modifications soumises, sélectionnez « N'envoyez pas de notifications de mes propres modifications soumises » comme suit.

![Capture d'écran de l'interface source — 15](/docs/rockchip-bug-system/assets/en-p015-figure-02.webp)

#### 2.2.4 Configuration de plusieurs utilisateurs {#224-setting-multiple-users}

Un compte Redmine peut être utilisé par plusieurs personnes en même temps, de sorte que plusieurs boîtes aux lettres peuvent recevoir une mise à jour des informations de "Émissions" en même temps, afin qu'ils puissent connaître les progrès dans le temps et accélérer l'efficacité de la résolution des problèmes. a. Dans le coin supérieur droit de l'interface "Mon compte", cliquez sur "Emails".

![Capture d'écran de l'interface source — 16](/docs/rockchip-bug-system/assets/en-p016-figure-01.webp)

b. Ensuite, l'interface suivante apparaîtra, s'il vous plaît ajouter un courriel, cliquez sur "Ajouter" pour enregistrer.

![Capture d'écran de l'interface source — 16](/docs/rockchip-bug-system/assets/en-p016-figure-02.webp)

c. Après avoir ajouté l'adresse électronique avec succès, les informations dynamiques de « Issues » peuvent être reçues dans l'adresse email principale de « Adresse courriel », et l'adresse électronique dans la liste suivante de « Email » peut obtenir ces informations;

![Capture d'écran de l'interface source — 17](/docs/rockchip-bug-system/assets/en-p017-figure-01.webp)

d Une fois l'ajout réussi, l'adresse électronique définie à la section 2.2.1 Réglage des informations de base recevra une notification par courriel.

![Capture d'écran de l'interface source — 17](/docs/rockchip-bug-system/assets/en-p017-figure-02.webp)

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. En cas de changement de personnel, comme la démission des utilisateurs de courriels, veuillez les supprimer de la liste à temps pour éviter l'occupation de la liste de diffusion et la confidentialité du projet.

![Capture d'écran de l'interface source — 18](/docs/rockchip-bug-system/assets/en-p018-figure-01.webp)

F. Une fois la suppression réussie, l'adresse électronique définie en 2.2.1 Définir les informations de base recevra une notification par courriel.

![Capture d'écran de l'interface source — 18](/docs/rockchip-bug-system/assets/en-p018-figure-02.webp)

#### 2.2.5 Modifier le mot de passe {#225-change-password}

a. Sur le côté droit de l'interface "Mon compte", cliquez sur le bouton "Modifier le mot de passe", et l'interface utilisateur apparaîtra;

![Capture d'écran de l'interface source — 18](/docs/rockchip-bug-system/assets/en-p018-figure-03.webp)

b. Après avoir entré le mot de passe actuel et le nouveau mot de passe, cliquez sur le bouton "Appliquer" et l'interface suivante apparaîtra, c'est-à-dire que le changement est réussi.

![Capture d'écran de l'interface source — 19](/docs/rockchip-bug-system/assets/en-p019-figure-01.webp)

c. En même temps, vous recevrez la notification suivante par courriel.

![Capture d'écran de l'interface source — 19](/docs/rockchip-bug-system/assets/en-p019-figure-02.webp)

#### 2.2.6 Récupérer le mot de passe {#226-retrieve-password}

Si vous oubliez votre mot de passe pendant l'utilisation, vous pouvez définir le mot de passe de récupération d'e-mail dans 2.2.1 Définir les informations de base. a. Ouvrez l'adresse officielle Rockchip : https://redmine.rock-chips.com/login et cliquez sur le bouton "Lost password".

![Capture d'écran de l'interface source — 20](/docs/rockchip-bug-system/assets/en-p020-figure-01.webp)

b. Sur l'interface suivante, remplissez le courriel de 2.2.1 Définir les informations de base et cliquez sur le bouton « Soumettre ».

![Capture d'écran de l'interface source — 20](/docs/rockchip-bug-system/assets/en-p020-figure-02.webp)

c. Une fois la soumission réussie, le message suivant s'affiche :

![Capture d'écran de l'interface source — 20](/docs/rockchip-bug-system/assets/en-p020-figure-03.webp)

d. Si vous visualisez l'adresse e-mail de 2.2.1 Définir les informations de base, vous recevrez le lien suivant avec le nom de connexion.

![Message électronique réinitialisé par mot de passe (copie de source anglaise effacée; URL de réinitialisation complète couverte)](/docs/rockchip-bug-system/assets/en-p021-figure-01-redacted.webp)

e) La Commission européenne a décidé de ne pas modifier le règlement (CE) no 798/2008. Après avoir ouvert le lien ci-dessus, entrez un nouveau mot de passe pour le compte.

![Capture d'écran de l'interface source — 21](/docs/rockchip-bug-system/assets/en-p021-figure-02.webp)

g. Après avoir défini le mot de passe ci-dessus, allez à la page de connexion pour vous connecter à nouveau, et l'adresse e-mail de 2.2.1 Définir les informations de base recevra le message suivant:

![Capture d'écran de l'interface source — 21](/docs/rockchip-bug-system/assets/en-p021-figure-03.webp)

## 3. Introduction aux matériaux du système {#3-introduction-to-materials-on-the-system}

Dans ce système, certains matériaux de plateforme Rockchip sont séparés et placés sur Redmine et FTP correspondant, pratique pour les clients de vérifier dans un temps, se réfère à : https://redmine.rockchip.com.cn/projects/f ae/documents. Principalement : notification de changement technique de plateforme, matériel clé de plate-forme (Flash, DDR, eMMC, Wi-Fi et Caméra), liste de support, etc. :

### 3.1 Serveur FTP {#31-ftp-server}

Dans le FTP, (adresse FTP :ftp://www.rockchip.com.cn ; nom de compte : rkwifi ; mot de passe : [obtenez par un contact autorisé]) stocke les matériaux communs de la plateforme, comme suit : La liste de support Wi-Fi, les pilotes et les outils d'authentification peuvent être obtenus par le biais du présent FTP. Lors du débogage Wi-Fi/BT, vous pouvez vous référer aux problèmes liés à la fixation, à l'analyse et au dépannage (01-Wifi, 02-BT, 11-Linux plate-forme) patchs de fonction personnalisés; (05-patch: multi-fenêtre, réglage de la température de couleur, montage multi-U disque multi-partition, suppression d'écho et de réduction du bruit patch, HDMI_IN, a2dpsink Bluetooth haut-parleur patch, etc.) code source d'application; (06- Toutes sortes de code source: lecteur, test pcba, test de contrainte, Wifidisplay, OtaUpdate, etc.) Fiche technique pour les plates-formes de puces grand public; (08-Fiche technique) Matériaux sur la plate-forme Linux; (11-Linux plate-forme: y compris DPDK, le code source pour diverses applications telles que Wi Fi et BT supporté par la plate-forme Linux) patchs de sécurité Google pour plate-forme Android; (10-Security_Patch) documentation et patch RKIVE module d'accélération matérielle; Version SDK (12-Rockchip_RKIVE_Simulator_release) et documents de diffusion SDK correspondants des plates-formes principales; (13- Rockchip_SDK_Release_Note)

### 3.2 Barre de documents Redmine {#32-redmine-document-bar}

Barre de document sur redmine: https://redmine.rock-chips.com/projects/fae/documents, qui énumère la liste des matériaux clés, la liste de support de la plateforme SDK, le patch de la plate-forme publié et la notification de changement technique, Maintenant, nous allons fournir une introduction détaillée comme suit:

#### 3.2.1 Libération des lots {#321-patch-release}

L'URL d'accès Redmine est :https://redmine.rock-chips.com/projects/rockchip_patch/issues

#### 3.2.2 Matériaux de panneaux EVB {#322-evb-board-materials}

L'URL d'accès Redmine est :https://redmine.rock-chips.com/projects/fae/urllist

#### 3.2.3 Rapport de synthèse technique {#323-technical-summary-report}

L'URL d'accès Redmine est :https://redmine.rock-chips.com/projects/fae/boards/6

#### 3.2.4 Version de conception de référence du matériel et liste de modèles de DDR {#324-hardware-reference-design-versions-and-ddr-template-list}

L'URL d'accès Redmine est : https://redmine.rock-chips.com/documents/116, qui comprend des versions de conception matérielle et des modèles DDR et des versions prises en charge par diverses plateformes de puces. Si vous obtenez une ressource inférieure à cette version, veuillez demander la dernière version à partir de matériaux RK obtenant la fenêtre.

#### 3.2.5 Liste de soutien Flash des composants clés {#325-key-component-flash-support-list}

L'URL d'accès à Redmine est : https://redmine.rock-chips.com/documents/46

#### 3.2.6 Liste de soutien des éléments clés du DDR {#326-key-component-ddr-support-list}

L'URL d'accès à Redmine est : https://redmine.rock-chips.com/documents/49

#### 3.2.7 Liste de support du composant clé eMMC {#327-key-component-emmc-support-list}

L'URL d'accès à Redmine est : https://redmine.rock-chips.com/documents/50

#### 3.2.8 Liste de soutien Wi-Fi des composants clés {#328-key-component-wi-fi-support-list}

L'URL d'accès Redmine est : https://redmine.rockchip.com.cn/documents/52, qui est associé à la liste de support Wi-Fi, le pilotage, les outils d'authentification, etc., peut être obtenu par FTP, c'est l'adresse : ftp://www.roc kchip.com.cn; Nom de compte : rkwifi; Mot de passe : [obtenez par un contact autorisé]

#### 3.2.9 Liste de support des composants clés de la caméra {#329-key-component-camera-support-list}

L'URL d'accès à Redmine est : https://redmine.rock-chips.com/documents/50 Source chinoise : https://redmine.rockchip.com.cn/documents/53 . Les sources sont en conflit; vérifier la ressource prévue.

#### 3.2.10 Versions et documents de diffusion pris en charge par SDK {#3210-sdk-supported-versions-and-release-documents}

L'URL d'accès Redmine est :https://redmine.rock-chips.com/documents/117 Les matériaux clés pour votre première version de matériel (Flash, eMMC, DDR et Wi-Fi) doivent figurer dans la liste de RK AVL, sinon, si le système ne peut pas fonctionner après le retour des PCB, il est très difficile pour nous de résoudre le problème. Si vous voulez que Rockchip co-travaille et vérifie des matériaux compatibles (tels que Flash, DDR, eMMC, Wi-Fi et Caméra), envoyez un email à la personne d'affaires ou d'interface correspondante de Rockchip pour application. Ajout de source chinoise: La caméra est également incluse parmi les composants AVL de première carte; établir le fonctionnement de base WiFi et de la caméra avant de demander des composants compatibles supplémentaires.

## 4. Assistance technique sur place {#4-on-site-technical-support}

Selon le calendrier du projet des clients et l'état du problème, Rockchip fera en sorte que l'ingénieur compétent fournisse des services de soutien technique sur place. Le support technique sur place comprend deux façons : les clients viennent à Rockchip pour le support sur place et les ingénieurs Rockchip viennent à la société cliente pour le support sur place.

### 4.1 Support sur place à Rockchip {#41-on-site-support-in-rockchip}

Dans les cas suivants, vous pouvez demander à Rockchip pour le support sur place: Diagrammes d'examen sur site (schéma schématique et diagramme de mise en page PCB); Nécessite le matériel ou le laboratoire Rockchip pour les essais; Nécessite la plateforme logicielle et matérielle spéciale de Rockchip pour résoudre les problèmes; Problèmes qui ne peuvent plus être résolus par la communication du système Bug besoin de coopération sur site, comme la construction d'un environnement de reproduction; Nécessite une plate-forme matérielle spéciale pour coopérer; La vitesse de traitement du système Bug ne peut plus répondre à l'état d'avancement actuel du projet; les projets clés nécessitent un travail urgent. Tous ces problèmes doivent être faits au moins un jour à l'avance (jours ouvrables) à Rockchip sur site de traitement, la méthode de rendez-vous est de communiquer avec le responsable de l'activité Rockchip ou de l'interface technique correspondante, Après qu'ils ont convenu, Rockchip organisera les ingénieurs appropriés à Shanghai, Shenzhen ou Fuzhou pour soutenir sur place selon le problème spécifique du client.

### 4.2 Support sur place dans la société de clients {#42-on-site-support-in-customers-company}

Dans les cas suivants, vous pouvez demander à des ingénieurs Rockchip de vous rendre à votre entreprise pour obtenir un soutien sur place. Examiner les dessins, exige principalement que Rockchip examine ensemble les dessins (schéma et plan de PCB); Exige que les ingénieurs Rockchip aillent à votre laboratoire pour les essais et la vérification;

Nécessite votre plateforme logicielle et matérielle spéciale pour résoudre les problèmes; Problèmes qui ne peuvent être résolus par la communication du système Bug, et besoin de coopération sur place, tels que les problèmes de la chaîne de production et la construction d'un environnement de reproduction; Nécessite une plate-forme matérielle spéciale pour coopérer; La vitesse de traitement du système Bug ne peut plus répondre à l'avancement actuel du projet; Les projets clés doivent être abordés d'urgence. Tous ces problèmes, vous devez prendre rendez-vous au moins deux jours à l'avance (jours ouvrables) pour demander Rockchip pour traiter ces problèmes sur place. La méthode de rendez-vous est de communiquer avec la personne d'affaires ou d'interface technique correspondante de Rockchip d'abord, après qu'ils ont convenu, Rockchip organisera les ingénieurs appropriés à Shanghai, Shenzhen ou Fuzhou pour soutenir sur place selon le problème spécifique du client. En général, il est recommandé que les clients aillent à Rockchip pour obtenir un soutien sur place. En raison du personnel limité disponible pour l'entreprise cliente, et des problèmes limités qui peuvent être résolus sur le site.

## 6. Q&amp;A {#6-qa}

### 6.1 Soumettre un exemple de cas de logiciel {#61-submit-an-example-of-a-software-case}

Pour résoudre le problème le plus rapidement possible et réduire le coût de la communication, voici un exemple.

#### 6.1.1 Renseignements requis pour soumettre une question {#611-information-required-to-submit-a-question}

a. logcat et log du noyau; logcat Information : port série ou shell adb saisissez la commande logcat -v time (S'il y a beaucoup d'informations d'interférence, il est préférable d'exécuter le logcat -c avant de saisir le log valide, par exemple, une exception se produit lors du démarrage d'un apk. Ensuite, un bon journal est d'exécuter logcat -c avant de démarrer l'apk, puis logcat -v time, puis de lancer l'apk, de sorte que les informations obtenues sont plus faciles à trouver les informations clés); kernel Information: Sortie directement depuis le port série ou le shell adb pour exécuter la commande dmesg. Si l'application est non-répondante ou fermée de force, fournir un fichier de trace (data/arn/trace.txt). b. Le processus d'exploitation de base, que les ingénieurs Rockchip peuvent reproduire selon les instructions, et reproduire le problème; c. Confirmation des informations de version sdk; Prenez RK3588 Linux SDK par exemple :

```text
~/linux_rk3588/.repo/manifests$ ls  rk3588_*
rk3588_linux_release.xml  rk3588_nvr_linux.xml

rk3588_linux:
RK3588_Linux5.10_SDK_Note.md            rk3588_linux_beta_v0.1.1_20220421.xml
rk3588_linux_release_v1.0.2_20220820.xml  rk3588_linux_release_v1.0.5_20221120.xml
rk3588_linux_release_v1.1.1_20230520.xml
rk3588_linux_alpha_v0.0.1_20220115.xml  rk3588_linux_release_v1.0.0_20220520.xml
rk3588_linux_release_v1.0.3_20220920.xml  rk3588_linux_release_v1.0.6_20221220.xml
rk3588_linux_release_v1.2.0_20230620.xml
rk3588_linux_beta_v0.1.0_20220414.xml   rk3588_linux_release_v1.0.1_20220620.xml
rk3588_linux_release_v1.0.4_20221020.xml  rk3588_linux_release_v1.1.0_20230420.xml
rk3588_linux_release_v1.2.1_20230720.xml

rk3588_nvr_linux:
rk3588_linux_nvr_release_v1.0.0_20220304.xml  rk3588_linux_nvr_release_v1.3.0_20220805.xml
rk3588_linux_nvr_release_v1.5.0_20230105.xml
rk3588_linux_nvr_release_v1.1.0_20220418.xml  rk3588_linux_nvr_release_v1.4.0_20221015.xml
rk3588_linux_nvr_release_v1.6.0_20230510.xml
rk3588_linux_nvr_release_v1.2.0_20220610.xml  rk3588_linux_nvr_release_v1.4.1_20221114.xml
RK3588_Linux_NVR_SDK_Note.md
```

Lors de la soumission d'un problème, en plus de sélectionner la version correcte du SDK, veuillez également nous indiquer la version mineure mise à jour du SDK : rk3588_linux_release_v1.2.1_20230720.xml ou rk3588_linux_nvr_release_v1.6.0_20230510.xml. Prenez RK3588 Android13 par exemple :

```text
~/rockchip_android13.0_sdk_release/.repo/manifests/include$ ls
partner_gms_express.xml      rk3326_repository.xml  rk3528_repository.xml
rk356x_repository.xml  rk_checkout_repository.xml
partner_modules_express.xml  rk3399_repository.xml  rk3562_repository.xml
rk3588_repository.xml  rk_modules_repository.xml`
```

AS ci-dessus, lors de la soumission d'un problème, en plus de sélectionner la version correcte du SDK, veuillez également nous indiquer la version mineure mise à jour du SDK : comme rk3588_repository.xml ou rk3399_repository.xml. Vérifiez la version Android de la maintenance RK comme suit:

```text
~/rockchip_android13.0_sdk_release/.repo/manifests/include$ cat rk3588_repository.xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <project path="device/rockchip/rk3588" name="rk/device/rockchip/rk3588" remote="rk"
revision="refs/tags/android-13.0-mid-rkr5" />
</manifest>
```

La version "android-13.0-mid-rkr5" est la version RK3588 android13 R5.

[ArmSoM Docs](https://docs.armsom.org/)

[Rockchip Redmine](https://redmine.rock-chips.com/)

{% endraw %}
