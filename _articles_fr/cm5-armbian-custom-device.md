---
title: 'CM5 avec Armbian : du prototype de module de calcul à un appareil Linux personnalisé'
description: Distinguer des images d'IO CM5 IO et CM4 IO, valider un support et planifier des logiciels reproductibles, la récupération et la maintenance de l'appareil.
excerpt: Distinguer des images d'IO CM5 IO et CM4 IO, valider un support et planifier des logiciels reproductibles, la récupération et la maintenance de l'appareil.
translation_key: cm5-armbian-custom-device
slug: cm5-armbian-custom-device
lang: fr
date: '2026-11-03'
author: ArmSoM
category: linux
products:
- CM5
tags:
- Armabe
- Linux
- ArmSoM
- Rockchip
- Debian
- Ubuntu
image: /assets/rk3576/cm5.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![CM5 avec Armbian : du prototype de module de calcul à un appareil Linux personnalisé](/assets/rk3576/cm5.webp)

*Image officielle du produit ArmSoM; les capacités illustrées de puce n'établissent pas un support complet d'accélération dans une image Armbian.*

Un module de calcul devient utile lorsqu'un prototype a besoin d'un boîtier, d'un connecteur ou d'une conception de puissance particulière. ArmSoM CM5 concentre la section informatique sur un module, permettant au carte porteuse de suivre les exigences du produit. Les images de cartes Armbian et les configurations de construction peuvent commencer l'évaluation du logiciel; une carte porteuse personnalisé a encore besoin de sa propre validation.

Ce guide décrit un chemin vers un appareil Linux durable. Ce n'est pas une certification de production ou une affirmation que chaque périphérique a été testé sur une image. Lisez le guide de sélection d'images avant de commencer un projet de module.

## 1. Choisissez ensemble le module, le support et l'image {#1-choose-module-carrier-and-image-together}

