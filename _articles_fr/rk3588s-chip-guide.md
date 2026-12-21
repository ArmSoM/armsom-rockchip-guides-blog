---
title: 'Comprendre le RK3588S : huit cœurs CPU, un NPU de 6 TOPS et les plateformes ArmSoM'
description: Explorez le CPU, le GPU, le NPU, la vidéo et les interfaces du RK3588S, ainsi que les possibilités de développement avec ArmSoM CM7S et Sige7S.
excerpt: Explorez le CPU, le GPU, le NPU, la vidéo et les interfaces du RK3588S, ainsi que les possibilités de développement avec ArmSoM CM7S et Sige7S.
translation_key: rk3588s-chip-guide
slug: rk3588s-chip-guide
lang: fr
date: '2026-11-01'
last_modified_at: '2026-12-01'
author: ArmSoM
category: ai
products:
- CM7S
- Sige7S
tags:
- RK3588S
- CM7S
- Sige7S
- ArmSoM
- Rockchip
image: /assets/rk3588s/block-diagram.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK3588S apporte le traitement d'applications, graphiques, inférence réseau neuronal, codecs vidéo et le traitement de la caméra dans un SoC. ArmSoM propose deux façons de construire autour d'elle : un ordinateur mono-board **Sige7S**pour le prototypage d'application, ou un système sur module**CM7S** pour une carte porteuse personnalisé.

![Diagramme de bloc original RK3588S](/assets/rk3588s/block-diagram.webp)

## Séparer les rôles du CPU, du GPU et du NPU {#separate-the-roles-of-cpu-gpu-and-npu}

Quatre carottes Cortex-A76 et quatre carottes Cortex-A55 fournissent un traitement à usage général. Les carottes A76 conviennent à des fils d'application plus lourds; les carottes A55 peuvent gérer le travail de fond, sous réserve du planificateur du système d'exploitation. V1.3 spécifie le cache d'instruction 64KB, le cache de données 64KB et le cache de données 512KB L2 par A76; le cache d'instruction 32KB, le cache de données 32KB et le cache de données 128KB L2 par A55; et un cache d'instruction 3MB L3 partagé.

Le Mali-G610 MP4 gère les graphiques et supporte les charges de travail de calcul. Le NPU séparé est évalué jusqu'à 6 TOPS. Il ne s'agit ni d'un taux de trame d'application ni d'un chiffre LLM par seconde. La structure du modèle, la précision, la taille des entrées, le support de l'opérateur et les transferts de données influent sur les résultats réels.

## Les capacités en silicone en bref {#silicon-capabilities-at-a-glance}

| Bloc | Capacité V1.3 | Vérifiez votre produit |
|---|---|---|
| CPU | 4× Cortex-A76 + 4× Cortex-A55, Armv8-A | Fréquence d'image, de refroidissement et de fonctionnement |
| GPU | Mali-G610 MP4; OpenGL ES 3.2, OpenCL 2.2, Vulkan 1.2 | Pilote installé et APIs exposées |
| NPU | Jusqu'à 6 TOPS; opérations mixtes INT4/INT8/INT16/FP16 | Débit à la précision sélectionnée et support SDK |
| Contrôleur de mémoire | LPDDR4/LPDDR4X/LPDDR5, 4×16 bits, jusqu'à l'espace d'adresse 32GB | Mémoire en fait monté sur le SKU |
| Décoder | H.265/VP9 8K60; H.264 8K30; AV1 4K60 | Format, profondeur du bit et bande passante simultanée |
| Encodage | H.264/H.265 jusqu ' à 8K30 | Format d'entrée et chemin d'encodage complet |
| ISP | Jusqu'à 48MP entrée de classe | Intégration de capteur, réglage de la lentille et du QI |

## Ne copiez pas une liste d'interface RK3588 sur RK3588S {#do-not-copy-an-rk3588-interface-list-onto-rk3588s}

Des noms similaires ne garantissent pas une expansion identique. V1.3 énumère un contrôleur Ethernet Gigabit et des ressources PHY Combo partagées par PCIe 2.1, SATA et USB. Ces derniers n'établissent pas PCIe 3.0 x4, double Ethernet ou disponibilité simultanée de chaque interface multiplexée.

De même, le support en silicium pour LPDDR5 ne signifie pas que CM7S ou Sige7S est peuplé avec LPDDR5 : leurs listes de documentation produit sont des configurations LPDDR4/LPDDR4X. Utilisez le SKU, la révision matérielle et le schéma pour l'achat et la conception.

## Que pouvez-vous construire avec RK3588S ? {#what-can-you-build-with-rk3588s}

