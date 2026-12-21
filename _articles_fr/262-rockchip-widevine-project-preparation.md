---
title: 'Rockchip Android Widevine: préparation du projet L1 et flux de travail de la boîte à clés'
description: 'Rockchip Android Widevine: Préparation du projet L1 et flux de travail Keybox — Android / Rockchip'
excerpt: 'Rockchip Android Widevine: Préparation du projet L1 et flux de travail Keybox — Android / Rockchip'
translation_key: 262-rockchip-widevine-project-preparation
slug: 262-rockchip-widevine-project-preparation
lang: fr
date: '2026-10-30'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de la plateforme pour les développeurs ArmSoM. Source: couverture V1.0 / tableau de révision V2.0. Faites correspondre le SoC, Android SDK/BSP, la configuration du noyau et les outils de fournisseur à votre carte avant l'utilisation; la source n'établit pas de support pour une carte ArmSoM spécifique ou la libération du noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Les exemples et les captures d'écran proviennent de la source, et non des résultats des tests ArmSoM.

## Version source et champ d'application {#source-version-and-scope}

C'est un guide historique de démarrage de projet de Rockchip Android Widevine. Sa couverture dit V1.0, tandis que son tableau de révision contient V2.0 et l'ajout des instructions d'application Keybox. Les deux étiquettes sont conservées ici; le corps technique complet est utilisé. Aucune version spécifique de SoC, SDK ou noyau n'est spécifiée. Widevine L1 nécessite une plate-forme avec TrustZone et un SDK Widevine L1 Android adapté. Ce matériel n'établit pas les conditions actuelles de licence, le comportement du portail, la certification ou l'admissibilité du produit ArmSoM. Seul le PDF chinois est fourni; les diagrammes originaux (certains avec des étiquettes en anglais) sont réutilisés dans toutes les langues.

## 1 Aperçu général {#1-overview}

### 1.1 Vigne large {#11-widevine}