CM5 utilise RK3576. Le module fournit la fondation de calcul; la carte porteuse détermine la puissance, les connecteurs et les signaux exposés. Le même processeur ne garantit pas un comportement de démarrage identique sur différents cartes porteuses. [CM5 information produit](https://www.armsom.org/cm5).

Enregistrement des révisions de modules et de supports, configuration de mémoire et de stockage, affichage, caméra et modèles d'appareils externes. Une table de connexion est plus utile que de simplement écrire - -CM5: donner à chaque interface un but, source d'alimentation, niveau de signal, dépendance du pilote et procédure d'acceptation.

## 2. CM5 IO et CM5 CM4 IO sont des cibles différentes {#2-cm5-io-and-cm5-cm4-io-are-different-targets}

| Entrée en armure | Construire l'identificateur de la cible | Principe de sélection |
|---|---|---|
| CM5 IO | `armsom-cm5-io` | La plateforme de référence CM5 IO décrite par sa page |
| CM5 CM4 IO | `armsom-cm5-rpi-cm4-io` | La configuration correspondante du porte-avions CM4 IO |

Ce ne sont pas seulement des étiquettes de téléchargement alternatives. Vérifiez les pages [CM5 IO](https://armbian.com/boards/armsom-cm5-io) et [CM5 CM4 IO](https://armbian.com/boards/armsom-cm5-rpi-cm4-io) et correspondent à l'ensemble réel. Les deux entrées portent actuellement le statut de communauté. Une configuration de carte porteuse de référence n'est pas une garantie pour chaque carte porteuse tiers.

## 3. Commencez l'évaluation de la compatibilité aux broches {#3-begin-compatibility-assessment-at-the-pins}

Les dimensions ou les connecteurs correspondants ne sont que le début. Examiner les rails, les signaux de remise à zéro et de démarrage, les canaux d'affichage, les rôles USB, PCIe, le réseau et les broches inutilisées. La documentation CM5 énumère les différences par rapport à CM4, y compris les nombres de canaux d'affichage. La capacité d'utiliser une catégorie de support n'implique pas l'équivalence des caractéristiques.

Comparer les schémas, les attributions des broches de module et la conception du support avant de décider quelles fonctions activer. Les caméras et les écrans comportent également des pilotes de connexion, de puissance et de logiciels. Utilisez la [ documentation matérielle CM5](https://docs.armsom.org/armsom-cm5) au lieu de transporter l'image ou la configuration périphérique d'un autre module.

## 4. Trois prototypes de produits à évaluer {#4-three-product-prototypes-to-evaluate}

**Compas de l'équipement :** connecter l'affichage et l'entrée sur le support, puis afficher l'état du périphérique. Commencez par une page en lecture seule et une indication hors ligne avant d'ajouter des contrôles. Valider la cartographie tactile, l'orientation et la récupération après un redémarrage anormal. Une interface Linux normale n'est pas un contrôleur de sécurité en temps réel.

**Priceway Acquisition:** adapter les interfaces de champ sur le support tandis que Linux gère la normalisation, la file d'attente et le téléchargement. Séparer les pilotes des protocoles d'affaires, des tampons de plafond, des enregistrements d'horodatage et des duplicata. La signalisation industrielle, l'isolement et la protection contre les surtensions sont des éléments de conception de support; une image OS ne les ajoute pas.

**Node de vision d'Edge :** valider séparément l'acquisition, l'inférence et la sortie réseau. Comparer les résultats du modèle avec les fichiers fixes avant de fixer une caméra et d'évaluer le refroidissement. L'accélération NPU et vidéo nécessite une pile logicielle correspondante. Un chemin de référence CPU aide à séparer les erreurs du modèle des problèmes de pilote.


![Workflow de développement : correspondez au matériel et à l'image, puis validez l'application et la maintenance.](/assets/armbian-series/workflow-en.svg)

## 5. Mettre en place une carte porteuse personnalisé par étapes {#5-bring-up-a-custom-carrier-in-stages}

| Étape | Ajouter une classe de variables | Exemple de condition d'acceptation |
|---|---|---|
| A | Puissance, milieu de démarrage, canal de débogage | Démarrer et redémarrer à froid observable |
| B | Stockage et réseau filaire | Données persistantes et chemins stables après redémarrage |
| C | Affichage, USB ou un capteur | Le dénombrement et l'entrée/sortie de l'application sont corrects |
| D | Toutes les interfaces essentielles ensemble | Aucun conflit de ressources non résolu |
| E | Pièce jointe et fourniture finale | Le comportement thermique et de récupération répond à l'objectif du projet |

Si l'étape B est stable et que C échoue, examinez la nouvelle interface avant de changer simultanément le noyau, le stockage et l'application. Conserver une image et une configuration à chaque étape, de sorte que les comparaisons restent significatives.

## 6. Reproductible du logiciel {#6-make-the-software-reproducible}

Enregistrer l'origine de l'image, révision des sources Armbian, cible de la carte, branche du noyau, changements de périphérique-arbre et dépendances d'application ensemble. Ne conservez pas une seule carte de stockage avec de nombreuses modifications manuelles non documentées. Chaque modification de configuration nécessite une raison, du matériel associé et un moyen de retour.

Ces commandes en lecture seule enregistrent l'environnement; elles ne construisent pas ou ne remplacent pas les fichiers de démarrage:

```sh
cat /etc/armbian-release
uname -a
cat /proc/device-tree/model
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
systemctl --failed
```

Le fichier de modèle de périphérique-arbre peut omettre une nouvelle ligne de fuite. Si un fichier est absent, vérifiez d'abord l'image et l'environnement. Pour les constructions personnalisées, suivez les instructions actuelles liées à la page de carte spécifique, épinglez la révision source et validez la sortie. Ne pas combiner les commandes pour les versions, les branches et les cartes porteuses non liés.

## 7. Installation et mises à jour nécessitent une récupération {#7-installation-and-updates-need-recovery}

Avant de migrer vers le stockage interne, confirmez le débit de démarrage supporté et le milieu cible. Sauvegarder les données et préserver un moyen d'entrer le mode de débogage ou de récupération. Ne pas supposer que chaque combinaison eMMC, NVMe ou SPI suit une seule procédure.

Un test de mise à jour doit couvrir le démarrage, le réseau, les données d'application, les périphériques et les permissions de service, et non pas seulement une nouvelle chaîne de version. Faire de la récupération un critère d'acceptation : restaurer l'application précédente si une mise à jour échoue, et reconstruire à partir de la documentation si le média échoue. Continuer d'évaluer les mises à jour de sécurité plutôt que de traiter une base gelée comme une suspension d'entretien permanente.

## 8. Élargir d'un prototype à plusieurs appareils {#8-expand-from-one-prototype-to-several-devices}

Séparer les modèles de configuration des identités par appareil. Générer ou attribuer des identifiants indépendants pendant la fourniture; ne clonez pas une clé privée partagée et une identité de réseau fixe sur chaque appareil. Expose des informations de version lisibles afin que le personnel de soutien puisse identifier la combinaison matériel/logiciel.

Conserver les révisions de module/porteur, le hachage d'image, la source de construction, la version d'application, les périphériques essentiels, les résultats des essais et les instructions de retour. Les images communautaires fournissent un point d'entrée d'évaluation, et non un accord de service de production. La livraison à long terme nécessite un propriétaire de maintenance et des ressources explicites pour la validation de mise à jour.

## 9. Commencez par une référence, personnalisez délibérément {#9-start-with-a-reference-customize-deliberately}

Explorer [configurations CM5](https://www.armsom.org/cm5) et [document CM5-IO](https://docs.armsom.org/armsom-cm5-io). Obtenez l'application essentielle travaillant sur un ensemble connu avant de changer de porteuse et de périphériques un à la fois. Cela maintient les défauts de personnalisation attribuables.

Le module vous permet de vous concentrer sur des interfaces et des comportements de produits distincts ; Armbian offre un point de départ d'évaluation Linux. L'avantage n'est pas d'éviter la validation, mais d'avoir un niveau de référence clair qui facilite chaque étape de validation.

## Continuez cette série {#continue-this-series}

- [ArmSoM × Armbian: de la sélection d'images à votre premier projet Linux](/fr/articles/armsom-armbian-getting-started/)
- [Sige5 / Sige7 avec Armbian: six projets Linux à construire](/fr/articles/sige5-sige7-armbian-projects/)