RK3588S peut combiner capture, traitement, inférence et affichage sur une plate-forme. Ces huit scénarios sont des orientations de développement proposées basées sur les capacités de silicium et les formats de carte, non complétés projets clients ou repères. Évaluer les interfaces, le support logiciel et la charge soutenue ensemble.

### 1. Vision des machines et inspection industrielle {#1-machine-vision-and-industrial-inspection}

Une caméra capture des pièces ou des emballages; le traitement d'image redimensionne et convertit l'entrée; un modèle NPU adapté détecte ou classifie les objets; et le CPU transmet les résultats au système d'application. Le traitement local peut réduire le besoin de télécharger chaque cadre.

Commencez par Sige7S et une caméra USB validée. Considérez un porte-avions CM7S pour les caméras, les déclencheurs ou les exigences de boîtier dédiés. L'éclairage, l'exposition, l'optique, l'étalonnage et les fausses détections nécessitent toujours de l'ingénierie. Le déclenchement déterministe, l'OI isolé ou le contrôle peuvent nécessiter un contrôleur distinct.

### 2. Caméras intelligentes et passerelles d'analyse vidéo {#2-smart-cameras-and-video-analysis-gateways}

Un pipeline de surveillance au détail, d'entrepôt ou de site peut relier l'ingestion de flux, le décodage du matériel, le prétraitement, la détection et l'enregistrement des événements. Les moteurs vidéo et le NPU gèrent leurs charges de travail respectives, tandis que le CPU gère les règles, les services et les données.

Valider un flux complet sur Sige7S avant d'augmenter la charge; CM7S peut supporter une conception de passerelle dédiée. Ni le décodage 8K ni 6 TOPS ne déterminent le nombre de flux supportés. Testez les flux, les modèles, le réseau, la mémoire et le refroidissement, et planifiez la capacité d'enregistrement et écrivez l'endurance.

### 3. Signalisation numérique, kiosques et affichages interactifs {#3-digital-signage-kiosks-and-interactive-displays}

Des panneaux de consultation, des salles de réunion, des kiosques de commande et des installations d'exposition combinent vidéo, contenu Web et graphisme. RK3588S fournit du matériel GPU, de décodage et d'affichage pour intégrer la lecture, l'interaction tactile et la logique locale des applications.

Utilisez Sige7S pour un prototype d'affichage externe ou CM7S pour un écran personnalisé. Valider plusieurs affichages, toucher, rotation et décoder dans l'image sélectionnée. Un standard d'affichage supporté ne garantit pas chaque combinaison de sortie à sa spécification maximale.

### 4. Perception des robots et calcul de niveau supérieur {#4-robot-perception-and-higher-level-computing}

RK3588S peut gérer la reconnaissance visuelle, l'interface utilisateur, la planification des tâches ou les journaux tandis qu'un MCU/contrôleur dédié gère les boucles de moteurs et l'arrêt d'urgence. Cela sépare le travail à forte intensité de calcul du contrôle déterministe.

Sige7S convient aux essais sur banc d'algorithmes et de communication; CM7S est une option lorsque l'espace, le positionnement du connecteur ou la puissance nécessitent une personnalisation. Vérifier les dépendances ARM64, les versions OS, les pilotes de caméra et les paquets ROS prévus. Le démarrage de Linux ne prouve pas qu'une pile robotique complète est prise en charge.

### 5. Interaction vocale locale et assistants AI {#5-local-voice-interaction-and-ai-assistants}

Les terminaux de réunion, les dispositifs d'exposition et les interfaces hors ligne peuvent combiner capture audio, reconnaissance, traitement de texte et synthèse de la parole. Les ressources du CPU et du NPU peuvent servir à différentes étapes, mais les modèles peuvent nécessiter des chemins logiciels différents. Évaluer la vision avec RKNN-Toolkit2 et vérifier séparément le support RKNN-LLM pour les modèles de langue.

Valider une interaction complète sur Sige7S avant de choisir la capacité de mémoire ou un design CM7S personnalisé. Mesurer le temps de réponse initial, la génération soutenue, la longueur du contexte, la mémoire de pointe et les performances du microphone. Aucune taille de modèle spécifique ou jetons/s n'est promis ici.

### 6. Postes de travail et plateformes pédagogiques Linux ARM {#6-arm-linux-workstations-and-teaching-platforms}

Huit cœurs de processeur, graphiques et mémoire configurable font de RK3588S un candidat pour l'évaluation de bureau ARM Linux, le développement de logiciels, les services de conteneur et les cours intégrés. Les exercices GPIO, vidéo et de déploiement de modèles peuvent connecter des concepts logiciels avec du matériel.