La source introduit Widevine comme fonctionnalité de DRM Google introduite après Android 3.0. Le [site Web Widevine](https://www.widevine.com/) fournit des informations sur les produits, les techniques, la documentation, la boîte à clés et le support. La source distingue trois niveaux de sécurité comme suit.

| Niveau | Chargeur d'amorçage sécurisé | Fournitures essentielles | Matériel de sécurité / TEE | Traitement des clés et des clés vidéo | Chemin vidéo |
|---|---|---|---|---|---|
| L1 | Oui | Usine | Oui | Les clés ne sont jamais exposées dans clair pour accueillir CPU | Chemin vidéo protégé par le matériel |
| L2 | Oui | Usine | Oui | Les clés ne sont jamais exposées dans clair pour accueillir CPU | Effacer les flux vidéo livrés au renduur |
| L3 | Oui | Champ | Non | Effacer les clés exposées au processeur hôte | Effacer les flux vidéo livrés au décodeur |

![Comparaison initiale du niveau de sécurité](/docs/rockchip-widevine-project-preparation/images/p004-01.webp)

* Comparaison originale du niveau de sécurité — source chinoise PDF; chiffre original, p. 4.*

Comme la demande de L2 était limitée, le guide offre principalement des L1 et L3. L3 offre une protection de base pour le contenu et la boîte à clés sans exigences spécifiques de puce ou de solution, pour les fournisseurs de contenu sans exigences particulières. L1 utilise la protection matérielle Rockchip TrustZone pour la boîte à clés, les clés de chiffrement/décryptage et les flux déchiffrés. Il s'applique lorsque le fournisseur de contenu nécessite explicitement TrustZone et un chemin vidéo sécurisé.

### 1.2 Déroulement de la chaîne de production {#12-widevine-workflow}

![Provisionnement, contenu et flux de travail de licence](/docs/rockchip-widevine-project-preparation/images/p005-01.webp)

*Provisionnement, contenu et flux de travail de licence — PDF source chinois; chiffre original, p. 5.*

1. Le serveur de chiffrement crypte le contenu clair et le stocke dans la bibliothèque de contenu. Un serveur HTTP standard livre du contenu chiffré aux périphériques clients.
2. Le serveur de provisionnement distribue un certificat unique. Le guide décrit cette étape comme facultative et destinée à améliorer la sécurité. L'appareil utilise sa boîte à clés Widevine comme racine de confiance pour obtenir le certificat. L'application utilise un certificat signé par RSA, plutôt que la boîte à clés elle-même, pour les demandes de licence.
3. Le client demande une licence au serveur de licence. Après avoir vérifié l'appareil, le serveur envoie une licence signée et cryptée. L'appareil ne peut accéder au contenu DRM qu'après avoir obtenu cette licence.

## 2 Développement de Widevine L1 {#2-widevine-l1-development}

### 2.1 Relations avec les projets {#21-project-relationships}

![Google, Rockchip et les relations des fabricants d'appareils](/docs/rockchip-widevine-project-preparation/images/p006-01.webp)

*Les relations entre les fabricants de Google, Rockchip et de dispositifs — Chinese source PDF; figure originale, p. 6.*

Le diagramme attribue la livraison de la boîte à clés à Google et les correctifs SDK/Widevine à Rockchip, avec le fabricant de l'appareil intégrant les deux entrées.

### 2.2 Séquence de développement du projet {#22-project-development-sequence}

![Flux de développement de projets L1](/assets/localized/figures/en/ddb8177d7bc2e40bc234.webp)

* Flux de développement de projet L1 — source chinoise PDF; chiffre original, p. 7.*

1. Sélectionnez une plateforme Rockchip; L1 nécessite un support TrustZone.
2. Obtenez un SDK Android Widevine L1 de Rockchip.
3. Établir la relation commerciale avec Widevine et demander le plug-in du MDP.
4. Pour Widevine Niveau 1, appliquez une boîte à clés.
5. Obtenir les patchs Rockchip associés.
6. Intégrer les patchs de niveau 1 et le client Widevine CDM dans le SDK.
7. Développer et tester.
8. Pendant la production en usine, programmez la boîte à clés.

### 2.3 Étapes de l'application de la boîte à clés {#23-keybox-application-steps}

![Application de la boîte à clés et flux de production](/docs/rockchip-widevine-project-preparation/images/p008-01.webp)

*Clavier application et flux de production — PDF source chinois; chiffre original, p. 8.*

Les boîtes bleues du diagramme original identifient les tâches d'OEM. Suivre la séquence :

1. Créez un compte Google en utilisant votre email d'entreprise.
2. Créez une clé PGP, spécifiée comme une clé de chiffrement RSA 2048 bits.
3. Inscrivez-vous sur la Plateforme d'intégration.
4. - Signez.
5. Ajoutez l'appareil.
6. Modèle d'approvisionnement, Marque et autres informations de l'appareil pour la liste blanche Google.
7. Générer l'appareilId manuellement et le télécharger.
8. La plateforme d'intégration génère Keybox à partir de cette information.
9. Télécharger et vérifier la boîte à clés.
10. Testez le niveau 1 de la grande cuvette sur l'appareil.
11. Dispositifs de niveau 1/2 produits en série après programmation de la boîte à clés.

## 3 FAQ {#3-faq}

### 3.1 Widevine_DRM_Getting_Started {#31-widevine_drm_getting_started}

Google fournit normalement son document de démarrage lorsqu'un fabricant demande Widevine L1. Le guide original présente les points de référence suivants:

1. Appliquer pour Widevine CDM Client, le plug-in d'intégration côté Android. Différents versions Android utilisent différents plug-ins.
2. Demander des pouvoirs propres à l'organisation. L'accès aux services de licence Widevine Cloud nécessite des références par organisation; le guide décrit une clé liée aux certificats d'authentification connexes dans le flux d'interaction.
3. Pour un produit Android intégrant Widevine, la route de rapport dépend de l'application finale et peut inclure des licenselists côté serveur. Un appareil nécessitant des applications Google telles que Play Store, Gmail ou YouTube est dirigé vers l'équipe de partenariat Android; un appareil AOSP sans applications Google est dirigé vers Widevine.
4. Le texte historique dit qu'un contrat de licence est requis et que Widevine ne facture pas de droits de licence pour ses produits/services. C'est le contexte source, et non la confirmation des termes commerciaux ou juridiques actuels.
5. La source dirige les questions vers le site Web Widevine.

### 3.2 Widevine_DRM_Getting_Started_Device_Management {#32-widevine_drm_getting_started_device_management}

Cette partie cible principalement le PAO. Les projets de certification de VTT doivent respecter les exigences applicables en matière de VTT. La source suggère de demander de l'aide à Rockchip si une application Keybox n'est pas résolue depuis plus d'un mois. Google fournit normalement le guide de gestion des périphériques lors d'une application Widevine L1 Keybox. Le processus résumé est le suivant :

1. Widevine gère les appareils et les boîtes à clés par l'intermédiaire de la plate-forme d'intégration. Créer et enregistrer un compte; fournir la clé publique PGP demandée par Widevine. Login est possible après approbation de compte.
2. Après avoir créé le compte Google, demandez à Widevine de l'enregistrer auprès de la plateforme d'intégration.
3. Connectez-vous à [Plateforme d'intégration](https://integration.widevine.com/).
4. Sous Gestion des périphériques →, utilisez les trois actions suivantes : ajouter un périphérique, modifier un enregistrement existant de périphérique ou générer des boîtes à clés pour un périphérique existant. La source épele le bouton correspondant `GENERATEKEYBOXS`.

![Interface de gestion des périphériques](/docs/rockchip-widevine-project-preparation/images/p011-01.webp)

* Interface de gestion des appareils — source chinoise PDF; figure originale, p. 11.*

### 3.3 Considérations relatives à l'accord de Google {#33-google-agreement-considerations}

La source indique que l'équipe Widevine peut demander des renseignements sur les entreprises, les effectifs, la proportion de personnel de R-D, les marques déjà desservies, les orientations futures des produits et si le demandeur a sa propre marque. Les questions de sécurité peuvent concerner la protection des clés, la sécurité des bottes et la protection contre les reflashs non autorisés; le guide offre l'aide Rockchip avec ces réponses. Elle cite également l'exigence selon laquelle, sur demande écrite de Google, le titulaire de licence peut être tenu de s'autocertificater en conformité avec les exigences de robustesse par écrit (y compris par courriel) dans un délai de sept (7) jours. Il s'agit d'énoncés de documents historiques et doivent être vérifiés par rapport à l'accord réellement applicable au projet.

Documentation officielle connexe: [ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

{% endraw %}