Sige7S offre un point de départ assemblé pour un moniteur, un clavier et un réseau. L'expérience dépend de l'image, du bureau, des pilotes et du stockage; le logiciel x86 seulement ne fonctionne pas nativement simplement parce que Linux est installé. CM7S est plus pertinent pour une étape ultérieure de conception de produits personnalisés.

### 7. Services de médias à domicile et stockage léger {#7-home-media-services-and-lightweight-storage}

RK3588S peut fournir des calculateurs pour la gestion des médias, les services de fichiers et les conteneurs d'application. Le processeur exécute des services, et un logiciel compatible peut utiliser l'accélération vidéo. Le codage dépend du cadre, des pilotes et des formats d'entrée/sortie exacts.

Prototypez les services de base sur Sige7S; considérez un porte-avions CM7S pour des connexions de stockage spécialisées ou une enceinte. Vérifiez la bande passante du réseau, la connectivité de l'entraînement, la puissance, les sauvegardes et le refroidissement. Ne pas présenter RK3588S comme fournissant intrinsèquement une plate-forme NAS SATA ou PCIe 3.0 multidrive; vérifier les ressources multiplexées par rapport aux schémas.

### 8. Portails HMI, de surveillance et de protocole industriels {#8-industrial-hmi-monitoring-and-protocol-gateways}

Les interfaces de machine affichent l'état, enregistrent les données, assurent la gestion du réseau et communiquent avec les contrôleurs. RK3588S peut gérer ces fonctions de niveau supérieur en même temps qu'une interface graphique et une maintenance à distance.

Sige7S aide à valider le flux d'interface utilisateur et de communication. Un porte-avions CM7S peut ajouter des émetteurs-récepteurs, une isolation et des connecteurs appropriés. Les exigences électriques des bus de terrain, les CEM, la température de fonctionnement et la stabilité à long terme nécessitent la validation du système; une liste de contrôleurs SoC ne permet pas à elle seule d'établir l'aptitude industrielle.

### Choisissez un tableau autour de l'application {#choose-a-board-around-the-application}

| Étape ou contrainte | Voie à suivre pour évaluer | Première validation |
|---|---|---|
| Atteindre rapidement une application de travail | Sige7S | Débit d'entrée à sortie complet et périphériques |
| Prescriptions concernant l'enceinte ou le connecteur fixe | CM7S + carte porteuse personnalisé | Pins, puissance, mécanique et intégrité du signal |
| Logiciel d'abord, carte porteuse personnalisé plus tard | CM7S + CM7S-IO | Les versions logicielles et une base de référence sur la carte porteuse correspondant |
| AI, vidéo et UI simultanés | Valider l'une ou l'autre des routes | Latence de bout en bout, bande passante mémoire, température et performance soutenue |

Commencez par le plus petit pipeline de travail, puis augmentez le nombre de caméras, la complexité du modèle et la charge d'affichage. Le format d'application et les résultats mesurés doivent conduire le choix de la plateforme ArmSoM, plutôt que le nombre de cœurs CPU ou TOPS seul.

## Transformer la capacité en produit {#turn-the-capability-into-a-product}

Commencez par Sige7S lors de la validation des logiciels et périphériques sur une carte assemblée. Considérez CM7S lorsque l'enceinte, le positionnement du connecteur et les interfaces spécifiques à l'application conduisent la conception. Le silicium partagé ne rend pas interchangeables les images de cartes, les arbres de dispositifs ou les accessoires.

Les spécifications ici sont des chiffres sources, pas des mesures faites par ArmSoM pour cet article. Enregistrez la révision du tableau, l'image, le noyau et le SDK avant de tester les fonctions et les charges de travail soutenues.


## Autres lectures et ressources de produits {#further-reading-and-product-resources}

- [CM7S ou Sige7S? Choisir une plateforme de développement RK3588S](/fr/articles/cm7s-sige7s-rk3588s-selection/)
- [RK3588S bord AI et multimédia: planifier un produit avec CM7S ou Sige7S](/fr/articles/rk3588s-edge-ai-multimedia/)
- [RK3588S Fiche technique V1.3: téléchargement, diagramme de blocs et guide de lecture du matériel](/fr/articles/rk3588s-datasheet-v13/)

### Produits et ressources de développement {#products-and-development-resources}

- [CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)
- [Citerne d'outils RKNN-Rockchip2](https://github.com/airockchip/rknn-toolkit2) · [RKNN-LLM](https://github.com/airockchip/rknn-llm)
