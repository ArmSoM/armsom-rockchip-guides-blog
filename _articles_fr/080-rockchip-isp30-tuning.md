---
title: 'Rockchip ISP30 Tuning: RK3588 complet de référence de qualité d''image'
description: Référence complète de la plate-forme V1.2.0 couvrant l'étalonnage, AEC, NR, SHARP, MERGE, RDC, dehaze, DPCC, Gamma, Debayer et GIC.
translation_key: 080-rockchip-isp30-tuning
slug: 080-rockchip-isp30-tuning
lang: fr
date: '2026-10-19'
author: Rédaction ArmSoM · documentation source Rockchip
category: camera
products: []
tags:
- Rockchip
- RK3588
- ISP30
- Appareil photo
- IQ
- HDR
keywords: ArmSoM Rockchip RK3588 ISP30 ISP3.0 AEC HDR réglage
excerpt: Référence complète de la plate-forme V1.2.0 couvrant l'étalonnage, AEC, NR, SHARP, MERGE, RDC, dehaze, DPCC, Gamma, Debayer et GIC.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip ISP30 Tuning: RK3588 complet de référence de qualité d'image

## Applicabilité d’ArmSoM et portée de la source {#armsom-applicability-and-source-scope}

C'est une référence de plateforme Rockchip, pas un rapport de test matériel ArmSoM. La seule source fournie est Rockchip_Tuning_Guide_ISP30_EN_v1.2.0.pdf, V1.2.0, document RK-SM-YF-611, 160 pages. Sa table de produits spécifie RK3588 / ISP3.0. Aucune source chinoise n'a été fournie : chinois et russe traduisent pleinement cette source anglaise ; toutes les éditions conservent ses chiffres originaux, dont certaines contiennent elles-mêmes des étiquettes chinoises. Aucune version du noyau n'est spécifiée par la source. Confirmez la carte ArmSoM exacte, RK3588 SDK/BSP, les pilotes de capteurs et d'objectifs, les versions d'outils AIQ/IQ et l'étalonnage avant l'adaptation. La compatibilité spécifique au tableau et les résultats de qualité d'image n'ont pas été validés. Toutes les valeurs d'échantillon et les comparaisons appartiennent à la source, et non aux mesures ArmSoM.

> Les incohérences de la source et les formules incomplètes sont conservées et documentées dans les notes rédactionnelles. Ils ne sont pas convertis silencieusement en conseils validés. Les numéros de chapitre et de figure originaux sont conservés même lorsque le texte est reproduit ou incohérent.

[ Notes de rédaction ](/docs/rockchip-isp30-tuning/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/)

### Portée du produit original (PDF page 2) {#original-product-scope-pdf-page-2}

| Puce | Version du ISP |
| --- | --- |
| RK3588 | ISP3.0 |

<!-- source: EN PDF p9; unit 0 -->

## 1 Description de la relation de débogage du document IQ {#1-iq-debugging-document-relationship-description}

<!-- source: EN PDF p9; unit 1 -->

L'utilisation du présent document est pertinente pour les documents suivants, qui sont résumés ci-après :

<!-- source: EN PDF p9; unit 2 -->

Rockchip_Development_Guide_ISP30_: décrit l'interface utilisateur et sa structure en conséquence

<!-- source: EN PDF p9; unit 3 -->

Rockchip_IQ_Tools_Guide_ISP30_: Instructions détaillées pour l'utilisation des outils RK IQ

<!-- source: EN PDF p9; unit 4 -->

Rockchip_Color_Optimization_Guide_ISP30: Une description détaillée de l'accord de couleur

<!-- source: EN PDF p9; unit 5 -->

Le premier chapitre du présent document explique principalement la description de la relation entre les documents qui sont impliqués dans le processus d'accordement des FSI, et le deuxième chapitre donne un aperçu du système d'accordement des FSI, y compris le diagramme fonctionnel des FSI et l'introduction de chaque module; le chapitre 3 introduit principalement les étapes de fonctionnement et les précautions de l'ensemble du processus d'accordement des images. Après le chapitre 4, les méthodes de débogage de chaque sous-module sont introduites dans les modules.

<!-- source: EN PDF p9; unit 6 -->

## 2 Aperçu du système des FSI {#2-isp-system-overview}

<!-- source: EN PDF p9; unit 7 -->

### 1. 2.1 Introduction à la fonction {#1---21-introduction-to-the-feature}

<!-- source: EN PDF p9; unit 8 -->

Le module ISP30 prend en charge le traitement standard des données d'image des capteurs, y compris les fonctions de base telles que l'équilibre automatique blanc, l'exposition automatique, la démosaic, la correction des pixels morts et la correction des ombres de lentilles, ainsi que le HDR, le dégazage, la réduction du bruit et d'autres fonctions de traitement avancées.

<!-- source: EN PDF p10; unit 9 -->

### 2. 2.2 Diagramme de bloc fonctionnel du FSI {#2---22-isp-functional-block-diagram}

<!-- source: EN PDF p10; unit 10 -->

![Original EN PDF figure 10](/assets/localized/figures/en/adddb2080ded32a8611d.webp)

<!-- source: EN PDF p10; unit 11 -->

Figure 2-1 Diagramme de bloc fonctionnel ISP30

<!-- source: EN PDF p11; unit 12 -->

#### 2.1 2.3 Introduction à chaque module {#21---23-introduction-to-each-module}

<!-- source: EN PDF p11; unit 13 -->

| Nom du module | Descriptif |
| --- | --- |
| FPN | L'image d'entrée du SIC est corrigée par le cadre noir ou la ligne noire du phénotype pour supprimer le bruit en mode fixe. |
| BLC | Fournit une correction du niveau noir liée au SIC. |
| Dégamma | Correction de non-linéarisation du SIC |
| DPCC | Permet de détecter et de corriger les pixels morts statiques et dynamiques. |
| SPC | Apporte une correction des pixels occlus (phase focus) |
| Gai | Fournit un gain linéaire numérique |
| Gain de la WB | Gain de correction du solde blanc |
| MERGE | Compositeur dynamique à 3 cadres. |
| 3DNR brut &amp; 2DNR brut | Domaine RAW, domaine spatial combiné avec module de réduction du bruit |
| DRC | Compression de la gamme dynamique |
| GIC | Corriger le déséquilibre entre les deux canaux de Gr et Gb, et améliorer la qualité d'image de certaines scènes |
| LSC | Utilisé pour la correction de l'ombre des lentilles. |
| CAC | Corrige l'aberration chromatique axiale introduite par la lentille (fraction pourpre) |
| Statistiques AE | Ce module produit les informations statistiques sur l'exposition automatique et le logiciel ajuste le CIS en fonction des informations statistiques pour réaliser la fonction d'exposition automatique. |
| AF | Supportez les statistiques d'évaluation de la netteté de l'image, utilisées pour compléter la fonction autofocus de support. |
| AWB | Le module produit des statistiques mondiales et régionales, et le logiciel complète la fonction de bilan blanc automatique basée sur les statistiques |
| Débayer | Convertir une image brute au format Bayer en une image RGB |
| CCM | Correction linéaire de l'espace de couleur peut être accomplie par la matrice 3X3 standard et les offsets vectoriels |
| Gamma | Le module ajuste la luminosité en fonction de la courbe gamma en trois canaux: R\G\B |
| Dehaze &amp; Améliorer | Fournit des capacités de dhaze puissantes pour améliorer le contraste vidéo et la clarté dans les scènes de brume. |

<!-- source: EN PDF p12; unit 14 -->

| Nom du module | Descriptif |
| --- | --- |
| CSM | L'entrée (R, G, B) est convertie en (Y, U, V) par la matrice standard 3X3 et l'offset vectoriel, et la sortie de l'échantillonnage par abaissement des chromas YUV422 est fournie au module post-étape |
| LDCH | Une distorsion correcte dans la direction verticale de la lentille |
| LUT 3D | La taille 9x9x9 3Dlut implémente des opérations complexes de réglage de couleur, telles que le réglage de luminosité, le réglage de saturation |
| Écarlate | Le domaine YUV réalise la netteté de l'image et améliore la clarté de l'image |
| YNR | Airspace dénouant pour la luminosité |
| UVNR | Détection du bruit de couleur séparée. |
| CGC | Conversion de l'espace couleur YUV |
| CMSK | Fournir une mosaïque d'image, fonction occlusion |
| FBC | Compresse de données |
| SCL | Échelle d'image |

<!-- source: EN PDF p12; unit 15 -->

## 3 Aperçu général de la qualité de l'image {#3-overall-overview-of-image-quality-tuning}

<!-- source: EN PDF p12; unit 16 -->

Il est principalement axé sur deux scénarios d'application, à savoir les scénarios d'application de sécurité de la CIB et les scénarios d'application pour les consommateurs, parmi lesquels les scénarios d'application de sécurité de la CIB comprennent le mode linéaire et le mode HDR; les scénarios d'application pour les consommateurs comprennent principalement le DV sportif, les enregistreurs de conduite et les produits de capture. En raison des besoins particuliers de l'industrie de la surveillance, les scénarios d'application de la CIB en matière de sécurité seront axés sur la qualité de l'image différemment des scénarios d'application pour les consommateurs.

<!-- source: EN PDF p12; unit 17 -->

### 1. 3.1 Aperçu de l'analyse des images de la CIB {#1---31-overview-of-ipc-application-image-tuning}

<!-- source: EN PDF p12; unit 18 -->

Pour les scénarios d'application de la CIB, il comprend principalement deux applications typiques : le mode linéaire et le mode HDR. La qualité d'image du mode linéaire comprend principalement la rationalité de luminosité de l'image, la précision de la reproduction des couleurs, la clarté globale de l'image, la netteté globale et la transparence. La qualité de l'image est principalement axée sur la gamme dynamique globale de l'image (les zones lumineuses ne sont pas exquises, et les détails dans les zones sombres peuvent être vus), la reproduction de la couleur est aussi précise que possible, et la clarté globale, la netteté et la transparence de l'image. On trouvera ci-après une description des étapes de débogage pour l'accordage de la qualité de l'image pour les deux modes et des précautions à prendre pour déboger l'algorithme du point unique du FSI.

<!-- source: EN PDF p13; unit 19 -->

#### 1.1 3.1.1 Réglage de la qualité d'image en mode linéaire {#11---311-linear-mode-image-quality-tuning}

<!-- source: EN PDF p13; unit 20 -->

Le diagramme d'image complet du réglage linéaire pour le scénario d'application de la CIB est présenté ci-dessous (figure 3-1):

<!-- source: EN PDF p13; unit 21 -->

![Original EN PDF figure 13](/assets/localized/figures/en/a30b1c246b781e7e4dcc.webp)

<!-- source: EN PDF p13; unit 22 -->

Figure 3-1 Diagramme de calibrage linéaire pour le scénario d'application de la CIB

<!-- source: EN PDF p13; unit 23 -->

2\. Les principales tâches à accomplir avant de régler la qualité d'image sont les suivantes:

<!-- source: EN PDF p13; unit 24 -->

1\. accostage du capteur: Selon la définition du produit, le CSI du capteur est réglé, y compris la vitesse de trame, la résolution, le mode HDR, le mode AE et la séquence du registre d'initialisation dans chaque mode est extraite selon la fiche de données du capteur ou FAE fournie par le fabricant, et la séquence d'initialisation est adaptée à la configuration MIPI de la plate-forme RK.

<!-- source: EN PDF p13; unit 25 -->

<!-- source: EN PDF p13; unit 26 -->

Norme d'achèvement : Le chemin du mode d'amarrage est normal, l'énergie de travail de base de l'AE est normale et RAW peut être tourné normalement Rockchip_Driver_Guide_ISP2x.

<!-- source: EN PDF p13; unit 27 -->

2\. Travail d'étalonnage du module : Le travail d'étalonnage comprend principalement l'étalonnage au niveau noir, l'étalonnage RawNR/YUV NR/3DNR, l'étalonnage statique mort du pixel, l'étalonnage de l'ombrage des lentilles, l'étalonnage AWB, l'étalonnage CCM, l'étalonnage du paramètre de distorsion des lentilles, etc. Cette étape d'étalonnage doit être effectuée en stricte conformité avec le processus indiqué à la figure 3-2:

<!-- source: EN PDF p13; unit 28 -->

<!-- source: EN PDF p13; unit 29 -->

![Original EN PDF figure 13](/assets/localized/figures/en/50110fdb465cedb7aef5.webp)

<!-- source: EN PDF p14; unit 30 -->

Figure 3-2 Diagramme de flux d'étalonnage du module

<!-- source: EN PDF p14; unit 31 -->

Pour les détails de calibrage de chaque module, veuillez consulter le chapitre 4 pour les détails de l'introduction du module, et pour AWB et CCM, veuillez consulter Rockchip_Color_Optimization_Guide_ISP30

<!-- source: EN PDF p14; unit 32 -->

3\. Tuylage de joint module ISP: Après avoir terminé le travail d'arrimage et d'étalonnage des lentilles du capteur, vous pouvez entrer dans le réglage de joint module ISP, réglage de qualité d'image linéaire comprend plusieurs ensembles d'éclairage ISO sous l'optimisation de la qualité d'image, capteur de niveau de la lumière étoilée a généralement besoin de la plus haute ISO 204800, et le lien ISO BayerNR, Demosaic, aiguiser, YUVNR, 3DNR, Dehaze, En plus des paramètres d'interface Mipi ouverts des modules améliorés et autres algorithmes, il ya des paramètres par défaut qui changeront selon le lien ISO.

<!-- source: EN PDF p14; unit 33 -->

<!-- source: EN PDF p14; unit 34 -->

Les scénarios de débogage linéaire comprennent principalement des scènes statiques de laboratoire et des scènes réelles en plein air, et utilisent généralement des scènes statiques de laboratoire pour simuler les scènes de chaque ISO, puis pour déboguer la luminosité, la couleur, la transparence, la clarté et le bruit sous chaque niveau d'éclairage raisonnablement. Ensuite, sur cette base, il est nécessaire d'affiner la scène réelle selon les différents scénarios d'application de IPC, et il est nécessaire de couvrir les scènes de jour et de nuit des intersections de trafic, des scènes de nuit à faible lumière, des scènes de jour en plein air avec de riches détails de texture, y compris un temps ensoleillé et nuageux, des scènes de coucher du soleil en plein air avec de riches textures de texture, etc. La figure 3-3 montre l'ordre des scénarios de réglage en mode linéaire.

<!-- source: EN PDF p14; unit 35 -->

![Original EN PDF figure 14](/assets/localized/figures/en/76f0b847552671d61be2.webp)

<!-- source: EN PDF p14; unit 36 -->

Figure 3-3 Graphique de la scène de réglage de l'image en mode linéaire

<!-- source: EN PDF p14; unit 37 -->

Le débit de base du débogage de la dimension d'attention de qualité d'image de l'ISP en mode linéaire est illustré à la figure 3-4.

<!-- source: EN PDF p15; unit 38 -->

![Original EN PDF figure 15](/assets/localized/figures/en/6cd861594816fd908f64.webp)

<!-- source: EN PDF p15; unit 39 -->

Figure 3-4 Diagramme de débogage de la dimension attention qualité de l'image

<!-- source: EN PDF p15; unit 40 -->

Dimensions de luminosité:

<!-- source: EN PDF p15; unit 41 -->

Le module principal de débogage de la dimension luminosité est AE, qui comprend principalement le réglage de la valeur cible d'AE, le réglage de la route AE, le réglage du tableau de poids d'AE et le réglage de la vitesse de convergence et de la luxure d'AE. L'environnement qui doit être préparé avant de régler AE : le calibrage de niveau noir est correct, le calibrage de l'ombrage est complet, l'étalonnage AWB et CCM sont corrects, un ensemble de paramètres gamma est prédéfini pour différents modes, etc.

<!-- source: EN PDF p15; unit 42 -->

Étape 1: La première étape du réglage de l'AE consiste à déterminer le tableau de poids de l'AE. Le tableau de pondération AE détermine la zone d'intérêt de l'exposition à l'AE, les différentes exigences d'application, le tableau de pondération AE sera également différent, généralement pour les scénarios d'application de la CIB, le sujet de la scène est la partie médiane de l'image, il est recommandé de placer le tableau de pondération AE dans la partie centrale de l'image plus haut que la partie environnante. La figure 3-5 montre un exemple de tableau de pondération AE:

<!-- source: EN PDF p15; unit 43 -->

![Original EN PDF figure 15](/docs/rockchip-isp30-tuning/assets/en-p015-X365.webp)

Transcrire la capture d'écran source sous forme de édition: AecGridWey, GridWeyMode: NightGridWey.

| 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- |
| 0 | 2 | 5 | 2 | 0 |
| 2 | 7 | 10 | 7 | 2 |
| 3 | 10 | 14 | 10 | 3 |
| 2 | 7 | 10 | 7 | 2 |
| 0 | 5 | 8 | 5 | 0 |

<!-- source: EN PDF p15; unit 44 -->

Figure 3-5 Tableau de pondération AE

<!-- source: EN PDF p16; unit 45 -->

Étape 2 : Sur la base de la détermination du tableau de pondération AE, l'étape suivante consiste à déterminer la voie d'AE, qui détermine principalement la méthode de distribution de l'exposition, c'est-à-dire la répartition du temps d'exposition et du gain. Différentes scènes doivent définir différentes voies d'AE, telles que la nécessité de prêter attention aux objets en mouvement rapide, doivent donner la priorité à l'utilisation du gain et limiter le temps d'exposition, comme la plaque d'immatriculation de capture de la scène diurne, doivent généralement limiter le temps d'exposition à 2~4ms, à ce moment-ci l'exposition est prioritaire sur le gain, comme les scènes de faible illumination de nuit, pour équilibrer la performance sonore de l'image, l'exposition doit être priorisée de façon appropriée sur le temps d'exposition.

<!-- source: EN PDF p16; unit 46 -->

Étape 3 : Sur la base de la détermination du poids AE et de la route AE, la prochaine étape est d'ajuster la valeur cible d'AE en fonction des différentes expositions, pour les scènes statiques de laboratoire, le standard de débogage de la valeur cible AE est que la zone la plus élevée au centre de l'image n'est pas une surexposition évidente, comme le montre la figure 3-6 schéma de scène statique, la carte de texture au milieu, tasse à café céramique ne peut pas être surexposée, coin carte de feuille morte et luminosité rose est raisonnable. La valeur cible AE implique principalement SetPoint, réglage dynamiqueSetpoint, et la sélection du mode rétroéclairage AE.

<!-- source: EN PDF p16; unit 47 -->

![Original EN PDF figure 16](/docs/rockchip-isp30-tuning/assets/en-p016-X368.webp)

<!-- source: EN PDF p16; unit 48 -->

Figure 3-6 Schéma de la scène statique

<!-- source: EN PDF p16; unit 49 -->

Étape 4: Enfin, vous devez ajuster la vitesse de convergence et la douceur AE de l'AE, la vitesse de convergence AE et la douceur AE sont une paire de points d'équilibre. Dans le cadre de la prévention de l'oscillation AE, il est possible d'augmenter de manière appropriée la vitesse de convergence de l'AE, en particulier pour les enregistreurs de conduite et les scénarios d'application DV sportive, et il est nécessaire d'augmenter de façon appropriée la vitesse de convergence de l'AE pour s'adapter aux changements radicaux de la scène. La vitesse de convergence et la stabilité de convergence de l'AE peuvent généralement être testées en activant les feux dans les scènes de nature morte en laboratoire.

<!-- source: EN PDF p16; unit 50 -->

Pour le réglage spécifique du module AE, veuillez vous référer au chapitre de description sur l'AE dans l'introduction du module AE de ce document. Il convient de noter que le module LSC affecte également la luminosité de l'image, donc LSC recommande une atténuation de liaison selon ISO pour éviter le bruit qui fera augmenter le vignetting de l'image en cas d'éclairage légèrement inférieur.

<!-- source: EN PDF p16; unit 51 -->

----Venez à une fin

<!-- source: EN PDF p17; unit 52 -->

Dimensions de couleur & #160;:

<!-- source: EN PDF p17; unit 53 -->

Sur la base d'un ajustement raisonnable de l'AE, le prochain réglage principal des paramètres liés aux couleurs, principalement en cause modules sont AWB et CCM. L'environnement qui doit être préparé avant la couleur: correction précise du niveau noir, étalonnage LSC terminé, et débogage raisonnable des paramètres de module AE.

<!-- source: EN PDF p17; unit 54 -->

Étape 1: Dans la scène de la lightbox de laboratoire, vous devez capturer l'étalonnage brut de sept groupes de 24 cartes de couleur à différentes températures de couleurs (D75, D65, D50, TL84, FCF, A, HZ) pour obtenir le coefficient d'équilibre blanc statique AWB et générer une boîte d'état point blanc de balance blanche. Pour plus de détails, veuillez consulter la sous-section 4 du chapitre 4 de Rockchip_IQ_Tools_Guide_ISP30.

<!-- source: EN PDF p17; unit 55 -->

Étape 2: Utiliser le diagramme RAW pour l'étalonnage AWB, utiliser l'outil pour générer la matrice CCM à la saturation de la source lumineuse correspondante.

<!-- source: EN PDF p17; unit 56 -->

Avant cela, vous devez confirmer la courbe gamma utilisée, généralement par défaut gamma 2.2, si vous avez des exigences particulières pour les gamma, vous devez remplir la courbe gamma d'abord. La référence de l'interface d'exploitation est la suivante:

<!-- source: EN PDF p17; unit 57 -->

![Original EN PDF figure 17](/docs/rockchip-isp30-tuning/assets/en-p017-X371.webp)

<!-- source: EN PDF p17; unit 58 -->

Figure 3-7 Interface d'étalonnage CCM

<!-- source: EN PDF p17; unit 59 -->

Étape 3 : Après avoir complété les étapes 1 et 2, nous pouvons prendre des photos de chaque source lumineuse en 24 couleurs dans la boîte à lumière standard, et tester les indicateurs de couleur de la carte 24 couleurs avec le logiciel imaster. Si les indicateurs répondent aux exigences, les paramètres AWB et la matrice CCM obtenus par calibrage peuvent être déterminés de façon préliminaire pour répondre aux exigences.

<!-- source: EN PDF p17; unit 60 -->

Étape 4: La rationalité des paramètres des modules AWB et CCM nécessite également beaucoup de tests et de débogage de scénarios d'applications pratiques. Les scénarios d'applications pratiques typiques comprennent des scènes extérieures typiques, y compris la lumière de devant, rétroéclairage, jours nuageux, coucher du soleil, nuit, et sources de lumière mixtes. S'il y a des blocs gris dans la scène et que la restauration est inexacte, vous devez ajuster les paramètres AWB, et certaines couleurs dans la scène sont couleur-cast, sursaturées ou lumière, nous vous recommandons de prioriser les paramètres de CCM. Pour les scénarios d'applications mixtes de source de lumière, vous devez ajuster les paramètres de détection de scène dans AWB, et si le tonus cutané des personnages dans la scène réelle n'est pas correctement restauré, vous devez ajuster les paramètres CCM ou 3Dlut.

<!-- source: EN PDF p17; unit 61 -->

Pour le réglage spécifique des modules AWB et CCM, voir Rockchip_Color_Optimization_Guide_ISP30

<!-- source: EN PDF p17; unit 62 -->

----Venez à une fin

<!-- source: EN PDF p18; unit 63 -->

Dimension contrastante

<!-- source: EN PDF p18; unit 64 -->

Sur la base de la dimension de luminosité et de couleur raisonnables, la prochaine étape est d'optimiser la dimension de contraste. Les modules qui affectent le contraste comprennent principalement Gamma, Dehaze, Enhance, etc., et l'accent général est sur l'ajustement des paramètres Gamma dans différents scénarios, et Dehaze et Enhanced sont des modules auxiliaires.

<!-- source: EN PDF p18; unit 65 -->

Préparer l'environnement avant de régler le contraste : correction du niveau noir est correcte, étalonnage LSC est complet, ajustement de l'exposition AE est raisonnable, paramètres AWB et CCM sont raisonnablement étalonnés.

<!-- source: EN PDF p18; unit 66 -->

Étape 1: Ajuster les paramètres gamma, qui sont les modules de base du contraste d'image, en prenant comme exemple des scènes réelles statiques, en ajustant les paramètres Gamma, la carte de tonalité de peau au milieu de l'image et les textures claires et sombres des plantes tridimensionnelles bordées ne sont pas perdues, et l'expérience visuelle contrastée de l'image est meilleure. La figure suivante est montrée.

<!-- source: EN PDF p18; unit 67 -->

![Original EN PDF figure 18](/docs/rockchip-isp30-tuning/assets/en-p018-X374.webp)

<!-- source: EN PDF p18; unit 68 -->

Figure 3-8 Exemple d'une zone affectée par une courbe gamma dans une scène statique

<!-- source: EN PDF p18; unit 69 -->

Étape 2: Sur la base de l'ajustement des paramètres Gamma, si vous avez des exigences plus élevées pour le contraste de l'image, vous pouvez ajuster Dehaze ou Enhanced pour améliorer le contraste. Pour les instructions de réglage pour Dehaze et Enhance, voir les sections 4.21 "Dehaze" et 4.22 "Enhance". Étape 3: Sur la base de l'optimisation des paramètres de contraste, il est nécessaire de tester objectivement l'effet de contraste global, tester la carte à échelle grise dans l'environnement source de lumière D65, observer si l'ordre gris peut atteindre plus de 18 étapes, et tester si elle peut atteindre 14étapes avec imastatest.

<!-- source: EN PDF p19; unit 70 -->

![Original EN PDF figure 19](/docs/rockchip-isp30-tuning/assets/en-p019-X377.webp)

<!-- source: EN PDF p19; unit 71 -->

Figure 3-9 Exemple de carte à échelle grise dans l'environnement de la source lumineuse D65 dans la lightbox de laboratoire et résultats d'analyses imatest

<!-- source: EN PDF p19; unit 72 -->

<!-- source: EN PDF p19; unit 73 -->

Étape 4: Dans la scène statique réelle, vous devez ajuster Gamma, Dehaze, Enhance et d'autres paramètres selon différentes applications et différentes illuminance pour obtenir l'équilibre de contraste dans chaque scène. Bien sûr, sous l'éclairage normal et faible illumination, il y aura certaines différences dans les styles de débogage de contraste, comme le mode nuit, Gamma va abaisser de manière appropriée la zone sombre pour réduire le fardeau du bruit de zone sombre.

<!-- source: EN PDF p19; unit 74 -->

----Venez à une fin

<!-- source: EN PDF p19; unit 75 -->

Clarté et bruit

<!-- source: EN PDF p19; unit 76 -->

La clarté et le bruit sont une paire de points d'équilibre, en raison de différentes illuminations, la performance sonore de l'image est également différente, l'éclairage normal est faible, le bruit de l'image sera plus grave, très affecter l'expérience visuelle, donc nous sacrifierons correctement les exigences de clarté, de sorte que les paramètres de clarté et de bruit doivent être contrôlés selon différentes scènes ISO.

<!-- source: EN PDF p19; unit 77 -->

Pour le débogage de la clarté et de la dimension bruit, il est recommandé d'accorder la priorité à la clarté en premier lieu, et de montrer les détails aiguisés avant la réduction du bruit, si le débogage dans l'environnement réel sur demande, vous devez définir le débit d'encodage élevé et le niveau 3DNR au minimum, et observer si les détails de l'image sont aiguisés. En partant du principe que la clarté répond aux exigences, le module de réduction du bruit est débrouillé pour finalement atteindre l'équilibre entre clarté et bruit.

<!-- source: EN PDF p19; unit 78 -->

Régler l'environnement de préparation de la netteté et du bruit : correction du niveau noir est correcte, étalonnage LSC est terminé, réglage de l'exposition à l'AE est raisonnable, étalonnage AWB et CCM est raisonnable, Gamma/Dehaze/Enhance et autres ajustements sont raisonnables.

<!-- source: EN PDF p19; unit 79 -->

Les modules qui affectent la clarté et le bruit comprennent principalement Bayer NR, Demosaic, DPCC, YNR, UVNR, 3DNR, aiguiser, Edgefilter, etc.

<!-- source: EN PDF p19; unit 80 -->

Étape 1 : Le premier seuil pour les détails de texture de base dans une image est Demosaic. Avant de déboger le module, nous devons confirmer que l'étalonnage du niveau noir est précis, que l'étalonnage RawNR est raisonnable et que l'étalonnage AWB/CCM est raisonnable.

<!-- source: EN PDF p20; unit 81 -->

Tout d'abord, nous devons déboguer le paramètre Demosaic contre la carte de résolution sous la source de lumière D65 dans l'environnement de la boîte à lumière de laboratoire sous la source de lumière ISO50, afin que la résolution de la carte de résolution réponde aux exigences d'index objectif, et en même temps, nous devons vérifier si la texture haute fréquence de la carte étoile dans la scène statique peut être interpolée dans l'environnement ISO50, afin d'aller et venir. Les autres ISO doivent alors être débrouillées de la même manière pour équilibrer le bruit à haute fréquence avec le bruit provenant des valeurs interpolées et si la clarté est appropriée. La figure 3-10 montre un schéma d'une carte de résolution dans l'environnement de la source lumineuse D50. Le cadre rouge est pour le champ de vision 4:3 et le cadre panier est la zone centrale d'intérêt. Pour les méthodes spécifiques de débogage de la démosaic, veuillez vous référer à la rubrique 4.4 "Démosaïc".

<!-- source: EN PDF p20; unit 82 -->

![Original EN PDF figure 20](/docs/rockchip-isp30-tuning/assets/en-p020-X380.webp)

<!-- source: EN PDF p20; unit 83 -->

Figure 3-10 Schéma de la fiche de clarté dans l'environnement de la boîte à lumière de laboratoire D65 source lumineuse

<!-- source: EN PDF p20; unit 84 -->

Étape 2: Après que les paramètres de la démosaic soient correctement débogés, la prochaine étape est de se concentrer sur les modules BayerNR, YNR, UVNR, 3DNR et Sharpen et DPCC.

<!-- source: EN PDF p20; unit 85 -->

Avant de déboger le module NR de Bayer, confirmez que l'étalonnage du niveau noir est exact, que l'étalonnage RawNR est raisonnable et que l'étalonnage AWB/CCM est raisonnable.

<!-- source: EN PDF p20; unit 86 -->

Bayer NR, en tant que module de traitement du bruit à l'avant, ne devrait pas ouvrir l'intensité trop grande, sinon la clarté de l'image sera perdue. Pour les méthodes spécifiques d'accord de Bayer NR, veuillez consulter la section 4.5 « Bayer NR ».

<!-- source: EN PDF p20; unit 87 -->

Étape 3 : Les modules YNNR et UVNR sont les modules de réduction du bruit qui doivent être débogés, pour le bruit de haute fréquence, de basse fréquence et de moyenne fréquence de l'image, YNR peut contrôler indépendamment l'intensité de la force, et UVNR est utilisé pour éliminer le bruit de couleur, et son intensité n'affecte pas la clarté, mais une force excessive entraînera une distorsion de couleur. Pour les méthodes d'accord spécifiques du YNNR et des UVNR, veuillez vous reporter à la section 4.6 « YNNR et UVNR ».

<!-- source: EN PDF p20; unit 88 -->

Étape 4: Les critères de débogage de l'affûtage et Edgefilter ajustent principalement les détails de texture et la netteté des bords de l'image à la bonne, prenant la scène statique du laboratoire comme exemple, aiguiser et Edgefilter deux modules doivent affûter les détails de la scène de vie morte tels que la vigne verte, les algues vertes, l'ours et la corde de chanvre avant que l'image passe à travers 3DNR, et aussi affûter les bords forts tels que la carte des étoiles du cercle au centre. La figure suivante est présentée. Pour les méthodes d'accordage spécifiques de l'affûtage et du filtre à bord, veuillez consulter la section 4.7 « Charpente et filtre à bord ».

<!-- source: EN PDF p21; unit 89 -->

![Original EN PDF figure 21](/docs/rockchip-isp30-tuning/assets/en-p021-X383.webp)

<!-- source: EN PDF p21; unit 90 -->

Figure 3-11 Scène statique ISO50 doit se concentrer sur le schéma de texture aiguisée

<!-- source: EN PDF p21; unit 91 -->

Étape 5 : L'intensité de pixel mort dédynamique de DPCC doit être confirmée clairement dans les scènes avec un éclairage légèrement inférieur. Les scènes avec un bon éclairage suggèrent que le niveau de DPCC est faible. Pour des méthodes de débogage spécifiques de DPCC, veuillez vous référer à la section 4.8 « DPCC ».

<!-- source: EN PDF p21; unit 92 -->

Étape 6 : La 3DNR est le point clé de l'équilibre global entre bruit et netteté, notamment le DEC, le REC et le réglage NR. Le module décompose le bruit en différentes bandes de fréquences, les retire séparément, puis les fusionne. Lors de l'optimisation de la 3DNR, nous devons prêter attention aux bords des objets en mouvement, au degré de dégât des objets en mouvement et à l'acceptabilité du bruit global. Comme le montre le cadre rouge de la figure ci-dessous, l'état flou du mouvement du personnage et le bruit global doivent être équilibrés. Pour les méthodes de débogage spécifiques de la 3DNR, veuillez vous reporter à la section 4.9 « 3DNR ».

<!-- source: EN PDF p21; unit 93 -->

![Original EN PDF figure 21](/docs/rockchip-isp30-tuning/assets/en-p021-X384.webp)

<!-- source: EN PDF p21; unit 94 -->

3-12 Schéma des points d ' essai 3DNR

<!-- source: EN PDF p22; unit 95 -->

Étape 7 : Après les étapes ci-dessus, l'effet final doit être testé de manière exhaustive selon chaque ISO et le réglage doit être effectué au besoin pour atteindre la clarté globale et l'équilibre sonore.

<!-- source: EN PDF p22; unit 96 -->

----Venez à une fin

<!-- source: EN PDF p22; unit 97 -->

#### 1.2 3.1.2 réglage de la qualité d ' image en mode HDR {#12---312-hdr-mode-image-quality-tuning}

<!-- source: EN PDF p22; unit 98 -->

Pour le mode HDR, la qualité d'image se concentre principalement sur les dimensions suivantes : plage dynamique, luminosité, clarté et bruit, transparence, reproduction des couleurs et performances de queue sportive, parmi lesquelles les modules impliqués dans la luminosité comprennent principalement AE et LSC ; La gamme dynamique dépend principalement du contrôle du rapport d'exposition, et les modules impliqués principalement dans la netteté et le bruit sont Bayer NR, Demosaic, DPCC, YNR, UVNR, 3DNR, aiguiser, Edgefilter, etc. ; La perméabilité affecte principalement les modules tels que Gamma, Dehaze, Ameal, etc.; La reproduction de couleurs implique des modules tels que AWB, CCM et 3DLUT; La gravité d'une queue sportive dépend du rapport de contrôle et d'exposition des paramètres HDR. La plupart des scénarios d'application typiques de HDR comprennent l'acquisition de visage sous rétroéclairage ou l'acquisition de plaque d'immatriculation sous une lumière forte. La figure 3-13 montre le diagramme d'architecture complet de l'accordage des images en mode HDR.

<!-- source: EN PDF p22; unit 99 -->

![Original EN PDF figure 22](/assets/localized/figures/en/9353722e53403a6ce65d.webp)

<!-- source: EN PDF p22; unit 100 -->

3-13 Diagramme d'architecture de réglage de l'image en mode HDR

<!-- source: EN PDF p22; unit 101 -->

Avant le réglage de la qualité de l'image en mode HDR, il est nécessaire d'arrimer le capteur et d'ajuster le module de lentille, et les étapes d'arrimage du capteur peuvent se référer à l'explication de l'arrimage du capteur en résumé 3.1.1. Dans l'étalonnage des modules de lentille, AWB, Shading, Bayer NR et d'autres modules peuvent se référer aux paramètres de calibrage en mode linéaire, si le mode HDR du capteur est HCG/LCG, il est nécessaire de suivre différents modes pour calibrer Bayer NR, YUV NR, 3DNR et d'autres modules. Comme le CCM est après le TMO HDR, le module TMO détruit la relation linéaire des données, de sorte que le CCM en mode HDR doit faire les ajustements appropriés:

<!-- source: EN PDF p22; unit 102 -->

1\. La valeur d'étalonnage de saturation est d'environ 80% ~ 90%;

<!-- source: EN PDF p22; unit 103 -->

2\. Si les couleurs individuelles apparaissent brusques, vous pouvez les affiner avec l'encéphalopathie 3D.

<!-- source: EN PDF p23; unit 104 -->

3\. Réduire de manière appropriée la luminosité du module TMO grandement améliorée et réduire l'impact sur la reproduction des couleurs. Lorsque la luminosité est insuffisante, vous pouvez envisager d'utiliser le module Gamma pour co-déboguer avec HDR TMO.

<!-- source: EN PDF p23; unit 105 -->

<!-- source: EN PDF p23; unit 106 -->

Après avoir terminé l'intégration du capteur et l'étalonnage du capteur/lentilles, la prochaine étape optimise les dimensions de la qualité d'image en mode HDR.

<!-- source: EN PDF p23; unit 107 -->

HDR scène rétroéclairée pour améliorer la luminosité du visage application guide de débogage

<!-- source: EN PDF p23; unit 108 -->

1\. Dimensions de luminosité:

<!-- source: EN PDF p23; unit 109 -->

La dimension de luminosité HDR, ici se réfère principalement à la rationalité de l'exposition à l'AE, principalement en débogant le module AE, le module AE dispose de l'AE HDR et de deux modules de sous-contrôle linéaires AE. La différence entre l'AE de HDR et l'AE linéaire est en partie due au fait qu'elle ajuste principalement le rapport d'exposition de l'AE pour déterminer le temps d'exposition des cadres longs et courts. Les autres paramètres de l'AE comprennent le tableau de poids AE, la route AE, la valeur cible AE et la vitesse de convergence et la douceur de l'AE, qui peuvent être référés à la sous-section dimension luminosité du 3.1.1 «Tonnage de qualité d'image en mode linéaire».

<!-- source: EN PDF p23; unit 110 -->

Le rapport d'exposition de HDR AE détermine la plage dynamique des images en mode HDR, de sorte que le mode HDR est utilisé pour différentes plages dynamiques de scène, et le rapport d'exposition de HDR AE doit être ajusté adaptativement. Le mode de rapport d'exposition HDR AE supporte le mode de rapport d'exposition automatique, le rapport d'exposition automatique, c'est-à-dire que HDR AE calculera automatiquement la plage dynamique de la scène selon l'histogramme de la scène pour obtenir un rapport d'exposition raisonnable, la rationalité du rapport d'exposition se reflète dans les détails de la zone lumineuse ne sont pas exposés et la luminosité de cadre longue est raisonnable. L'exposition à long cadre est utilisée comme référence et détermine l'exposition à court cadre par rapport à l'exposition.

<!-- source: EN PDF p23; unit 111 -->

En mode HDR, les images à cadre court sont préférées pour les zones lumineuses et les images à cadre long sont utilisées pour les zones sombres. Dans un scénario rétroéclairé, le visage est dans la zone sombre de la scène, et les étapes pour améliorer la luminosité du visage sont les suivantes:

<!-- source: EN PDF p23; unit 112 -->

1\. Améliorer la luminosité des images de cadre long en ajustant les paramètres AE, y compris la table de poids, la route AE, la valeur cible AE de cadre long, etc.

<!-- source: EN PDF p23; unit 113 -->

<!-- source: EN PDF p23; unit 114 -->

2\. Améliorer la luminosité des zones sombres en ajustant les paramètres du module HDR TMO, y compris DétailsLowLight.

<!-- source: EN PDF p23; unit 115 -->

<!-- source: EN PDF p23; unit 116 -->

3\. En limitant le rapport d'exposition maximal, la plage dynamique de l'image est contrôlée, ce qui augmentera légèrement la luminosité des zones sombres dans une certaine mesure.

<!-- source: EN PDF p23; unit 117 -->

<!-- source: EN PDF p23; unit 118 -->

![Original EN PDF figure 23](/docs/rockchip-isp30-tuning/assets/en-p023-X392.webp)

<!-- source: EN PDF p23; unit 119 -->

3-14 Schéma des zones sombres dans les cadres longs

<!-- source: EN PDF p24; unit 120 -->

1\. Dimension de la zone de composition:

<!-- source: EN PDF p24; unit 121 -->

Le mode HDR affecte les images dans la zone de composition à partir de cadres longs et courts, respectivement. En principe, le dégât de mouvement est causé par la différence de temps entre le temps d'exposition des cadres longs et des cadres courts, et le déplacement du contenu de l'image. Le rapport d'exposition du module principal HDR et de l'AE HDR est ajusté pour cette dimension, et plus le rapport d'exposition est grand, plus la probabilité de dégât de mouvement dans la zone composite est grande.

<!-- source: EN PDF p24; unit 122 -->

1\. Prendre en compte la plage dynamique de la scène et du mouvement, et déboguer raisonnablement le rapport d'exposition à l'EA HDR.

<!-- source: EN PDF p24; unit 123 -->

<!-- source: EN PDF p24; unit 124 -->

2\. Dans le même état de risque, réduire le délai d'exposition des périodes de temps de période longue et courte en ajustant le temps d'exposition des périodes courtes, puis en réduisant le degré de frottis.

<!-- source: EN PDF p24; unit 125 -->

<!-- source: EN PDF p24; unit 126 -->

3\. Réduire la probabilité de mal utiliser les cadres courts dans la zone de composition en raison du mouvement en ajustant les paramètres OECurve_XXX et MDCurve_XXX du module HDR MERGE, réduisant ainsi la situation de l'arrière du mouvement.

<!-- source: EN PDF p24; unit 127 -->

<!-- source: EN PDF p24; unit 128 -->

![Original EN PDF figure 24](/docs/rockchip-isp30-tuning/assets/en-p024-X396.webp)

<!-- source: EN PDF p24; unit 129 -->

3-15 Diagramme composite de mouvement de zone de mouvement

<!-- source: EN PDF p24; unit 130 -->

Dimension de la plage dynamique de la scène :

<!-- source: EN PDF p24; unit 131 -->

Le mode HDR affecte la plage dynamique d'images, y compris : le rapport d'exposition d'AE, le module HDR DRC et le module Gamma. Déboguez les conditions d'entrée du module DRC : calibration correcte du niveau noir, calibrage Shadimng terminé, débogage raisonnable du module AE, calibrage AWB et CCM complet, préréglage d'un ensemble de paramètres Gamma.

<!-- source: EN PDF p24; unit 132 -->

Comme le montre la figure 3-14, une scène similaire est disposée dans une boîte séparée, un lux-meter est mis en place et des feux de remplissage LED dimmables sont placés à 45 degrés des deux côtés de la boîte, de sorte que les scènes avec différentes plages dynamiques peuvent être simulées.

<!-- source: EN PDF p25; unit 133 -->

![Original EN PDF figure 25](/docs/rockchip-isp30-tuning/assets/en-p025-X399.webp)

<!-- source: EN PDF p25; unit 134 -->

3-14 Scénario de réglage dynamique de la plage

<!-- source: EN PDF p25; unit 135 -->

Dimensions de couleur & #160;:

<!-- source: EN PDF p25; unit 136 -->

Veuillez vous référer à la méthode de débogage des couleurs en mode linéaire; Notez que, grâce au Tonemap en mode HDR, la performance de la couleur est légèrement différente de celle de la ligne et il est recommandé de réduire la saturation de manière appropriée selon la situation après étalonnage.

<!-- source: EN PDF p25; unit 137 -->

Dimensions différentes:

<!-- source: EN PDF p25; unit 138 -->

Veuillez vous référer à la méthode de débogage du contraste en mode linéaire;

<!-- source: EN PDF p25; unit 139 -->

Dimensions claires et sonores:

<!-- source: EN PDF p25; unit 140 -->

Veuillez vous référer à la méthode de débogage de la netteté et du bruit en mode linéaire;

<!-- source: EN PDF p25; unit 141 -->

## 4 Introduction du module {#4-module-introduction}

<!-- source: EN PDF p25; unit 142 -->

Ce chapitre introduit principalement les fonctions de chaque module et description des paramètres, dans lesquels les paramètres sont stockés dans le firmware sous forme de fichiers XML, et certains paramètres peuvent être débogés avec des outils de débogage. Le format de description des paramètres dans cette section est décrit brièvement comme suit:

<!-- source: EN PDF p25; unit 143 -->

" " : Indique que le paramètre est en forme de chaîne

<!-- source: EN PDF p25; unit 144 -->

xxx/aaa: Représente l'entité de l'élément yyy dans le fichier xml est une entité de l'élément enfant xxx

<!-- source: EN PDF p26; unit 145 -->

### 1. 4.1 AEC {#1---41-aec}

<!-- source: EN PDF p26; unit 146 -->

#### 1.1 4.1.1 Description de la caractéristique {#11---411-feature-description}

<!-- source: EN PDF p26; unit 147 -->

Le module AE est composé principalement de deux parties : le module statistique de mesure et le module de contrôle de l'algorithme AE. Le module statistique de mesure entre dans les statistiques de luminosité du module de contrôle de l'algorithme AE, et les statistiques de luminance comprennent des statistiques d'histogramme et des statistiques de luminosité moyennes de blocs. Les statistiques comprennent principalement les parties suivantes : statistiques d'histogramme pondérées par 256 segments sur la base du graphique RAW, statistiques moyennes R/G/B/Y sur la base d'un tracé RAW; statistiques d'histogramme pondérées par 32 segments sur la base d'un tracé pré-RGB gamma, et statistiques moyennes de R/G/B/Y sur la base d'un tracé pré-RGB gamma.

<!-- source: EN PDF p26; unit 148 -->

Le module de contrôle AE compare la valeur des statistiques de luminance d'entrée avec la luminosité cible, calcule la nouvelle exposition et attribue finalement automatiquement le temps d'exposition du capteur, le gain d'exposition et la valeur d'ouverture de la lentille pour obtenir une image de luminosité appropriée.

<!-- source: EN PDF p26; unit 149 -->

<!-- source: EN PDF p26; unit 150 -->

![Original EN PDF figure 26](/docs/rockchip-isp30-tuning/assets/en-p026-X403.webp)

<!-- source: EN PDF p26; unit 151 -->

Figure 4-1 Schéma du module AEC

<!-- source: EN PDF p26; unit 152 -->

#### 1.2 4.1.2 Paramètres clés {#12---412-key-parameters}

<!-- source: EN PDF p26; unit 153 -->

Les paramètres du module AEC sont divisés en paramètres de contrôle des fonctions publiques, en modules de débogage linéaire de l'exposition et en modules de débogage HDR de l'exposition selon les fonctions. En outre, cette section introduit également les paramètres système SensorInfo et les paramètres système liés à l'exposition, et leurs fonctions spécifiques sont détaillées dans la description du module.

<!-- source: EN PDF p26; unit 154 -->

<!-- source: EN PDF p27; unit 155 -->

##### 1.2.1 4.1.2.1 Paramètres communs de contrôle des fonctions du module AEC {#121---4121-aec-module-common-function-control-parameters}

<!-- source: EN PDF p27; unit 156 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Activer | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| AecRunIntervalle | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| Type d'AecOp | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| HistStatsMode | Paramètres de débogage | Les paramètres de débogage de l'utilisateur utilisent généralement la valeur par défaut |
| Mode des statistiques brutes | Paramètres de débogage | Les paramètres de débogage de l'utilisateur utilisent généralement la valeur par défaut |
| YrangeMode | Paramètres de débogage | Les paramètres de débogage de l'utilisateur utilisent généralement la valeur par défaut |
| AecSpeed | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| AecDelayFrmNum | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| Mode AecFrameRate | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| AecAntiFlicker | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| AecGridWeyight | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| AecManualCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |

<!-- source: EN PDF p27; unit 157 -->

###### 1.2.1.1 Activer {#1211---enable}

<!-- source: EN PDF p27; unit 158 -->

Description

<!-- source: EN PDF p27; unit 159 -->

Fonction de commutation du module AEC. 0: Fermer; 1: Ouvrir

<!-- source: EN PDF p27; unit 160 -->

Remarques

<!-- source: EN PDF p27; unit 161 -->

Lorsque la valeur Activer est 0, l'algorithme AEC est désactivé. L'exposition reste à la valeur avant qu'elle ne s'éteigne.

<!-- source: EN PDF p27; unit 162 -->

###### 1.2.1.2 AecRunIntervalle {#1212---aecruninterval}

<!-- source: EN PDF p27; unit 163 -->

Description

<!-- source: EN PDF p27; unit 164 -->

L'algorithme AE fonctionne à une plage de valeurs de [0,255], et la valeur par défaut est 0. Si la valeur est 0, exécutez AE chaque image; Si la valeur est 1, exécutez AE chaque image; Et ainsi de suite.

<!-- source: EN PDF p27; unit 165 -->

Il est recommandé que cette valeur ne soit pas trop grande, sinon elle peut causer une réponse lente et non lissée à l'AE

<!-- source: EN PDF p28; unit 166 -->

###### 1.2.1.3 AecOpType {#1213---aecoptype}

<!-- source: EN PDF p28; unit 167 -->

Description

<!-- source: EN PDF p28; unit 168 -->

Modes d'exposition, divisés en mode d'exposition automatique (RK_AIQ_OP_MODE_AUTO) / mode d'exposition manuel (RK_AIQ_OP_MODE_MANUAL).

<!-- source: EN PDF p28; unit 169 -->

Le mode d'exposition manuelle doit être utilisé conjointement avec AecManualCtrl pour définir la valeur d'exposition manuelle.

<!-- source: EN PDF p28; unit 170 -->

Les paramètres AecManualCtrl sont détaillés ci-dessous.

<!-- source: EN PDF p28; unit 171 -->

###### 1.2.1.4 Mode HistStats {#1214---histstatsmode}

<!-- source: EN PDF p28; unit 172 -->

Description

<!-- source: EN PDF p28; unit 173 -->

Mode statistique histogramme du module AEC. Il y a cinq modes : CAM_HISTV2_MODE_Y/R/G/B/RGB, et le mode par défaut est Y.

<!-- source: EN PDF p28; unit 174 -->

###### 1.2.1.5 Mode des statistiques brutes {#1215---rawstatsmode}

<!-- source: EN PDF p28; unit 175 -->

Description

<!-- source: EN PDF p28; unit 176 -->

Mode de statistiques de luminance du module AEC. Il y a quatre modes : CAM_RAWSTATSV2_MODE_Y/R/G/B, et le mode par défaut est Y.

<!-- source: EN PDF p28; unit 177 -->

###### 1.2.1.6 Mode Yrange {#1216---yrangemode}

<!-- source: EN PDF p28; unit 178 -->

Description

<!-- source: EN PDF p28; unit 179 -->

Le mode de gamme Y du module Aec. Les deux modes sont CAM_YRANGEV2_MODE_FULL/LIMITED, et le mode par défaut est FULL.

<!-- source: EN PDF p28; unit 180 -->

Ce paramètre n'est valide que lorsque RawStatsMode est en mode Y.

<!-- source: EN PDF p28; unit 181 -->

###### 1.2.1.7 Poids d'AecGrid {#1217---aecgridweight}

<!-- source: EN PDF p28; unit 182 -->

Description

<!-- source: EN PDF p28; unit 183 -->

Compter les poids de chaque sous-fenêtre de la fenêtre principale, y compris les paramètres 15x15

<!-- source: EN PDF p28; unit 184 -->

Remarques

<!-- source: EN PDF p28; unit 185 -->

Le matériel de la plate-forme 3588 peut supporter le réglage de poids des spécifications 5X5 et 15X15, et le poids de 15X15 est uniformément défini dans le fichier de débogage, et le poids est comprimé ou élargi selon la configuration matérielle réelle dans l'algorithme.

<!-- source: EN PDF p29; unit 186 -->

###### 1.2.1.8 AecWinScale {#1218---aecwinscale}

<!-- source: EN PDF p29; unit 187 -->

Description

<!-- source: EN PDF p29; unit 188 -->

Paramètres de configuration du ratio de taille de fenêtre des statistiques matérielles du module AE

<!-- source: EN PDF p29; unit 189 -->

Membre

<!-- source: EN PDF p29; unit 190 -->

| Nom du membre | descriptif |
| --- | --- |
| Entrée | Le paramètre de configuration du ratio de taille de la fenêtre basé sur le graphique brut contient un total de 4 paramètres, correspondant à [h_off,v_off,h_size,v_size], et à la plage=[0,1] de chaque paramètre |
| TmoRaw | Le paramètre de configuration de la taille de la fenêtre des statistiques matérielles AE basé sur le graphique brut après le module TMO contient un total de 4 paramètres, correspondant à [h_off, v_off, h_size, v_size], et à la plage=[0,1] de chaque paramètre |
| Autres | Le paramètre de configuration du ratio de taille de la fenêtre basé sur le diagramme yuv contient un total de 4 paramètres, correspondant à [h_off,v_off,h_size,v_size], et à la plage=[0,1] de chaque paramètre |

<!-- source: EN PDF p29; unit 191 -->

Remarques

<!-- source: EN PDF p29; unit 192 -->

Le paramètre de configuration du ratio de taille de la fenêtre est basé sur la résolution du capteur, définissez la valeur d'échelle correspondante, où le paramètre de configuration d'échelle s'étend=[0,1]. Les h_off et v_off représentent les valeurs de décalage horizontal et vertical du coin supérieur gauche de la fenêtre des statistiques matérielles par rapport à la zone sensible au capteur, respectivement. Les h_size et v_size représentent respectivement les dimensions horizontales et verticales de la fenêtre des statistiques matérielles.

<!-- source: EN PDF p29; unit 193 -->

La résolution du capteur est exprimée en res, et la valeur réelle configurée de décalage de fenêtre matérielle est [res x h_off, res x v_off]; La valeur réelle configurée de taille de fenêtre matérielle est [res x h_size, res x v_size].

<!-- source: EN PDF p29; unit 194 -->

La somme de la valeur offset et de la taille de la fenêtre matérielle ne peut pas dépasser 1, c'est-à-dire que la condition est h_off + h_size &lt;=1, v_off + v_size &lt;=1.

<!-- source: EN PDF p29; unit 195 -->

###### 1.2.1.9 AecManualCtrl {#1219---aecmanualctrl}

<!-- source: EN PDF p29; unit 196 -->

Description

<!-- source: EN PDF p29; unit 197 -->

Le paramètre d'exposition manuel, selon le mode d'exposition, est divisé en deux ensembles de paramètres : LinearAE et HdrAE.

<!-- source: EN PDF p29; unit 198 -->

Membre

<!-- source: EN PDF p30; unit 199 -->

| Nom du membre | Descriptif |
| --- | --- |
| Temps de travail | Temps d'exposition manuel activé, valeur par défaut est 1 |
| ManuelGainEn | Temps d'exposition manuel activé, valeur par défaut est 1 |
| ManuelIspDgainEn | Manuel ISP gain numérique activé, valeur par défaut est 1 |
| Valeur | Valeurs manuelles du temps d'exposition, en s, valeurs de paramètre limitées par capteur |
| Valeur du gain | Valeur de gain manuelle du capteur, où la valeur de gain est la valeur réelle en unités de 1x, et la valeur de paramètre est limitée par le capteur |
| Valeur de l'ISPDGain | Valeur de gain numérique manuelle du FSI, où la valeur de gain est la valeur réelle, l'unité est 1x et la valeur de paramètre est limitée par le FSI |

<!-- source: EN PDF p30; unit 200 -->

Remarques

<!-- source: EN PDF p30; unit 201 -->

Ce module ne fonctionne que lorsque AeOptype = MANUEL. ManualTimeEn, ManualGainEn, ManualIspDgainEn sont tous 1, ce qui est le mode manuel; Tant que l'un des trois ci-dessus n'est pas activé, il est semi-automatique; Si les trois ci-dessus sont 0, il est équivalent au mode automatique, et le système signalera un rappel d'erreur.

<!-- source: EN PDF p30; unit 202 -->

En mode manuel/semi-manuel, le temps d'exposition et le gain d'exposition sont limités par le temps d'exposition maximal/minimum et le gain en mode automatique. Une fois la limite d'exposition automatique dépassée, la valeur maximale/minimum en mode automatique est utilisée à la place.

<!-- source: EN PDF p30; unit 203 -->

La plateforme 3588 ne supporte pas actuellement le gain numérique ISP, donc ManualIspDgainEn, IspDGainValue sont invalides.

<!-- source: EN PDF p30; unit 204 -->

###### 1.2.1.10 AecSpeed {#12110---aecspeed}

<!-- source: EN PDF p30; unit 205 -->

Description

<!-- source: EN PDF p30; unit 206 -->

L'exposition automatique ajuste l'attribut vitesse.

<!-- source: EN PDF p30; unit 207 -->

Membre

<!-- source: EN PDF p31; unit 208 -->

| Nom du membre | Descriptif |
| --- | --- |
| DyDampEn | Le commutateur de vitesse de réglage dynamique est activé : la vitesse de réglage de l'exposition est réglée dynamiquement avec la luminosité de la scène, et désactivée : la vitesse de réglage de l'exposition est fixée avec la valeur DampOver/DampUnder/DampDark2Bright/DampBright2Dark |
| Smoothen | Allumage sans contact: Permet de lisser l'exposition Off: Désactive le lissage d'exposition pour augmenter le réglage de l'exposition |
| Dampover | La luminosité ambiante est stable, et la vitesse de réglage de l'exposition correspondante lorsque la luminosité de l'image est supérieure à la valeur cible, la plage de valeurs [0,1] |
| Dampsous | La luminosité ambiante est stable et la vitesse de réglage de l'exposition correspondante lorsque la luminosité de l'image est inférieure à la valeur cible, la plage de valeurs [0,1] |
| DampDark2Bright | Changement soudain de la luminosité ambiante, vitesse d'ajustement de l'exposition correspondante de l'obscurité à la lumière, plage de valeurs [0,1] |
| DampBright2Dark | Changement soudain de la luminosité ambiante, vitesse d'ajustement de l'exposition correspondante de la lumière à l'obscurité, plage de valeurs[0,1] |

<!-- source: EN PDF p31; unit 209 -->

Précautions

<!-- source: EN PDF p31; unit 210 -->

Coefficient d'amortissement automatique de l'exposition, en ajustant le poids de la valeur exposée actuelle et de la valeur exposée actuelle, pour obtenir l'ajustement de la vitesse d'exposition. Valeur d'exposition finale = valeur d'exposition courante x DampCoef + nouvelle valeur d'exposition x (1 - DampCoef )

<!-- source: EN PDF p31; unit 211 -->

Plus le facteur d'amortissement de l'ajustement AE est élevé, plus le réglage de l'exposition est faible et vice versa. Afin d'assurer un processus de réglage en douceur, il est recommandé de régler la vitesse de réglage dans la plage de [0,4, 0,7].

<!-- source: EN PDF p31; unit 212 -->

Utiliser DampDark2Bright/DampBright2Dark comme coefficient d'amortissement de la vitesse lorsque la luminosité ambiante change brusquement (dark devient plus lumineux/lumière devient plus foncée); Lorsque la luminosité ambiante est stable, DampOver/DampUnder est utilisé comme coefficient d'amortissement de la vitesse pendant la convergence AE. Il est recommandé que la valeur DampDark2Bright/DampBright2Dark soit inférieure à DampOver/DampUnder, la valeur DampDark2Bright est inférieure à DampBright2Dark et la valeur DampOver est inférieure à DampUnder.

<!-- source: EN PDF p31; unit 213 -->

###### 1.2.1.11 AecDelayFrmNum {#12111---aecdelayfrmnum}

<!-- source: EN PDF p31; unit 214 -->

Description

<!-- source: EN PDF p31; unit 215 -->

L'exposition automatique déclenche la propriété time-lapse

<!-- source: EN PDF p31; unit 216 -->

Membres

<!-- source: EN PDF p32; unit 217 -->

| Nom du membre | Descriptif |
| --- | --- |
| BlackDelay | L'exposition automatique déclenche la propriété time-lapse, et lorsque la luminosité de l'image est inférieure à la valeur cible et dépasse le cadre BlackDelay, Ae commence à ajuster |
| Delay Blanc | L'exposition automatique déclenche la propriété time-lapse, et lorsque la luminosité de l'image est supérieure à la valeur cible et dépasse le cadre WhiteDelay, Ae commence à ajuster |

<!-- source: EN PDF p32; unit 218 -->

Précautions

<!-- source: EN PDF p32; unit 219 -->

BlackDelay/WhiteDelay ne devrait pas être trop grand, sinon la réponse du déclencheur AE sera trop lente.

<!-- source: EN PDF p32; unit 220 -->

###### 1.2.1.12 Mode AecFrameRate {#12112---aecframeratemode}

<!-- source: EN PDF p32; unit 221 -->

Description

<!-- source: EN PDF p32; unit 222 -->

Mode de taux d'exposition automatique, qui peut être divisé en mode de taux d'exposition fixe et en mode de réduction automatique du cadre

<!-- source: EN PDF p32; unit 223 -->

Membres

<!-- source: EN PDF p32; unit 224 -->

| Nom du membre | Descriptif |
| --- | --- |
| isFpsFix | La valeur par défaut du mode à taux d'image fixe est 0, c'est-à-dire que le mode à taux d'image automatique est utilisé, et la valeur de 1 est le mode à taux d'image fixe. |
| Valeur Fps | Valable uniquement en mode de taux d'image fixe, le taux d'image par défaut du pilote est utilisé lorsque la valeur par défaut est 0, et la valeur de taux d'image définie est utilisée lorsque la valeur n'est pas 0. |

<!-- source: EN PDF p32; unit 225 -->

Précautions

<!-- source: EN PDF p32; unit 226 -->

Mode de taux d'exposition fixe : isFpsFix doit être activé. Si la valeur FpsValue est 0, le taux d'exposition par défaut dans le pilote est utilisé et si la valeur n'est pas 0, la valeur de taux d'exposition définie est utilisée. En mode de taux d'exposition fixe, le temps d'exposition maximal sera déterminé par le taux d'exposition maximal et le temps d'exposition maximal fixés dans AecRoute. Lorsque le temps d'exposition maximal fixé dans AecRoute dépasse la limite du taux d'exposition fixe actuel, l'algorithme corrigera le temps d'exposition maximum.

<!-- source: EN PDF p32; unit 227 -->

Dégradation du cadre automatique : isFpsFix est réglé à 0, et la valeur FpsValue est invalide. Le taux minimal de l'image du mode Auto Frame Down est déterminé par le temps d'exposition maximal dans AecRoute et le CISMinFps dans SensorInfo. Lorsque le temps d'exposition maximal dans AecRoute dépasse le temps d'exposition maximal autorisé par CISMinFps, la valeur sera corrigée en interne par l'algorithme. Après la décomposition de l'exposition actuelle, si le temps d'exposition est supérieur au temps d'exposition autorisé par le taux d'image par défaut du pilote, la valeur vblank sera modifiée pour réduire le taux d'image et augmenter le temps d'exposition, et si le temps d'exposition est inférieur ou égal au temps d'exposition autorisé par le taux d'image par défaut du pilote, le taux d'image actuel sera réglé sur le taux d'image par défaut du pilote. La mise en œuvre spécifique de la dévalorisation automatique du cadre dépend du paramètre AecRoute, qui définit le seuil de gain dans AecRoute et déclenche la dévalorisation du cadre lorsque le gain est supérieur au seuil.

<!-- source: EN PDF p33; unit 228 -->

###### 1.2.1.13 AecAntiFlicker {#12113---aecantiflicker}

<!-- source: EN PDF p33; unit 229 -->

Description

<!-- source: EN PDF p33; unit 230 -->

Propriété de la fonction anti-power frequency flicker

<!-- source: EN PDF p33; unit 231 -->

Membres

<!-- source: EN PDF p33; unit 232 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | La fonction de clignotant de fréquence anti-puissance est activée lorsque la valeur est 1, la fonction de clignotant de fréquence anti-puissance est activée, et vice versa. |
| Fréquence | Réglez la fréquence de puissance en deux types : AECV2_FLICKER_FREQUENCY_50HZ et AECV2_FLICKER_FREQUENCY_60HZ |
| Mode | Mode de fonctionnement du clignotant de fréquence anti-puissance, un total de deux modes: le mode AECV2_ANTIFLICKER_NORMAL_MODE, le mode AECV2_ANTIFLICKER_AUTO_MODE. Par différents modes de travail, le temps d'exposition est ajusté pour obtenir un clignotant de fréquence anti-puissance |

<!-- source: EN PDF p33; unit 233 -->

Précautions

<!-- source: EN PDF p33; unit 234 -->

Lorsque l'activation est 0, la fonction anti-flash est désactivée.

<!-- source: EN PDF p33; unit 235 -->

Mode NORMAL anti-flash: Temps d'exposition minimal et réglage du temps d'exposition fixé à 1/120 s (60Hz) ou 1/100 s (50Hz). Par conséquent, dans un environnement à forte luminosité, une surexposition peut survenir. Dans un environnement éclairé, le temps d'exposition peut être adapté à la fréquence de la source lumineuse, ce qui peut empêcher l'image de clignoter.

<!-- source: EN PDF p33; unit 236 -->

Mode AUTO anti-flash : le temps d'exposition est réglé en fonction de la luminosité, le temps d'exposition minimum peut atteindre le temps d'exposition minimum du capteur, et la différence par rapport au mode normal anti-flash est l'environnement de luminosité élevée, qui peut supprimer la surexposition, mais l'anti-flash échoue.

<!-- source: EN PDF p33; unit 237 -->

Le clignotant de fréquence de puissance ne peut pas être complètement éliminé, et il est nécessaire de sélectionner le mode de fonctionnement approprié selon le scénario d'utilisation actuel et l'application du produit. Le mode NOMRAL peut supprimer complètement le clignotant de fréquence de puissance, mais une surexposition se produira dans l'environnement lumineux, et l'information d'image sera perdue; le mode AUTO peut éviter une surexposition, mais le clignotant de fréquence de puissance se produira dans des environnements lumineux, il est recommandé de régler la vitesse du cadre à 30fps (60HZ) ou 25fps (50HZ).

<!-- source: EN PDF p33; unit 238 -->

###### 1.2.1.14 AecEnvLvCalib {#12114---aecenvlvcalib}

<!-- source: EN PDF p33; unit 239 -->

Description

<!-- source: EN PDF p33; unit 240 -->

Paramètres d'étalonnage de la luminosité ambiante

<!-- source: EN PDF p33; unit 241 -->

Membres

<!-- source: EN PDF p34; unit 242 -->

| Nom du membre | Descriptif |
| --- | --- |
| Numéro d'étalonnage | La taille relative de l'ouverture de la référence pour l'étalonnage de la luminosité ambiante, qui est dépendante de la lentille |
| CourbeCoeff | Coefficient de courbe d'étalonnage de la luminosité ambiante |

<!-- source: EN PDF p34; unit 243 -->

Précautions

<!-- source: EN PDF p34; unit 244 -->

Ce paramètre est temporairement invalide et la fonction d'étalonnage de la luminosité ambiante est temporairement indisponible.

<!-- source: EN PDF p34; unit 245 -->

##### 1.2.2 4.1.2.2 Paramètres de débogage linéaire du module AEC {#122---4122-aec-module-linear-exposure-debugging-parameters}

<!-- source: EN PDF p34; unit 246 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Statistiques brutes | Paramètres de débogage | Le paramètre de débogage de l'utilisateur est généralement la valeur par défaut |
| EvBias | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| Tolérance en/hors | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| StratégieMode | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| Itinéraire | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| InitExp | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| DySetpoint | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| BackLightCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| SurExpCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |

<!-- source: EN PDF p34; unit 247 -->

###### 1.2.2.1 Statistiques brutes {#1221---rawstatsen}

<!-- source: EN PDF p34; unit 248 -->

Description

<!-- source: EN PDF p34; unit 249 -->

L'exposition linéaire supporte le calcul de l'exposition en utilisant la luminance statistique du domaine Raw ou la luminance statistique du domaine RGB, qui peut être commutée selon les besoins spécifiques de l'application. Par défaut, la valeur statistique du graphique RAW est utilisée, c'est-à-dire la position 1.

<!-- source: EN PDF p34; unit 250 -->

RawStatsEn = 0, indiquant que l'exposition est calculée à l'aide des valeurs statistiques de la courbe RGB (avant gamma).

<!-- source: EN PDF p34; unit 251 -->

RawStatsEn = 1, indiquant que l'exposition est calculée à l'aide de la valeur statistique de la parcelle brute (niveau noir réduit et multiplié par la valeur du gain de solde blanc).

<!-- source: EN PDF p34; unit 252 -->

Précautions

<!-- source: EN PDF p34; unit 253 -->

L'exposition linéaire de 3588 étapes ne prend en charge que les statistiques de domaine RAW, donc ce paramètre ne peut être réglé qu'à 1, et la valeur 0 est invalide.

<!-- source: EN PDF p35; unit 254 -->

###### 1.2.2.2 Tolérance en/hors {#1222---toleranceinout}

<!-- source: EN PDF p35; unit 255 -->

Description

<!-- source: EN PDF p35; unit 256 -->

La tolérance de la luminosité de l'image lors du réglage de l'exposition automatique. L'unité est % et la plage de valeurs est [0,100]

<!-- source: EN PDF p35; unit 257 -->

Lorsque l'AE converge, la valeur de luminosité de l'écran B doit être comprise dans la plage de [Luminance réelle effective de la cible X(1-tolérance/100), Luminance réelle effective de la cible X(1+Tolérance/100)].

<!-- source: EN PDF p35; unit 258 -->

ToleranceIn représente la tolérance lorsque l'exposition ne converge pas, et ToleranceOut représente la tolérance lorsque l'exposition converge. ToleranceIn &lt; ToleranceOut est recommandé pour éviter une sensibilité excessive aux changements d'exposition et stabiliser l'exposition.

<!-- source: EN PDF p35; unit 259 -->

###### 1.2.2.3 EvBias {#1223---evbias}

<!-- source: EN PDF p35; unit 260 -->

Description

<!-- source: EN PDF p35; unit 261 -->

Lors de l'ajustement de l'exposition auto, l'écart en pourcentage du montant de l'exposition en % se situe dans la fourchette [-200, +200]

<!-- source: EN PDF p35; unit 262 -->

Il est utilisé pour ajuster la valeur de luminosité de la cible (fixe/dynamique) (SetPoint/NightSetPoint) dans des scénarios spéciaux. La vraie luminosité de la cible efficace est (SetPoint/NightSetPoint)*[1+abs(EvBias)/100]^[EvBias/abs(EvBias)].

<!-- source: EN PDF p35; unit 263 -->

Si vous définissez EvBias=100, la luminosité est deux fois le paramètre par défaut; Lorsque EvBias=-100, la luminosité est la moitié du paramètre par défaut.

<!-- source: EN PDF p35; unit 264 -->

Précautions

<!-- source: EN PDF p35; unit 265 -->

Par exemple, le réglage toleranceIn/Out ci-dessus est important, ce qui affectera la vitesse de réponse d'AE d'une part, et la valeur EvBias d'autre part. Lorsque la valeur d'intervalle de l'ajustement EvBias est inférieure à toleranceIn/Out, cela peut faire que le réglage de luminosité ne prend pas effet.

<!-- source: EN PDF p35; unit 266 -->

###### 1.2.2.4 StratégieMode {#1224---strategymode}

<!-- source: EN PDF p35; unit 267 -->

Description

<!-- source: EN PDF p35; unit 268 -->

Mode Stratégie d'exposition automatique, priorité de mise en évidence ou priorité de faible luminosité

<!-- source: EN PDF p35; unit 269 -->

Précautions

<!-- source: EN PDF p35; unit 270 -->

Actuellement, ce paramètre est actuellement invalide

<!-- source: EN PDF p35; unit 271 -->

###### 1.2.2.5 Itinéraire {#1225---route}

<!-- source: EN PDF p35; unit 272 -->

Description

<!-- source: EN PDF p35; unit 273 -->

Propriétés de la stratégie de décomposition d'exposition automatique. Utilisée pour définir la voie de décomposition d'exposition AE, l'exposition calculée par l'algorithme AE sera répartie selon la voie définie, et l'utilisateur peut définir la voie à la priorité de temps d'exposition (priorité de découpe), obtenir la priorité et la priorité d'ouverture selon les besoins de l'application spécifique.

<!-- source: EN PDF p35; unit 274 -->

Membres

<!-- source: EN PDF p36; unit 275 -->

Autres

<!-- source: EN PDF p36; unit 276 -->

| Nom du membre | Descriptif |
| --- | --- |
| HeureDot | Noeud de temps d'exposition en secondes |
| GainDot | Capteur de gain noeud, où la valeur de gain est la valeur réelle en unités de 1x |
| IspgainDot | Le nœud de gain numérique ISO, où la valeur de gain est la valeur réelle, en unités de 1x |
| PirisDot | L'ouverture est équivalente au nœud de gain, où la valeur de gain est la valeur réelle en unités de 1x |

<!-- source: EN PDF p36; unit 277 -->

Précautions

<!-- source: EN PDF p36; unit 278 -->

![Original EN PDF figure 36](/docs/rockchip-isp30-tuning/assets/en-p036-X449.webp)

<!-- source: EN PDF p36; unit 279 -->

Figure 4-2 Schéma de décomposition de l'exposition

<!-- source: EN PDF p36; unit 280 -->

Il n'y a pas de limite au nombre de nœuds dans la courbe de décomposition d'exposition, Il est recommandé de fixer au moins 6 noeuds pour empêcher la transition de décomposition d'exposition d'être non lisses.

<!-- source: EN PDF p36; unit 281 -->

La quantité d'exposition d'un noeud est le produit de chaque composant, comme le temps d'exposition, le gain de capteur, le gain numérique du FSI et le gain équivalent d'ouverture. L'exposition du nœud doit être augmentée de façon monotonique, c'est-à-dire que l'exposition du prochain noeud doit être supérieure à l'exposition du noeud précédent. Le premier noeud a le moins d'exposition et le second le plus d'exposition.

<!-- source: EN PDF p36; unit 282 -->

L'unité du composant de temps d'exposition dans le nœud est de secondes, et la valeur minimale est permise à 0, et le code de temps d'exposition minimal réel sera corrigé en fonction de la limite du capteur.

<!-- source: EN PDF p36; unit 283 -->

Le composant d'ouverture ne prend en charge que P-Iris, et non DC-Iris. Le composant de gain équivalent P-iris n'est valide que lorsque la fonction Airis auto-iris est activée, sinon l'ouverture par défaut est fixée à la valeur par défaut. Le calcul du gain équivalent P-iris est détaillé dans le module AecIrisCtrl.

<!-- source: EN PDF p36; unit 284 -->

Le nœud de la route d'exposition Explode de série n'est pas la voie d'exposition finale qui explose. La valeur maximale/minimum réelle de chaque composant d'exposition dans le système final est déterminée à la fois par le nœud de décomposition de l'exposition et par la valeur maximale/minimum de chaque composant d'exposition configurée manuellement. Lorsque la valeur maximale/minimum du nœud ne dépasse pas la limite du capteur ou du FSI, la valeur maximale/minimum du noeud reste inchangée et lorsque la valeur maximale/minimum du nœud dépasse la limite du capteur ou du FSI, la valeur maximale/minimum du nœud prévaut selon la limite du capteur ou du FSI. Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement est 0, la voie de décomposition effective de l'exposition finale doit être soumise à la voie de décomposition de la première correction;Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement n'est pas 0 et que la valeur maximale/petite ne dépasse pas la limite du capteur ou du FSI, la deuxième correction de la voie de décomposition de l'exposition doit être effectuée, et la valeur maximale/petite du nœud doit être soumise à la plage de décomposition manuelle; Si la valeur maximale/petite de la composante exposée est déterminée/ Lorsque la petite valeur dépasse la limite du capteur ou du FSI, la valeur maximale/petite du nœud de la composante exposée de la voie de décomposition de l'exposition est soumise au premier résultat de correction. Si l'exposition à un noeud adjacent augmente, un seul composant d'exposition devrait augmenter et les autres composants d'exposition sont fixés. Les éléments ajoutés déterminent la stratégie d'attribution de ce segment de la route. Par exemple, si la composante gain augmente et que les autres composantes sont fixes, la stratégie d'attribution de cette section de la route est prioritaire.

<!-- source: EN PDF p37; unit 285 -->

<!-- source: EN PDF p37; unit 286 -->

La plateforme 3588 ne supporte pas le gain numérique ISP, donc le paramètre IspgainDot est invalide.

<!-- source: EN PDF p37; unit 287 -->

###### 1.2.2.6 InitExp {#1226---initexp}

<!-- source: EN PDF p37; unit 288 -->

Description

<!-- source: EN PDF p37; unit 289 -->

Réglage initial de la valeur du mode d'exposition linéaire.

<!-- source: EN PDF p37; unit 290 -->

Membres

<!-- source: EN PDF p37; unit 291 -->

| Nom du membre | Descriptif |
| --- | --- |
| Valeur d'initialisation | Valeur initiale du temps d'exposition en secondes |
| InitGainValue | La valeur de gain initiale du capteur, où la valeur de gain est la valeur réelle, en unités de 1x |
| Valeur | La valeur de gain numérique initiale du FSI, où la valeur de gain est la valeur réelle, en unités de 1x |
| InitPIrisGainValue | La valeur initiale de l'ouverture P est équivalente à la valeur de gain, où la valeur de gain est la valeur réelle en unités de 1x |
| InitDCIrisDutyValue | La valeur initiale du cycle d ' ouverture en courant continu dans la plage [0,100] |

<!-- source: EN PDF p37; unit 292 -->

Précautions

<!-- source: EN PDF p37; unit 293 -->

Lorsque la valeur d'exposition automatique initiale n'est pas définie (c'est-à-dire lorsque chaque valeur est 0), la valeur par défaut du système est utilisée.

<!-- source: EN PDF p37; unit 294 -->

La taille de la valeur AE initiale, limitée par la valeur maximale/petite de la courbe de décomposition de l'AE. Lorsque la taille de la valeur initiale de l'exposition automatique dépasse ou tombe en dessous de la valeur maximale/petite de la courbe de décomposition de l'exposition automatique, elle est remplacée par la valeur maximale/petite de la courbe de décomposition de l'exposition automatique.

<!-- source: EN PDF p37; unit 295 -->

Exposition automatique P-ouverture équivalent gain initial, valide uniquement lorsque le type d'ouverture est P-ouverture, la valeur initiale par défaut est la valeur de gain équivalente correspondant à l'ouverture maximale supportée par l'ouverture P. La signification du gain équivalent est décrite dans le module Paramètre de Tuning d'ouverture IrisCtrl.

<!-- source: EN PDF p37; unit 296 -->

Valeur initiale du cycle d'ouverture DC d'exposition automatique, valable uniquement lorsque le type d'ouverture est l'ouverture DC, la valeur initiale par défaut est la valeur MaxPwmValue de l'ouverture DC, à laquelle DC-iris ouvrira l'ouverture à vitesse maximale. Le cycle d'utilisation et la signification de MaxPwmValue sont décrits dans le module Paramètres de réglage d'ouverture IrisCtrl.

<!-- source: EN PDF p37; unit 297 -->

La plateforme 3588 ne supporte pas le gain numérique ISP, donc InitIspDGainValue est invalide.

<!-- source: EN PDF p38; unit 298 -->

###### 1.2.2.7 DySetpoint {#1227---dysetpoint}

<!-- source: EN PDF p38; unit 299 -->

Description

<!-- source: EN PDF p38; unit 300 -->

Réglage dynamique de la valeur de luminosité de la cible.

<!-- source: EN PDF p38; unit 301 -->

Membres

<!-- source: EN PDF p38; unit 302 -->

| Nom du membre | Descriptif |
| --- | --- |
| Déplacement | Attribut d'exposition dynamique, valeur du noeud est la valeur d'exposition courante, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. |
| DySetpoint | Plus la valeur du nœud d'exposition est élevée, plus la valeur de la luminosité cible est faible et plus elle correspond au noeud d'exposition unique. Il n'y a pas de limite au nombre de nœuds, et il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. |

<!-- source: EN PDF p38; unit 303 -->

Précautions

<!-- source: EN PDF p38; unit 304 -->

ExpLevel est la valeur d'exposition courante, c'est-à-dire (Curgain * Curtime).

<!-- source: EN PDF p38; unit 305 -->

Si vous devez définir une valeur cible fixe, la valeur de chaque nœud dans DySetpoint peut être définie à la même valeur.

<!-- source: EN PDF p38; unit 306 -->

Lors de la mise en place des nœuds DySetpoint, essayez de faire changer les valeurs de chaque noeud en douceur avec ExpLevel pour éviter le scintillement.

<!-- source: EN PDF p38; unit 307 -->

###### 1.2.2.8 DosLightCtrl {#1228---backlightctrl}

<!-- source: EN PDF p38; unit 308 -->

Description

<!-- source: EN PDF p38; unit 309 -->

La fonction de compensation du rétroéclairage, c'est-à-dire dans la scène rétroéclairage, supporte la luminosité de la zone sombre du rétroéclairage pour reproduire les détails de la zone noire.

<!-- source: EN PDF p38; unit 310 -->

Membres

<!-- source: EN PDF p39; unit 311 -->

| Nom du membre | Descriptif |
| --- | --- |
| Activer | Module Activer bit, 1: activé, 0: désactivé |
| Zone de la rougeole | Zone de détection des zones sombres, comprenant un total de 6 modes: AECV2_MEASURE_AREA_AUTO/UP/BOTTOM/LEFT/RIGHT/CENTER |
| LumaDistTh | Tolérance à la croissance régionale |
| OEROILOWTh | La valeur minimale de luminosité de la zone surexposée, qui distingue la zone surexposée de la zone non surexposée |
| LvHighTh | Seuil de luminosité élevé |
| LvLowTh | Limite de luminosité ambiante |
| Déplacement | Attribut d'exposition dynamique, valeur du noeud est la valeur d'exposition courante, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. La valeur du nœud est la valeur exposée (gain*temps, temps en s) |
| Non OEPdfHighTh | Le seuil de proportion de la zone non surexposée (0~1), le nombre de nœuds n'est pas limité, il est recommandé de fixer au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. Le nombre de nœuds doit être cohérent avec ExpLevel, et la valeur du noeud doit correspondre à ExpLevel. |
| FaibleLightPdfTh | Le seuil de rapport de surface sombre (0~1), le nombre de nœuds n'est pas limité, il est recommandé de fixer au moins 6 noeuds pour empêcher la transition d'exposition d'être lisse. Le nombre de nœuds doit être cohérent avec ExpLevel, et la valeur du noeud doit correspondre à ExpLevel. |
| CibleLLLuma | Le nombre de nœuds dans la zone sombre dynamique n'est pas limité, et il est recommandé de fixer au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse. Le nombre de nœuds doit être le même que celui de l'Explevel, et la valeur du noeud doit correspondre à l'Explevel un contre un, qui diminue à mesure que l'Explevel augmente |

<!-- source: EN PDF p39; unit 312 -->

Précautions

<!-- source: EN PDF p39; unit 313 -->

Une étape importante dans la fonction de compensation des feux arrières est de déterminer l'emplacement de la zone sombre (zone d'intérêt) du rétroéclairage, puis d'augmenter la luminosité de la zone noire en augmentant l'exposition. La détection des zones sombres des feux arrières est divisée en mode automatique et mode manuel, qui sont configurés dans MeasArea, et comprennent un total de 6 modes: AUTO, UP, BOTTOM, LEFT, DROITE, CENTER. Lorsque MeasArea est configuré comme AUTO, cela signifie que la zone sombre des feux arrières est automatiquement détectée. Lorsque MeasArea est configuré comme UP, BOTTOM, LEFT, DROITE ou CENTER, il représente le mode manuel, et la position de la zone sombre est soumise à des réglages manuels.

<!-- source: EN PDF p39; unit 314 -->

Lorsque MeasArea est configuré comme AUTO, des zones sombres sont recherchées en fonction de la répartition de la luminosité de la sous-fenêtre et de la probabilité de rétroéclairage dans la scène actuelle. La probabilité de rétroéclairage de la scène actuelle est principalement composée de trois facteurs : le facteur de luminosité ambiante (Lv_fac), le facteur de rapport de surface sombre (DarkPdf_fac) et le facteur de contraste (Contrast_fac). Les paramètres associés aux trois facteurs sont décrits ci-dessous.

<!-- source: EN PDF p39; unit 315 -->

luminosité ambiante Lv=moyenluma/exp/1000 (exp=gain*temps, unité:s)

<!-- source: EN PDF p40; unit 316 -->

LvHighTh: Seuil de luminosité ambiante élevé, plus la valeur est élevée, moins il est probable de déclencher une compensation du rétroéclairage, et vice versa, il est plus facile de déclencher une compensation du rétroéclairage. Équivalent à la distinction entre les seuils de luminosité ambiante intérieure et extérieure, LvHighTh=setpoint/ est recommandé. Ce paramètre est valide lorsque MeasArea est configuré comme AUTO.

<!-- source: EN PDF p40; unit 317 -->

LvLowTh: seuil de luminosité ambiante faible, plus la valeur est élevée, moins il est probable de déclencher une compensation du rétroéclairage, et vice versa. Équivalent au seuil de luminosité ambiante qui distingue entre la lumière intérieure et les environnements sombres, LvHighTh=setpoint/ est recommandé. Ce paramètre est valide lorsque MeasArea est configuré comme AUTO.

<!-- source: EN PDF p40; unit 318 -->

Les seuils de luminosité ambiante ci-dessus sont utilisés pour calculer le facteur de luminosité ambiante. LowLightPdfTh Seuil de proportion de surface sombre, ce qui affecte le calcul du facteur de proportion de zone sombre. La proportion de zones sombres ne devrait pas être trop grande, sinon il est facile de déclencher compensation de rétroéclairage, ce qui entraîne une luminosité excessive dans l'environnement intérieur. Il est recommandé de contrôler la proportion de zones sombres dans les environnements lumineux à moins de 20 %, et la proportion de zones sombres augmente à mesure que la luminosité ambiante diminue. Ce paramètre est valide lorsque MeasArea est configuré comme AUTO.

<!-- source: EN PDF p40; unit 319 -->

![Original EN PDF figure 40](/docs/rockchip-isp30-tuning/assets/en-p040-X461.png)

<!-- source: EN PDF p40; unit 320 -->

Figure 4-3 Zone de la mésange rétroéclairée

<!-- source: EN PDF p40; unit 321 -->

Lorsque MeasArea est réglé sur UP, BOTTOM, LEFT, Right ou CENTER, la MeasArea est réglée en mode manuel. Lorsque la luminosité de la zone spécifiée est inférieure à la valeur de luminosité cible de la zone sombre, augmenter l'exposition pour augmenter la luminosité de la zone spécifiée, et lorsque la luminosité de la zone spécifiée est supérieure à la valeur de luminosité cible de la zone noire, cela signifie que la zone spécifiée n'est pas une zone sombre ou que la scène actuelle n'est pas une scène rétroéclairée, alors l'augmentation ou la diminution de l'exposition est déterminée par la luminosité globale. Dans ce mode, la compensation du rétroéclairage n'est activée que lorsque la luminosité de la zone spécifiée est inférieure à la valeur de luminosité cible de la zone sombre.

<!-- source: EN PDF p40; unit 322 -->

Valeur cible de la luminosité de zone sombre de TargetLLuma. La valeur cible de la luminosité de zone sombre ne doit pas dépasser 50% de la valeur cible de luminosité globale, et il est recommandé de la contrôler à 40% ~50% de la luminosité cible globale%, sinon la luminosité peut être trop lumineuse dans la scène rétro-éclairée. MeasArea est configuré avec n'importe quelle valeur, et le paramètre est valide.

<!-- source: EN PDF p40; unit 323 -->

###### 1.2.2.9 SurExpCtrl {#1229---overexpctrl}

<!-- source: EN PDF p40; unit 324 -->

Description

<!-- source: EN PDF p40; unit 325 -->

Module de suppression de la lumière lumineuse pour réduire l'exposition et réduire le degré de surexposition de l'image.

<!-- source: EN PDF p40; unit 326 -->

Membres

<!-- source: EN PDF p41; unit 327 -->

| Nom du membre | Descriptif |
| --- | --- |
| Activer | Module Activer bit, 1: activé, 0: désactivé |
| Haute Lumière | Seuil de luminosité pour les zones en évidence, plage de valeurs [0,255] |
| FaibleLightTh | Seuil de luminosité pour les zones à faible luminosité, plage de valeurs [0,255] |
| MaxPoids | Valeur maximale en poids |
| OEPdf | La proportion de surface surexposée, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition de non lisses, la valeur de la proportion change de petite à grande, la plage de valeurs est [0,1] |
| Poids élevé | Le poids de la zone surlignée, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition d'être lisse, correspondant à la proportion du noeud de zone surexposé, la valeur maximale est limitée par MaxWeight. |
| Faible poids de la lumière | Poids de surface faible en point fort, le nombre de nœuds n'est pas limité, il est recommandé de définir au moins 6 nœuds pour empêcher la transition d'exposition n'est pas lisse, correspondant à la proportion de noeuds de zone surexposés, la valeur maximale est limitée par MaxWeight. |

<!-- source: EN PDF p41; unit 328 -->

Précautions

<!-- source: EN PDF p41; unit 329 -->

HighLightTh représente le seuil de luminosité de la zone surlignée, et les zones au-dessus du seuil de luminosité sont considérées comme la zone surlignée, correspondant au poids de HighLightWeight. LowLightTh représente le seuil de luminosité de la zone basse lumière, et la zone avec une luminosité au-dessous du seuil est considérée comme une zone basse lumière, et le poids correspondant est LowLightWeight. La luminosité est située dans la zone entre LowLightTh et HighLightTh, et sa valeur de poids est une interpolation de LowLightWeight et HighLightWeight.

<!-- source: EN PDF p41; unit 330 -->

Plus la lumière est grande, plus l'intensité de la suppression de la lumière forte est élevée, et vice versa. Plus la lumière est grande, moins la lumière forte est puissante et vice versa. Il est recommandé de contrôler la lumière élevée dans la gamme 1~4 et la lumière basse dans la gamme 0,7~1.

<!-- source: EN PDF p41; unit 331 -->

Module de suppression de la lumière lumineuse, si vous supprimez la forte lumière dans n'importe quelle scène avec des zones surexposées, de nombreuses scènes auront le phénomène que l'image globale est trop sombre. Par conséquent, HighLightWeight ne devrait pas être trop grand, il est recommandé qu'avec l'augmentation de la proportion de zone surexposée, HighLightWeight est réduit, afin d'éviter une suppression excessive de la lumière forte, ce qui entraîne la luminosité globale de l'image est trop sombre.

<!-- source: EN PDF p41; unit 332 -->

Lorsque le module de suppression de la lumière est activé, il est recommandé de permettre à la fonction TMO linéaire d'éviter en même temps le problème des zones trop sombres pendant le processus de suppression de la lumière.

<!-- source: EN PDF p42; unit 333 -->

##### 1.2.3 4.1.2.3 Paramètres de débogage de l'exposition au DHR du module AEC {#123---4123-aec-module-hdr-exposure-debugging-parameters}

<!-- source: EN PDF p42; unit 334 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Tolérance en/hors | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| StratégieMode | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| EvBias | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| ExpRatioCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| Itinéraire | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| InitExp | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| LongFrmMode | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| LframeCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| MframeCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |
| SframeCtrl | Paramètres de débogage | Paramètres de débogage de l'utilisateur |

<!-- source: EN PDF p42; unit 335 -->

###### 1.2.3.1 Tolérance en/hors {#1231---toleranceinout}

<!-- source: EN PDF p42; unit 336 -->

Description

<!-- source: EN PDF p42; unit 337 -->

La tolérance de la luminosité de l'image. L'unité est % et la plage de valeurs est [0,100]

<!-- source: EN PDF p42; unit 338 -->

Lorsque l'AE converge, la valeur de luminosité de l'écran B doit être comprise dans la plage de [Luminance réelle effective de la cible X(1-tolérance/100), Luminance réelle effective de la cible X(1+Tolérance/100)].

<!-- source: EN PDF p42; unit 339 -->

ToleranceIn représente la tolérance lorsque l'exposition ne converge pas, et ToleranceOut représente la tolérance lorsque l'exposition converge. ToleranceIn &lt; ToleranceOut est recommandé pour éviter une sensibilité excessive aux changements d'exposition et stabiliser l'exposition.

<!-- source: EN PDF p42; unit 340 -->

###### 1.2.3.2 StratégieMode {#1232---strategymode}

<!-- source: EN PDF p42; unit 341 -->

Description

<!-- source: EN PDF p42; unit 342 -->

Mode de stratégie d'exposition automatique, mettre en évidence la priorité ou la faible priorité de lumière.

<!-- source: EN PDF p42; unit 343 -->

Membres

<!-- source: EN PDF p42; unit 344 -->

Priorité de mise en avant: AECV2_STRATEGY_MODE_HIGHLIGHT_PRIOR

<!-- source: EN PDF p42; unit 345 -->

Priorité faible en lumière: AECV2_STRATEGY_MODE_LOWLIGHT_PRIOR

<!-- source: EN PDF p42; unit 346 -->

Précautions

<!-- source: EN PDF p42; unit 347 -->

Ce paramètre se comporte différemment selon les modes d'exposition, voir le paramètre ExpRatioCtrl.

<!-- source: EN PDF p43; unit 348 -->

###### 1.2.3.3 EvBias {#1233---evbias}

<!-- source: EN PDF p43; unit 349 -->

Description

<!-- source: EN PDF p43; unit 350 -->

Lors de l'ajustement de l'exposition automatique, l'écart en pourcentage du montant de l'exposition en % est compris entre [-200 et +200]. Il est utilisé pour ajuster la valeur de luminosité de la cible dans des scénarios spéciaux. La vraie luminosité effective de la cible est la valeur cible X [1+abs(EvBias)/100]^[EvBias/abs(EvBias)].

<!-- source: EN PDF p43; unit 351 -->

Si EvBias=100 est défini, la luminosité de la cible est le double du paramètre par défaut. Lorsque EvBias=-100, la luminosité de la cible est la 1/2 du paramètre par défaut.

<!-- source: EN PDF p43; unit 352 -->

Précautions

<!-- source: EN PDF p43; unit 353 -->

Par exemple, le réglage toleranceIn/Out ci-dessus est important, ce qui affectera la vitesse de réponse d'AE d'une part, et la valeur EvBias d'autre part. Lorsque la valeur d'intervalle de l'ajustement EvBias est inférieure à toleranceIn/Out, cela peut faire que le réglage de luminosité ne prend pas effet.

<!-- source: EN PDF p43; unit 354 -->

###### 1.2.3.4 InitExp {#1234---initexp}

<!-- source: EN PDF p43; unit 355 -->

Description

<!-- source: EN PDF p43; unit 356 -->

Réglage initial de la valeur en mode exposition HDR.

<!-- source: EN PDF p43; unit 357 -->

Membres

<!-- source: EN PDF p43; unit 358 -->

| Nom du membre | Descriptif |
| --- | --- |
| Valeur d'initialisation | Valeur initiale du temps d'exposition en secondes |
| InitGainValue | La valeur de gain initiale du capteur, où la valeur de gain est la valeur réelle, en unités de 1x |
| Valeur | La valeur de gain numérique initiale du FSI, où la valeur de gain est la valeur réelle, en unités de 1x |
| InitPIrisGainValue | La valeur initiale de l'ouverture P est équivalente à la valeur de gain, où la valeur de gain est la valeur réelle en unités de 1x |
| InitDCIrisDutyValue | La valeur initiale du cycle d ' ouverture en courant continu dans la plage [0,100] |

<!-- source: EN PDF p43; unit 359 -->

Précautions

<!-- source: EN PDF p43; unit 360 -->

Lorsque la valeur d'exposition automatique initiale n'est pas définie (c'est-à-dire lorsque chaque valeur est 0), la valeur par défaut du système est utilisée.

<!-- source: EN PDF p43; unit 361 -->

La taille de la valeur AE initiale, limitée par la valeur maximale/petite de la courbe de décomposition de l'AE. Lorsque la taille de la valeur initiale de l'exposition automatique dépasse ou tombe en dessous de la valeur maximale/petite de la courbe de décomposition de l'exposition automatique, elle est remplacée par la valeur maximale/petite de la courbe de décomposition de l'exposition automatique.

<!-- source: EN PDF p43; unit 362 -->

Certains capteurs ont des exigences particulières pour l'exposition initiale en mode d'exposition au HDR, comme l'os04a10, ce qui exige que l'exposition initiale des cadres courts soit inférieure à 0,005s.

<!-- source: EN PDF p43; unit 363 -->

Exposition automatique P-ouverture équivalent gain initial, valide seulement lorsque le type d'ouverture est P-ouverture, la valeur initiale par défaut est la valeur de gain équivalente correspondant à l'ouverture maximale supportée par l'ouverture P. La signification d'un gain équivalent est décrite dans le module AecIrisCtrl.

<!-- source: EN PDF p44; unit 364 -->

Exposition automatique à l'ouverture DC valeur initiale du cycle de service, valide uniquement lorsque le type d'ouverture est l'ouverture DC, la valeur initiale par défaut est la valeur MaxPwmValue de l'ouverture DC, à laquelle DC-iris ouvrira l'ouverture à la vitesse maximale. Le cycle de service et la signification de MaxPwmValue sont décrits dans le module AecIrisCtrl.

<!-- source: EN PDF p44; unit 365 -->

La plateforme 3588 ne supporte pas le gain numérique ISP, donc InitIspDGainValue est invalide.

<!-- source: EN PDF p44; unit 366 -->

###### 1.2.3.5 Itinéraire {#1235---route}

<!-- source: EN PDF p44; unit 367 -->

Description

<!-- source: EN PDF p44; unit 368 -->

Propriétés de la stratégie de décomposition d'exposition automatique. Utilisée pour définir la voie de décomposition d'exposition AE, l'exposition calculée par l'algorithme AE sera répartie selon la voie définie, et l'utilisateur peut définir la voie à la priorité de temps d'exposition (priorité de découpe), obtenir la priorité et la priorité d'ouverture selon les besoins de l'application spécifique.

<!-- source: EN PDF p44; unit 369 -->

Membres

<!-- source: EN PDF p44; unit 370 -->

| Nom du membre | Descriptif |
| --- | --- |
| Frm0/1/2TimeDot | Le nœud du temps d'exposition, en quelques secondes. En mode HDR 2 frame, seul Frm0/1TimeDot est valide; en mode HDR 3, Frm0/1/2TimeDot est valide. FRM0~3 est le numéro de séquence du cadre de courte à longue exposition |
| Frm0/1/2Dot de Gain | capteur gagne nœud. Seulement Frm0/1GainDot fonctionne en mode Hdr 2 frame, et Frm0/1/2GainDot fonctionne en mode Hdr 3. La valeur de gain ici est la valeur réelle et est en unités de 1x. FRM0~3 est le nombre de séquences de cadres avec une exposition de courte à longue. |
| Frm0/1/2IspDGainDot | Les nœuds de gain numérique de l'ISP. En mode Hdr 2, seul Frm0/1IspDGainDot est valide, et en mode Hdr 3 frame, Frm0/1/2IspDGainDot est en vigueur. La valeur de gain ici est la valeur réelle et est en unités de 1x. FRM0~3 est le nombre de séquences de cadres avec exposition de courte à longue |
| PirisDot | L'ouverture est équivalente au nœud de gain, où la valeur de gain est la valeur réelle en unités de 1x |

<!-- source: EN PDF p44; unit 371 -->

Précautions

<!-- source: EN PDF p44; unit 372 -->

![Original EN PDF figure 44](/docs/rockchip-isp30-tuning/assets/en-p044-X449.webp)

<!-- source: EN PDF p44; unit 373 -->

Figure 4-2 Schéma de décomposition de l'exposition

<!-- source: EN PDF p44; unit 374 -->

Il n'y a pas de limite au nombre de nœuds dans la courbe de décomposition d'exposition, Il est recommandé de fixer au moins 6 noeuds pour obtenir une décomposition d'exposition en douceur.

<!-- source: EN PDF p45; unit 375 -->

En mode HDR 2 frame, vous devez seulement définir Frm0/1TimeDot, Frm0/1GainDot et Frm0/1IspDGainDot pour correspondre aux cadres courts et longs, respectivement, et en mode HDR 3, vous devez définir Frm0/1/2TimeDot, Frm0/1/2GainDot et Frm0/1/2IspDGainDot pour correspondre aux cadres courts, moyens et longs, respectivement. Lors du réglage du temps d'exposition du capteur de chaque cadre en mode HDR, vous devez répartir raisonnablement le temps d'exposition, et la somme du temps d'exposition de chaque cadre ne peut pas dépasser le temps d'exposition maximal permis par le taux d'exposition !

<!-- source: EN PDF p45; unit 376 -->

La quantité d'exposition d'un noeud est le produit de chaque composant, comme le temps d'exposition, le gain de capteur, le gain numérique du FSI et le gain équivalent d'ouverture. L'exposition du nœud doit être augmentée de façon monotonique, c'est-à-dire que l'exposition du prochain noeud doit être supérieure à l'exposition du noeud précédent. Le premier noeud a le moins d'exposition et le second le plus d'exposition.

<!-- source: EN PDF p45; unit 377 -->

L'unité du composant de temps d'exposition dans le nœud est de secondes, et la valeur minimale est permise à 0, et le code de temps d'exposition minimal réel sera corrigé en fonction de la limite du capteur.

<!-- source: EN PDF p45; unit 378 -->

Le composant d'ouverture ne prend en charge que P-Iris, et non DC-Iris. Le composant de gain équivalent P-iris n'est valide que lorsque la fonction Airis auto-iris est activée, sinon l'ouverture par défaut est fixée à la valeur par défaut. Le calcul du gain équivalent P-iris est détaillé dans le module AecIrisCtrl.

<!-- source: EN PDF p45; unit 379 -->

Le nœud de la route d'exposition d'explosivité défini n'est pas la voie d'exposition finale qui explose. La valeur maximale/minimum réelle de chaque composant d'exposition du système final est déterminée à la fois par le nœud de décomposition d'exposition et la valeur maximale/minimum manuellement configurée de la composante d'exposition. Lorsque la valeur maximale/minimum du noeud ne dépasse pas la limite du capteur ou du FSI, la valeur maximale/minimum du nœud demeure inchangée et lorsque la valeur maximale/minimum du nœud dépasse la limite du capteur ou du FSI, la valeur maximale/minimum du nœud doit prévaloir selon la limite du capteur ou du FSI. Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement est 0, la voie de décomposition effective de l'exposition finale doit être soumise à la voie de décomposition de la première correction;Lorsque la valeur maximale/minimum du composant d'exposition configuré manuellement n'est pas 0 et que la valeur maximale/petite ne dépasse pas la limite du capteur ou du FSI, la deuxième correction de la voie de décomposition de l'exposition doit être faite, et la valeur maximale/petite du nœud doit être soumise à la plage de réglage manuel; si la valeur maximale/petite du composant d'exposition est fixée/ Lorsque la petite valeur dépasse la limite du capteur ou du FSI, la valeur maximale/petite du noeud du composant d'exposition du parcours de décomposition de l'exposition doit être soumise au premier résultat de correction.

<!-- source: EN PDF p45; unit 380 -->

Si l'exposition d'un noeud adjacent augmente, une seule composante d'exposition devrait augmenter et les autres composantes d'exposition sont fixes. Les composantes ajoutées déterminent la stratégie d'attribution pour ce segment de la route. Par exemple, si la composante gain augmente et que les autres composantes sont fixes, la stratégie d'attribution pour cette section de la route est prioritaire.

<!-- source: EN PDF p45; unit 381 -->

3588 ne supporte pas actuellement le gain numérique ISP, donc Frm0/1/2ispDGainDot sont invalides.

<!-- source: EN PDF p45; unit 382 -->

###### 1.2.3.6 ExpratioCtrl {#1236---expratioctrl}

<!-- source: EN PDF p45; unit 383 -->

Description

<!-- source: EN PDF p45; unit 384 -->

Module de contrôle du rapport d'exposition HdrAE.

<!-- source: EN PDF p45; unit 385 -->

Membres

<!-- source: EN PDF p46; unit 386 -->

| Nom du membre | Descriptif |
| --- | --- |
| Type d'explication | Mode de rapport d'exposition, valable uniquement sous le mode HDR composite multi-images AUTO: Calcule automatiquement le rapport d'exposition des cadres longs et courts selon la scène FIX: Rapport d'exposition fixe pour les cadres longs et courts |
| RapportExpDot | Indique le nœud d'exposition, en fonction du montant de l'exposition, fixe dynamiquement le rapport d'exposition ou le rapport d'exposition maximal, les deux correspondent à un. Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. |
| M2SRatioFix | Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. Le nombre de nœuds doit être le même que celui des nœuds RatioExpDot. ExpratioType = AUTO, non valide. Lorsque ExpRatioType = FIX, il indique le rapport d'exposition entre le cadre moyen et le cadre court, ce qui correspond au nœud d'exposition RatioExpDot. |
| L2MRatioFix | Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. Le nombre de nœuds doit être le même que celui des nœuds RatioExpDot. ExpratioType = AUTO, non valide. Quand ExpRatioType = FIX, il représente le rapport d'exposition des cadres longs à des cadres moyens, ce qui correspond au nœud d'exposition RatioExpDot. HDR n'est pas valide lors de la constitution de 2 cadres et valide lors de la constitution de 3 cadres |
| M2SRatioMax | Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. Le nombre de nœuds doit être le même que celui des nœuds RatioExpDot. Quand ExpRatioType = AUTO, il indique le rapport d'exposition maximal dynamique des cadres moyens et courts, qui correspond au nœud d'expositionRatioExpDot. ExpratioType = FIX, invalide |
| L2MRatioMax | Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. Le nombre de nœuds doit être le même que celui des nœuds RatioExpDot. Lorsque ExpRatioType = AUTO, il indique la valeur maximale dynamique du rapport d'exposition entre les cadres longs et moyens, qui correspond au nœud d'exposition RatioExpDot. HDR n'est pas valide pour la synthèse à 2 images et pour le calcul à 3 images. ExpratioType = FIX, non valide. |

<!-- source: EN PDF p46; unit 387 -->

Précautions

<!-- source: EN PDF p46; unit 388 -->

ExpRatioType est AUTO, en mode auto-exposition ratio. En mode 2 images, le rapport d'exposition maximal des cadres longs et courts est limité par M2SratioMax; En mode 3 images, le rapport d'exposition maximal des cadres courts et moyens est limité par M2SratioMax, et le rapport d'exposition maximum des cadres longs et moyens est limité par L2MratioMax. Le ratio d'exposition minimal est illimité et ne doit pas être inférieur à 1. ExpRatioType est FIX, qui utilise un mode d'exposition fixe. En mode 2-frame, le rapport d'exposition des cadres longs et courts est M2SRatioFix; en mode 3-frame, le rapport d'exposition est M2SRatioFix pour les cadres courts et moyens et L2MratioFix pour les cadres longs.

<!-- source: EN PDF p46; unit 389 -->

Le mode de rapport d'exposition automatique, le mode HDR à 2 images, lorsque le rapport d'exposition des cadres longs et courts obtenus par le module de contrôle AEC dépasse la limite maximale d'exposition M2SratioMax, sélectionne le cadre qui doit être priorisé pour assurer l'exposition selon StrategyMode. StrategyMode = HIGHLIGHT_PRIOR, priorité est donnée à l'exposition des cadres courts, exposition des cadres longs = exposition des cadres courts * M2SratioMax; StrategyMode = LOWLIGHT_PRIOR, priorité est donnée à l'exposition des cadres longs, exposition des cadres courts = exposition des cadres longs/M2SratioMax. Par analogie, en mode HDR à 3 images, lorsque StrategyMode = HIGHLIGHT_PRIOR, priorité est donnée à l'exposition des cadres courts; StrategyMode = LOWLIGHT _PRIOR, qui priorise l'exposition pour les cadres plus longs. Mode de ratio d'exposition fixe, 2 cadres Mode HDR, StrategyMode = HIGHLIGHT_PRIOR, basé sur l'exposition à de courtes cadres d'exposition, calculer l'exposition à une longue cadre d'exposition, égale à l'exposition à une courte cadre d'exposition * M2SRatioFix; StrategyMode = LOWLIGHT_PRIOR, basé sur l'exposition à une longue cadre d'exposition, calculer l'exposition à une courte cadre d'exposition, égale à l'exposition à une longue cadre d'exposition / M2SRatioFix. 3 fps Mode HDR, etc.

<!-- source: EN PDF p47; unit 390 -->

<!-- source: EN PDF p47; unit 391 -->

###### 1.2.3.7 Mode de la fr. longue {#1237---longfrmmode}

<!-- source: EN PDF p47; unit 392 -->

Description

<!-- source: EN PDF p47; unit 393 -->

Module de contrôle de fonction en mode HdrAE long frame

<!-- source: EN PDF p47; unit 394 -->

Membres

<!-- source: EN PDF p47; unit 395 -->

| Nom du membre | Descriptif |
| --- | --- |
| Mode | Mode de cadre long, y compris : NORMAL/AUTO_LONGFRAME/LONGFRAME NORMAL : Mode Hdr normal. Les modules de synthèse AE et HDR fonctionnent selon le rapport d'exposition manuel/automatique. AUTO_LONGFRAME: Mode d'image automatique longue. Lorsque l'exposition dépasse le seuil fixé, le temps d'exposition à long terme est proche du maximum autorisé pour 1 cadre et le module de composition ne produit que des cadres longs. Le modèle de la longue durée. AE fixe le temps d'exposition à court terme au minimum, le temps d'exposition à long terme est proche de la valeur maximale permise pour 1 cadre, et le module de composition ne produit que des cadres longs |
| Ligne de SfrmMin | Mode frame long/mode frame long automatique, ligne d'exposition minimale de cadre court. En raison de certaines limites du capteur, la ligne d'exposition minimale pour les cadres courts en mode cadre long peut ne pas atteindre la ligne d'exposition minimale autorisée par le capteur, de sorte qu'il doit être réglé séparément. |
| LfrmModeExpTh | En mode Auto Long Frame, lorsque l'exposition des cadres longs dépasse LfrmModeExpTh, passer au mode Long Frame |

<!-- source: EN PDF p47; unit 396 -->

###### 1.2.3.8 LframeCtrl {#1238---lframectrl}

<!-- source: EN PDF p47; unit 397 -->

Description

<!-- source: EN PDF p47; unit 398 -->

Paramètres de débogage de cadre long. Dans la stratégie HdrAE, en mode 2-frame, les cadres longs doivent être compatibles avec les scènes dynamiques générales et rétroéclairées, de sorte qu'il y a deux contraintes de luminosité : la luminosité de la cible globale et la luminosité de la zone sombre. Tout en veillant à ce que la luminosité globale des cadres longs soit dans la plage de tolérance de la luminosité globale de la cible, la luminosité de zone sombre est nécessaire pour être supérieure ou égale à la luminosité de la cible de zone sombre.

<!-- source: EN PDF p47; unit 399 -->

Membres

<!-- source: EN PDF p48; unit 400 -->

| Nom du membre | Descriptif |
| --- | --- |
| OEROILOWTh | La plus faible valeur de luminosité pour la zone surexposée, qui est utilisée pour distinguer la zone surexposée de la zone non surexposée |
| LvHighTh | Seuil de luminosité élevé |
| LvLowTh | Luminosité ambiante Faible seuil |
| Niveau LExp | Le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 nœuds pour obtenir une transition d'exposition en douceur. ExpLevel = gain*temps(temps en s) |
| Point d'arrêt | Le nombre de nœuds doit être cohérent avec le nombre de nœuds dans le niveau LExp, et les valeurs des noeuds doivent correspondre aux valeurs de chaque noeud dans le niveau LExp |
| Non OEPdfHighTh | Le seuil de la proportion de zones non surexposées (0~1), le nombre de nœuds doit être conforme au niveau LExp et la valeur du noeud doit correspondre au niveau LExp. |
| FaibleLightPdfTh | Le nombre de nœuds doit être cohérent avec le nombre de nœuds dans LExpLevel, et la valeur du noeud doit correspondre à la valeur de chaque noeud dans LExpLevel, et augmenter avec l'augmentation de ExpLevel |
| CibleLLLuma | Le nombre de nœuds dans la zone sombre dynamique à cadre long doit être compatible avec le niveau LExp, et la valeur du noeud doit correspondre à la valeur de chaque noeud dans le niveau LExp un à un, et diminuer à mesure que le niveau ExpLive augmente |

<!-- source: EN PDF p48; unit 401 -->

Précautions

<!-- source: EN PDF p48; unit 402 -->

luminosité ambiante Lv=moyenluma/exp/1000 (exp=gain*temps,unité:s)

<!-- source: EN PDF p48; unit 403 -->

LvHighTh: Seuil de luminosité ambiante élevé, plus la valeur est élevée, moins il est probable de déclencher une compensation de rétroéclairage, et vice versa, il est plus facile de déclencher une compensation de rétroéclairage. Équivalent à la distinction entre les seuils de luminosité ambiante intérieure et extérieure, LvHighTh=setpoint/ est recommandé.

<!-- source: EN PDF p48; unit 404 -->

LvLowTh: seuil de luminosité ambiante faible, plus la valeur est élevée, moins il est probable de déclencher une compensation de rétroéclairage, et vice versa. Équivalent au seuil de luminosité ambiante qui distingue entre lumière intérieure et environnements sombres, LvHighTh=setpoint/ est recommandé.

<!-- source: EN PDF p48; unit 405 -->

Les seuils de luminosité ambiante ci-dessus sont utilisés pour calculer le facteur de luminosité ambiante.

<!-- source: EN PDF p48; unit 406 -->

LowLightPdfTh Seuil de proportion de surface sombre, ce qui affecte le calcul du facteur de proportion de zone sombre. La proportion de zones sombres ne devrait pas être trop grande, sinon il est facile de déclencher compensation de rétroéclairage, ce qui entraîne une luminosité excessive dans l'environnement intérieur. Il est recommandé de contrôler la proportion de zones sombres dans les environnements lumineux à moins de 20 %, et la proportion de zones sombres augmente à mesure que la luminosité ambiante diminue.

<!-- source: EN PDF p48; unit 407 -->

Il est recommandé que la valeur cible de la zone sombre ne dépasse pas 50% de la valeur cible globale, et contrôlez-la à 40% ~50% de la luminosité cible globale, sinon la luminosité peut être trop lumineuse dans la scène rétroéclairage.

<!-- source: EN PDF p49; unit 408 -->

###### 1.2.3.9 MframeCtrl {#1239---mframectrl}

<!-- source: EN PDF p49; unit 409 -->

Description

<!-- source: EN PDF p49; unit 410 -->

Paramètres de débogage moyen (valable uniquement aux cadres HDR 3)

<!-- source: EN PDF p49; unit 411 -->

Membres

<!-- source: EN PDF p49; unit 412 -->

| Nom du membre | Descriptif |
| --- | --- |
| Niveau MExp | Paramètre de valeur d'exposition dynamique du cadre, le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 noeuds pour obtenir une transition d'exposition en douceur. ExpLevel = gain*temps(les unités de temps sont s) |
| Point MSet | Le nombre de nœuds doit être compatible avec la valeur MExpLevel de la luminosité cible globale du cadre moyen dynamique, et la valeur du noeud doit correspondre à la valeur de chaque noeud dans MExpLevel. À mesure que l'exposition augmente, la cible diminue. |

<!-- source: EN PDF p49; unit 413 -->

###### 1.2.3.10 SframeCtrl {#12310---sframectrl}

<!-- source: EN PDF p49; unit 414 -->

Description

<!-- source: EN PDF p49; unit 415 -->

Paramètres de débogage de cadre court

<!-- source: EN PDF p49; unit 416 -->

Membres

<!-- source: EN PDF p49; unit 417 -->

| Nom du membre | Descriptif |
| --- | --- |
| Niveau SExp | Paramètre dynamique de la valeur d'exposition maximale du cadre court, le nombre de nœuds n'est pas limité, Il est recommandé de définir au moins 6 noeuds pour obtenir une transition d'exposition en douceur. ExpLevel = gain*temps(les unités de temps sont s) |
| Point SSet | Le nombre de nœuds doit être compatible avec la luminosité moyenne globale cible des cadres courts dynamiques, et les valeurs des noeuds doivent correspondre aux valeurs de chaque noeud dans MExpLevel. La valeur de luminosité de la zone lumineuse dans le même intervalle doit être supérieure à la valeur de luminosité globale correspondante. |
| CibleHLLuma | La valeur cible moyenne de la zone de mise en évidence dynamique du cadre court, le nombre de nœuds doit être compatible avec MExpLevel et la valeur du noeud doit correspondre à la valeur de chaque noeud dans MExpLevel. |
| Tolérance à l'HLuma | Définit le pourcentage de tolérance cible pour les points saillants de la base courte en % |
| HLROIExpanden | Extension de la zone de surbrillance de cadre court activée. =1, ignorer la petite zone de surbrillance, réduire la sensibilité de la zone de surbrillance; =0 pour supprimer la luminosité de toutes les zones de surbrillance et augmenter la sensibilité des zones de surbrillance |

<!-- source: EN PDF p50; unit 418 -->

##### 1.2.4 4.1.2.4 Paramètres de débogage de l'ouverture du module AEC {#124---4124-aec-module-aperture-debugging-parameters}

<!-- source: EN PDF p50; unit 419 -->

Les données sont disponibles sur le site internet de l'Agence.

<!-- source: EN PDF p50; unit 420 -->

Description

<!-- source: EN PDF p50; unit 421 -->

Paramètres de contrôle d'ouverture

<!-- source: EN PDF p50; unit 422 -->

Membres

<!-- source: EN PDF p50; unit 423 -->

| Nom du membre | Descriptif |
| --- | --- |
| Activer | Fonction de contrôle automatique de l'iris activée |
| Type d'iris | Type d'ouverture, P (c.-à-d. Ouverture de l'iris P) ou DC (c'est-à-dire Ouverture DC-iris) |
| ManuelEn | Activer l'ouverture manuelle |
| InitAttr | Paramètres de valeur initiale d'ouverture |
| DCIrisAttr | Paramètres de contrôle d'ouverture DC |

<!-- source: EN PDF p50; unit 424 -->

ManuelAttr

<!-- source: EN PDF p50; unit 425 -->

| Nom du membre | Descriptif |
| --- | --- |
| PIrisGainValue | Valeur de gain équivalente à l'ouverture P manuelle, où la valeur de gain est la valeur réelle, l'unité est 1x, et la valeur du paramètre est limitée par le dispositif d'ouverture P, la plage de valeur est [1 1024] |
| DCIrisHoldValue | Valeur de la valeur de paramètre, la valeur de paramètre est liée à l'appareil d'ouverture DC, la plage de valeurs est [0,100] |

<!-- source: EN PDF p50; unit 426 -->

InitAttr

<!-- source: EN PDF p50; unit 427 -->

| Nom du membre | Descriptif |
| --- | --- |
| PIrisGainValue | P-ouverture équivalente à la valeur de gain initiale, où la valeur de gain est la valeur réelle, l'unité est 1x, et la valeur de paramètre est limitée par le périphérique d'ouverture P, la plage de valeur est [1 1024] |
| DCIrisHoldValue | Valeur de la valeur de la valeur de l'ouverture DC, valeur du paramètre est liée à un périphérique d'ouverture DC, la plage de valeurs est [0,100] |

<!-- source: EN PDF p50; unit 428 -->

PIrisAttr

<!-- source: EN PDF p51; unit 429 -->

| Nom du membre | Descriptif |
| --- | --- |
| TotalÉtape | Le nombre total d'étapes du moteur P-iris stepper, la taille spécifique est liée à la lentille P-iris. |
| Étape d'effc | Nombre d'étapes disponibles pour le moteur à pas P-iris, la taille spécifique est liée à la lentille P-iris |
| ZéroIsMax | Si le moteur pas à pas P-iris correspond à la position d'ouverture maximale, la valeur spécifique est liée à la lentille P-iris. Cette valeur est 0, ce qui signifie que lorsque la position du moteur de pas est step0, l'ouverture est tournée au minimum; La valeur est 1, ce qui signifie que lorsque la position du moteur de pas stepper est step0, l'ouverture est tournée au maximum. |
| Tableau des étapes | Tableau de correspondance de la position du moteur à pas P-iris à l'équivalent gain de l'ouverture, la valeur spécifique est liée à la lentille P-iris |

<!-- source: EN PDF p51; unit 430 -->

DCIrisAttr

<!-- source: EN PDF p52; unit 431 -->

| Nom du membre | Descriptif |
| --- | --- |
| Kp | Un facteur d'échelle qui limite la vitesse de commutation de l'ouverture changeant radicalement le cercle temporel, plus la valeur est grande, plus l'ouverture lumineuse change lentement le cercle temporel s'ouvre et se ferme. Si cette valeur est trop élevée, le freinage du processus de réglage sera en avance, ce qui entraînera un temps de réglage trop long; Si cette valeur est trop faible, le freinage sera en retard pendant le processus de réglage, ce qui entraînera une augmentation du dépassement. Le réglage raisonnable de cette valeur est lié aux caractéristiques de la lentille et du circuit DC-iris. La valeur recommandée est de 0,5. La plage de valeurs est [0,1]. |
| Ki | Le coefficient d'intégration qui ajuste la vitesse de commutation de l'ouverture, plus l'ouverture est grande, plus la vitesse à laquelle l'ouverture s'ouvre et se ferme est grande. Cette valeur est trop grande, et il est facile de dépasser et de provoquer une oscillation; Si cette valeur est trop petite, les oscillations ont tendance à se produire lorsque la vitesse de réglage de l'ouverture est plus lente et que la luminosité ambiante change fortement. La valeur recommandée est de 0,2. La plage de valeurs est [0,1]. |
| Kd | Un coefficient différentiel qui ajuste la vitesse de commutation de l'ouverture, plus la valeur est grande, plus la vitesse à laquelle l'ouverture s'ouvre et se ferme est grande. La valeur recommandée est 0,3. La plage de valeurs est [0,1]. |
| MinPwmDuty | Cycle d'essai minimal de la MFP, la taille spécifique est liée aux caractéristiques de la lentille et du circuit DC-iris, en %. Plus la valeur est petite, plus l'ouverture supportée se ferme rapidement, mais a tendance à provoquer une oscillation de l'ouverture. La plage de valeurs est [0,100], et la valeur par défaut est 0. |
| MaxPwmDuty | Le cycle de travail maximal du MFP, la taille spécifique est liée aux caractéristiques de la lentille et du circuit DC-iris, en %. Une valeur plus élevée ouvre l'ouverture supportée plus rapidement, et une valeur trop petite peut faire sortir la commande d'ouverture avant que l'ouverture maximale soit atteinte. La plage de valeurs est [0,100], et la valeur par défaut est 100. |
| OpenPwmDuty | Seuil du cycle de travail PWM lorsque l'ouverture est ouverte, ouverture lorsque le cycle de travail PWM d'ouverture est supérieur à OpenPwmDuty (non inclus). La taille spécifique est liée à la lentille DC-iris dans la plage de valeurs % [0,100]. |
| FermerPwmDuty | Seuil du cycle de service de la MFP lorsque l'ouverture est désactivée, ouverture désactivée lorsque le cycle de service de la MFP est inférieur (non inclus) ClosePwmDuty. La taille spécifique est liée à la lentille DC- iris dans la plage de valeurs % [0,100]. |

<!-- source: EN PDF p52; unit 432 -->

Précautions

<!-- source: EN PDF p52; unit 433 -->

Lorsque la fonction auto iris est désactivée, pour l'ouverture DC-iris, elle sera activée au maximum par défaut; Pour l'ouverture P-iris, la position du moteur de pas correspondant à l'ouverture maximale est activée par défaut. Si vous voulez changer la position d'ouverture ci-dessus, vous pouvez modifier PIrisGainValue et DCIrisHoldValue dans le module InitAttr.

<!-- source: EN PDF p52; unit 434 -->

ManuelIrisEn, commande manuelle iris activée. Lorsque le type d'ouverture IrisType est P-ouverture, seul PirisGainValue est valide; Lorsque le type d'ouverture est DC ouverture, seul DCIrisHoldValue est valide.

<!-- source: EN PDF p52; unit 435 -->

DCIrisHoldValue, fixe directement la valeur du cycle de travail PWM du moteur en mode manuel, la plage de valeurs [0,100]. Si la valeur HoldValue est définie en mode manuel (c'est-à-dire la valeur dans la plage ClosePwmDuty à OpenPwmDuty dans DCIrisAttr), l'ouverture DC reste à la taille courante; Si la valeur est supérieure à OpenPwmDuty, l'ouverture est activée et plus la valeur est grande, plus la vitesse d'ouverture est grande; Si la valeur est inférieure à ClosePwmDuty, l'ouverture est désactivée et plus la valeur est petite, plus la vitesse de fermeture est grande.

<!-- source: EN PDF p53; unit 436 -->

Le débit de contrôle de base de l'algorithme automatique d'iris Airis est le suivant:

<!-- source: EN PDF p53; unit 437 -->

Pour les lentilles DC-iris, Airis contrôle la taille de l'ouverture de la lentille DC-iris en fonction de l'écart de luminosité du courant par rapport à la luminosité cible. Lorsque l'exposition atteint la valeur minimale et que la luminosité du courant dépasse la plage de tolérance de luminosité cible, le contrôle AE sera éliminé, et le gain de temps d'exposition et d'exposition sera fixé et entrer dans la plage de contrôle AERIS. Si la luminosité de l'écran est stable et que la charge PWM de DC-iris est supérieure à OpenPwmDuty, l'ouverture du courant est considérée comme ayant atteint le maximum, et le contrôle d'ouverture Airis est retiré, et le contrôle est remis à AE.

<!-- source: EN PDF p53; unit 438 -->

Pour les lentilles P-iris, le contrôle d'ouverture est effectué via le module AecRoute. La taille d'ouverture de la lentille P-iris est convertie en gain équivalent et participe au calcul de décomposition de l'exposition.

<!-- source: EN PDF p53; unit 439 -->

La position du moteur de l'escalier P-iris et le tableau de correspondance de gain d'ouverture équivalent StepTable est généralement faite selon la correspondance entre la position du moteur de l'escalier et l'ouverture fournie par les fabricants de lentilles. Le contrôle de P-iris est contrôlé par le module AecRoute d'AE, qui convertit la taille de l'ouverture en gain équivalent, de sorte que le contrôle de P-iris doit avoir une bonne linéarité. Le gain équivalent va de [1 1024], avec un gain équivalent de 1024 pour F1.0, un gain équivalent de 512 pour F1.4, et ainsi de suite, un gain équivalent de 1 pour F32.0. Lors de la fabrication d'une table, il est nécessaire de convertir l'ouverture d'ouverture correspondant à la position du moteur de l'escalier à l'équivalent gain, de la remplir dans la Table de marche et de la fixer à incrément selon la position du moteur de l'escalier (c'est-à-dire l'étape0, l'étape1...). stepN.

<!-- source: EN PDF p53; unit 440 -->

TotalStep représente le nombre total d'étapes du moteur à pas P-iris, et la taille spécifique est liée à la lentille P-iris. EffcStep indique le nombre d'étapes disponibles pour les moteurs à pas P-iris, qui est généralement inférieur à TotalStep. Puisque la position près de l'extrémité fermée de l'ouverture a une grande erreur dans la valeur correspondant au gain équivalent, et que les oscillations sont susceptibles de se produire lors du réglage de l'iris, la position de l'étape près de l'extrémité fermée de l'ouverture n'est généralement pas utilisée.

<!-- source: EN PDF p53; unit 441 -->

Le tableau 4-1 est un tableau correspondant à la position du moteur à pas P-iris par rapport à l'ouverture d'ouverture et au gain équivalent, et il est donné par exemple dans ce tableau pour illustrer comment régler la table à pas. La correspondance entre l'étape de la position du moteur et la zone d'ouverture dans les colonnes 1-2 et 4-5 du tableau 4-1 est fournie par un fabricant de lentilles. La lentille P-iris a un réglage moteur pas à pas de 81 marches, avec la plus grande ouverture à pas 0 et une ouverture maximale nominale de 1,4. Un certain nombre d'ouvertures de 1,4 correspond à un gain équivalent de 512, donc le gain équivalent à l'étape 0 est de 512. Le gain équivalent correspondant aux autres zones d'ouverture, en prenant l'étape 3 comme exemple, est calculé comme suit : la zone d'ouverture de l'étape 3 est de 195.869 et le gain équivalent correspondant = 512* (195.869/201.062) = 499(arrondi). Par analogie, les valeurs de gain équivalentes correspondant aux positions d'autres moteurs pas à pas peuvent également être calculées à partir de cela. On peut voir dans le tableau 1-1 que lorsque la position du moteur de la passeuse est proche de l'extrémité fermée, la zone d'ouverture correspondante est très petite et que la différence par rapport à la plus grande zone d'ouverture peut être de milliers de fois, et que l'erreur de gain équivalente correspondante est importante, il est donc recommandé de ne pas utiliser la position du moteur de la passeuse près de l'extrémité fermée de l'ouverture, de manière à ne pas provoquer d'oscillation d'exposition en raison d'erreurs. Le gain équivalent correspondant à chaque position du moteur de la table est incrémenté en fonction de la position du moteur de la table (c.-à-d., étape0, étape1...). stepN) est rempli dans la table des étapes.

<!-- source: EN PDF p53; unit 442 -->

Les valeurs de DC-iris OpenPwmDuty et ClosePwmDuty doivent être mesurées et sont liées aux objectifs DC-iris. Pour certains objectifs, lorsque le cycle de travail PWM est supérieur à OpenPwmDuty, l'ouverture effectue une opération ouverte; Lorsque le cycle de travail PWM est inférieur à OpenPwmDuty, l'ouverture effectue une opération fermée; Lorsque le cycle de travail PWM est supérieur ou égal à ClosePwmDuty et inférieur ou égal à OpenPwmDuty, l'ouverture est stable à la position actuelle, et les valeurs dans cet intervalle sont HoldValue. En outre, il y a des lentilles, et il n'y a qu'un seuil de l'interrupteur d'ouverture, c'est-à-dire que lorsque le cycle de travail du PWM est supérieur à ce seuil, l'ouverture effectue une opération ouverte; Lorsque le cycle de travail du PWM est inférieur à ce seuil, l'ouverture effectue une opération hors tension; Lorsque le cycle de travail du PWM est égal à ce seuil, l'ouverture se stabilise à la position actuelle, qui est HoldValue. Dans ce cas, vous pouvez faire ClosePwmDuty = OpenPwmDuty = HoldValue.

<!-- source: EN PDF p54; unit 443 -->

<!-- source: EN PDF p54; unit 444 -->

Tableau 4-1 Position du moteur à pas P-iris et ouverture d'ouverture et tableau de correspondance des gains équivalents

<!-- source: EN PDF p55; unit 445 -->

| Étape | Zone d'ouverture (mm2) | Gain équivalent | Étape | Zone d'ouverture (mm2) | Gain équivalent |
| --- | --- | --- | --- | --- | --- |
| 0 | 201.062 | 512 | 41 | 56.653 | 144 |
| 1 | 200.759 | 511 | 42 | 53.438 | 136 |
| 2 | 198.583 | 506 | 43 | 50.282 | 128 |
| 3 | 195.869 | 499 | 44 | 47.188 | 120 |
| 4 | 192.879 | 491 | 45 | 44.159 | 112 |
| 5 | 189.677 | 483 | 46 | 41.197 | 105 |
| 6 | 186.293 | 474 | 47 | 38.307 | 98 |
| 7 | 182.744 | 465 | 48 | 35.49 | 90 |
| 8 | 179.035 | 456 | 49 | 32.751 | 83 |
| 9 | 175.271 | 446 | 50 | 30.093 | 77 |
| 10 | 171.484 | 437 | 51 | 27.519 | 70 |
| 11 | 167.681 | 427 | 52 | 25.034 | 64 |
| 12 | 163.865 | 417 | 53 | 22.642 | 58 |
| 13 | 160.036 | 408 | 54 | 20.347 | 52 |
| 14 | 156.198 | 398 | 55 | 18.154 | 46 |
| 15 | 152.351 | 388 | 56 | 16.068 | 41 |
| 16 | 148.499 | 378 | 57 | 14.096 | 36 |
| 17 | 144.642 | 368 | 58 | 12.245 | 31 |
| 18 | 140.783 | 359 | 59 | 10.522 | 27 |
| 19 | 136.925 | 349 | 60 | 8.935 | 23 |
| 20 | 133.069 | 339 | 61 | 7.484 | 19 |
| 21 | 129.217 | 329 | 62 | 6.169 | 16 |
| 22 | 125.371 | 319 | 63 | 4.987 | 13 |
| 23 | 121.535 | 309 | 64 | 3.936 | 10 |
| 24 | 117.709 | 300 | 65 | 3.014 | 8 |
| 25 | 113.897 | 290 | 66 | 2.22 | 6 |
| 26 | 110.1 | 280 | 67 | 1.55 | 4 |
| 27 | 106.321 | 271 | 68 | 1.003 | 3 |
| 28 | 102.562 | 261 | 69 | 0.577 | 1 |

<!-- source: EN PDF p56; unit 446 -->

| Étape | Zone d'ouverture (mm2) | Gain équivalent | Étape | Zone d'ouverture (mm2) | Gain équivalent |
| --- | --- | --- | --- | --- | --- |
| 29 | 98.826 | 252 | 70 | 0.268 | 1 |
| 30 | 95.115 | 242 | 71 | 0.075 | 0 |
| 31 | 91.431 | 233 | 72 | fermer | 0 |
| 32 | 87.777 | 224 | 73 | fermer | 0 |
| 33 | 84.156 | 214 | 74 | fermer | 0 |
| 34 | 80.569 | 205 | 75 | fermer | 0 |
| 35 | 77.02 | 196 | 76 | fermer | 0 |
| 36 | 73.51 | 187 | 77 | fermer | 0 |
| 37 | 70.043 | 178 | 78 | fermer | 0 |
| 38 | 66.621 | 170 | 79 | fermer | 0 |
| 39 | 63.247 | 161 | 80 | fermer | 0 |
| 40 | 59.923 | 153 |  |  |  |

<!-- source: EN PDF p56; unit 447 -->

##### 1.2.5 4.1.2.5 Paramètres d ' essai synchronisés du module AEC {#125---4125--aec-module-synchronously-test-parameters}

<!-- source: EN PDF p56; unit 448 -->

SyncTest

<!-- source: EN PDF p56; unit 449 -->

Description

<!-- source: EN PDF p56; unit 450 -->

La fonction d'essai synchrone de l'exposition et les statistiques permettent de déterminer le réglage cyclique des groupes N de différentes valeurs d'exposition en fonction du nombre de cadres à un intervalle donné. En fixant cycliquement les différentes valeurs d'exposition des groupes N, vous pouvez vérifier si le temps d'exposition et le gain d'exposition du capteur, ainsi que le nombre de cadres efficaces de commutation de DCG sont corrects, et peuvent également être utilisés pour tester la linéarité de l'exposition, afin de confirmer si la formule de conversion de valeur de registre et les paramètres connexes du temps d'exposition et du gain d'exposition sont corrects.

<!-- source: EN PDF p56; unit 451 -->

Membres

<!-- source: EN PDF p56; unit 452 -->

| Nom du membre | Descriptif |
| --- | --- |
| Activer | Permet de tester simultanément l'exposition et les statistiques |
| Moyenne | Nombre de cadres entre les changements d'exposition |
| AlterExp | Paramètres de commutation d'exposition |

<!-- source: EN PDF p56; unit 453 -->

AlterExp

<!-- source: EN PDF p56; unit 454 -->

Selon les différents modes, il est divisé en deux ensembles de paramètres : LinearAE et HdrAE.

<!-- source: EN PDF p57; unit 455 -->

| Nom du membre | Descriptif |
| --- | --- |
| Valeur | Valeur de temps d'exposition |
| Valeur du gain | Valeur du gain d'exposition |
| Valeur de l'ISPDgain | Valeur de gain numérique des FSI |
| DcgMode | Valeur du mode DCG |
| PIrisGainValue | Gain équivalent P-iris |

<!-- source: EN PDF p57; unit 456 -->

##### 1.2.6 4.1.2.5 paramètre sensorinfo {#126---4125-sensorinfo-parameter}

<!-- source: EN PDF p57; unit 457 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Gain2Reg | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| Heure2Reg | Paramètres d'entraînement du SIC | Sur la base de la fiche technique du CIS, le paramètre non-debug est généralement la valeur par défaut et il n'est pas nécessaire de modifier |
| CISGainSet | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| CISTimeSet | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| CISHdrSet | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| CISDcgSet | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| CISExpMise à jour | Paramètres d'entraînement du SIC | La fiche de données du CIS prévaut, les paramètres non debugging |
| FPMI | Paramètres d'entraînement du SIC | En général, c'est la valeur par défaut, si vous devez définir un taux d'image inférieur, vous pouvez modifier |
| CISFlip | Paramètres de débogage | Paramètres de débogage de l'utilisateur Flip et miroir selon les paramètres d'application du produit |

<!-- source: EN PDF p57; unit 458 -->

Le module de paramètres sensorinfo, rempli par le pilote ou le personnel d'accord, est utilisé pour informer les informations de paramètres CIS relatives à l'exposition, ce qui est pratique pour déboger. Avant de régler, vous devez confirmer si les paramètres du module sont compatibles avec la fiche de données du capteur, sinon il peut causer des problèmes tels que les erreurs de clignotement d'exposition et d'effet HDR.

<!-- source: EN PDF p58; unit 459 -->

###### 1.2.6.1 Gain2Reg {#1261---gain2reg}

<!-- source: EN PDF p58; unit 460 -->

Description

<!-- source: EN PDF p58; unit 461 -->

La configuration de la formule de conversion du capteur gagne en valeur pour enregistrer la valeur. En raison des différentes formules de conversion de gain de différents fabricants de capteurs, elle peut être grossièrement divisée en linéaire (y compris linéaire à la pièce, proportionnel inverse) et non linéaire. La non-linéarité est principalement pour les fabricants de capteurs tels que Sony, et ne prend actuellement en charge que la formule de conversion de gain en mode dB.

<!-- source: EN PDF p58; unit 462 -->

Membres

<!-- source: EN PDF p58; unit 463 -->

| Nom du membre | Descriptif |
| --- | --- |
| Mode de gain | Mode de formule de conversion de gain, mode EXPGAIN_MODE_NONLINEAR_DB non linéaire, mode EXPGAIN_MODE_LINEAR linéaire |
| Gains | Formule de conversion linéaire avec support de linéarité à la pièce. Valable lorsque GainMode = EXPGAIN_MODE_LINEAR. |

<!-- source: EN PDF p58; unit 464 -->

Précautions

<!-- source: EN PDF p58; unit 465 -->

Le gain du capteur dans la formule de valeur de l'enregistrement de gain du capteur signifie que le gain total du capteur = encore*dgain. Si la formule de conversion de nouveau et dgain est différente, le réglage de segmentation est supporté, comme le montre la figure ci-dessus, et la taille doit être modifiée adaptativement.

<!-- source: EN PDF p58; unit 466 -->

La formule de la valeur de gain à l'enregistrement du capteur linéaire, constituée de 3 coefficients (M0, C0, C1), est décrite comme suit:

<!-- source: EN PDF p58; unit 467 -->

La formule de conversion est: définie pour le pilote reg = (gain^M0)*C1 - C0+ 0,5

<!-- source: EN PDF p58; unit 468 -->

Les paramètres XML correspondent à :

<!-- source: EN PDF p58; unit 469 -->

Première colonne : valeur de début de l'intervalle de gain, deuxième valeur finale de l'intervalle de gain, troisième colonne : C1, quatrième colonne : C0,

<!-- source: EN PDF p58; unit 470 -->

<!-- source: EN PDF p58; unit 471 -->

La cinquième colonne : M0, la sixième colonne : gain valeur de début correspond à reg, et la septième colonne : gain valeur de fin correspond à reg

<!-- source: EN PDF p58; unit 472 -->

<!-- source: EN PDF p58; unit 473 -->

Lorsque GainMode = EXPGAIN_MODE_NONLINEAR_DB, utilisant la formule de conversion de gain de capteur non linéaire, seul le mode dB est actuellement pris en charge. La formule de conversion correspondant au mode dB est : reg = 20xlog10(gain)x10/3, cette formule n'a pas besoin d'être remplie, et l'algorithme utilise cette formule par défaut.

<!-- source: EN PDF p58; unit 474 -->

Pour les capteurs compatibles avec le DCG et la formule de conversion est linéaire, GainRange remplit la formule de conversion du gain de LCG.

<!-- source: EN PDF p58; unit 475 -->

-Exemple

<!-- source: EN PDF p58; unit 476 -->

s5kgm1sp

<!-- source: EN PDF p58; unit 477 -->

Les formules de gain analogique et de conversion numérique de gain de ce capteur sont différentes, comme le montre la figure. 4-3 et 4-4, la valeur du registre des gains analogiques est 32 fois le gain analogique, et la valeur du registre des gains numériques est 256 fois le gain numérique.

<!-- source: EN PDF p59; unit 478 -->

![Original EN PDF figure 59](/docs/rockchip-isp30-tuning/assets/en-p059-X517.png)

Le gain analogique peut être calculé comme `gain = x / 0x20`. Dans S5KGM1ST03, le gain analogique est global; il n'y a pas de gain par canal. `gain = x / 32`; le gain est supporté jusqu'à X16.

<!-- source: EN PDF p59; unit 479 -->

Figure 4-3 Exemple de valeur analogique de gain à enregistrement

<!-- source: EN PDF p59; unit 480 -->

![Original EN PDF figure 59](/docs/rockchip-isp30-tuning/assets/en-p059-X518.webp)

L'interface de registre de gains SMIA est grossière et supporte un gain fractionnel en unités de 1/256. Le gain numérique des quatre canaux Bayer est contrôlé séparément par les quatre paramètres. Lors de l'application du gain numérique, tamponner le ou les LSB résultants avec des zéros. Tableau 15: exemples de gains numériques.

| Valeur du gain | Valeur d'enregistrement api_rw_digital_gain_code_XXX |
| --- | --- |
| X1 | 0x0100 |
| X2 | 0x0200 |
| X3 | 0x0300 |
| X8 | 0x0800 |
| X16 | 0x1000 |

<!-- source: EN PDF p59; unit 481 -->

Figure 4-4 Exemple de valeur numérique de gain à enregistrement

<!-- source: EN PDF p59; unit 482 -->

Le gain analogique maximum de s5kgm1sp est connu pour être 16X, le gain numérique maximum est 16X, et le gain total = encore*dgain. Lorsque le gain total &lt;=16X, est de nouveau valide, dgain=1X; Lorsque le gain total &gt; 16X, à nouveau = 16X, dgain est valide. Par conséquent, lors du remplissage de la formule de conversion, [1,16] fois le gain total et [16,256] fois le gain total doivent être configurés séparément, et la configuration spécifique est la suivante:

<!-- source: EN PDF p59; unit 483 -->

[1.0000 16.0000 32.0000 0.0000 1.0000 32.0000 512.0000 16.0000 256.0000 16.0000 -512.0000 1.0000 768.0000 4608.0000 ]

<!-- source: EN PDF p59; unit 484 -->

[16,256] fois Intervalle de gain total, gain analogique fixé à 16X (a_reg=16x32=512), gain numérique d_reg = dgain x 256, et la formule de configuration correspondante donne une valeur de registre reg=a_reg+d_reg = 512 + Gain total /16 x 256 = 512 + Gain total x 16, c'est-à-dire M0=1, C0=512, C1=16. La valeur totale du registre des gains (ci-après indiquée par le reg) émise par la demande doit être modifiée comme suit:

<!-- source: EN PDF p59; unit 485 -->

```c
  if(reg <= 0x200){
      a_reg = reg;
      d_reg = 0x0100;
  }else{
      a_reg = 0x200;
      d_reg = reg-0x200;
  }
```

<!-- source: EN PDF p59; unit 486 -->

###### 1.2.6.2 Heure2Reg {#1262---time2reg}

<!-- source: EN PDF p59; unit 487 -->

Description

<!-- source: EN PDF p59; unit 488 -->

La formule de conversion pour le nombre de lignes d'exposition dans le registre des transferts de temps d'exposition du capteur se compose de quatre coefficients (C0, C1, C2, C3).

<!-- source: EN PDF p59; unit 489 -->

Formule de conversion: ligne = C0*VTS + C1 + C2 * (temps * pclk / HTS + C3) Paramètres XML correspondants: Premier: C0, deuxième: C1, troisième C2, quatrième C3 Selon la formule, le temps d'exposition est calculé en inverse:

<!-- source: EN PDF p60; unit 490 -->

Durée = ((ligne - C0 x vts - C1) / C2 - C3)*hts/pclk

<!-- source: EN PDF p60; unit 491 -->

Précautions

<!-- source: EN PDF p60; unit 492 -->

Les coefficients par défaut 4 sont 0, 0, 1, 0,5, et le nombre de lignes d'exposition obtenues est incrémenté en 1 ligne. Généralement, cette valeur n'a pas besoin d'être modifiée.

<!-- source: EN PDF p60; unit 493 -->

###### 1.2.6.3 CISGainSet {#1263---cisgainset}

<!-- source: EN PDF p60; unit 494 -->

Description

<!-- source: EN PDF p60; unit 495 -->

Paramètres de gain liés au SIC

<!-- source: EN PDF p60; unit 496 -->

Membres

<!-- source: EN PDF p60; unit 497 -->

| Nom du membre | Descriptif |
| --- | --- |
| CISA de nouveau | La plage supportée par le gain analogique/LCG du capteur est minimale et maximale, respectivement, où la valeur minimale ne doit pas être inférieure à 1. - Lorsque le capteur supporte le gain de conversion double, cet élément indique la plage de LCG supportée par le capteur. - Si un gain numérique est rencontré pour compléter la précision, cela peut représenter la plage de gain totale du capteur |
| CISExtraAgainRange | La plage de gain analogique du capteur (HCG) est la valeur minimale et maximale, où la valeur minimale ne doit pas être inférieure à 1. - Lorsque le capteur supporte le gain de conversion double, cet élément indique la plage de HCG supportée par le capteur. - Gamme généralement = CISAgainRange * dcg_ratio, mais il y a des exceptions, comme ov2718. La fiche technique spécifique donnée par l'usine de capteurs prévaudra. - Lorsque le capteur ne supporte pas le gain de double conversion, cet élément est invalide, il est recommandé de remplir 1 pour les valeurs maximales et minimales afin de faciliter la référence de débogage. |
| CISDgainRange | La plage de gain numérique supportée par le capteur ne doit pas être inférieure à 1. Si le gain numérique est utilisé pour compléter la précision, remplissez 1 |
| CISspDgainRange | La plage de gain numérique des FSI, la valeur minimale ne doit pas être inférieure à 1 356x, la plate-forme ne supporte pas actuellement le gain numérique des FSI, et les valeurs maximale et minimale de cet article sont remplies en 1 respectivement. |
| CISHdrGainIndSetEn | La prise en charge de plusieurs cadres par le capteur est-elle autonome? Une valeur de 0 signifie que plusieurs cadres partagent un gain, comme le capteur GC2093; - Une valeur de 1 indique que plusieurs cadres supportent un réglage indépendant du gain. Ce mode est uniquement pour le mode de décalage HDR, mode HDR DCG Ce paramètre n'est pas valide |

<!-- source: EN PDF p61; unit 498 -->

###### 1.2.6.4 CISTimeSet {#1264---cistimeset}

<!-- source: EN PDF p61; unit 499 -->

Description

<!-- source: EN PDF p61; unit 500 -->

Les paramètres de temps d'exposition liés au CIS sont divisés en modes linéaire et HDR selon le mode d'exposition, et HDR est divisé en deux configurations : 2 cadres et 3 cadres.

<!-- source: EN PDF p61; unit 501 -->

Membres

<!-- source: EN PDF p62; unit 502 -->

| Nom du membre | Descriptif |
| --- | --- |
| CISLinTimeRegMaxFac | En mode exposition linéaire, la relation entre la ligne de temps d'exposition maximale et le VTS se compose de deux coefficients (C0, C1) MaxTimeLine = C0*vts – La valeur spécifique du coefficient C1 est détaillée dans la feuille de données |
| CISHdrTimeRegSumFac | En mode d'exposition HDR, la somme des durées d'exposition maximales de plusieurs cadres * et VTS se compose de deux coefficients (C0, C1) MaxTimeLineSum = C0vts – C1 La valeur spécifique du coefficient est détaillée dans la fiche technique |
| CISTimeRegMin | La valeur minimale permise pour la ligne de temps d'exposition du capteur (valeur d'enregistrement) en mode d'exposition linéaire/HDR est entière |
| CISTimeRegOdevité | Parité de temps d'exposition du capteur en mode d'exposition linéaire/HDR, constituée de deux coefficients (C0, C1) Ligne = C0*x+C1 - Aucune limite de parité : C0=1 C1=0- Ligne fixe impair : C0=2 C1=1 - Ligne fixe pair : C0=2 C1=0 - rangée fixe entière multiple de N : C0=N C1=0 |
| CISTimeRegUnEqualEn | Mode HDR Le capteur ne limite pas la ligne de temps d'exposition de chaque image (S/M/L) de façon inégale- Le mode HDR du capteur En=0 permet d'égaler la ligne de temps d'exposition de chaque image; - Le mode HDR du capteur En=1 ne permet pas d'égale ligne de temps d'exposition pour chaque image |
| CISTimeRegMax | Mode d'exposition HDR : La valeur maximale admissible de la ligne de temps d'exposition du capteur (valeur d'enregistrement), qui est entière. - Ce paramètre se compose de 3 éléments, les 2 premiers éléments sont valides à l'image HDR2, représentant la ligne de temps d'exposition maximale correspondant respectivement aux cadres courts et longs; Les trois éléments sont valides à l'image HDR3, représentant les lignes de temps d'exposition maximale correspondant aux cadres courts, moyens et longs. - En général, le capteur n'a pas de limite sur la ligne de temps d'exposition maximale de chaque image en mode HDR, auquel cas ce paramètre peut être rempli avec 0**, ce qui signifie que le capteur n'a pas de limite sur la ligne de temps d'exposition maximale. Lorsque la valeur n'est pas 0, la ligne de temps d'exposition maximale pour chaque image est soumise à ce paramètre. En prenant IMX307 comme exemple, le capteur a une limite de 222 lignes pour la ligne d'exposition maximale pour les cadres courts, et aucune limite pour les cadres longs. Par conséquent, ce paramètre peut être rempli dans : [222 0] |

<!-- source: EN PDF p63; unit 503 -->

###### 1.2.6.5 CISTimeSet {#1265---cistimeset}

<!-- source: EN PDF p63; unit 504 -->

Description

<!-- source: EN PDF p63; unit 505 -->

Les paramètres de temps d'exposition liés au CIS sont divisés en modes linéaire et HDR selon le mode d'exposition, et HDR est divisé en deux configurations : 2 cadres et 3 cadres.

<!-- source: EN PDF p63; unit 506 -->

Membres

<!-- source: EN PDF p64; unit 507 -->

| Nom du membre | Descriptif |
| --- | --- |
| CISLinTimeRegMaxFac | En mode exposition linéaire, la relation entre la ligne de temps d'exposition maximale et le VTS se compose de deux coefficients (C0, C1) MaxTimeLine = C0*vts – La valeur spécifique du coefficient C1 est détaillée dans la feuille de données |
| CISHdrTimeRegSumFac | En mode d'exposition HDR, la somme des durées d'exposition maximales de plusieurs cadres * et VTS se compose de deux coefficients (C0, C1) MaxTimeLineSum = C0vts – C1 La valeur spécifique du coefficient est détaillée dans la fiche technique |
| CISTimeRegMin | La valeur minimale permise pour la ligne de temps d'exposition du capteur (valeur d'enregistrement) en mode d'exposition linéaire/HDR est entière |
| CISTimeRegOdevité | Parité de temps d'exposition du capteur en mode d'exposition linéaire/HDR, constituée de deux coefficients (C0, C1) Ligne = C0*x+C1 - Aucune limite de parité : C0=1 C1=0- Ligne fixe impair : C0=2 C1=1 - Ligne fixe pair : C0=2 C1=0 - rangée fixe entière multiple de N : C0=N C1=0 |
| CISTimeRegUnEqualEn | Mode HDR Le capteur ne limite pas la ligne de temps d'exposition de chaque image (S/M/L) de façon inégale- Le mode HDR du capteur En=0 permet d'égaler la ligne de temps d'exposition de chaque image; - Le mode HDR du capteur En=1 ne permet pas d'égale ligne de temps d'exposition pour chaque image |
| CISTimeRegMax | Mode d'exposition HDR : La valeur maximale admissible de la ligne de temps d'exposition du capteur (valeur d'enregistrement), qui est entière. - Ce paramètre se compose de 3 éléments, les 2 premiers éléments sont valides à l'image HDR2, représentant la ligne de temps d'exposition maximale correspondant respectivement aux cadres courts et longs; Les trois éléments sont valides à l'image HDR3, représentant les lignes de temps d'exposition maximale correspondant aux cadres courts, moyens et longs. - En général, le capteur n'a pas de limite sur la ligne de temps d'exposition maximale de chaque image en mode HDR, auquel cas ce paramètre peut être rempli avec 0**, ce qui signifie que le capteur n'a pas de limite sur la ligne de temps d'exposition maximale. Lorsque la valeur n'est pas 0, la ligne de temps d'exposition maximale pour chaque image est soumise à ce paramètre. En prenant IMX307 comme exemple, le capteur a une limite de 222 lignes pour la ligne d'exposition maximale pour les cadres courts, et aucune limite pour les cadres longs. Par conséquent, ce paramètre peut être rempli dans : [222 0] |

<!-- source: EN PDF p65; unit 508 -->

###### 1.2.6.6 CISHdrSet {#1266---cishdrset}

<!-- source: EN PDF p65; unit 509 -->

Description

<!-- source: EN PDF p65; unit 510 -->

Paramètres de réglage pertinents pour le mode HDR

<!-- source: EN PDF p65; unit 511 -->

Membres

<!-- source: EN PDF p65; unit 512 -->

| Nom du membre | Descriptif |
| --- | --- |
| Activer | Mode HDR activé, = 0 mode HDR n'est pas supporté; =1 supporte le mode HDR activé. |
| Support_mode | HDR utilise quatre types de modes de trame. MODE_2_LINE/MODE_3_LINE, MODE_2_FRAME/MODE_3_FRAME |
| Line_mode | Le Line_mode utilisé par HDR ne prend actuellement en charge que les modes DCG et STAGGER. NOTE: DOL EST ÉQUIVALANT AU STAGGER, ET EST ÉCRIT UNIFORMEMENT EN MODÈLE DE STAGGER |

<!-- source: EN PDF p65; unit 513 -->

###### 1.2.6.7 CDIMcgSet {#1267---cisdcgset}

<!-- source: EN PDF p65; unit 514 -->

Description

<!-- source: EN PDF p65; unit 515 -->

La fonction double gain de conversion définit les modules de paramètres, y compris les modes linéaires et HDR. Ce module est utilisé pour contrôler la commutation DCG, et nécessite un capteur pour supporter la configuration de commutation de mode DCG. Si la fonction DCG du capteur est commutée en interne, le module doit être désactivé.

<!-- source: EN PDF p65; unit 516 -->

Membres

<!-- source: EN PDF p65; unit 517 -->

| Nom du membre | Descriptif |
| --- | --- |
| Support_en | Indique s'il faut prendre en charge la fonction de gain de conversion double, =1 est valide lorsque le paramètre module est valide, =0 indique que la fonction de gain de conversion double n'est pas prise en charge. |
| dcg_optype | Mode de commutation de la fonction de gain de conversion double, divisé en RK_AIQ_OP_MODE_AUTO et RK_AIQ_OP_MODE_MANUAL. AUTO: Commutation LCG/HCG selon le seuil MANUEL: Pas de commutation automatique, une valeur fixe, sous réserve de dcgmode_init. |
| dcgmode_init | La valeur initiale du mode gain de conversion double pour chaque cadre. |
| dcg_ratio | Valeur du gain de conversion |
| sync_switch | Synchroniser le commutateur de basculement (valable en mode HDR seulement). =1, chaque cadre commute synchronement le mode de gain de conversion double, sous réserve du long cadre; =0, chaque cadre est hors de la synchronisation Switch Gain de conversion double |
| gain_ctrl | En fonction du gain d'exposition, passer à Double gain de conversion. lcg2hcg_th: LCG à seuil HCG hcg2lcg_th: HCG à seuil LCG |

<!-- source: EN PDF p65; unit 518 -->

Précautions

<!-- source: EN PDF p66; unit 519 -->

Ce module est utilisé pour contrôler la commutation de DCG, exigeant que le capteur supporte la configuration de la commutation de mode DCG. Si la fonction DCG du capteur est commutée en interne, le module doit être désactivé.

<!-- source: EN PDF p66; unit 520 -->

Lorsque le capteur utilise le mode HDR-DCG, la courte image d'exposition est fixée comme LCG et la longue image d'exposition est fixée comme HCG. Par conséquent, la dcg_optype doit être réglée à MANUEL, dcgmode_init = [0 1 0] à 2 images et dcgmode_init = [0 0 1] à 3 images.

<!-- source: EN PDF p66; unit 521 -->

Si le capteur ne supporte pas la fonction de gain de conversion double, le dcg_ratio doit être réglé à 1.

<!-- source: EN PDF p66; unit 522 -->

###### 1.2.6.8 CISExpMise à jour {#1268---cisexpupdate}

<!-- source: EN PDF p66; unit 523 -->

Description

<!-- source: EN PDF p66; unit 524 -->

Le paramètre module de l'effet d'exposition, généralement connu à partir de la fiche technique du capteur. Étant donné que le nombre effectif d'expositions de certains capteurs en mode normal et en mode HDR est différent, ce module doit être rempli séparément selon le mode.

<!-- source: EN PDF p66; unit 525 -->

Membres

<!-- source: EN PDF p66; unit 526 -->

| Nom du membre | Descriptif |
| --- | --- |
| time_update | Nombre de cadres efficaces pour l'exposition au capteur |
| gain_update | capteur: gain d'exposition, cadres efficaces |
| dcg_update | Double mode gain de conversion cadre actif |

<!-- source: EN PDF p66; unit 527 -->

Précautions

<!-- source: EN PDF p66; unit 528 -->

La valeur du module doit être basée sur la fiche de données donnée par l'usine de capteurs et ne peut pas être réglée arbitrairement. Si la valeur de ce module est incorrecte, elle peut provoquer un scintillement lors du réglage de l'exposition.

<!-- source: EN PDF p66; unit 529 -->

La fiche de données du capteur général décrit le temps d'exposition et le nombre de cadres en fonction du gain. Si le temps d'exposition et le gain sont écrits à l'image n, et l'image n+2 prend effet, alors time_delay = 2, gain_delay = 2, et ainsi de suite.

<!-- source: EN PDF p66; unit 530 -->

Le temps d'exposition et le nombre de cadres efficaces de certains capteurs sont différents, si les paramètres du module sont erronés, cela peut faire que le temps d'exposition et l'effet de gain d'exposition sont hors de synchronisation pendant le processus de réglage de l'exposition, ce qui entraîne un clignotement.

<!-- source: EN PDF p66; unit 531 -->

###### 1.2.6.9 FPMI de la CEI {#1269---cisminfps}

<!-- source: EN PDF p66; unit 532 -->

Description

<!-- source: EN PDF p66; unit 533 -->

Permettre une vitesse minimale de l'image, pour le mode réduction automatique de l'image, limite la vitesse minimale de l'image afin d'éviter que la vitesse de l'image ne soit trop faible dans les environnements à faible luminosité, ce qui a pour effet de nuire gravement à l'effet.

<!-- source: EN PDF p66; unit 534 -->

###### 1.2.6.10 CISFlip {#12610---cisflip}

<!-- source: EN PDF p66; unit 535 -->

Description

<!-- source: EN PDF p66; unit 536 -->

Contrôle d'orientation de l'image de sortie du capteur.

<!-- source: EN PDF p67; unit 537 -->

bit 0, qui est le bit de contrôle du miroir

<!-- source: EN PDF p67; unit 538 -->

bit 1, retournez le bit de contrôle

<!-- source: EN PDF p67; unit 539 -->

##### 1.2.7 4.1.2.5 paramètre moduleinfo {#127---4125-moduleinfo-parameter}

<!-- source: EN PDF p67; unit 540 -->

Description

<!-- source: EN PDF p67; unit 541 -->

Paramètres d'information du module, généralement obtenus à partir de la fiche technique du module.

<!-- source: EN PDF p67; unit 542 -->

Membres

<!-- source: EN PDF p67; unit 543 -->

| Nom du membre | Descriptif |
| --- | --- |
| Numéro | La taille relative de l'ouverture de la lentille du module, sans débogage, dépend de la lentille |
| EFL | La longueur focale de la lentille du module, sans débogage, dépend de la lentille. |
| LentilleTavg | Transmittance des lentilles, pas de débogage nécessaire, lié à la lentille |
| IRCutTavg | Transmittance IRCut, pas de débogage nécessaire, dépendant de la lentille |

<!-- source: EN PDF p67; unit 544 -->

Précautions

<!-- source: EN PDF p67; unit 545 -->

Cette partie du paramètre est actuellement invalide

<!-- source: EN PDF p67; unit 546 -->

#### 1.3 4.1.3 Étapes de débogage {#13---413-debugging-steps}

<!-- source: EN PDF p67; unit 547 -->

Le débogage du module AEC comprend principalement le débogage de la valeur cible AE, le débogage du chemin de décomposition de l'exposition AE, le débogage du poids AE, le débogage de la vitesse de convergence AE, etc. Avant le débogage de l'ISP, il est nécessaire de confirmer si le pilote du capteur fonctionne normalement et si les paramètres d'exposition liés au CIS sont correctement définis pour éviter des réglages d'exposition incorrects.

<!-- source: EN PDF p67; unit 548 -->

Avant de déboger l'AEC, vous devez également vous assurer que les modules suivants sont étalonnés et fonctionnellement corrects : BLC, AWB, LSC, CCM, modules gamma peuvent utiliser les courbes gamma par défaut.

<!-- source: EN PDF p67; unit 549 -->

###### 1.3.5.1 Étape 1. Paramètres d'exposition du capteur {#1301---step-1-sensor-exposure-parameter-setting}

<!-- source: EN PDF p67; unit 550 -->

Comme décrit à la section 4.1.2, avant le débogage formel, il est nécessaire d'assurer la justesse des paramètres SensorInfo pour éviter les problèmes tels que les mauvais réglages d'exposition ou le flickering. Les paramètres de ce module proviennent de la fiche de données originale du capteur, qui nécessite une attention particulière du personnel de débogage et des auteurs responsables du pilote. Après avoir complété les paramètres du module, vous pouvez activer le débogage de la fonction de test synchrone du module AE ci-dessus SyncTest pour tester. La fonction SyncTest peut vérifier si le temps d'exposition et le gain d'exposition du capteur, et le nombre de cadres efficaces de commutation de DCG sont corrects en fixant cycliquement des groupes N de différentes valeurs d'exposition, et peuvent également être utilisés pour tester la linéarité de l'exposition, afin de confirmer si la formule de conversion de valeur du registre et les paramètres connexes du temps d'exposition et du gain d'exposition sont corrects.

<!-- source: EN PDF p67; unit 551 -->

Si les paramètres ont été confirmés avant l'étalonnage, cette étape peut être ignorée.

<!-- source: EN PDF p68; unit 552 -->

###### 1.3.2.2 Étape 2.Établir le paramètre AE Weight {#1302---step-2set-the-ae-weight-parameter}

<!-- source: EN PDF p68; unit 553 -->

Le module de statistiques de mesure d'AEC peut compter les informations histographiques ainsi que les informations de luminance de bloc. En divisant l'écran en blocs NXN à intervalles égaux, chaque bloc reçoit un poids correspondant. Le poids peut être augmenté pour la zone d'intérêt, de sorte que le poids sera différent selon les exigences de la demande. En général, pour les scénarios d'utilisation de la CIB, le sujet intéressé est généralement situé au centre de la scène, il est recommandé d'augmenter le poids de la zone centrale et de diminuer le poids de la zone environnante pour mettre en évidence la zone centrale; Pour les scénarios d'utilisation de la CVR, le sujet d'intérêt est généralement situé dans les zones médiane et inférieure de la scène (zone routière), et il est recommandé d'augmenter le poids des régions médiane et inférieure et de diminuer le poids de la zone supérieure (zone bleue).

<!-- source: EN PDF p68; unit 554 -->

![Figure originale EN PDF 68](/docs/rockchip-isp30-tuning/assets/en-p068-X550.webp)

Transcrire l'exemple original de AecGridWight (15×15) (225 valeurs).

```xml
<AecGridWeight index="1" type="double" size="[15 15]">
  [0 1 1 1 1 1 1 1 1 1 1 1 1 1 0
   1 2 2 2 2 2 2 2 2 2 2 2 2 2 1
   1 2 5 5 5 5 5 5 5 5 5 5 5 2 1
   1 2 5 8 8 8 8 8 8 8 8 8 5 2 1
   1 2 5 8 10 10 10 10 10 10 10 8 5 2 1
   1 2 5 8 10 13 13 13 13 13 10 8 5 2 1
   1 2 5 8 10 13 15 15 15 13 10 8 5 2 1
   1 2 5 8 10 13 15 15 15 13 10 8 5 2 1
   1 2 5 8 10 13 15 15 15 13 10 8 5 2 1
   1 2 5 8 10 13 13 13 13 13 10 8 5 2 1
   1 2 5 8 10 10 10 10 10 10 10 8 5 2 1
   1 2 5 8 8 8 8 8 8 8 8 8 5 2 1
   1 2 5 5 5 5 5 5 5 5 5 5 5 2 1
   1 2 2 2 2 2 2 2 2 2 2 2 2 2 1
   0 1 1 1 1 1 1 1 1 1 1 1 1 1 0]
</AecGridWeight>
```

<!-- source: EN PDF p68; unit 555 -->

Figure 4-5 Paramètres de poids de la CAE

<!-- source: EN PDF p68; unit 556 -->

Il est à noter que certains modèles de matériel de puce supportent plus de statistiques de luminosité de bloc. Afin de faciliter le débogage, le poids de 15X15 est uniformément défini dans le fichier de débogage, et le poids est élargi en fonction du nombre de blocs dans l'algorithme.

<!-- source: EN PDF p68; unit 557 -->

###### 1.3.3.3 Étape 3.Établir les paramètres de décomposition de l'exposition à l'AE {#1303---step-3set-ae-exposure-decomposition-parameters}

<!-- source: EN PDF p68; unit 558 -->

L'exposition calculée par le module de contrôle de l'algorithme AE doit être décomposée en composant de temps d'exposition du capteur, en composant de gain d'exposition du capteur, en composant de gain numérique ISP et en composant d'ouverture, et chaque composant est réglé sur le module correspondant pour réaliser conjointement le réglage de l'exposition afin d'obtenir l'image de luminosité souhaitée. L'opération de décomposition est complétée par les paramètres du module AecRoute, et les descriptions des paramètres sont décrites à la section 4.1.2. Différents scénarios d'application doivent définir différents AecRoutes : pour les scènes diurnes, il est généralement nécessaire de limiter le temps d'exposition et de prioriser le gain pour éviter les frottages provoqués par une exposition excessive; Pour les scènes nocturnes, il est généralement nécessaire de prioriser l'ajustement du temps d'exposition et ensuite d'ajuster le gain d'exposition afin d'améliorer le rapport signal-bruit de l'image et d'améliorer la luminosité la nuit.

<!-- source: EN PDF p68; unit 559 -->

###### 1.3.0.4 Étape 4.Déterminez la valeur de luminosité de la cible AE {#1304---step-4set-the-ae-target-brightness-value}

<!-- source: EN PDF p68; unit 560 -->

Le mode d'exposition linéaire recommande d'activer la fonction de luminosité de la cible dynamique pour répondre aux besoins des différentes scènes de luminosité. Le réglage de la luminosité cible du mode linéaire implique DySetpoint, ToleranceIn/ToléranceOut, BackLightCtrl, OverExpCtrl paramètres, etc., et la description de chaque paramètre est détaillée dans la section 4.1.2. Il est nécessaire d'être adapté pour les scènes statiques intérieures, et il n'y a pas de surexposition à grande échelle. L'environnement passe de la lumière à l'obscurité, et la luminosité peut se transformer trop facilement.

<!-- source: EN PDF p69; unit 561 -->

<!-- source: EN PDF p69; unit 562 -->

Selon le mode d'exposition et le mode StrategyMode, les étapes de débogage de la valeur de luminance cible sont également différentes. Selon le mode de rapport d'exposition et le mode StrategyMode, ajuster le paramètre de luminosité cible au module de paramètre de débogage du cadre correspondant. Les paramètres de luminosité cible longue image impliquent LSetPoint et TargetLLLuma, qui représentent respectivement la luminosité cible globale et la luminosité cible zone sombre. Le paramètre de luminosité cible du cadre moyen implique MSetPoint, qui représente la luminosité cible globale du cadre moyen; La luminosité cible courte implique SSetPoint et TargetHLLuma, qui représentent respectivement la luminosité cible globale du cadre court et la luminosité cible de la zone de mise en évidence. La description de chaque paramètre est décrite dans la section 4.1.2.

<!-- source: EN PDF p69; unit 563 -->

###### 1.3.0.5 Étape 5.Convergence AE et vitesse de réponse {#1305---step-5set-ae-convergence-and-response-speed}

<!-- source: EN PDF p69; unit 564 -->

Le réglage de la convergence et de la vitesse de réponse de l'AE affecte la vitesse de réponse à l'exposition, la vitesse de convergence et la douceur du processus de réglage. Les paramètres impliqués dans cette étape comprennent AecRunInterval, AecSpeed, AecDelayFrmNum, et la description de chaque paramètre est décrite dans la section 4.1.2. Dans les scènes statiques intérieures, les lumières peuvent être allumées et éteintes pour détecter la vitesse de convergence lorsque la lumière change fortement. Une convergence plus rapide peut provoquer des transitions ou des dépassements sans lissage lorsque la luminosité change lentement, de sorte que des compromis sont nécessaires.

<!-- source: EN PDF p69; unit 565 -->

### 2. 4.2 NR & SHARP {#2---42-nr--sharp}

<!-- source: EN PDF p69; unit 566 -->

Le module de dénising ISP se compose de 4 modules : Bayernr 2D, Bayernr 3D, YNR et CNR.

<!-- source: EN PDF p69; unit 567 -->

Le module d'affûtage ISP contient un module SHARP.

<!-- source: EN PDF p69; unit 568 -->

![Original EN PDF figure 69](/docs/rockchip-isp30-tuning/assets/en-p069-X556.webp)

<!-- source: EN PDF p69; unit 569 -->

Schéma de bloc du pipeline NR

<!-- source: EN PDF p69; unit 570 -->

Il est recommandé de procéder au débogage du bruit dans l'ordre du pipeline, et chaque débogage du module doit tenir compte de l'influence mutuelle et de l'effet global des effets précédents et suivants du module.

<!-- source: EN PDF p69; unit 571 -->

Lors du débogage du bruit, il faut considérer les effets de chaque étape afin de clarifier l'impact de chaque étape sur la dénomination.

<!-- source: EN PDF p69; unit 572 -->

Pour voir l'effet Bayernr2D, il faut comparer l'image originale non-ennoyée avec seulement l'effet Bayernr2D ouvert.

<!-- source: EN PDF p69; unit 573 -->

Si vous voulez voir l'effet YNARR, vous devez comparer la sortie Bayernr3D avec l'image qui n'a été que YNR mais SHARP désactivée.

<!-- source: EN PDF p69; unit 574 -->

Et ainsi de suite.

<!-- source: EN PDF p70; unit 575 -->

RV1106 diffère de RK3588 sur la ligne de canalisation de la manière suivante:

<!-- source: EN PDF p70; unit 576 -->

1: Avancer Bayer3dnr à avant Bayer2dnr.

<!-- source: EN PDF p70; unit 577 -->

2: Bayer3DNR's BayE3D Gain donne pour instruction à Bayer2DNR de fixer différentes forces de dénouement pour les zones mobiles et stationnaires.

<!-- source: EN PDF p70; unit 578 -->

3: Le module YNR, CNR, SHARP définira une intensité de dénie différente pour les zones de mouvement et stationnaires selon le module de gain local.

<!-- source: EN PDF p70; unit 579 -->

#### 2.1 4.2.1 Bayer2dnr {#21---421-bayer2dnr}

<!-- source: EN PDF p70; unit 580 -->

##### 2.1.1 4.2.1.1 Description de la caractéristique {#211---4211-feature-description}

<!-- source: EN PDF p70; unit 581 -->

Le module 2D de Bayernr est principalement un module pour la réduction du bruit spatial des données RAW. Le module déterminera s'il s'agit du mode HDR et convertira la force de dénouement pour réduire le bruit des cadres longs et courts de HDR en même temps.

<!-- source: EN PDF p70; unit 582 -->

Le processus d'étalonnage exige que la variance du bruit des données RAW soit étalonnée pour obtenir les données d'étalonnage correspondantes.

<!-- source: EN PDF p70; unit 583 -->

Sur la base des résultats de l'étalonnage du bruit, le module de désennoblissement établit un modèle de désennoblissement plus conforme aux caractéristiques du bruit.

<!-- source: EN PDF p70; unit 584 -->

Supporter deux types de paramètres d'étalonnage du bruit et de bruit pour un rapport signal/bruit élevé et un faible rapport signal/bruit respectivement.

<!-- source: EN PDF p70; unit 585 -->

Par exemple, le CIS qui prend en charge le gain de conversion double DCG, le gain de conversion élevé (HCG) pour le mode signal-bruit élevé et le gain de conversion faible (HCG) pour le mode signal-bruit faible.

<!-- source: EN PDF p70; unit 586 -->

![Original EN PDF figure 70](/docs/rockchip-isp30-tuning/assets/en-p070-X561.png)

<!-- source: EN PDF p70; unit 587 -->

Diagramme de bloc Bayernr2D

<!-- source: EN PDF p71; unit 588 -->

##### 2.1.2 4.2.1.2 Paramètres clés {#212---4212-key-parameters}

<!-- source: EN PDF p71; unit 589 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| activer | Paramètres de débogage | Paramètre fréquemment débogé |
| SNR_Mode | Paramètres de mode | Le mode DCG correspond au mode de rapport signal/bruit élevé et faible |
| Sensor_Mode | Paramètres de mode | mode capteur dcg |
| ISO | Paramètres de débogage | Paramètre fréquemment débogé |
| Lumatine | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |
| Sigma | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |
| gauss_guide | Paramètres de débogage | Paramètre fréquemment débogé |
| filter_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| les fils de fer ou de fer | Paramètres de débogage | Paramètres rarement débogés |
| Taux | Paramètres de débogage | Paramètre fréquemment débogé |
| Poids | Paramètres de débogage | Paramètre fréquemment débogé |
| pix_diff | Paramètres de débogage | Paramètres de débogage rares, non ouverts dans l'interface d'outil pour le moment, et ouverts dans le futur |
| diff_thld | Paramètres de débogage | Paramètres de débogage rares, non ouverts dans l'interface d'outil pour le moment, et ouverts dans le futur |

<!-- source: EN PDF p71; unit 590 -->

###### 2.1.2.1 activer: {#2121---enable}

<!-- source: EN PDF p71; unit 591 -->

Description

<!-- source: EN PDF p71; unit 592 -->

Différente luminosité de pixel correspond à différents points de courbe de sigma de bruit. Au total, 16 points.

<!-- source: EN PDF p72; unit 593 -->

###### 2.1.2.2   SNR_Mode {#2122---snr_mode}

<!-- source: EN PDF p72; unit 594 -->

Description

<!-- source: EN PDF p72; unit 595 -->

LCG et HCG correspondent à différents modes de bruit.

<!-- source: EN PDF p72; unit 596 -->

HSNR correspond au HCG, et LSNR correspond au mode LCG.

<!-- source: EN PDF p72; unit 597 -->

###### 2.1.2.3   Sensor_Mode {#2123---sensor_mode}

<!-- source: EN PDF p72; unit 598 -->

Description

<!-- source: EN PDF p72; unit 599 -->

Les modes HCG et LCG pris en charge par Sensor, si le mode DCG n'est pas pris en charge, les paramètres LCG sont utilisés par défaut.

<!-- source: EN PDF p72; unit 600 -->

###### 2.1.2.4 ISO {#2124---iso}

<!-- source: EN PDF p72; unit 601 -->

Description

<!-- source: EN PDF p72; unit 602 -->

Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge.

<!-- source: EN PDF p72; unit 603 -->

###### 2.1.2.5   filter_strength {#2125---filter_strength}

<!-- source: EN PDF p72; unit 604 -->

Description

<!-- source: EN PDF p72; unit 605 -->

Paramètres de force dénoisante. La plage de valeurs [0, 16], plus la valeur est grande, plus la force de dénigrement est grande.

<!-- source: EN PDF p72; unit 606 -->

###### 2.1.2.6   gauss_guide {#2126---gauss_guide}

<!-- source: EN PDF p72; unit 607 -->

Description

<!-- source: EN PDF p72; unit 608 -->

Indique si le guidage gaussien est activé. 1: Activer. 0: Désactive.

<!-- source: EN PDF p72; unit 609 -->

###### 2.1.2.7 Lumapoint/sigma {#2127---lumapointsigma}

<!-- source: EN PDF p72; unit 610 -->

Description

<!-- source: EN PDF p72; unit 611 -->

Données d'étalonnage, luminosité différente Pixel correspond à différents points de courbe SIGMA de bruit. Un total de 16 points.

<!-- source: EN PDF p72; unit 612 -->

LumaPoint correspond à la luminosité du pixel abscissa, plage de valeurs [0, 65535]

<!-- source: EN PDF p72; unit 613 -->

Sigma correspond à la courbe de valeur sonore, la plage de valeurs [0, 65535];

<!-- source: EN PDF p73; unit 614 -->

###### 2.1.2.8 Boutons de bord {#2128---edgesofts}

<!-- source: EN PDF p73; unit 615 -->

Description

<!-- source: EN PDF p73; unit 616 -->

Influe sur les poids de l'espace aérien. La plage de valeurs est [1, 16], et la valeur par défaut est 1.

<!-- source: EN PDF p73; unit 617 -->

###### 2.1.2.9 Rapport {#2129---ratio}

<!-- source: EN PDF p73; unit 618 -->

Description

<!-- source: EN PDF p73; unit 619 -->

Des poids de seuil souples. La plage de valeurs est [0, 1.0]. Plus la valeur est faible, plus la force de dénouement est grande.

<!-- source: EN PDF p73; unit 620 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0,01.

<!-- source: EN PDF p73; unit 621 -->

###### 2.1.2.10 Poids {#21210---weight}

<!-- source: EN PDF p73; unit 622 -->

Description

<!-- source: EN PDF p73; unit 623 -->

Plus la valeur de sortie du filtre est élevée, plus la force de dénouement est grande.

<!-- source: EN PDF p73; unit 624 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0.5.

<!-- source: EN PDF p73; unit 625 -->

###### 2.1.2.11   pix_diff {#21211---pix_diff}

<!-- source: EN PDF p73; unit 626 -->

Description

<!-- source: EN PDF p73; unit 627 -->

Les paramètres ne sont pas souvent débogés, et ils ne sont pas ouverts dans l'interface de l'outil pour le moment, et seront ouverts dans le futur.

<!-- source: EN PDF p73; unit 628 -->

Un seuil de différence de pixel de la fenêtre 5x5 pour le filtrage bilatéral, avec une valeur par défaut de 0x3fff.

<!-- source: EN PDF p73; unit 629 -->

###### 2.1.2.12   diff_thld {#21212---diff_thld}

<!-- source: EN PDF p73; unit 630 -->

Description

<!-- source: EN PDF p73; unit 631 -->

Les paramètres ne sont pas souvent débogés, et ils ne sont pas ouverts dans l'interface de l'outil pour le moment, et seront ouverts dans le futur.

<!-- source: EN PDF p73; unit 632 -->

Le seuil de différence carrée pour le calcul des distances euclidiennes pour le filtrage bilatéral est de 0x3ff par défaut.

<!-- source: EN PDF p74; unit 633 -->

##### 2.1.3 4.2.1.3 Étapes de débogage {#213---4213-debugging-steps}

<!-- source: EN PDF p74; unit 634 -->

Pendant le débogage : Désactiver les modules tels que Bayernr3D, Ynr, CNR et Sharp.

<!-- source: EN PDF p74; unit 635 -->

Bayernr2D supprime le bruit à haute fréquence qui affecte les détails d'image et la morphologie du bruit. Lorsque la force est élevée, les particules de bruit deviennent de basse fréquence et les détails deviennent moins.

<!-- source: EN PDF p74; unit 636 -->

Régler la vitesse de baiernr2D pour équilibrer le bruit et la perte de détails.

<!-- source: EN PDF p74; unit 637 -->

À faible ISO, l'annulation globale du bruit est plus petite, le filter_strength est plus petit et le poids est plus petit.

<!-- source: EN PDF p74; unit 638 -->

En cas de haute ISO, il est recommandé d'augmenter progressivement l'intensité de façon appropriée, filter_strength est plus grand et le poids est plus grand.

<!-- source: EN PDF p74; unit 639 -->

#### 2.2 4.2.2 BayerTnr {#22---422-bayertnr}

<!-- source: EN PDF p74; unit 640 -->

##### 2.2.1 4.2.2.1 Description fonctionnelle {#221---4221-functional-description}

<!-- source: EN PDF p74; unit 641 -->

Ce module effectue des opérations de dénouement dans le domaine du temps et de dénigrement dans le domaine RAW.

<!-- source: EN PDF p74; unit 642 -->

Les données actuelles du cadre et du cadre IIR seront divisées en couches à basse fréquence et en couches à haute fréquence pour le traitement et la réduction du bruit.

<!-- source: EN PDF p74; unit 643 -->

Les données de réglage pour ce module nécessitent les mêmes données d'étalonnage que pour le module Bayernr 2D.

<!-- source: EN PDF p74; unit 644 -->

Sur la base des résultats de l'étalonnage du bruit, le module de désennoblissement établit un modèle de désennoblissement plus conforme aux caractéristiques du bruit.

<!-- source: EN PDF p74; unit 645 -->

Supporter deux étalonnages du bruit et des paramètres de bruit pour les SNR élevés et faibles, respectivement.

<!-- source: EN PDF p74; unit 646 -->

Par exemple, un CIS qui prend en charge le mode gain de conversion double (DCG), un gain de conversion élevé (HCG) correspond à un mode de rapport signal-bruit élevé, et un gain de conversion faible (HCG) correspond à un mode de rapport signal-bruit faible.

<!-- source: EN PDF p74; unit 647 -->

![D'origine EN PDF figure 74](/docs/rockchip-isp30-tuning/assets/en-p074-X586.png)

<!-- source: EN PDF p74; unit 648 -->

Schéma fonctionnel de bayernr3d

<!-- source: EN PDF p75; unit 649 -->

##### 2.2.2 4.2.2.2 Paramètres clés {#222---4222-key-parameters}

<!-- source: EN PDF p75; unit 650 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Activer | Paramètres de débogage | Paramètre fréquemment débogé |
| SNR_Mode | Paramètres de mode | Le mode DCG correspond au mode de rapport signal/bruit élevé et faible |
| sensor_Mode | Paramètres de mode | mode capteur dcg |
| iso | Paramètres de débogage | Paramètre fréquemment débogé |
| Pouces | Paramètres de débogage | Paramètres rarement débogés |
| lo_enable | Paramètres de débogage | Paramètre fréquemment débogé |
| hi_enable | Paramètres de débogage | Paramètre fréquemment débogé |
| lo_med_en、lo_gsbay_en、 lo_gslum_en | Paramètres de débogage | Paramètres rarement débogés |
| hi_med_en、hi_gslum_en | Paramètres de débogage | Paramètres rarement débogés |
| hi_wgt_comp | Paramètres de débogage | Paramètres rarement débogés |
| clipwgt | Paramètres de débogage | Paramètres rarement débogés |
| global_pk_en | Paramètres de débogage | Paramètres rarement débogés |
| global_pksq | Paramètres de débogage | Paramètres rarement débogés |
| hidif_th | Paramètres de débogage | Paramètres rarement débogés |
| lo_filter_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| hi_filter_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| softwgt | Paramètres de débogage | Paramètre fréquemment débogé |

<!-- source: EN PDF p76; unit 651 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| lumapoint/sigm | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |
| Lumapoint2 / lo_sigma | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |
| Lumapoint2 / hi_sigma | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |

<!-- source: EN PDF p76; unit 652 -->

###### 2.2.2.1 Activer : {#2221---enable}

<!-- source: EN PDF p76; unit 653 -->

Description

<!-- source: EN PDF p76; unit 654 -->

Le module Bayernr3d active bit, 0: off, 1: on.

<!-- source: EN PDF p76; unit 655 -->

###### 2.2.2.2   SNR_Mode {#2222---snr_mode}

<!-- source: EN PDF p76; unit 656 -->

Description

<!-- source: EN PDF p76; unit 657 -->

LCG et HCG correspondent à différents modes de bruit. HSNR correspond à HCG, et LSNR correspond au mode LCG.

<!-- source: EN PDF p76; unit 658 -->

###### 2.2.2.3   sensor_Mode {#2223---sensor_mode}

<!-- source: EN PDF p76; unit 659 -->

Description

<!-- source: EN PDF p76; unit 660 -->

Si le capteur ne supporte pas le mode DCG, le paramètre LCG est utilisé par défaut.

<!-- source: EN PDF p76; unit 661 -->

###### 2.2.2.4 ISO {#2224---iso}

<!-- source: EN PDF p76; unit 662 -->

Description

<!-- source: EN PDF p76; unit 663 -->

Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge.

<!-- source: EN PDF p76; unit 664 -->

###### 2.2.2.5 Pouces {#2225---thumbds}

<!-- source: EN PDF p76; unit 665 -->

Description

<!-- source: EN PDF p76; unit 666 -->

Rapport d'échantillonnage en aval. Pas de débogage nécessaire, la valeur par défaut est 8.

<!-- source: EN PDF p76; unit 667 -->

###### 2.2.2.6   lo_enable {#2226---lo_enable}

<!-- source: EN PDF p76; unit 668 -->

Description

<!-- source: EN PDF p76; unit 669 -->

Le mouvement basse fréquence détermine s'il est ouvert ou non, 1 s'ouvre, 0 se ferme. Il est activé par défaut.

<!-- source: EN PDF p77; unit 670 -->

###### 2.2.2.7   hi_enable {#2227---hi_enable}

<!-- source: EN PDF p77; unit 671 -->

Description

<!-- source: EN PDF p77; unit 672 -->

Jugement de mouvement haute fréquence s'il faut ouvrir, 1 ouvrir, 0 désactive. Il est activé par défaut.

<!-- source: EN PDF p77; unit 673 -->

###### 2.2.2.8   lo_med_en、lo_gsbay_en、lo_gslum_en {#2228---lo_med_enlo_gsbay_enlo_gslum_en}

<!-- source: EN PDF p77; unit 674 -->

Description

<!-- source: EN PDF p77; unit 675 -->

Interrupteur interne de sous-module basse fréquence, 1 marche, 0 marche. Il est activé par défaut.

<!-- source: EN PDF p77; unit 676 -->

###### 2.2.2.9   hi_med_en、hi_gslum_en {#2229---hi_med_enhi_gslum_en}

<!-- source: EN PDF p77; unit 677 -->

Description

<!-- source: EN PDF p77; unit 678 -->

Interrupteur interne de sous-module haute fréquence, 1 marche, 0 marche. Il est activé par défaut.

<!-- source: EN PDF p77; unit 679 -->

###### 2.2.2.10   hi_wgt_comp {#22210---hi_wgt_comp}

<!-- source: EN PDF p77; unit 680 -->

Description

<!-- source: EN PDF p77; unit 681 -->

La valeur du coefficient proportionnel de la compensation du poids de superposition n'est utile que lorsque la haute fréquence est activée;

<!-- source: EN PDF p77; unit 682 -->

La valeur par défaut est 0,16 et la plage de valeurs est [0,0, 1,0].

<!-- source: EN PDF p77; unit 683 -->

###### 2.2.2.11 clipwgt {#22211---clipwgt}

<!-- source: EN PDF p77; unit 684 -->

Description

<!-- source: EN PDF p77; unit 685 -->

La valeur limite de poids de l'image superposée.

<!-- source: EN PDF p77; unit 686 -->

La valeur par défaut est 0,03215, et la plage de valeurs est 0,0, 1.0.

<!-- source: EN PDF p77; unit 687 -->

###### 2.2.2.12   global_pk_en {#22212---global_pk_en}

<!-- source: EN PDF p77; unit 688 -->

Description

<!-- source: EN PDF p77; unit 689 -->

Indique s'il faut utiliser PK global pour le dénouement du domaine temporel, 1 est utilisé, 0 n'est pas utilisé.

<!-- source: EN PDF p77; unit 690 -->

Actuellement, seulement 0.

<!-- source: EN PDF p77; unit 691 -->

###### 2.2.2.13   global_pksq {#22213---global_pksq}

<!-- source: EN PDF p77; unit 692 -->

Description

<!-- source: EN PDF p77; unit 693 -->

La valeur carrée du pk global, qui est utilisé lorsque le global_pk_en est 1.

<!-- source: EN PDF p77; unit 694 -->

La valeur par défaut est 1024, et la plage de valeurs est [0, 268435455].

<!-- source: EN PDF p78; unit 695 -->

###### 2.2.2.14   hidif_th {#22214---hidif_th}

<!-- source: EN PDF p78; unit 696 -->

Description

<!-- source: EN PDF p78; unit 697 -->

Seuil de différence de fréquence élevée.

<!-- source: EN PDF p78; unit 698 -->

La valeur par défaut est 32767 et la plage de valeurs est 0, 65535.

<!-- source: EN PDF p78; unit 699 -->

###### 2.2.2.15   lo_filter_strength {#22215---lo_filter_strength}

<!-- source: EN PDF p78; unit 700 -->

Description

<!-- source: EN PDF p78; unit 701 -->

L'exercice à haute fréquence détermine la force. En fin de compte, il affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine du temps.

<!-- source: EN PDF p78; unit 702 -->

La valeur par défaut est 1, et la plage de valeurs est [0,0, 16,0].

<!-- source: EN PDF p78; unit 703 -->

###### 2.2.2.16   hi_filter_strength {#22216---hi_filter_strength}

<!-- source: EN PDF p78; unit 704 -->

Description

<!-- source: EN PDF p78; unit 705 -->

L'exercice à haute fréquence détermine la force. En fin de compte, il affecte Hi Sigma, qui à son tour affecte l'intensité de dénigrement dans le domaine du temps.

<!-- source: EN PDF p78; unit 706 -->

La valeur par défaut est 1, et la plage de valeurs est [0,0, 16,0].

<!-- source: EN PDF p78; unit 707 -->

###### 2.2.2.17 softwgt {#22217---softwgt}

<!-- source: EN PDF p78; unit 708 -->

Description

<!-- source: EN PDF p78; unit 709 -->

Des poids de seuil souples. Plus la valeur est élevée, plus le bruit est retenu.

<!-- source: EN PDF p78; unit 710 -->

La plage de valeurs est de 0.0 1.0, et la valeur par défaut est 0.

<!-- source: EN PDF p78; unit 711 -->

###### 2.2.2.18 lumapoint/sigma {#22218---lumapoint--sigma}

<!-- source: EN PDF p78; unit 712 -->

Description

<!-- source: EN PDF p78; unit 713 -->

La valeur de la courbe de bruit correspondant à la luminosité différente des pixels. Un total de 16 points.

<!-- source: EN PDF p78; unit 714 -->

LumaPoint correspond à la luminosité des pixels, avec une plage de valeur de [0, 65535];

<!-- source: EN PDF p78; unit 715 -->

La sigma correspond à la valeur de la courbe de bruit dans la plage [0, 65535].

<!-- source: EN PDF p78; unit 716 -->

###### 2.2.2.19 lumapoint2 / lo_sigma {#22219---lumapoint2--lo_sigma}

<!-- source: EN PDF p78; unit 717 -->

Description

<!-- source: EN PDF p78; unit 718 -->

La valeur de la courbe de bruit correspondant à la luminosité différente des pixels. Un total de 16 points.

<!-- source: EN PDF p78; unit 719 -->

lumapoint2 correspond à la luminosité du pixel, et la plage de valeurs est [0, 65535];

<!-- source: EN PDF p78; unit 720 -->

lo_sigma correspond à la valeur de la courbe de bruit, et la plage de valeurs est [0, 65535].

<!-- source: EN PDF p79; unit 721 -->

###### 2.2.2.20 lumapoint2 / hi_sigma {#22220---lumapoint2--hi_sigma}

<!-- source: EN PDF p79; unit 722 -->

Description

<!-- source: EN PDF p79; unit 723 -->

La valeur de la courbe de bruit correspondant à la luminosité différente des pixels. Un total de 16 points.

<!-- source: EN PDF p79; unit 724 -->

lumapoint2 correspond à la luminosité du pixel, et la plage de valeurs est [0, 65535];

<!-- source: EN PDF p79; unit 725 -->

hi_sigma correspond à la valeur de la courbe de bruit, et la plage de valeurs est [0, 65535].

<!-- source: EN PDF p79; unit 726 -->

##### 2.2.3 4.2.2.3 Étapes de débogage {#223---4223-debugging-steps}

<!-- source: EN PDF p79; unit 727 -->

Fermez les modules bayernr2d, yrr, cnr, pointus

<!-- source: EN PDF p79; unit 728 -->

Régler les paramètres filter_strength, lo_clipwgt, hi_clipwgt pour équilibrer les niveaux de dénouement et de dénouement.

<!-- source: EN PDF p79; unit 729 -->

La dénomination normale des superpositions multi-cadres dans le temps n'affecte pas le profil sonore.

<!-- source: EN PDF p79; unit 730 -->

Cependant, après la superposition de plusieurs cadres, il y a aussi un traitement à seuil mou dans Bayernr3D, donc il affectera le profil sonore.

<!-- source: EN PDF p79; unit 731 -->

Plus le traitement des seuils mous est fort, plus la fréquence des particules sonores est faible.

<!-- source: EN PDF p79; unit 732 -->

##### 2.2.4 4.2.2.3 Étapes de débogage {#224---4223-debugging-steps}

<!-- source: EN PDF p79; unit 733 -->

Lors du débogage : bayernr3d ouvert, fermer les modules yrr, cnr, pointu et autres.

<!-- source: EN PDF p79; unit 734 -->

Bayernr2D supprime le bruit à haute fréquence, qui affecte les détails d'image et la morphologie du bruit. Lorsque la force est élevée, les particules de bruit deviennent de basse fréquence et les détails deviennent moins.

<!-- source: EN PDF p79; unit 735 -->

Régler la dynamique de bayernr2D pour équilibrer le bruit et la perte de détails.

<!-- source: EN PDF p79; unit 736 -->

À faible ISO, la force de dénouement globale est plus faible, le filter_strength est plus petit et le poids est plus faible.

<!-- source: EN PDF p79; unit 737 -->

En cas de haute ISO, il est recommandé d'augmenter l'intensité de façon appropriée et progressive, de la taille de filter_strength et du poids plus important.

<!-- source: EN PDF p79; unit 738 -->

Selon la valeur GAIN de la zone de mouvement, le tableau de cartographie du gain_adj est ajusté pour augmenter l'intensité de dénigrement de la zone de mouvement.

<!-- source: EN PDF p79; unit 739 -->

#### 2.3 4.2.3 YNR {#23---423-ynr}

<!-- source: EN PDF p79; unit 740 -->

##### 2.3.1 4.2.3.1 Description de l ' élément {#231---4231-feature-description}

<!-- source: EN PDF p79; unit 741 -->

Le module effectue le dénouement et d'autres traitements des signaux de luminosité d'image sur le domaine YUV. Le module utilisera l'image de l'échantillonnage précédent et l'image de l'image de l'image actuelle pour effectuer le dénouement bilatéral, le dénouement de seuil mou, le filtrage des bords et d'autres traitements.

<!-- source: EN PDF p79; unit 742 -->

YNR utilisera la taille du bruit local enregistrée par le module GAIN pour déniser différentes zones de la locale.

<!-- source: EN PDF p80; unit 743 -->

YNR mettra également en place différents efforts de dénigrement dans la direction radiale avec le centre de l'image comme origine pour résoudre le bruit d'angle correspondant au LSC.

<!-- source: EN PDF p80; unit 744 -->

Sur la base des résultats de l'étalonnage du bruit, le module de désennoblissement établit un modèle de désennoblissement plus conforme aux caractéristiques du bruit.

<!-- source: EN PDF p80; unit 745 -->

Supporter deux types de paramètres d'étalonnage du bruit et de bruit pour un rapport signal/bruit élevé et un faible rapport signal/bruit respectivement.

<!-- source: EN PDF p80; unit 746 -->

Par exemple, le CIS qui prend en charge le gain de conversion double DCG, le gain de conversion élevé (HCG) pour le mode signal-bruit élevé et le gain de conversion faible (HCG) pour le mode signal-bruit faible.

<!-- source: EN PDF p80; unit 747 -->

![Original EN PDF figure 80](/docs/rockchip-isp30-tuning/assets/en-p080-X629.png)

<!-- source: EN PDF p80; unit 748 -->

Voir fig. 4-2-3-1 Schéma de bloc fonctionnel YNNR

#### 4.2.3.2 Principaux paramètres {#4232-key-parameters}

<!-- source: EN PDF p81; unit 749 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Activer | Paramètres de débogage | Paramètre fréquemment débogé |
| SNR_Mode | Paramètres de mode | Le mode DCG correspond au mode de rapport signal/bruit élevé et faible |
| Sensor_Mode | Paramètres de mode | mode capteur dcg |
| iso | Paramètres de débogage | Paramètre fréquemment débogé |
| ynr_bft3x3_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| ynr_lbft5x5_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| ynr_lgft3x3_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| ynr_flt1x1_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| ynr_sft5x5_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| ynr_global_gain_alpha | Paramètres de débogage | Paramètres rarement débogés |
| ynr_global_gain | Paramètres de débogage | Paramètres rarement débogés |
| ynr_adjust_thres | Paramètres de débogage | Paramètre fréquemment débogé |
| ynr_adjust_scale | Paramètres de débogage | Paramètre fréquemment débogé |
| rnr_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| low_bf | Paramètres de débogage | Paramètre fréquemment débogé |
| low_thred_adj | Paramètres de débogage | Paramètre fréquemment débogé |
| low_peak_supress | Paramètres de débogage | Paramètre fréquemment débogé |
| low_edge_adj_thresh | Paramètres de débogage | Paramètre fréquemment débogé |

<!-- source: EN PDF p82; unit 750 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| low_lbf_weight_thresh | Paramètres de débogage | Paramètre fréquemment débogé |
| low_center_weight | Paramètres de débogage | Paramètre fréquemment débogé |
| low_dist_adj | Paramètres de débogage | Paramètre fréquemment débogé |
| low_weight | Paramètres de débogage | Paramètre fréquemment débogé |
| low_filt_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| low_bi_weight | Paramètres de débogage | Paramètre fréquemment débogé |
| base_filter_weight | Paramètres de débogage | Paramètres rarement débogés |
| high_thred_adj | Paramètres de débogage | Paramètre fréquemment débogé |
| high_weight | Paramètres de débogage | Paramètre fréquemment débogé |
| high_direction_weight | Paramètres de débogage | Paramètres rarement débogés |
| hi_min_adj | Paramètres de débogage | Paramètre fréquemment débogé |
| hi_edge_thed | Paramètres de débogage | Paramètre fréquemment débogé |
| sigma_curve | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |
| ynr_ci | Données d'étalonnage | L'outil d'étalonnage génère un paramètre |

<!-- source: EN PDF p82; unit 751 -->

###### 2.3.1.1 Activer : {#2311---enable}

<!-- source: EN PDF p82; unit 752 -->

Description

<!-- source: EN PDF p82; unit 753 -->

Le module ynr permet l'interrupteur, 1: module allumé, 0: module éteint.

<!-- source: EN PDF p83; unit 754 -->

###### 2.3.1.2   SNR_Mode {#2312---snr_mode}

<!-- source: EN PDF p83; unit 755 -->

Description

<!-- source: EN PDF p83; unit 756 -->

LCG et HCG correspondent à différents modes de bruit.

<!-- source: EN PDF p83; unit 757 -->

HSNR correspond au HCG, et LSNR correspond au mode LCG.

<!-- source: EN PDF p83; unit 758 -->

###### 2.3.1.3   Sensor_Mode {#2313---sensor_mode}

<!-- source: EN PDF p83; unit 759 -->

Description

<!-- source: EN PDF p83; unit 760 -->

Les modes HCG et LCG pris en charge par Sensor, si le mode DCG n'est pas pris en charge, les paramètres LCG sont utilisés par défaut.

<!-- source: EN PDF p83; unit 761 -->

###### 2.3.1.4 ISO {#2314---iso}

<!-- source: EN PDF p83; unit 762 -->

Description

<!-- source: EN PDF p83; unit 763 -->

Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge.

<!-- source: EN PDF p83; unit 764 -->

###### 2.3.1.5   ynr_bft3x3_bypass,ynr_lbft5x5_bypass,ynr_lgft3x3_bypass,ynr_flt1x1_bypass， ynr_sft5x5_bypass {#2315---ynr_bft3x3_bypassynr_lbft5x5_bypassynr_lgft3x3_bypassynr_flt1x1_bypass-ynr_sft5x5_bypass}

<!-- source: EN PDF p83; unit 765 -->

Description

<!-- source: EN PDF p83; unit 766 -->

Le module est une fonction de contournement sous-module. 0: Fonction activée. 1: Perturbation de fonction.

<!-- source: EN PDF p83; unit 767 -->

En général, tous les sous-modules sont activés et ces valeurs sont fixées à 0.

<!-- source: EN PDF p83; unit 768 -->

###### 2.3.1.6   ynr_global_gain_alpha/ynr_global_gain {#2316---ynr_global_gain_alphaynr_global_gain}

<!-- source: EN PDF p83; unit 769 -->

Description

<!-- source: EN PDF p83; unit 770 -->

Ynr déniant le mode local et la configuration de force interpolée du mode global.

<!-- source: EN PDF p83; unit 771 -->

Généralement, la valeur par défaut est utilisée, aucune configuration, et tous utilisent la méthode de gain local.

<!-- source: EN PDF p83; unit 772 -->

Formule: Gain = (global_gain_alphaglobal_gain+(8-global_gain_alpha)local_gain)&gt;&gt;3

<!-- source: EN PDF p83; unit 773 -->

Global gain alpha prend la plage de valeurs [0.0 1.0], et la valeur par défaut est 0.

<!-- source: EN PDF p83; unit 774 -->

Le gain global prend la plage de valeur [0,0 64,0]. Valeur par défaut 1.

<!-- source: EN PDF p84; unit 775 -->

###### 2.3.1.7   ynr_adjust_thresh /ynr_adjust_scale {#2317---ynr_adjust_thresh-ynr_adjust_scale}

<!-- source: EN PDF p84; unit 776 -->

Description

<!-- source: EN PDF p84; unit 777 -->

Contrôle de la force de Denoise pour le bruit supérieur au seuil ynr_adjust_thresh.

<!-- source: EN PDF p84; unit 778 -->

La conception est sur le point de penser que le bruit dans la zone mobile est relativement important et fixe un seuil approprié pour augmenter l'intensité de dénouement du YYR dans la zone mobile.

<!-- source: EN PDF p84; unit 779 -->

ynr_adjust_thresh, la plage de valeurs est [0.0, 1.0], et la valeur par défaut est 1.

<!-- source: EN PDF p84; unit 780 -->

ynr_adjust_scale, la plage de valeurs est [0, 16.0], et la valeur par défaut est 1.

<!-- source: EN PDF p84; unit 781 -->

###### 2.3.1.8   rnr_strength {#2318---rnr_strength}

<!-- source: EN PDF p84; unit 782 -->

Description

<!-- source: EN PDF p84; unit 783 -->

Au centre de l'image, différentes forces de dénouement sont placées dans la direction du rayon r du cercle.

<!-- source: EN PDF p84; unit 784 -->

Il est principalement configuré pour le bruit de LSC.

<!-- source: EN PDF p84; unit 785 -->

La plage de valeurs est [0, 16.0], et la valeur par défaut est 1.

<!-- source: EN PDF p84; unit 786 -->

###### 2.3.1.9   low_bf {#2319---low_bf}

<!-- source: EN PDF p84; unit 787 -->

Description

<!-- source: EN PDF p84; unit 788 -->

Paramètres bilatéraux de force de filtrage.

<!-- source: EN PDF p84; unit 789 -->

La première ligne est la force de filtrage bilatérale 3x3, plus la valeur est grande, plus la dénouement est forte.

<!-- source: EN PDF p84; unit 790 -->

La plage de valeurs est [0.01, 32], et la valeur par défaut est 1.

<!-- source: EN PDF p84; unit 791 -->

La deuxième ligne est la force de filtrage bilatérale 5x5 du cadre précédent, plus la valeur est grande, plus la dénouement est forte.

<!-- source: EN PDF p84; unit 792 -->

La plage de valeurs est [0.01, 32], et la valeur par défaut est 1.

<!-- source: EN PDF p84; unit 793 -->

###### 2.3.1.10   low_thred_adj {#23110---low_thred_adj}

<!-- source: EN PDF p84; unit 794 -->

Description

<!-- source: EN PDF p84; unit 795 -->

Plus la valeur du seuil mou à basse fréquence est élevée, plus la force de réduction du bruit à basse fréquence est importante.

<!-- source: EN PDF p84; unit 796 -->

La plage de valeurs est [0, 31], et la valeur par défaut est 0.5.

<!-- source: EN PDF p85; unit 797 -->

###### 2.3.1.11   low_peak_supress {#23111---low_peak_supress}

<!-- source: EN PDF p85; unit 798 -->

Description

<!-- source: EN PDF p85; unit 799 -->

Contrôle la force avec laquelle le bruit isolé est éliminé, plus la valeur est faible, plus la force de dénouement est grande.

<!-- source: EN PDF p85; unit 800 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0.5.

<!-- source: EN PDF p85; unit 801 -->

###### 2.3.1.12   low_edge_adj_thresh {#23112---low_edge_adj_thresh}

<!-- source: EN PDF p85; unit 802 -->

Description

<!-- source: EN PDF p85; unit 803 -->

Le seuil du facteur de réglage pour la détection des bords de la petite parcelle, qui est utilisé pour limiter la valeur maximale que peut prendre le facteur de réglage.

<!-- source: EN PDF p85; unit 804 -->

Plus la valeur est petite, plus la force de désossage est grande et plus l'image est floue. La plage de valeurs [0, 1023] entier, valeur par défaut 7.

<!-- source: EN PDF p85; unit 805 -->

###### 2.3.1.13   low_lbf_weight_thresh {#23113---low_lbf_weight_thresh}

<!-- source: EN PDF p85; unit 806 -->

Description

<!-- source: EN PDF p85; unit 807 -->

Le poids utilisé pour limiter le filtrage bilatéral 5x5, plus la valeur est élevée, plus la réduction du bruit à basse fréquence est faible.

<!-- source: EN PDF p85; unit 808 -->

La plage de valeurs est [0.0, 1.0]. La valeur par défaut est 0,25.

<!-- source: EN PDF p85; unit 809 -->

###### 2.3.1.14   low_center_weight {#23114---low_center_weight}

<!-- source: EN PDF p85; unit 810 -->

Description

<!-- source: EN PDF p85; unit 811 -->

Le poids du point central pendant le filtrage bilatéral 5x5, plus la valeur est faible, plus la réduction du bruit est forte.

<!-- source: EN PDF p85; unit 812 -->

La plage de valeurs est [0,1], et la valeur par défaut est 0.5.

<!-- source: EN PDF p85; unit 813 -->

###### 2.3.1.15   low_dist_adj {#23115---low_dist_adj}

<!-- source: EN PDF p85; unit 814 -->

Description

<!-- source: EN PDF p85; unit 815 -->

Facteur de réglage du poids de la distance de filtre bilatérale. Plus la valeur est faible, plus le dénouement est fort.

<!-- source: EN PDF p85; unit 816 -->

La plage de valeurs est [0, 1270], et la valeur par défaut est 8.0.

<!-- source: EN PDF p86; unit 817 -->

###### 2.3.1.16   low_weight {#23116---low_weight}

<!-- source: EN PDF p86; unit 818 -->

Description

<!-- source: EN PDF p86; unit 819 -->

Le poids du résultat de dénigrement à basse fréquence, plus la valeur est grande, plus la force de réduction du bruit à basse fréquence est élevée.

<!-- source: EN PDF p86; unit 820 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0.5.

<!-- source: EN PDF p86; unit 821 -->

###### 2.3.1.17   low_filt_strength {#23117---low_filt_strength}

<!-- source: EN PDF p86; unit 822 -->

Description

<!-- source: EN PDF p86; unit 823 -->

La première ligne effectue le filtrage gaussien sur le graphique d'origine avec le poids du noyau filtrant.

<!-- source: EN PDF p86; unit 824 -->

La plage de valeurs est [0,1.0], et la valeur par défaut est 0,7.

<!-- source: EN PDF p86; unit 825 -->

La deuxième ligne effectue les poids du noyau filtrant du filtrage gaussien sur les résultats du filtrage bilatéral.

<!-- source: EN PDF p86; unit 826 -->

La plage de valeurs est [0,1.0], et la valeur par défaut est 0,85.

<!-- source: EN PDF p86; unit 827 -->

###### 2.3.1.18   low_bi_weight {#23118---low_bi_weight}

<!-- source: EN PDF p86; unit 828 -->

Description

<!-- source: EN PDF p86; unit 829 -->

Le premier poids de filtre bilatéral utilisé dans le traitement des seuils souples, plus la valeur est élevée, plus la réduction du bruit est importante.

<!-- source: EN PDF p86; unit 830 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0.3.

<!-- source: EN PDF p86; unit 831 -->

###### 2.3.1.19   base_filter_weight {#23119---base_filter_weight}

<!-- source: EN PDF p86; unit 832 -->

Description

<!-- source: EN PDF p86; unit 833 -->

Le coefficient du filtre directionnel. Les réglages ne sont généralement pas nécessaires.

<!-- source: EN PDF p86; unit 834 -->

###### 2.3.1.20   high_thred_adj {#23120---high_thred_adj}

<!-- source: EN PDF p86; unit 835 -->

Description

<!-- source: EN PDF p86; unit 836 -->

Plus la valeur est élevée, plus l'intensité de la réduction du bruit à haute fréquence est élevée.

<!-- source: EN PDF p86; unit 837 -->

La plage de valeurs est 0, 31.0, et la valeur par défaut est 1.0.

<!-- source: EN PDF p87; unit 838 -->

###### 2.3.1.21   high_weight {#23121---high_weight}

<!-- source: EN PDF p87; unit 839 -->

Description

<!-- source: EN PDF p87; unit 840 -->

poids de dénuisage haute fréquence, noter que cette valeur représente la proportion des composants haute fréquence retenus,

<!-- source: EN PDF p87; unit 841 -->

Plus la valeur est basse, plus la réduction du bruit est forte. La valeur par défaut est 0,78.

<!-- source: EN PDF p87; unit 842 -->

###### 2.3.1.22   high_direction_weight {#23122---high_direction_weight}

<!-- source: EN PDF p87; unit 843 -->

Description

<!-- source: EN PDF p87; unit 844 -->

Les poids dans chaque direction sont fixés, plus la valeur dans une certaine direction est élevée, Indique que la réduction du bruit est plus forte dans cette direction.

<!-- source: EN PDF p87; unit 845 -->

<!-- source: EN PDF p87; unit 846 -->

###### 2.3.1.23   hi_min_adj {#23123---hi_min_adj}

<!-- source: EN PDF p87; unit 847 -->

Description

<!-- source: EN PDF p87; unit 848 -->

Le rapport de toutes les valeurs de variance moins la plus petite valeur de variance, plus la valeur est grande, plus les bords sont aiguisés.

<!-- source: EN PDF p87; unit 849 -->

La plage de valeurs est 0,0, 1,0, et la valeur par défaut est 0,9

<!-- source: EN PDF p87; unit 850 -->

###### 2.3.1.24   hi_edge_thed {#23124---hi_edge_thed}

<!-- source: EN PDF p87; unit 851 -->

Description

<!-- source: EN PDF p87; unit 852 -->

Plus le seuil est faible, plus la réduction du bruit à haute fréquence est importante.

<!-- source: EN PDF p87; unit 853 -->

Un entier dans la plage de 0, 255, avec la valeur par défaut de 100.

<!-- source: EN PDF p87; unit 854 -->

###### 2.3.1.25   sigma_curve {#23125---sigma_curve}

<!-- source: EN PDF p87; unit 855 -->

Description

<!-- source: EN PDF p87; unit 856 -->

Courbe de sigma sonore.

<!-- source: EN PDF p88; unit 857 -->

###### 2.3.1.26   ynr_ci {#23126---ynr_ci}

<!-- source: EN PDF p88; unit 858 -->

Description

<!-- source: EN PDF p88; unit 859 -->

Influencer le facteur d'impact du sigma sonore. Plus la valeur est élevée, plus le sigma sonore est grand et plus le bruit est fort.

<!-- source: EN PDF p88; unit 860 -->

La première ligne affecte la sigma de basse fréquence.

<!-- source: EN PDF p88; unit 861 -->

La deuxième ligne affecte la sigma à haute fréquence.

<!-- source: EN PDF p88; unit 862 -->

###### 2.3.1.27   hi_center_weight {#23127---hi_center_weight}

<!-- source: EN PDF p88; unit 863 -->

Description

<!-- source: EN PDF p88; unit 864 -->

Plus le poids du centre de haute fréquence est élevé, plus la réduction du bruit est faible.

<!-- source: EN PDF p88; unit 865 -->

La plage de valeurs est [0, 1], et la valeur par défaut est 0,8.

<!-- source: EN PDF p88; unit 866 -->

##### 2.3.2 4.2.3.3 Étapes de débogage {#232---4233-debugging-steps}

<!-- source: EN PDF p88; unit 867 -->

Fermez le module SHARP.

<!-- source: EN PDF p88; unit 868 -->

Régler les paramètres de dénigrement de basse fréquence tels que Lob, Lothred Adi, Lowitt, Lobivet, etc.,

<!-- source: EN PDF p88; unit 869 -->

Régler les paramètres de dénigrement haute fréquence tels que Hewitt et Hesley Adi,

<!-- source: EN PDF p88; unit 870 -->

Réglez An_Strent pour régler l'intensité sonore des coins.

<!-- source: EN PDF p88; unit 871 -->

Réglez Ian Adjast Sresh et Ian Adjast Skelle pour régler le bruit dans la zone de déplacement.

<!-- source: EN PDF p88; unit 872 -->

Niveaux globalement équilibrés de réduction du bruit et de perte de détails. Plus l'intensité de dénouement est élevée, plus le bruit devient faible.

<!-- source: EN PDF p88; unit 873 -->

#### 2.4 4.2.4 RNC {#24---424-cnr}

<!-- source: EN PDF p88; unit 874 -->

##### 2.4.1 4.2.4.1 Description de la caractéristique {#241---4241-feature-description}

<!-- source: EN PDF p88; unit 875 -->

Ce module est principalement axé sur la réduction du bruit de couleur pour les données UV. Il est proche de l'algorithme du module UVNR de RK ISP2X.

<!-- source: EN PDF p88; unit 876 -->

L'image est principalement sous-échantillonnée à différentes échelles, et finalement rehaussée à l'échelle de l'image originale.

<!-- source: EN PDF p88; unit 877 -->

Le filtre médian est effectué sur l'échantillonnage ascendant de chaque échelle, puis les données UV sont filtrées à double face, et le bruit de couleur du bord est traité en référence au gradient de y, et enfin la sortie est interpolée avec l'image non néonisée.

<!-- source: EN PDF p88; unit 878 -->

Supporter les paramètres d'affûtage pour un rapport signal/bruit élevé et un rapport signal/bruit faible respectivement.

<!-- source: EN PDF p89; unit 879 -->

Par exemple, un CIS qui prend en charge le mode gain de conversion double (DCG), un gain de conversion élevé (HCG) correspond à un mode de rapport signal-bruit élevé, et un gain de conversion faible (HCG) correspond à un mode de rapport signal-bruit faible.

<!-- source: EN PDF p89; unit 880 -->

![D'origine EN PDF figure 89](/docs/rockchip-isp30-tuning/assets/en-p089-X680.png)

<!-- source: EN PDF p89; unit 881 -->

Voir fig. 4-2-3-1 Schéma de bloc fonctionnel du RNC

<!-- source: EN PDF p90; unit 882 -->

##### 2.4.2 4.2.4.2 Paramètres clés {#242---4242-key-parameters}

<!-- source: EN PDF p90; unit 883 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Activer | Paramètres de débogage | Paramètre fréquemment débogé |
| SNR_Mode | Paramètres de mode | Le mode DCG correspond au mode de rapport signal/bruit élevé et faible |
| Sensor_Mode | Paramètres de mode | mode capteur dcg |
| iso | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| lf_bypass | Paramètres de débogage | Paramètres de débogage peu fréquents, commutateur de module interne |
| global_gain | Paramètres de débogage | Paramètres rarement débogés |
| global_gain_alpha | Paramètres de débogage | Paramètres rarement débogés |
| global_gain_scale | Paramètres de débogage | Paramètres rarement débogés |
| gain_adj_strength_ratio | Paramètres de débogage | Paramètre fréquemment débogé |
| color_sat_adj | Paramètres de débogage | Paramètre fréquemment débogé |
| color_sat_adj_alpha | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_spikes_reducion_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_denoise_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_color_sat | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_denoise_alpha | Paramètres de débogage | Paramètre fréquemment débogé |
| hf_bf_wgt_clip | Paramètres de débogage | Paramètre fréquemment débogé |

<!-- source: EN PDF p91; unit 884 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| thumb_spikes_reducion_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| thumb_denoise_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| thumb_color_sat | Paramètres de débogage | Paramètre fréquemment débogé |
| lf_denoise_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| lf_color_sat | Paramètres de débogage | Paramètre fréquemment débogé |
| lf_denoise_alpha | Paramètres de débogage | Paramètre fréquemment débogé |
| kernel_5x5 | Paramètres de débogage | Paramètres rarement débogés |

<!-- source: EN PDF p91; unit 885 -->

###### 2.4.2.1 Activer {#2421---enable}

<!-- source: EN PDF p91; unit 886 -->

Description

<!-- source: EN PDF p91; unit 887 -->

Le commutateur du module est activé. 1: Module ouvert, 0: Module désactivé.

<!-- source: EN PDF p91; unit 888 -->

###### 2.4.2.2   SNR_Mode {#2422---snr_mode}

<!-- source: EN PDF p91; unit 889 -->

Description

<!-- source: EN PDF p91; unit 890 -->

LCG et HCG correspondent à différents modes de bruit. HSNR correspond à HCG, et LSNR correspond à LCG.

<!-- source: EN PDF p91; unit 891 -->

###### 2.4.2.3   Sensor_Mode {#2423---sensor_mode}

<!-- source: EN PDF p91; unit 892 -->

Description

<!-- source: EN PDF p91; unit 893 -->

Les modes HCG et LCG pris en charge par Sensor, si le mode DCG n'est pas pris en charge, les paramètres LCG sont utilisés par défaut.

<!-- source: EN PDF p92; unit 894 -->

###### 2.4.2.4 ISO {#2424---iso}

<!-- source: EN PDF p92; unit 895 -->

Description

<!-- source: EN PDF p92; unit 896 -->

Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge.

<!-- source: EN PDF p92; unit 897 -->

###### 2.4.2.5   hf_bypass {#2425---hf_bypass}

<!-- source: EN PDF p92; unit 898 -->

Description

<!-- source: EN PDF p92; unit 899 -->

Paramétrage de réduction du bruit à haute fréquence. 0: Pas de contournement, 1: contournement.

<!-- source: EN PDF p92; unit 900 -->

###### 2.4.2.6   lf_bypass {#2426---lf_bypass}

<!-- source: EN PDF p92; unit 901 -->

Description

<!-- source: EN PDF p92; unit 902 -->

Brouillage de réduction du bruit à basse fréquence.0:Pas de contournement, 1:parpasse.

<!-- source: EN PDF p92; unit 903 -->

###### 2.4.2.7   global_gain/global_gain_alpha {#2427---global_gainglobal_gain_alpha}

<!-- source: EN PDF p92; unit 904 -->

Description

<!-- source: EN PDF p92; unit 905 -->

La configuration de résistance d'interpolation en mode local et en mode global est dénouée par le CNR.

<!-- source: EN PDF p92; unit 906 -->

En général, la valeur par défaut est utilisée et la méthode de gain local est utilisée sans configuration.

<!-- source: EN PDF p92; unit 907 -->

Formule: Gain=(global_gain_alphaglobal_gain+(8-global_gain_alpha)local_gain)&gt;&gt;3

<!-- source: EN PDF p92; unit 908 -->

La plage de valeur du gain global alpha est [0,0 1.0], et la valeur par défaut est 0.

<!-- source: EN PDF p92; unit 909 -->

La plage de valeurs du gain global est de 0,0 à 64.0, et la valeur par défaut est 1.

<!-- source: EN PDF p92; unit 910 -->

###### 2.4.2.8   local_gain_scale {#2428---local_gain_scale}

<!-- source: EN PDF p92; unit 911 -->

Description

<!-- source: EN PDF p92; unit 912 -->

Pour amplifier la force de dénuisage du CNR, la valeur par défaut est généralement utilisée et il n'est pas facile de l'ajuster.

<!-- source: EN PDF p92; unit 913 -->

La plage de valeurs est de 0, 128, et la valeur par défaut est 1.

<!-- source: EN PDF p93; unit 914 -->

###### 2.4.2.9   gain_adj_strength_ratio {#2429---gain_adj_strength_ratio}

<!-- source: EN PDF p93; unit 915 -->

Description

<!-- source: EN PDF p93; unit 916 -->

Régler l'intensité du filtre en fonction de la valeur de gain locale. Plus la valeur est faible, plus le bruit est fort.

<!-- source: EN PDF p93; unit 917 -->

La plage de valeurs est [1, 255], la valeur par défaut est 255.

<!-- source: EN PDF p93; unit 918 -->

###### 2.4.2.10   color_sat_adj {#24210---color_sat_adj}

<!-- source: EN PDF p93; unit 919 -->

Description

<!-- source: EN PDF p93; unit 920 -->

Le rapport UV du filtrage bilatéral basé sur le réglage du gradient, 1~255. Plus la valeur est faible, plus la suppression du bruit de couleur est élevée.

<!-- source: EN PDF p93; unit 921 -->

Valeurs valides : [1, 255]. La valeur par défaut est 40.

<!-- source: EN PDF p93; unit 922 -->

###### 2.4.2.11   color_sat_adj_alpha {#24211---color_sat_adj_alpha}

<!-- source: EN PDF p93; unit 923 -->

Description

<!-- source: EN PDF p93; unit 924 -->

color_sat_adj Rapport ajusté. Plus la valeur est élevée, plus la suppression du bruit de couleur est importante.

<!-- source: EN PDF p93; unit 925 -->

La plage de valeurs est 0, 1.0. La valeur par défaut est 0.8.

<!-- source: EN PDF p93; unit 926 -->

###### 2.4.2.12   hf_spikes_reducion_strength {#24212---hf_spikes_reducion_strength}

<!-- source: EN PDF p93; unit 927 -->

Description

<!-- source: EN PDF p93; unit 928 -->

Intensité médiane du filtre à haute fréquence. Plus la valeur est élevée, plus le filtrage médian est fort.

<!-- source: EN PDF p93; unit 929 -->

La plage de valeurs est 0, 1.0. La valeur par défaut est 0.5.

<!-- source: EN PDF p93; unit 930 -->

###### 2.4.2.13   hf_denoise_strength {#24213---hf_denoise_strength}

<!-- source: EN PDF p93; unit 931 -->

Description

<!-- source: EN PDF p93; unit 932 -->

Intensité du filtre bilatéral à haute fréquence. Plus la valeur est élevée, plus la couleur est enlevée.

<!-- source: EN PDF p93; unit 933 -->

La plage de valeurs est [1, 1023]. La valeur par défaut est 10.

<!-- source: EN PDF p94; unit 934 -->

###### 2.4.2.14   hf_color_sat {#24214---hf_color_sat}

<!-- source: EN PDF p94; unit 935 -->

Description

<!-- source: EN PDF p94; unit 936 -->

Facteur d'échelle UV pour le filtrage bilatéral à haute fréquence. Plus la valeur est faible, plus la saturation en couleur diminue.

<!-- source: EN PDF p94; unit 937 -->

La plage de valeurs est de 0,0, 7,9. La valeur par défaut est 1,5.

<!-- source: EN PDF p94; unit 938 -->

###### 2.4.2.15   hf_denoise_alpha {#24215---hf_denoise_alpha}

<!-- source: EN PDF p94; unit 939 -->

Description

<!-- source: EN PDF p94; unit 940 -->

Le poids du point central du filtre bilatéral haute fréquence.

<!-- source: EN PDF p94; unit 941 -->

Valeurs valides : 0.0, 1.0. La valeur par défaut est 0.

<!-- source: EN PDF p94; unit 942 -->

###### 2.4.2.16   hf_bf_wgt_clip {#24216---hf_bf_wgt_clip}

<!-- source: EN PDF p94; unit 943 -->

Description

<!-- source: EN PDF p94; unit 944 -->

Dénuement minimum à haute fréquence. Plus la valeur est élevée, plus la dénudation est forte.

<!-- source: EN PDF p94; unit 945 -->

La plage de valeurs est 0, 255. La valeur par défaut est 0.

<!-- source: EN PDF p94; unit 946 -->

###### 2.4.2.17   thumb_spikes_reducion_strength {#24217---thumb_spikes_reducion_strength}

<!-- source: EN PDF p94; unit 947 -->

Description

<!-- source: EN PDF p94; unit 948 -->

Intensité médiane du filtre de la vignette. Plus la valeur est élevée, plus le filtrage médian est fort.

<!-- source: EN PDF p94; unit 949 -->

Valeurs valides : 0.0, 1.0. La valeur par défaut est 0.5.

<!-- source: EN PDF p94; unit 950 -->

###### 2.4.2.18   thumb_denoise_strength {#24218---thumb_denoise_strength}

<!-- source: EN PDF p94; unit 951 -->

Description

<!-- source: EN PDF p94; unit 952 -->

Intensité du filtre bilatéral de la vignette. Plus la valeur est élevée, plus la couleur est enlevée.

<!-- source: EN PDF p94; unit 953 -->

La plage de valeurs est [1, 1023]. La valeur par défaut est 8.

<!-- source: EN PDF p95; unit 954 -->

###### 2.4.2.19   thumb_color_sat {#24219---thumb_color_sat}

<!-- source: EN PDF p95; unit 955 -->

Description

<!-- source: EN PDF p95; unit 956 -->

Le facteur d'échelle UV du filtrage double face de vignette, plus la saturation en couleur diminue.

<!-- source: EN PDF p95; unit 957 -->

La plage de valeurs est de 0,0, 7,9. La valeur par défaut est 4.

<!-- source: EN PDF p95; unit 958 -->

###### 2.4.2.20   lf_denoise_strength {#24220---lf_denoise_strength}

<!-- source: EN PDF p95; unit 959 -->

Description

<!-- source: EN PDF p95; unit 960 -->

Intensité de filtrage bilatérale basse fréquence. Plus la valeur est élevée, plus la couleur est enlevée.

<!-- source: EN PDF p95; unit 961 -->

La plage de valeurs est [1, 1023]. La valeur par défaut est 8.

<!-- source: EN PDF p95; unit 962 -->

###### 2.4.2.21   lf_color_sat {#24221---lf_color_sat}

<!-- source: EN PDF p95; unit 963 -->

Description

<!-- source: EN PDF p95; unit 964 -->

Le rapport UV du filtrage bilatéral à basse fréquence est dû à. Plus la valeur est faible, plus la saturation de couleur diminue.

<!-- source: EN PDF p95; unit 965 -->

La plage de valeurs est de 0,0, 7,9. La valeur par défaut est 4.

<!-- source: EN PDF p95; unit 966 -->

###### 2.4.2.22   lf_denoise_alpha {#24222---lf_denoise_alpha}

<!-- source: EN PDF p95; unit 967 -->

Description

<!-- source: EN PDF p95; unit 968 -->

Le poids du point central du filtre bilatéral à basse fréquence.

<!-- source: EN PDF p95; unit 969 -->

Valeurs valides : 0.0, 1.0. La valeur par défaut est 0.5.

<!-- source: EN PDF p95; unit 970 -->

###### 2.4.2.23   kernel_5x5 {#24223---kernel_5x5}

<!-- source: EN PDF p95; unit 971 -->

Description

<!-- source: EN PDF p95; unit 972 -->

5x5 noyau de filtre bilatéral.

<!-- source: EN PDF p96; unit 973 -->

##### 2.4.3 4.2.4.3 Étapes de débogage {#243---4243-debugging-steps}

<!-- source: EN PDF p96; unit 974 -->

Fermez le module SHARP.

<!-- source: EN PDF p96; unit 975 -->

Régler les paramètres tels que denoise_strength, denoise_alpha et color_sat de chaque couche.

<!-- source: EN PDF p96; unit 976 -->

Contrôler l'élimination du bruit de couleur haute et basse fréquence, en pesant pour des défauts tels que la coloration du chroma et la réduction de saturation.

<!-- source: EN PDF p96; unit 977 -->

#### 2.5 4.2.5 SHARP {#25---425-sharp}

<!-- source: EN PDF p96; unit 978 -->

##### 2.5.1 4.2.5.1 Description de la caractéristique {#251---4251-feature-description}

<!-- source: EN PDF p96; unit 979 -->

Le module Sharpen est utilisé pour améliorer la netteté de l'image, et l'algorithme est proche de celui de rk isp2x.

<!-- source: EN PDF p96; unit 980 -->

Il extrait principalement des données à haute fréquence, puis préfiltres, aiguise l'amélioration et la suppression du bruit, et superpose finalement la sortie avec l'interpolation de l'image originale non harpurée.

<!-- source: EN PDF p96; unit 981 -->

Prise en charge des paramètres d'affûtage pour les modes de bruit SNR élevés et faible respectivement.

<!-- source: EN PDF p96; unit 982 -->

Par exemple, un CIS qui prend en charge le mode gain de conversion double (DCG), un gain de conversion élevé (HCG) correspond à un mode de rapport signal-bruit élevé, et un gain de conversion faible (HCG) correspond à un mode de rapport signal-bruit faible.

<!-- source: EN PDF p96; unit 983 -->

![Original EN PDF figure 96](/docs/rockchip-isp30-tuning/assets/en-p096-X720.png)

<!-- source: EN PDF p96; unit 984 -->

Figure 4-2-5-1 Diagramme de blocs des fonctions du SHARP

<!-- source: EN PDF p97; unit 985 -->

##### 2.5.2 4.2.5.2 Principaux paramètres {#252---4252-key-parameters}

<!-- source: EN PDF p97; unit 986 -->

| Nom du paramètre | Type de paramètre | Brève description |
| --- | --- | --- |
| Activer | Paramètres de débogage | Paramètre fréquemment débogé |
| SNR_Mode | Paramètres de mode | Le mode DCG correspond au mode de rapport bruit/signal élevé et faible |
| Sensor_Mode | Paramètres de mode | mode capteur dcg |
| iso | Paramètres de débogage | Paramètre fréquemment débogé |
| pbf_gain | Paramètres de débogage | Paramètre fréquemment débogé |
| pbf_add | Paramètres de débogage | Paramètre fréquemment débogé |
| pbf_ratio | Paramètres de débogage | Paramètre fréquemment débogé |
| gaus_ratio | Paramètres de débogage | Paramètre fréquemment débogé |
| sharp_ratio | Paramètres de débogage | Paramètre fréquemment débogé |
| bf_gain | Paramètres de débogage | Paramètre fréquemment débogé |
| bf_add | Paramètres de débogage | Paramètre fréquemment débogé |
| luma_point / luma_sigma | Paramètres de débogage | Paramètre fréquemment débogé |
| luma_point / hf_clip | Paramètres de débogage | Paramètre fréquemment débogé |
| luma_point / local_sharp_strength | Paramètres de débogage | Paramètre fréquemment débogé |
| prefilter_coeff | Paramètres de débogage | Paramètre fréquemment débogé |
| GaussianFilter_coeff | Paramètres de débogage | Paramètre fréquemment débogé |
| hfBilateralFilter_coeff | Paramètres de débogage | Paramètre fréquemment débogé |

<!-- source: EN PDF p98; unit 987 -->

###### 2.5.2.1 Activer : {#2521---enable}

<!-- source: EN PDF p98; unit 988 -->

Description

<!-- source: EN PDF p98; unit 989 -->

Le module Sharp permet l'interrupteur.

<!-- source: EN PDF p98; unit 990 -->

1: Module ouvert, 0: Module désactivé.

<!-- source: EN PDF p98; unit 991 -->

###### 2.5.2.2   SNR_Mode {#2522---snr_mode}

<!-- source: EN PDF p98; unit 992 -->

Description

<!-- source: EN PDF p98; unit 993 -->

LCG et HCG correspondent à différents modes de bruit. HSNR correspond à HCG, et LSNR correspond à LCG.

<!-- source: EN PDF p98; unit 994 -->

###### 2.5.2.3   Sensor_Mode {#2523---sensor_mode}

<!-- source: EN PDF p98; unit 995 -->

Description

<!-- source: EN PDF p98; unit 996 -->

Les modes HCG et LCG pris en charge par Sensor, si le mode DCG n'est pas pris en charge, les paramètres LCG sont utilisés par défaut.

<!-- source: EN PDF p98; unit 997 -->

###### 2.5.2.4 ISO {#2524---iso}

<!-- source: EN PDF p98; unit 998 -->

Description

<!-- source: EN PDF p98; unit 999 -->

Différents rapports ISO, correspondant à différents paramètres de débogage. Actuellement, seuls 13 rapports sont pris en charge.

<!-- source: EN PDF p98; unit 1000 -->

###### 2.5.2.5   pbf_gain {#2525---pbf_gain}

<!-- source: EN PDF p98; unit 1001 -->

Description

<!-- source: EN PDF p98; unit 1002 -->

Le sigma préfiltré est multiplié par le rapport, plus la valeur est grande, plus le filtrage est fort, moins le bruit et moins le détail sont importants.

<!-- source: EN PDF p98; unit 1003 -->

La plage de valeurs est [0.0, 2.0] et la valeur par défaut est 1.0.

<!-- source: EN PDF p98; unit 1004 -->

###### 2.5.2.6   pbf_add {#2526---pbf_add}

<!-- source: EN PDF p98; unit 1005 -->

Description

<!-- source: EN PDF p98; unit 1006 -->

Le décalage de la superposition de sigma préfiltrée, plus la valeur est grande, plus le filtrage est fort, moins le bruit est élevé et moins les détails sont détaillés.

<!-- source: EN PDF p99; unit 1007 -->

La plage de valeurs est [0, 1023], et la valeur par défaut est 0.

<!-- source: EN PDF p99; unit 1008 -->

###### 2.5.2.7   pbf_ratio {#2527---pbf_ratio}

<!-- source: EN PDF p99; unit 1009 -->

Description

<!-- source: EN PDF p99; unit 1010 -->

Les poids de fusion préfiltre, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés.

<!-- source: EN PDF p99; unit 1011 -->

La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5.

<!-- source: EN PDF p99; unit 1012 -->

###### 2.5.2.8   gaus_ratio {#2528---gaus_ratio}

<!-- source: EN PDF p99; unit 1013 -->

Description

<!-- source: EN PDF p99; unit 1014 -->

L'image guidée du filtrage bilatéral haute fréquence est le résultat de la fusion du filtrage gaussien et de l'image originale.

<!-- source: EN PDF p99; unit 1015 -->

Plus la valeur est grande, plus le poids du filtre bilatéral gaussien est élevé.

<!-- source: EN PDF p99; unit 1016 -->

La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.

<!-- source: EN PDF p99; unit 1017 -->

###### 2.5.2.9   sharp_ratio {#2529---sharp_ratio}

<!-- source: EN PDF p99; unit 1018 -->

Description

<!-- source: EN PDF p99; unit 1019 -->

Aiguiser la force, plus la valeur est élevée, plus l'affûtage est fort.

<!-- source: EN PDF p99; unit 1020 -->

Plage de valeurs [0.0, 32], valeur par défaut 6.

<!-- source: EN PDF p99; unit 1021 -->

###### 2.5.2.10   bf_gain {#25210---bf_gain}

<!-- source: EN PDF p99; unit 1022 -->

Description

<!-- source: EN PDF p99; unit 1023 -->

La proportion de sigma de filtrage bilatéral haute fréquence s'est multipliée, plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés.

<!-- source: EN PDF p99; unit 1024 -->

La plage de valeurs est [0.0, 2.0] et la valeur par défaut est 1.0.

<!-- source: EN PDF p99; unit 1025 -->

###### 2.5.2.11   bf_add {#25211---bf_add}

<!-- source: EN PDF p99; unit 1026 -->

Description

<!-- source: EN PDF p99; unit 1027 -->

Découpe de la superposition de sigma de filtrage bilatéral haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés.

<!-- source: EN PDF p100; unit 1028 -->

La plage de valeurs est [0, 1023], et la valeur par défaut est 0.

<!-- source: EN PDF p100; unit 1029 -->

###### 2.5.2.12   bf_ratio {#25212---bf_ratio}

<!-- source: EN PDF p100; unit 1030 -->

Description

<!-- source: EN PDF p100; unit 1031 -->

Les poids de fusion de filtres bilatéraux à haute fréquence. Plus la valeur est grande, plus le filtrage est fort, plus le bruit est faible et moins les détails sont détaillés.

<!-- source: EN PDF p100; unit 1032 -->

La plage de valeurs est [0.0, 1.0], et la valeur par défaut est 0.5.

<!-- source: EN PDF p100; unit 1033 -->

###### 2.5.2.13   luma_point / luma_sigma {#25213---luma_point--luma_sigma}

<!-- source: EN PDF p100; unit 1034 -->

Description

<!-- source: EN PDF p100; unit 1035 -->

Différente luminosité de pixel correspond à différentes courbes SIGMA de bruit.

<!-- source: EN PDF p100; unit 1036 -->

luma_point est la valeur de luminosité de la courbe, la plage de valeurs [0, 1023].

<!-- source: EN PDF p100; unit 1037 -->

luma_sigma est la valeur d'intensité sonore, la plage de valeurs [0, 1023] .

<!-- source: EN PDF p100; unit 1038 -->

###### 2.5.2.14   luma_point / hf_clip {#25214---luma_point--hf_clip}

<!-- source: EN PDF p100; unit 1039 -->

Description

<!-- source: EN PDF p100; unit 1040 -->

Gamme de clips de valeurs haute fréquence de luminosité de pixel différents.

<!-- source: EN PDF p100; unit 1041 -->

Plus la valeur est élevée, plus la résistance maximale autorisée à l'affûtage est forte.

<!-- source: EN PDF p100; unit 1042 -->

La plage de valeurs est [0, 1023]. La valeur par défaut est 256.

<!-- source: EN PDF p100; unit 1043 -->

###### 2.5.2.15   luma_point / local_sharp_strength {#25215---luma_point--local_sharp_strength}

<!-- source: EN PDF p100; unit 1044 -->

Description

<!-- source: EN PDF p100; unit 1045 -->

Calculer la proportion de différentes luminosités de pixel, des poids de superposition haute fréquence.

<!-- source: EN PDF p100; unit 1046 -->

Plus la valeur est élevée, plus les hautes fréquences permettent de superposer et plus l'image est nette.

<!-- source: EN PDF p101; unit 1047 -->

###### 2.5.2.16   prefilter_coeff: {#25216---prefilter_coeff}

<!-- source: EN PDF p101; unit 1048 -->

Description

<!-- source: EN PDF p101; unit 1049 -->

Les opérateurs de préfiltre.

<!-- source: EN PDF p101; unit 1050 -->

###### 2.5.2.17   GaussianFilter_coeff {#25217---gaussianfilter_coeff}

<!-- source: EN PDF p101; unit 1051 -->

Description

<!-- source: EN PDF p101; unit 1052 -->

Les opérateurs de filtres gaussiens.

<!-- source: EN PDF p101; unit 1053 -->

###### 2.5.2.18   hfBilateralFilter_coeff {#25218---hfbilateralfilter_coeff}

<!-- source: EN PDF p101; unit 1054 -->

Description

<!-- source: EN PDF p101; unit 1055 -->

Opérateur de filtrage bilatéral haute fréquence.

<!-- source: EN PDF p101; unit 1056 -->

##### 2.5.3 4.2.5.3 Étapes de débogage {#253---4253-debugging-steps}

<!-- source: EN PDF p101; unit 1057 -->

Réglez sharp_ratio, local_sharp_strength, hf_clip, contrôlez l'intensité de l'amélioration des bords haute fréquence.

<!-- source: EN PDF p101; unit 1058 -->

Régler les paramètres de gaus_ratio, pbf_ratio, pbf_gain, pbf_add, bf_ratio, bf_gain, bf_add pour réduire le bruit causé par l'affûtage, et équilibrer le bruit et les détails d'affûtage.

<!-- source: EN PDF p101; unit 1059 -->

Le module Sharp peut améliorer les détails tout en supprimant le bruit, mais finalement il conduit inévitablement à une augmentation du bruit global.

<!-- source: EN PDF p101; unit 1060 -->

### 3. 4.3 MERGE {#3---43-merge}

<!-- source: EN PDF p101; unit 1061 -->

#### 3.1 4.3.1 Description de la caractéristique {#31---431-feature-description}

<!-- source: EN PDF p101; unit 1062 -->

Avec ce module, il est possible d'ajuster la proportion de cadres courts longs (médiums) utilisés lors du calcul. La proportion d'utilisation d'un cadre est déterminée par la combinaison du poids surexposition et du poids de mouvement du cadre, qui est une relation de produit, où le poids surexposition est déterminé par la courbe de surexposition et le poids de mouvement est déterminé par la courbe de mouvement.

<!-- source: EN PDF p101; unit 1063 -->

Pendant le processus de fusion, le cadre de référence peut être sélectionné comme cadre long ou cadre court, correspondant respectivement au mode frame long et au mode frame court.

<!-- source: EN PDF p102; unit 1064 -->

La courbe de surexposition est déterminée par deux paramètres, OECurve_smooth et OECurve_offset, en mode à deux cadres, si la surexposition est jugée entre le cadre long et le cadre court, et dans le mode à trois cadres, si la surexposition est jugée entre le cadre long et le cadre moyen.

<!-- source: EN PDF p102; unit 1065 -->

En mode frame long, il y a des courbes de mouvement de cadre et de cadre moyen (déterminées par les paramètres LM_smooth et LM_offset) et des courbes de mouvement de cadre et de cadre court (parametres MS_smooth et MS_offset), dans le mode à deux images, seules les courbes de mouvement de cadre et de cadre court prennent effet, et dans le mode frame court, la courbe est déterminée par les paramètres Coef, ms_thd0 et lm_thd0.

<!-- source: EN PDF p102; unit 1066 -->

![Original EN PDF figure 102](/docs/rockchip-isp30-tuning/assets/en-p102-X759.webp)

<!-- source: EN PDF p102; unit 1067 -->

Fusionner le diagramme de bloc

<!-- source: EN PDF p102; unit 1068 -->

#### 3.2 4.3.2 Paramètres clés {#32---432-key-parameters}

<!-- source: EN PDF p102; unit 1069 -->

##### 3.2.1 4.3.2.1 Frm de base {#321---4321-basefrm}

<!-- source: EN PDF p102; unit 1070 -->

Description

<!-- source: EN PDF p102; unit 1071 -->

Représente la sélection d'un cadre fictif pendant le processus de fusion.

<!-- source: EN PDF p102; unit 1072 -->

Membres

<!-- source: EN PDF p102; unit 1073 -->

| Nom du membre | Descriptif |
| --- | --- |
| BASEFRAME_LONG | Les cadres longs sont la base |
| BASEFRAME_SHORT | Les cadres courts sont la base |

<!-- source: EN PDF p102; unit 1074 -->

Précautions

<!-- source: EN PDF p102; unit 1075 -->

En utilisant BASEFRAME_LONG et BASEFRAME_SHORT, la luminosité est fondamentalement la même après fusion. Les principales différences sont de mieux en mieux en mode BASEFRAME_SHORT et de mieux en plus de bruit en mode BASEFRAME_LONG.

<!-- source: EN PDF p103; unit 1076 -->

Lorsque vous utilisez le mode BASEFRAME_LONG, les paramètres de LongFrmModeData prennent effet et lorsque vous utilisez le mode BASEFRAME_SHORT, les paramètres de ShortFrmModeData prennent effet.

<!-- source: EN PDF p103; unit 1077 -->

##### 3.2.2 4.3.2.2 Passé par la poste {#322---4322-bypassthr}

<!-- source: EN PDF p103; unit 1078 -->

Description

<!-- source: EN PDF p103; unit 1079 -->

Indique le seuil de contournement du module actuel, avec une plage de valeurs de [0,1]. Lorsque la différence de pourcentage entre la luminosité ambiante actuelle et la luminosité ambiante du cadre précédent est inférieure à ByPassThr, les paramètres de ce module ne sont pas mis à jour.

<!-- source: EN PDF p103; unit 1080 -->

Membres

<!-- source: EN PDF p103; unit 1081 -->

Précautions

<!-- source: EN PDF p103; unit 1082 -->

Lors du débogage avec l'outil, écrivez la valeur à 0, sinon le débogage peut être invalide.

<!-- source: EN PDF p103; unit 1083 -->

##### 3.2.3 4.3.2.3 Données de la longue frmMode {#323---4323-longfrmmodedata}

<!-- source: EN PDF p103; unit 1084 -->

Description

<!-- source: EN PDF p103; unit 1085 -->

En mode frame long, fusionner le paramètre.

<!-- source: EN PDF p103; unit 1086 -->

Membres

<!-- source: EN PDF p103; unit 1087 -->

| Nom du membre | Descriptif |
| --- | --- |
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |
| OECurve_damp | Le coefficient de lissage du changement de la courbe de surexposition est la proportion du paramètre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9. |
| MDCurveLM_damp | Le coefficient de lissage de la variation de la courbe de mouvement entre les cadres longs et les cadres moyens est la proportion du paramètre frame actuel, la plage de valeurs est [0,1], et la valeur par défaut est 0,9. En mode HDR x2, il ne prend pas effet |
| MDCurveMS_damp | Le coefficient de lissage du changement de courbe de mouvement entre le cadre moyen et le cadre court est la proportion du paramètre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9. |

<!-- source: EN PDF p103; unit 1088 -->

Précautions

<!-- source: EN PDF p103; unit 1089 -->

###### 3.2.3.1 4.3.2.3.1 Activer chaque Chn {#3231---43231-enableeachchn}

<!-- source: EN PDF p103; unit 1090 -->

Description

<!-- source: EN PDF p103; unit 1091 -->

Interrupteur de détection de surexposition à un canal. 0: Arrêt, 1: En marche.

<!-- source: EN PDF p103; unit 1092 -->

Membres

<!-- source: EN PDF p104; unit 1093 -->

Précautions

<!-- source: EN PDF p104; unit 1094 -->

Lorsqu'il y a une zone monochrome dans l'image qui est surexposée, ce qui entraîne la zone monochrome surexposition, il est recommandé de l'allumer lorsque le bruit est grand après la fusion.

<!-- source: EN PDF p104; unit 1095 -->

###### 3.2.3.2 4.3.2.3.2 OEECurve {#3232---43232-oecurve}

<!-- source: EN PDF p104; unit 1096 -->

Description

<!-- source: EN PDF p104; unit 1097 -->

En mode frame long, les paramètres de courbe surexposition.

<!-- source: EN PDF p104; unit 1098 -->

Membres

<!-- source: EN PDF p104; unit 1099 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Paramètre de courbe de surexposition |
| EnvLv_len | Longueur du tableau EnvLv |
| Lisse | La pente de la courbe de surexposition peut être comprise entre [0,1], avec une valeur par défaut de 0,4 et une précision de 0,01. |
| Smooth_len | Longueur de la matrice lisse |
| Décalage | La valeur offset de la courbe de surexposition varie de [108 280], la valeur par défaut est 210 et la précision est 0,1 |
| Offset_len | Longueur du tableau de compensation |

<!-- source: EN PDF p104; unit 1100 -->

Précautions

<!-- source: EN PDF p104; unit 1101 -->

###### 3.2.3.3 4.3.2.3.3 MDCurve {#3233---43233-mdcurve}

<!-- source: EN PDF p104; unit 1102 -->

Description

<!-- source: EN PDF p104; unit 1103 -->

En mode frame long, paramètres de courbe de mouvement.

<!-- source: EN PDF p104; unit 1104 -->

Membres

<!-- source: EN PDF p105; unit 1105 -->

| Nom du membre | Descriptif |
| --- | --- |
| Déplacer le coef | Le degré de mouvement de la photo peut être pris dans la plage de [0,1], où 0 représente l'allure complète et 1 représente le mouvement complet |
| MoveCoef_len | Déplacer la longueur du tableau de Beef |
| LM_smooth | La pente de la courbe de mouvement entre le cadre long et le cadre moyen, la plage de valeur est [0,1], et la valeur par défaut est 0,4. En mode HDR x2, il ne prend pas effet. |
| LM_smooth_len | Longueur du tableau LM_smooth |
| LM_offset | La valeur de décalage de la courbe de mouvement entre le cadre long et le cadre moyen peut être [0,26,1], et la valeur par défaut est 0,38. En mode HDR x2, il ne prend pas effet. |
| LM_offset_len | Longueur du tableau LM_offset |
| MS_smooth | La pente de la courbe de mouvement entre le cadre moyen et le cadre court, la plage de valeurs est [0,1], et la valeur par défaut est 0,4. |
| MS_smooth_len | Longueur du tableau MS_smooth |
| MS_offset | La valeur de décalage de la courbe de mouvement entre le cadre moyen et le cadre court peut être [0.26,1], et la valeur par défaut est 0,38. |
| MS_offset_len | Longueur du tableau MS_offset |

<!-- source: EN PDF p105; unit 1106 -->

Précautions

<!-- source: EN PDF p105; unit 1107 -->

MoveCoef : Comme la détection de scène actuelle n'est pas faite, la quantité de mouvement ne peut pas être obtenue, et l'utilisation réelle est que MoveComeEf est égal à 1

<!-- source: EN PDF p105; unit 1108 -->

##### 3.2.4 4.3.2.4 Données de type abrégé {#324---4324-shortfrmmodedata}

<!-- source: EN PDF p105; unit 1109 -->

Description

<!-- source: EN PDF p105; unit 1110 -->

En mode image courte, fusionner le paramètre.

<!-- source: EN PDF p105; unit 1111 -->

Membres

<!-- source: EN PDF p105; unit 1112 -->

| Nom du membre | Descriptif |
| --- | --- |
| OECOurve | Paramètres de courbe de surexposition |
| MDCurve | Paramètres du profil de mouvement |
| OECurve_damp | Le coefficient de lissage du changement de la courbe de surexposition est la proportion du paramètre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9. |
| MDCurve_damp | Le coefficient de lissage de la variation de la courbe de mouvement est la proportion du paramètre courant, la plage de valeurs est [0,1], et la valeur par défaut est 0,9. |

<!-- source: EN PDF p105; unit 1113 -->

Précautions

<!-- source: EN PDF p106; unit 1114 -->

###### 3.2.4.1 4.3.2.4.1 OECurve {#3241---43241-oecurve}

<!-- source: EN PDF p106; unit 1115 -->

Description

<!-- source: EN PDF p106; unit 1116 -->

En mode frame long, les paramètres de courbe surexposition.

<!-- source: EN PDF p106; unit 1117 -->

Membres

<!-- source: EN PDF p106; unit 1118 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Paramètre de courbe de surexposition |
| EnvLv_len | Longueur du tableau EnvLv |
| Lisse | La pente de la courbe de surexposition peut être comprise entre [0,1], avec une valeur par défaut de 0,4 et une précision de 0,01. |
| Smooth_len | Longueur de la matrice lisse |
| Décalage | La valeur offset de la courbe de surexposition varie de [108 280], la valeur par défaut est 210 et la précision est 0,1 |
| Offset_len | Longueur du tableau de compensation |

<!-- source: EN PDF p106; unit 1119 -->

Précautions

<!-- source: EN PDF p106; unit 1120 -->

###### 3.2.4.2 4.3.2.4.2 MDCurve {#3242---43242-mdcurve}

<!-- source: EN PDF p106; unit 1121 -->

Description

<!-- source: EN PDF p106; unit 1122 -->

En mode frame long, les paramètres de courbe surexposition.

<!-- source: EN PDF p106; unit 1123 -->

Membres

<!-- source: EN PDF p106; unit 1124 -->

| Nom du membre | Descriptif |
| --- | --- |
| Déplacer le coef | Le degré de mouvement de la photo peut être pris dans la plage de [0,1], où 0 représente l'allure complète et 1 représente le mouvement complet |
| MoveCoef_len | Déplacer la longueur du tableau de Beef |
| Coef | La valeur par défaut est 0,05 et la précision est 0,0001 |
| Coef_len | Longueur du tableau Coef |
| ms_thd0 | Le coefficient de contrôle pour les cadres courts et moyens est de [0,1], la valeur par défaut est 0,0 et la précision est 0,1 |
| ms_thd0_len | Longueur du tableau ms_thd0 |
| lm_thd0 | Le coefficient de contrôle des cadres longs et moyens peut être fixé à 0,0 et la précision est de 0,1. En mode HDR x2, il ne prend pas effet. |
| lm_thd0_len | Longueur du tableau lm_thd0 |

<!-- source: EN PDF p107; unit 1125 -->

Précautions

<!-- source: EN PDF p107; unit 1126 -->

#### 3.3 4.3.3 Étapes de débogage {#33---433-debugging-steps}

<!-- source: EN PDF p107; unit 1127 -->

Le débogage de fusion comprend principalement deux parties : le débogage de la courbe de surexposition et le débogage de la courbe de mouvement.

<!-- source: EN PDF p107; unit 1128 -->

##### 3.3.1 4.3.3.1 Débogage de la courbe de surexposition {#331---4331-overexposure-curve-debugging}

<!-- source: EN PDF p107; unit 1129 -->

Description

<!-- source: EN PDF p107; unit 1130 -->

La courbe de surexposition OECurve est déterminée par les OECurve_smooth et OECurve_offset (la courbe est représentée dans la figure ci-dessous), et en même temps, différentes courbes de surexposition sont définies sous différentes Envlv.

<!-- source: EN PDF p107; unit 1131 -->

![FR PDF figure 107](/docs/rockchip-isp30-tuning/assets/en-p107-X781.webp)

<!-- source: EN PDF p107; unit 1132 -->

Schéma de l'OECurve

<!-- source: EN PDF p107; unit 1133 -->

Membres

<!-- source: EN PDF p107; unit 1134 -->

| Nom du membre | Descriptif |
| --- | --- |
| Lisse | Pente de la courbe de surexposition |
| Décalage | Pente de la courbe de surexposition |

<!-- source: EN PDF p108; unit 1135 -->

Précautions

<!-- source: EN PDF p108; unit 1136 -->

1\.Smooth:

<!-- source: EN PDF p108; unit 1137 -->

Au niveau de l'image, cette valeur représente le lissage des zones de transitions de cadre long et court : plus la valeur est petite, plus la transition entre les zones surexposées et non surexposées est lisse, et plus la zone de transition est grande, et inversement, plus brusquement la transition entre les zones surexposées et non surexposées, mais plus petite est la zone de transition. Dans la figure ci-dessous, la courbe rouge représente la valeur de 0, la courbe verte représente la valeur de 0,4, et la courbe bleue représente la valeur de 1.

<!-- source: EN PDF p108; unit 1138 -->

![Original EN PDF figure 108](/docs/rockchip-isp30-tuning/assets/en-p108-X786.webp)

<!-- source: EN PDF p108; unit 1139 -->

Schéma OECurve_smooth

<!-- source: EN PDF p108; unit 1140 -->

2\.Déduction:

<!-- source: EN PDF p108; unit 1141 -->

En termes d'images, cette valeur représente la valeur initiale de l'utilisation de cadres courts à surexposition. Plus la valeur est petite, le poids maximal est utilisé pour les cadres courts.

<!-- source: EN PDF p108; unit 1142 -->

Plusieurs points particuliers : où 108 représente, la valeur de l'ensemble de courbes de surexposition est la totalité de 1023, à ce moment, le poids utilisé par le cadre court est le plus important, comme le montre la courbe jaune de la figure ci-dessous ; La valeur 128 représente que des cadres courts peuvent être utilisés dès le début de la luminosité de 128, comme le montre la courbe bleue de la figure ci-dessous ; 215 est le représentant, 215 est la valeur représente que depuis le début de la luminosité de 215, le cadre court peut être utilisé, et juste quand il atteint 256, le poids du cadre court est exactement 1023, comme le montre la courbe verte de la figure ci-dessous ; 280 est de représenter que la valeur de la courbe de surexposition est tout le 0, et fusion n'utilisera pas de cadres courts, comme le montre la courbe rouge de la figure suivante :

<!-- source: EN PDF p109; unit 1143 -->

![Original EN PDF figure 109](/docs/rockchip-isp30-tuning/assets/en-p109-X789.webp)

<!-- source: EN PDF p109; unit 1144 -->

Schéma OECurve_offset

<!-- source: EN PDF p109; unit 1145 -->

##### 3.3.2 4.3.3.2 Débogage de la courbe de mouvement en mode frame long {#332---4332-motion-curve-debugging-in-long-frame-mode}

<!-- source: EN PDF p109; unit 1146 -->

Description

<!-- source: EN PDF p109; unit 1147 -->

La courbe réelle de la courbe de mouvement (MS_smooth et MS_offset, déterminée par deux ensembles de paramètres LM_smooth et LM_offset en mode frame long) est représentée dans la figure ci-dessous.

<!-- source: EN PDF p110; unit 1148 -->

![Original EN PDF figure 110](/docs/rockchip-isp30-tuning/assets/en-p110-X793.webp)

<!-- source: EN PDF p110; unit 1149 -->

Schéma de MDCurve

<!-- source: EN PDF p110; unit 1150 -->

Lorsque l'image est en mouvement, le poids doit être réduit, afin de réduire l'utilisation des cadres courts, réduisant ainsi le fantôme causé par le mouvement. En même temps, différentes courbes de mouvement sont définies sous différents MoveCoef

<!-- source: EN PDF p110; unit 1151 -->

Membres

<!-- source: EN PDF p110; unit 1152 -->

| Nom du membre | Descriptif |
| --- | --- |
| MS_smooth | Pente de la courbe de mouvement |
| MS_offset | Pente de la courbe de mouvement |

<!-- source: EN PDF p110; unit 1153 -->

Précautions

<!-- source: EN PDF p110; unit 1154 -->

1\.MS_smooth：

<!-- source: EN PDF p110; unit 1155 -->

Cette valeur indique le lissage de la zone de transition des cadres courts et moyens : plus la valeur est petite, plus la transition entre les zones surexposées et non exposées est lisse, et plus la zone de transition est grande, et inversement, plus brusquement la transition entre les zones surexposées et non exposées, mais plus petite est la zone de transition. Dans la figure ci-dessous, la courbe verte représente la valeur de 0, la courbe rouge représente la valeur de 0,4, et la courbe bleue représente la valeur de 1.

<!-- source: EN PDF p111; unit 1156 -->

![Original EN PDF figure 111](/docs/rockchip-isp30-tuning/assets/en-p111-X796.webp)

<!-- source: EN PDF p111; unit 1157 -->

Schéma MDCurve_smooth

<!-- source: EN PDF p111; unit 1158 -->

2\.MS_offset：

<!-- source: EN PDF p111; unit 1159 -->

Cette valeur représente la valeur initiale d'utilisation de cadres courts à surexposition. Plus la valeur est petite, le poids maximal est utilisé pour les cadres courts. La courbe verte représente une valeur de 0, la courbe bleue représente une valeur de 0,38, et la courbe rouge représente une valeur de 1.

<!-- source: EN PDF p112; unit 1160 -->

![D'origine EN PDF figure 112](/docs/rockchip-isp30-tuning/assets/en-p112-X799.webp)

<!-- source: EN PDF p112; unit 1161 -->

Schéma MDCurve_offset

<!-- source: EN PDF p112; unit 1162 -->

##### 3.3.3 4.3.3.2 Débogage de la courbe de mouvement en mode image courte {#333---4332-motion-curve-debugging-in-short-frame-mode}

<!-- source: EN PDF p112; unit 1163 -->

Description

<!-- source: EN PDF p112; unit 1164 -->

La courbe réelle de la courbe de mouvement (déterminée par Coef, ms_thd0 et lm_thd0 trois paramètres) en mode image courte est représentée dans la figure ci-dessous.

<!-- source: EN PDF p113; unit 1165 -->

![D'origine EN PDF figure 113](/docs/rockchip-isp30-tuning/assets/en-p113-X793.webp)

<!-- source: EN PDF p113; unit 1166 -->

Schéma de MDCurve

<!-- source: EN PDF p113; unit 1167 -->

Lorsque l'image se déplace, le poids doit être réduit, afin de réduire l'utilisation des cadres courts, réduisant ainsi le fantôme causé par le mouvement. En même temps, différentes courbes de mouvement sont placées sous différents MoveCoef.

<!-- source: EN PDF p113; unit 1168 -->

Membres

<!-- source: EN PDF p113; unit 1169 -->

| Nom du membre | Descriptif |
| --- | --- |
| Coef | Coefficient de contrôle, plage de valeurs [0,1], valeur par défaut est 0,05, précision 0,0001 |
| ms_thd0 | Le coefficient de contrôle moyen et court a une plage de valeurs de [0,1], et la valeur par défaut est 0,0 et la précision est 0,1. |
| lm_thd0 | Le coefficient de contrôle moyen de long cadre a une plage de valeur de [0,1], la valeur par défaut est 0,0 et la précision est 0,1. |

<!-- source: EN PDF p113; unit 1170 -->

Précautions

<!-- source: EN PDF p114; unit 1171 -->

### 4. 4.4 RDC {#4---44-drc}

<!-- source: EN PDF p114; unit 1172 -->

#### 4.1 4.4.1 Description de la caractéristique {#41---441-description-of-the-feature}

<!-- source: EN PDF p114; unit 1173 -->

La plage dynamique se réfère au rapport de luminosité entre les objets les plus brillants et les plus sombres d'une scène. Une plage dynamique plus grande indique généralement un niveau de luminosité plus riche dans la scène.

<!-- source: EN PDF p114; unit 1174 -->

| Catégorie | Gamme dynamique |
| --- | --- |
| Scénario réel | &gt;= 180 dB |
| Perception du système visuel humain | Environ 100 dB |
| Pixel de capteur d'image traditionnel | Environ 60 dB |

<!-- source: EN PDF p114; unit 1175 -->

Si vous photographiez une scène à grande portée dynamique avec un capteur d'image traditionnel, vous serez soit surexposé et perdrez les détails ; Soit les zones sombres sont sous-exposées et les détails sont difficiles à distinguer. Afin de pouvoir enregistrer des scènes à grande portée dynamique, des capteurs dynamiques plus élevés ou une synthèse d'images multi-exposition sont nécessaires. Et les appareils d'affichage courant général ont une portée dynamique limitée, et ne peuvent pas afficher une large image dynamique, afin de résoudre ce problème, le module RDC peut compresser la gamme dynamique de l'image. Permet à la fois l'observateur de la scène réelle et l'observateur du dispositif d'affichage d'obtenir la même expérience visuelle.

<!-- source: EN PDF p114; unit 1176 -->

#### 4.2 4.4.2 Paramètres clés {#42---442-key-parameters}

<!-- source: EN PDF p114; unit 1177 -->

##### 4.2.1 4.4.2.1 Activer {#421---4421-enable}

<!-- source: EN PDF p114; unit 1178 -->

Description

<!-- source: EN PDF p114; unit 1179 -->

Indique la fonction de commutation, 0: désactivé, 1: allumé.

<!-- source: EN PDF p114; unit 1180 -->

Membres

<!-- source: EN PDF p114; unit 1181 -->

Précautions

<!-- source: EN PDF p114; unit 1182 -->

Ce commutateur n'entre en vigueur qu'en mode linéaire et n'est pas valide en mode HDR (forced to be on).

<!-- source: EN PDF p114; unit 1183 -->

##### 4.2.2 4.4.2.2 DrcGain {#422---4422-drcgain}

<!-- source: EN PDF p114; unit 1184 -->

Description

<!-- source: EN PDF p114; unit 1185 -->

Le module DrcGain permet de régler la RAW d'entrée avec brillance, c'est-à-dire avec la luminosité globale ou locale.

<!-- source: EN PDF p114; unit 1186 -->

Membres

<!-- source: EN PDF p115; unit 1187 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante, la plage de valeur est [0,1], 0: tout noir, 1: le plus lumineux. |
| EnvLv_len | Longueur du tableau EnvLv |
| DrcGain | Le gain du module RDC peut être dans la gamme [1,8] |
| DrcGain_len | Longueur du tableau de DrcGain |
| Alpha | La plage de valeurs est [0,1] |
| Alpha_len | Longueur du tableau alpha |
| Couper | La valeur varie de 0,64 à |
| Clip_len | Longueur du tableau de coupure |

<!-- source: EN PDF p115; unit 1188 -->

Précautions

<!-- source: EN PDF p115; unit 1189 -->

##### 4.2.3 4.4.2.3 HiLight {#423---4423-hilight}

<!-- source: EN PDF p115; unit 1190 -->

Le module HiLight permet de régler les zones surlignées de la sortie RAW.

<!-- source: EN PDF p115; unit 1191 -->

Membres

<!-- source: EN PDF p115; unit 1192 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante, la plage de valeur est [0,1], 0: tout noir, 1: le plus lumineux. |
| EnvLv_len | Longueur du tableau EnvLv |
| Résistance | Détails de la zone de mise en évidence, plage de valeurs [0,1] |
| Strength_len | Longueur du tableau de résistance |

<!-- source: EN PDF p115; unit 1193 -->

Précautions

<!-- source: EN PDF p115; unit 1194 -->

##### 4.2.4 4.4.2.4 Mise en place locale {#424---4424-localsetting}

<!-- source: EN PDF p115; unit 1195 -->

Description

<!-- source: EN PDF p115; unit 1196 -->

Le module LocalSetting vous permet d'ajuster les paramètres liés à Local.

<!-- source: EN PDF p115; unit 1197 -->

###### 4.2.4.1 4.4.2.4.1 Données locales {#4241---44241-localdata}

<!-- source: EN PDF p115; unit 1198 -->

Description

<!-- source: EN PDF p115; unit 1199 -->

LocalData est principalement pour ajuster le poids et le contraste locaux.

<!-- source: EN PDF p115; unit 1200 -->

Membres

<!-- source: EN PDF p116; unit 1201 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante, la plage de valeur est [0,1], 0: tout noir, 1: le plus lumineux. |
| EnvLv_len | Longueur du tableau EnvLv |
| LocalWeit | La plage de valeurs de Local est 0,1, 0: Global, 1: All Local, et la valeur par défaut est 0 |
| LocalWeit_len | Longueur du tableau localWeit |
| LocalAutoActivable | Interrupteur automatique local, la plage de valeur est [0,1], la valeur par défaut est 1, et la précision est 1 |
| LocalAutoEnable_len | Longueur de l'image locale |
| LocalAutoWeit | Valeur automatique de LocalWeit dans la plage de 0,1, la valeur par défaut est 0,4, et la précision est 0,01 |
| LocalAutoWeit_len | Longueur du tableau local AutoWeit |
| GlobalContrast | Par contraste global, la plage de valeurs est 0,1, la valeur par défaut est 0 et la précision est 0,01 |
| GlobalContrast_len | Longueur du tableau GlobalContrast |
| LoLitContrast | Le rapport de contraste de la zone lumineuse basse peut être 0,1, la valeur par défaut est 0, et la précision est 0,01 |
| LoLitContrast_len | Longueur du tableau LoLitContrast |

<!-- source: EN PDF p116; unit 1202 -->

Précautions

<!-- source: EN PDF p116; unit 1203 -->

Lorsque LocalAutoEnable est activé, LocalAutoWeit prend effet, LocalWeit ne le fait pas.

<!-- source: EN PDF p116; unit 1204 -->

###### 4.2.4.2   4.4.2.4.3 curPixWeit {#4242---44243-curpixweit}

<!-- source: EN PDF p116; unit 1205 -->

Description

<!-- source: EN PDF p116; unit 1206 -->

Représente le poids bilatéral du point courant, la plage de valeur est [0,1], la valeur par défaut est 0,37 et la précision est 0,001.

<!-- source: EN PDF p116; unit 1207 -->

Membres

<!-- source: EN PDF p116; unit 1208 -->

Précautions

<!-- source: EN PDF p116; unit 1209 -->

###### 4.2.4.3   4.4.2.4.4 preFrameWeit {#4243---44244-preframeweit}

<!-- source: EN PDF p116; unit 1210 -->

Description

<!-- source: EN PDF p116; unit 1211 -->

Indique le poids bilatéral du cadre actuel, avec une plage de valeurs de [0,1], et la valeur par défaut est 0,8 et la précision est 0,001.

<!-- source: EN PDF p116; unit 1212 -->

Membres

<!-- source: EN PDF p116; unit 1213 -->

Précautions

<!-- source: EN PDF p117; unit 1214 -->

###### 4.2.4.4   4.4.2.4.5 Range_force_sgm {#4244---44245-range_force_sgm}

<!-- source: EN PDF p117; unit 1215 -->

Description

<!-- source: EN PDF p117; unit 1216 -->

Représente la réciproque de la plage de valeurs bilatérales sigma, avec une plage de valeurs de [0,1], une valeur par défaut de 0 et une précision de 0,0001.

<!-- source: EN PDF p117; unit 1217 -->

Membres

<!-- source: EN PDF p117; unit 1218 -->

Précautions

<!-- source: EN PDF p117; unit 1219 -->

Lorsque le Range_force_sgm est non nul, les Range_sgm_cur et Range_sgm_pre ne prennent pas effet.

<!-- source: EN PDF p117; unit 1220 -->

###### 4.2.4.5   4.4.2.4.6 Range_sgm_cur {#4245---44246-range_sgm_cur}

<!-- source: EN PDF p117; unit 1221 -->

Description

<!-- source: EN PDF p117; unit 1222 -->

Représente la réciproque de la sigma bilatérale de l'espace aérien du cadre actuel, la plage de valeur est [0,1], la valeur par défaut est 0,2 et la précision est 0,0001.

<!-- source: EN PDF p117; unit 1223 -->

Membres

<!-- source: EN PDF p117; unit 1224 -->

Précautions

<!-- source: EN PDF p117; unit 1225 -->

###### 4.2.4.6   4.4.2.4.7 Range_sgm_pre {#4246---44247-range_sgm_pre}

<!-- source: EN PDF p117; unit 1226 -->

Description

<!-- source: EN PDF p117; unit 1227 -->

Représente la réciproque de la sigma bilatérale de l'espace aérien dans le cadre précédent, la plage de valeurs est [0,1], la valeur par défaut est 0,2 et la précision est 0,0001.

<!-- source: EN PDF p117; unit 1228 -->

Membres

<!-- source: EN PDF p117; unit 1229 -->

Précautions

<!-- source: EN PDF p117; unit 1230 -->

###### 4.2.4.7   4.4.2.4.8 Space_sgm_cur {#4247---44248-space_sgm_cur}

<!-- source: EN PDF p117; unit 1231 -->

Description

<!-- source: EN PDF p117; unit 1232 -->

Représente la réciproque de la plage de valeurs bilatérales sigma du cadre actuel, la plage de valeurs est [0,4095], la valeur par défaut est 4068 et la précision est 1.

<!-- source: EN PDF p117; unit 1233 -->

Membres

<!-- source: EN PDF p117; unit 1234 -->

Précautions

<!-- source: EN PDF p118; unit 1235 -->

###### 4.2.4.8   4.4.2.4.9 Space_sgm_pre {#4248---44249-space_sgm_pre}

<!-- source: EN PDF p118; unit 1236 -->

Description

<!-- source: EN PDF p118; unit 1237 -->

Représente la réciproque de la plage de valeurs bilatérales sigma dans le cadre précédent, la plage de valeurs est [0,4095], et la valeur par défaut est 3068, et la précision est 1.

<!-- source: EN PDF p118; unit 1238 -->

Membres

<!-- source: EN PDF p118; unit 1239 -->

Précautions

<!-- source: EN PDF p118; unit 1240 -->

##### 4.2.5 4.4.2.5 Réglage de la compression {#425---4425-compresssetting}

<!-- source: EN PDF p118; unit 1241 -->

Description

<!-- source: EN PDF p118; unit 1242 -->

La courbe de compression peut être ajustée via le module CompressSetting.

<!-- source: EN PDF p118; unit 1243 -->

Membres

<!-- source: EN PDF p118; unit 1244 -->

| Nom du membre | Descriptif |
| --- | --- |
| Mode | Pour entrer le mode de sélection de la table courbe |

<!-- source: EN PDF p118; unit 1245 -->

Précautions

<!-- source: EN PDF p118; unit 1246 -->

Par défaut, le mode AUTO est utilisé

<!-- source: EN PDF p118; unit 1247 -->

##### 4.2.6   4.4.2.6 Scale_y {#426---4426-scale_y}

<!-- source: EN PDF p118; unit 1248 -->

Description

<!-- source: EN PDF p118; unit 1249 -->

Indique le tableau d'échelle modifié par gain, plage de valeurs [0,2048]

<!-- source: EN PDF p118; unit 1250 -->

Membres

<!-- source: EN PDF p118; unit 1251 -->

Précautions

<!-- source: EN PDF p118; unit 1252 -->

##### 4.2.7 4.4.2.7 ParPassThr {#427---4427-bypassthr}

<!-- source: EN PDF p118; unit 1253 -->

Description

<!-- source: EN PDF p118; unit 1254 -->

Indique le seuil de contournement du module actuel, avec une plage de valeurs de [0,1]. Lorsque la différence de pourcentage entre la luminosité ambiante actuelle et la luminosité ambiante du cadre précédent est inférieure à ByPassThr, les paramètres de ce module ne sont pas mis à jour.

<!-- source: EN PDF p118; unit 1255 -->

Membres

<!-- source: EN PDF p118; unit 1256 -->

Précautions

<!-- source: EN PDF p118; unit 1257 -->

Lors du débogage avec l'outil, écrivez la valeur à 0, sinon le débogage peut être invalide.

<!-- source: EN PDF p119; unit 1258 -->

##### 4.2.8   4.4.2.8 Edge_Weit {#428---4428-edge_weit}

<!-- source: EN PDF p119; unit 1259 -->

Description

<!-- source: EN PDF p119; unit 1260 -->

Indique la valeur de l'échelle de réponse de bord, la plage de valeurs [0,1], la valeur par défaut est 0,02 et la précision est 0,01. Utilisée pour réduire les artefacts à bords à contraste élevé.

<!-- source: EN PDF p119; unit 1261 -->

Membres

<!-- source: EN PDF p119; unit 1262 -->

Précautions

<!-- source: EN PDF p119; unit 1263 -->

##### 4.2.9 4.4.2.9 Cadre de sortie {#429---4429-outputlongframe}

<!-- source: EN PDF p119; unit 1264 -->

Description

<!-- source: EN PDF p119; unit 1265 -->

Cela signifie que seuls les cadres longs sont en sortie, 0: off, 1: on.

<!-- source: EN PDF p119; unit 1266 -->

Membres

<!-- source: EN PDF p119; unit 1267 -->

Précautions

<!-- source: EN PDF p119; unit 1268 -->

Ce paramètre n'est utilisé que pendant la phase de débogage.

<!-- source: EN PDF p119; unit 1269 -->

##### 4.2.10   4.4.2.10 IIR_frame {#4210---44210-iir_frame}

<!-- source: EN PDF p119; unit 1270 -->

Description

<!-- source: EN PDF p119; unit 1271 -->

Indique le nombre de cadres du filtre IIR, la plage de valeurs [11000], la valeur par défaut est 2, et la précision est 1.

<!-- source: EN PDF p119; unit 1272 -->

Membres

<!-- source: EN PDF p119; unit 1273 -->

Précautions

<!-- source: EN PDF p119; unit 1274 -->

Ce paramètre n'est pas valide en mode linéaire.

<!-- source: EN PDF p119; unit 1275 -->

##### 4.2.11 4.4.2.11 Tolérance {#4211---44211-tolerance}

<!-- source: EN PDF p119; unit 1276 -->

Description

<!-- source: EN PDF p119; unit 1277 -->

Représente la valeur de tolérance du paramètre (DrcGain, Alpha, Clip, Strength, LocalWeit, GlobalContrast, LoLitContrast) qui change avec EnvLv. Plage de valeurs[0,1].

<!-- source: EN PDF p119; unit 1278 -->

Membres

<!-- source: EN PDF p119; unit 1279 -->

Précautions

<!-- source: EN PDF p119; unit 1280 -->

##### 4.2.12 4.4.2.12 Humidité {#4212---44212-damp}

<!-- source: EN PDF p119; unit 1281 -->

Description

<!-- source: EN PDF p120; unit 1282 -->

Le coefficient de lissage des paramètres (DrcGain, Alpha, Clip, Strength, LocalWeit, GlobalContrast, LoLitContrast) qui change avec EnvLv est la proportion des paramètres du cadre courant, la plage de valeurs est [0,1] et la valeur par défaut est 0,9.

<!-- source: EN PDF p120; unit 1283 -->

Membres

<!-- source: EN PDF p120; unit 1284 -->

Précautions

<!-- source: EN PDF p120; unit 1285 -->

#### 4.3 4.4.3 Étapes de débogage {#43---443-debugging-steps}

<!-- source: EN PDF p120; unit 1286 -->

##### 4.3.1 4.4.3.1 Débogage de DrcGain {#431---4431-drcgain-debugging}

<!-- source: EN PDF p120; unit 1287 -->

Description

<!-- source: EN PDF p120; unit 1288 -->

Le module DrcGain permet de régler la RAW d'entrée avec brillance, c'est-à-dire avec la luminosité globale ou locale.

<!-- source: EN PDF p120; unit 1289 -->

Membres

<!-- source: EN PDF p120; unit 1290 -->

| Nom du membre | Descriptif |
| --- | --- |
| DrcGain | Gain de bloc en RDC, plage de valeurs [1,8] |
| Alpha | Plage de valeurs : [0,1] |
| Couper | Plage de valeurs : [0,64] |

<!-- source: EN PDF p120; unit 1291 -->

Précautions

<!-- source: EN PDF p120; unit 1292 -->

La courbe de DrcGain est composée de trois paramètres : DrcGain, Alpha et Clip, et son image approximative est représentée dans la figure suivante :

<!-- source: EN PDF p121; unit 1293 -->

![Figure originale EN PDF 121](/docs/rockchip-isp30-tuning/assets/en-p121-X844.webp)

<!-- source: EN PDF p121; unit 1294 -->

Dans l'illustration, l'abscisse représente la luminosité du pixel de 0 ~ 4096, et la coordonnée verticale représente le gain multiple du pixel de luminosité courant.

<!-- source: EN PDF p121; unit 1295 -->

- C'est pas vrai.

<!-- source: EN PDF p121; unit 1296 -->

DrcGain confirme le gain maximum multiple, limité par deux conditions :

![Contraintes en RDC](/docs/rockchip-isp30-tuning/assets/en-p121-vector-drc-constraints.webp)

`1 <= DrcGain <= 8`

`AERatio * DrcGain <= 256`

<!-- source: EN PDF p121; unit 1297 -->

Il y a les deux conditions ci-dessus pour savoir que le DrcGain réel est inférieur à 8x, pendant le processus de débogage, si DrcGain est réglé à 8x, mais le produit avec AERatio est supérieur à 256x, le DrcGain sera coupé en interne pour satisfaire à la condition que le produit soit inférieur à 256x.

<!-- source: EN PDF p121; unit 1298 -->

Dans le débogage réel, la signification de DrcGain est qu'à la même luminosité, ajouter DrcGain peut réduire l'erreur de déplacement des cadres longs et courts (sauf pour les capteurs autres que le mode DCG). Compte tenu de l'effet sonore causé par DrcGain, puisque DrcGain est numérique, si le capteur est toujours en mode gain analogique, augmenter DrcGain augmentera le niveau de bruit; Inversement, si le capteur est en mode gain numérique, il n'y a pas de différence significative dans l'augmentation du niveau de bruit de DrcGain.

<!-- source: EN PDF p121; unit 1299 -->

La figure suivante montre la courbe approximative de DrcGain lorsqu'elle est égale à 1x (ligne rouge) et 8x (ligne bleue):

<!-- source: EN PDF p122; unit 1300 -->

![Original EN PDF figure 122](/docs/rockchip-isp30-tuning/assets/en-p122-X847.webp)

<!-- source: EN PDF p122; unit 1301 -->

Alpha:

<!-- source: EN PDF p122; unit 1302 -->

Alpha confirme la pente de la courbe DrcGain, comme le montre la figure ci-dessous pour la différence entre 0 (ligne rouge) et 0,9 (ligne bleue) pour Alpha:

<!-- source: EN PDF p123; unit 1303 -->

![Original EN PDF figure 123](/docs/rockchip-isp30-tuning/assets/en-p123-X850.webp)

<!-- source: EN PDF p123; unit 1304 -->

Comme on peut le voir dans la figure ci-dessus, lorsque l'alpha est plus petit, la courbe de DrcGain est plus proche d'une ligne droite horizontale, c'est-à-dire que chaque luminosité sera agrandie de façon égale, ce qui peut introduire des problèmes tels que le contraste insuffisant et le bruit sombre étant amplifié.

<!-- source: EN PDF p123; unit 1305 -->

<!-- source: EN PDF p123; unit 1306 -->

Clip :

<!-- source: EN PDF p124; unit 1307 -->

![Original EN PDF figure 124](/docs/rockchip-isp30-tuning/assets/en-p124-X853.webp)

<!-- source: EN PDF p124; unit 1308 -->

##### 4.3.2 4.4.3.2 Déboguement de la lumière de Hi {#432---4432-hilight-debugging}

<!-- source: EN PDF p124; unit 1309 -->

Description

<!-- source: EN PDF p124; unit 1310 -->

Le module HiLight vous permet d'ajuster le détail des zones surlignées de la sortie RAW.

<!-- source: EN PDF p124; unit 1311 -->

Membres

<!-- source: EN PDF p124; unit 1312 -->

| Nom du membre | Descriptif |
| --- | --- |
| Résistance | Détails de la zone de mise en évidence, plage de valeurs [0,1] |

<!-- source: EN PDF p124; unit 1313 -->

Précautions

<!-- source: EN PDF p124; unit 1314 -->

Plus la valeur de Slongth est élevée, plus les détails seront serrés dans les points forts, mais les halos sont plus susceptibles d'apparaître à la limite de mise en évidence. Comme le montre la figure ci-dessous, la figure de gauche indique quand la force est 0, et la figure de droite indique la force quand elle est 1:

<!-- source: EN PDF p125; unit 1315 -->

![Original EN PDF figure 125](/docs/rockchip-isp30-tuning/assets/en-p125-X857.webp)

<!-- source: EN PDF p125; unit 1316 -->

![Original EN PDF figure 125](/docs/rockchip-isp30-tuning/assets/en-p125-X858.webp)

<!-- source: EN PDF p125; unit 1317 -->

##### 4.3.3 4.4.3.3 Débogage local {#433---4433-localsetting-debugging}

<!-- source: EN PDF p125; unit 1318 -->

Description

<!-- source: EN PDF p125; unit 1319 -->

Le module LocalSetting vous permet d'ajuster les paramètres liés à Local. Tous les paramètres de ce module ne prennent pas effet lorsque LocalAutoEnable=0 et LocalWeit=0, ou LocalAutoEnable=1 et LocalAutoWeit=0.

<!-- source: EN PDF p125; unit 1320 -->

###### 4.3.3.1 4.4.3.3.1 Débogage local des données {#4331---44331-localdata-debugging}

<!-- source: EN PDF p125; unit 1321 -->

Description

<!-- source: EN PDF p125; unit 1322 -->

LocalTMOData ajuste principalement le poids localTMO, le contraste global et le contraste de zone sombre.

<!-- source: EN PDF p125; unit 1323 -->

Membres

<!-- source: EN PDF p126; unit 1324 -->

| Nom du membre | Descriptif |
| --- | --- |
| LocalWeit | Poids TMO local, plage de valeurs [0,1], 0: OMT mondial, 1: Tous les OMT locaux |
| LocalAutoActivable | Interrupteur automatique local, plage de valeurs [0,1], valeur par défaut est 1, précision 1 |
| LocalAutoWeit | Valeur automatique de LocalWeit, plage de valeurs [0,1], valeur par défaut 0,4, précision 0,01. |
| GlobalContrast | Contrastre global, plage de valeurs [0,1], valeur par défaut est 0, précision 0,01. |
| LoLitContrast | Faible contraste de la zone de luminosité, plage de valeur [0,1], valeur par défaut 0, précision 0,01. |

<!-- source: EN PDF p126; unit 1325 -->

Précautions

<!-- source: EN PDF p126; unit 1326 -->

La RDC est le mode global lorsque LocalAutoEnable = 0 et LocalWeit = 0, ou lorsque LocalAutoEnable = 1 et LocalAutoWeit=0. Lorsque LocalAutoEnable=0 et LocalWeit &gt; 0, ou LocalAutoEnable=1 et LocalAutoWeit&gt;0

<!-- source: EN PDF p126; unit 1327 -->

GlobalContrast: Plus la valeur est élevée, plus le contraste global est fort (à l'exclusion des zones sombres). Comme le montre la figure ci-dessous, la figure de gauche indique quand GlobalContrast est 0, et la figure de droite indique quand GlobalContrast est 1.

<!-- source: EN PDF p126; unit 1328 -->

![Original EN PDF figure 126](/docs/rockchip-isp30-tuning/assets/en-p126-X863.webp)

<!-- source: EN PDF p126; unit 1329 -->

![Original EN PDF figure 126](/docs/rockchip-isp30-tuning/assets/en-p126-X864.webp)

<!-- source: EN PDF p126; unit 1330 -->

LoLitContrast: Plus la valeur est élevée, plus le contraste est fort dans les zones sombres. Comme le montre la figure ci-dessous, la figure de gauche indique quand LoLitContrast est 0, et la figure de droite indique quand LoLitContrast est 1.

<!-- source: EN PDF p127; unit 1331 -->

![Original EN PDF figure 127](/docs/rockchip-isp30-tuning/assets/en-p127-X867.webp)

<!-- source: EN PDF p127; unit 1332 -->

![Original EN PDF figure 127](/docs/rockchip-isp30-tuning/assets/en-p127-X868.webp)

<!-- source: EN PDF p127; unit 1333 -->

##### 4.3.4 4.4.3.4 Débogage Edge_Weit {#434---4434-edge_weit-debugging}

<!-- source: EN PDF p127; unit 1334 -->

Description

<!-- source: EN PDF p127; unit 1335 -->

Réduire le bord de l'Artefact en modifiant cette valeur.

<!-- source: EN PDF p127; unit 1336 -->

Membres

<!-- source: EN PDF p127; unit 1337 -->

Précautions

<!-- source: EN PDF p128; unit 1338 -->

![Original EN PDF figure 128](/docs/rockchip-isp30-tuning/assets/en-p128-X872.webp)

<!-- source: EN PDF p128; unit 1339 -->

![Original EN PDF figure 128](/docs/rockchip-isp30-tuning/assets/en-p128-X873.webp)

<!-- source: EN PDF p128; unit 1340 -->

### 5. 4.5 Déhazé et amélioration {#5---45-dehaze--enhance}

<!-- source: EN PDF p128; unit 1341 -->

#### 5.1 4.5.1 Description de l ' élément {#51---451-feature-description}

<!-- source: EN PDF p128; unit 1342 -->

Par mauvais temps comme le brouillard et la brume, la qualité des images recueillies sera sérieusement réduite en raison de la diffusion atmosphérique, de sorte que la couleur de l'image est blanc grisâtre, le contraste est réduit et les caractéristiques de l'objet sont difficiles à identifier. La technologie de délazage des images est donc nécessaire pour améliorer ou réparer l'effet visuel.

<!-- source: EN PDF p128; unit 1343 -->

Ce module est composé de trois modules, Dehaze, Enhance, et Hist. Dehaze est principalement utilisé lorsque le brouillard et la brume sont grands dans l'image, et le Enhanced et Hist sont principalement utilisés pour améliorer le contraste de l'image. Parmi eux, Dehaze et Hist peuvent être ouverts en même temps que deux modules seulement si deux sont activés en même temps, seul le module Add prend effet, et Hist peut être ouvert avec d'autres modules.

<!-- source: EN PDF p128; unit 1344 -->

[] (Ressources/diagramme de bloc Dehaze .png)

<!-- source: EN PDF p129; unit 1345 -->

![Figure originale EN PDF 129](/docs/rockchip-isp30-tuning/assets/en-p129-X878.webp)

<!-- source: EN PDF p129; unit 1346 -->

Diagramme de bloc du module Dehaze

<!-- source: EN PDF p129; unit 1347 -->

#### 5.2.4.5 Paramètres clés {#52---452-key-parameters}

<!-- source: EN PDF p129; unit 1348 -->

##### 5.2.1 4.7.2.1 Activer {#521---4721-enable}

<!-- source: EN PDF p129; unit 1349 -->

Description

<!-- source: EN PDF p129; unit 1350 -->

Dehaze &amp; Fonction de commutation améliorée

<!-- source: EN PDF p129; unit 1351 -->

0: Arrêt

<!-- source: EN PDF p129; unit 1352 -->

1: Ouvrir

<!-- source: EN PDF p129; unit 1353 -->

Membres

<!-- source: EN PDF p129; unit 1354 -->

Précautions

<!-- source: EN PDF p129; unit 1355 -->

##### 5.2.2   4.5.2.2 cfg_alpha {#522---4522-cfg_alpha}

<!-- source: EN PDF p129; unit 1356 -->

Description

<!-- source: EN PDF p129; unit 1357 -->

La proportion de configuration du logiciel, la plage de valeurs [0,1], la valeur par défaut est 1, et la précision est 0,01.

<!-- source: EN PDF p129; unit 1358 -->

0: Tous les paramètres adaptatifs sont utilisés

<!-- source: EN PDF p129; unit 1359 -->

1: Tous utilisent les paramètres de configuration du logiciel, vous pouvez contrôler les paramètres adaptatifs et les paramètres de configuration du logiciel en fonction de la proportion

<!-- source: EN PDF p129; unit 1360 -->

Membres

<!-- source: EN PDF p129; unit 1361 -->

Précautions

<!-- source: EN PDF p129; unit 1362 -->

Lorsque la valeur est 0, les cfg_wt, cfg_air, cfg_tmax dans Dehaze et cfg_gratio dans Hist ne sont pas valides; Inversement, lorsque la valeur est 1, le paramètre Dehaze est entièrement déterminé par les cfg_wt, cfg_air et cfg_tmax, et le paramètre Hist est entièrement déterminé par le cfg_gratio.

<!-- source: EN PDF p129; unit 1363 -->

##### 5.2.3 4.5.2.3 ParpassThr {#523---4523-bypassthr}

<!-- source: EN PDF p129; unit 1364 -->

Description

<!-- source: EN PDF p130; unit 1365 -->

Indique le seuil de contournement du module actuel, avec une plage de valeurs de [0,1]. Lorsque la différence de pourcentage entre la luminosité ambiante actuelle et la luminosité ambiante du cadre précédent est inférieure à ByPassThr, les paramètres de ce module ne sont pas mis à jour.

<!-- source: EN PDF p130; unit 1366 -->

Membres

<!-- source: EN PDF p130; unit 1367 -->

Précautions

<!-- source: EN PDF p130; unit 1368 -->

Lors du débogage avec l'outil, écrivez la valeur à 0, sinon le débogage peut être invalide.

<!-- source: EN PDF p130; unit 1369 -->

##### 5.2.4   4.5.2.4 Dehaze_Setting {#524---4524-dehaze_setting}

<!-- source: EN PDF p130; unit 1370 -->

Description

<!-- source: EN PDF p130; unit 1371 -->

Les paramètres de dégazage peuvent être ajustés à travers ce module.

<!-- source: EN PDF p130; unit 1372 -->

Membres

<!-- source: EN PDF p130; unit 1373 -->

| Nom du membre | Descriptif |
| --- | --- |
| en | Fonction de commutation |
| air_lc_en | Indique s'il faut utiliser Airlight Base pour faire un minimum de coupure toggle |
| stab_fnum | La valeur maximale pour la stabilisation du cadre |
| Sigma | Sigma contrôlé par l'IIR |
| wt_sigma | Coefficient de filtre WT inter-cadre |
| air_sigma | Coefficient de filtration d'air inter-cadre |
| tmax_sigma | Coefficient de filtre tmax inter-cadre |
| pre_wet | Facteur de filtre IIR des données de référence |
| Données de déhaze | paramètre debug dehaze |

<!-- source: EN PDF p131; unit 1374 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante |
| EnvLv_len | Longueur du tableau EnvLv |
| dc_min_th | La plage statistique de WT est adaptative, la plage de valeurs est [16, 120] et la valeur par défaut est 64. |
| dc_min_th_len | Longueur du tableau dc_min_th |
| dc_max_th | La plage statistique de zone d'exposition élevée adaptative WT, la plage de valeur est [170, 255] et la valeur par défaut est 192. |
| dc_max_th_len | Longueur du tableau dc_max_th |
| yhist_th | La plage statistique de la zone d'exposition élevée du composant y est [170, 255] et la valeur par défaut est 249 |
| yhist_th_len | Longueur du tableau yhist_th |
| yblk_th | Le seuil de la proportion du nombre de blocs de composants y, la plage de valeurs est de 0.002, 0,01 et la valeur par défaut est de 0.002. |
| yblk_th_len | Longueur du tableau yblk_th |
| dark_th | WT s'adapte au seuil de valeur minimale du bloc de composants Y, la plage de valeur est [230, 250], et la valeur par défaut est 250 |
| dark_th_len | Longueur du tableau dark_th |
| bright_min | La valeur minimale du seuil d'adaptation de l'air, qui varie de 160 à 200, et la valeur par défaut est de 180 |
| bright_min_len | Longueur du tableau bright_min |
| bright_max | La valeur maximale du seuil d'adaptation de l'air, qui varie de 210 à 250, et la valeur par défaut est 240 |
| bright_max_len | Longueur du tableau bright_max |
| wt_max | La valeur maximale de WT adaptative est de 0,75, 0,9, et la valeur par défaut est 0,9 |
| wt_max_len | Longueur du tableau wt_max |
| air_min | La valeur minimale de l'adaptation de l'air varie de 200 à 220, et la valeur par défaut est de 200 |
| air_min_len | Longueur du tableau air_min |
| air_max | La valeur maximale de l'adaptation de l'air varie de 230 à 250, et la valeur par défaut est de 250 |
| air_max_len | Longueur du tableau air_max |
| tmax_base | La valeur par défaut de tmax est 125, et la configuration correspondante est la suivante : 200 (131), 210 (125), 220 (119), 230 (114), 240 (109), 250 (105) et 131-105 |

<!-- source: EN PDF p132; unit 1375 -->

| Nom du membre | Descriptif |
| --- | --- |
| tmax_base_len | Longueur du tableau tmax_base |
| tmax_off | tmax est une valeur fixe adaptative, la plage de valeurs est [0,1, 0,5], et la valeur par défaut est 0,1 |
| tmax_off_len | Longueur du tableau tmax_off |
| tmax_max | La valeur maximale de tmax peut être 0,1, 0,5 et la valeur par défaut est 0,5 |
| tmax_max_len | Longueur du tableau tmax_max |
| cfg_wt | Le logiciel est configuré avec wt, la force de dégât des images, la plage de valeurs [0, 1], la valeur par défaut 0.8. |
| cfg_wt_len | Longueur du tableau cfg_wt |
| cfg_air | Le logiciel configure le coefficient de lumière atmosphérique et atmosphérique, et la plage de valeurs est [0, 255], et la valeur par défaut est 210 |
| cfg_air_len | Longueur du tableau cfg_air |
| cfg_tmax | Le logiciel est configuré à tmax, la valeur maximale de dégazage, la plage de valeur est 0, 1, et la valeur par défaut est 0.2 |
| cfg_tmax_len | Longueur du tableau cfg_tmax |
| bf_weight | Le poids composite des deux filtres bilatéraux peut être pris dans la plage de [0, 1], et la valeur par défaut est de 0,5 |
| bf_weight_len | Longueur du tableau bf_weight |
| dc_weitcur | Le poids de la partie canal sombre, la plage de valeurs est [0, 1], et la valeur par défaut est |
| dc_weitcur_len | Longueur du tableau dc_weitcur |
| range_sigma | La valeur sigma de la plage de valeurs du filtre bilatéral, la plage de valeurs est [0, 1] et la valeur par défaut est 0,4. |
| range_sigma_len | Longueur du tableau range_sigma |
| space_sigma_pre | Lorsque les données de l'IIR sont utilisées comme référence, la valeur sigma de l'espace aérien filtré double face peut être dans la plage [0, 1], et la valeur par défaut est 0,4 |
| space_sigma_pre_len | Longueur du tableau space_sigma_pre |
| space_sigma_cur | Lorsque les données actuelles sont utilisées comme référence, la valeur sigma de l'espace aérien filtré bilatéral peut être dans la plage [0, 1], et la valeur par défaut est 0,8 |
| space_sigma_cur_len | Longueur du tableau space_sigma_cur |

<!-- source: EN PDF p132; unit 1376 -->

Précautions

<!-- source: EN PDF p132; unit 1377 -->

stab_fnum: Le paramètre de dehaze est d'atteindre progressivement une valeur stable de 0, sw_dhaze_stab_fnum est le nombre d'images spécifié par le logiciel pour atteindre la stabilité, généralement 10 images est plus approprié, la valeur maximale de ce paramètre peut être allouée à 31, et le temps de 1s va entrer dans un état stable;

<!-- source: EN PDF p133; unit 1378 -->

##### 5.2.5   4.5.2.5 Enhance_Setting {#525---4525-enhance_setting}

<!-- source: EN PDF p133; unit 1379 -->

Description

<!-- source: EN PDF p133; unit 1380 -->

Ce module vous permet d'ajuster le contraste d'image.

<!-- source: EN PDF p133; unit 1381 -->

Membres

<!-- source: EN PDF p133; unit 1382 -->

| Nom du membre | Descriptif |
| --- | --- |
| en | améliorer le commutateur de fonction |
| enhance_curve | Courbe basse fréquence |
| Améliorer les données | améliorer le paramètre de débogage |

<!-- source: EN PDF p133; unit 1383 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante |
| EnvLv_len | Longueur du tableau de luminosité ambiante |
| enhance_value | Dynamique du contraste universel, plage de valeurs [0, 16], plage recommandée [1, 2] |
| enhance_value_len | Longueur du tableau enhance_value |
| enhance_chroma | Paramètres de réglage de la chromaticité, plage de valeurs [0, 16], plage recommandée [1, 2] |
| enhance_chroma_len | Longueur du tableau enhance_chroma |

<!-- source: EN PDF p133; unit 1384 -->

Précautions

<!-- source: EN PDF p133; unit 1385 -->

enhance_value: Plus le contraste est grand

<!-- source: EN PDF p133; unit 1386 -->

enhance_chroma: Plus la saturation est grande, plus la saturation est élevée

<!-- source: EN PDF p133; unit 1387 -->

##### 5.2.6   4.5.2.6 Hist_Setting {#526---4526-hist_setting}

<!-- source: EN PDF p133; unit 1388 -->

Description

<!-- source: EN PDF p133; unit 1389 -->

Ce module ajuste le contraste d'image, qui est généralement utilisé lorsque le contraste n'est pas suffisant après le dégazage.

<!-- source: EN PDF p133; unit 1390 -->

Membres

<!-- source: EN PDF p134; unit 1391 -->

| Nom du membre | Descriptif |
| --- | --- |
| en | Interrupteur de fonction Hist |
| hist_para_en | Interrupteur de commande d'étirement d'histogramme |
| HistData | paramètre de débogage de l'hist |

<!-- source: EN PDF p134; unit 1392 -->

| Nom du membre | Descriptif |
| --- | --- |
| EnvLv | Brillante ambiante |
| EnvLv_len | Longueur du tableau EnvLv |
| hist_gratio | Histogramme stretch multiple, coefficient de contrôle de l'égalisation de l'histogramme, plage de valeurs [0, 32] |
| hist_gratio_len | Longueur du tableau hist_gratio |
| hist_th_off | Le seuil statistique de l'histogramme varie de 0 à 255, et la valeur par défaut est 64 |
| hist_th_off_len | Longueur du tableau hist_th_off |
| hist_k | Le seuil d'amplification adaptatif de l'histogramme varie de 0 à 7, et la valeur par défaut est de 2 |
| hist_k_len | Longueur du tableau hist_k |
| hist_min | La valeur minimale du seuil statistique de l'histogramme, la plage de valeurs est [0,2], et la valeur par défaut est 0,016 |
| hist_min_len | Longueur du tableau hist_min |
| hist_scale | Coefficient de contrôle de l'égalisation des histogrammes, plage de valeurs [0, 32] |
| hist_scale_len | Longueur du tableau hist_scale |
| cfg_gratio | Le logiciel configure le multiplicateur d'étirement de l'histogramme et le coefficient de contrôle de l'égalisation de l'histogramme, et la plage de valeurs est [0, 32] |
| cfg_gratio_len | Longueur du tableau cfg_gratio |

<!-- source: EN PDF p134; unit 1393 -->

Précautions

<!-- source: EN PDF p134; unit 1394 -->

hist_para_en : Lorsque la valeur est 1, la hist_scale prend effet, mais la hist_gratio ne prend pas effet; Inversement, lorsque la valeur est 0, la hist_scale ne prend pas effet, la hist_gratio prend effet.

<!-- source: EN PDF p134; unit 1395 -->

hist_gratio: Plus la valeur est élevée, plus l'histogramme est tendu et plus la luminosité globale de l'image est élevée.

<!-- source: EN PDF p134; unit 1396 -->

hist_th_off : Plus la valeur est élevée, plus la valeur statistique de l'histogramme est grande et plus la luminosité globale de l'image est élevée.

<!-- source: EN PDF p134; unit 1397 -->

hist_k : Plus la valeur est élevée, plus la valeur statistique de l'histogramme est grande et plus la luminosité globale de l'image est élevée.

<!-- source: EN PDF p135; unit 1398 -->

hist_min: Plus la valeur est grande, plus la valeur statistique de l'histogramme est grande et plus la luminosité globale de l'image est élevée.

<!-- source: EN PDF p135; unit 1399 -->

#### 5.3 4.5.3 Étapes de débogage {#53---453-debugging-steps}

<!-- source: EN PDF p135; unit 1400 -->

Le débogage de Dehaze comprend principalement trois parties : le débogage de Dehaze, le débogage de Enhanced et le débogage de Hist.

<!-- source: EN PDF p135; unit 1401 -->

##### 5.3.1 4.5.3.1 Déboguement des dézazes {#531---4531-dehaze-debugging}

<!-- source: EN PDF p135; unit 1402 -->

Description

<!-- source: EN PDF p135; unit 1403 -->

L'intensité de décompression est recommandée pour être ajustée par les trois paramètres suivants. Les trois paramètres suivants varient selon ISO. Pendant le processus de réglage, le cfg_alpha doit être réglé à 1.

<!-- source: EN PDF p135; unit 1404 -->

Membres

<!-- source: EN PDF p135; unit 1405 -->

| Nom du membre | Descriptif |
| --- | --- |
| cfg_wt | Configuration du logiciel wt, force de déchiquetage des images |
| cfg_air | Configuration du logiciel air, coefficient de barrière immatérielle atmosphérique |
| cfg_tmax | Configuration du logiciel tmax, dégazage maximum |

<!-- source: EN PDF p135; unit 1406 -->

Précautions

<!-- source: EN PDF p135; unit 1407 -->

1\.cfg_wt: Plus la valeur, plus la force de dégazage est grande, il convient de noter que wt est préférable de ne pas dépasser 0,9, dans la plupart des cas wt plus de 0,9 apparaîtra effet de traitement non naturel, à moins que le brouillard dans la scène soit très grand. (Comme indiqué dans la figure ci-dessous, de gauche à droite, Dehaze_en= 0, Dehaze_en = 1 et cfg_wt= 0,4, Dehaze_en = 1 et cfg_wt= 0,8)

<!-- source: EN PDF p135; unit 1408 -->

![Figure originale EN PDF 135](/docs/rockchip-isp30-tuning/assets/en-p135-X898.webp)

<!-- source: EN PDF p135; unit 1409 -->

Tableau de comparaison cfg_wt

<!-- source: EN PDF p135; unit 1410 -->

2\.cfg_air: Il peut également contrôler l'intensité de dhazing, et en même temps affecter l'effet de dhazing de la zone surexposée de l'image, qui est utilisé avec sw_dhaz_cfg_wt.

<!-- source: EN PDF p135; unit 1411 -->

Comme on peut le voir dans la figure ci-dessous, pour l'image d'entrée suivante, plus l'effet de dégazage à la jonction du ciel dans la cfg_air est naturel, plus l'effet de dégazage est naturel lorsque la cfg_air est 250, plus il n'y aura pas de problème de stratification intermédiaire, plus le débogage d'AIR se demande s'il y a un ciel et une zone de surexposition dans l'image, s'il y a besoin d'augmenter l'AIR, pour éviter le problème de stratification ou de perte de détails. (Comme indiqué dans la figure ci-dessous, de gauche à droite, Dehaze_en= 0, Dehaze_en= 1 et cfg_air= 200, Dehaze_en= 1 et cfg_air= 250)

<!-- source: EN PDF p136; unit 1412 -->

![Original EN PDF figure 136](/docs/rockchip-isp30-tuning/assets/en-p136-X903.webp)

<!-- source: EN PDF p136; unit 1413 -->

Tableau de comparaison cfg_air

<!-- source: EN PDF p136; unit 1414 -->

3\.cfg_tmax: Plus la valeur est petite, plus la force de dhazing est grande dans la profondeur de la direction du champ et plus la valeur est grande, plus la force de dhazing est petite dans la profondeur de la direction du champ.

<!-- source: EN PDF p136; unit 1415 -->

Comme on peut le voir dans la figure ci-dessous, lorsque le cfg_tmax est 0,1, le brouillard dans la profondeur de la direction du champ est enlevé relativement proprement, certains détails peuvent déjà être vus, et lorsque le cfg_tmax est 0,5, il est beaucoup plus faible, le brouillard dans la profondeur de la direction du champ n'est pas enlevé autant que possible, en supprimant trop de détruire la couche de l'image, habituellement 0,2 est une valeur plus appropriée. (Comme le montre la figure ci-dessous, de gauche à droite, Dehaze_en= 0, Dehaze_en= 1 et cfg_tmax= 0,1, Dehaze_en= 1 et cfg_tmax= 0,5)

<!-- source: EN PDF p136; unit 1416 -->

![Original EN PDF figure 136](/docs/rockchip-isp30-tuning/assets/en-p136-X904.webp)

<!-- source: EN PDF p136; unit 1417 -->

Tableau de comparaison cfg_tmax

<!-- source: EN PDF p136; unit 1418 -->

##### 5.3.2 4.5.3.2 Débogage amélioré {#532---4532-enhanced-debugging}

<!-- source: EN PDF p136; unit 1419 -->

Description

<!-- source: EN PDF p136; unit 1420 -->

L'amélioration du contraste universel est ajustée par enhance_value. enhance_value varie selon ISO.

<!-- source: EN PDF p136; unit 1421 -->

Membres

<!-- source: EN PDF p136; unit 1422 -->

| Nom du membre | Descriptif |
| --- | --- |
| enhance_value | Force de contraste générale |
| enhance_chroma | Paramètres de réglage améliorés pour la chromaticité |
| enh_curve | Courbe basse fréquence |

<!-- source: EN PDF p136; unit 1423 -->

Précautions

<!-- source: EN PDF p136; unit 1424 -->

1\.enhance_value: Plus la valeur est grande, plus le contraste est fort. (Comme indiqué dans la figure ci-dessous, de gauche à droite, Enhance_en = 0, Enhance_en = 1 et enhance_value = 1,5)

<!-- source: EN PDF p137; unit 1425 -->

![Original EN PDF figure 137](/docs/rockchip-isp30-tuning/assets/en-p137-X908.webp)

<!-- source: EN PDF p137; unit 1426 -->

Tableau de comparaison enhance_value

<!-- source: EN PDF p137; unit 1427 -->

2\.enhance_chroma: Plus la saturation est grande, plus la saturation est élevée (comme le montre la figure ci-dessous, de gauche à droite, Enhance_en = 0, Enhance_en = 1 et enhance_chroma = 1,5)

<!-- source: EN PDF p137; unit 1428 -->

![Original EN PDF figure 137](/docs/rockchip-isp30-tuning/assets/en-p137-X909.webp)

<!-- source: EN PDF p137; unit 1429 -->

Tableau de comparaison enhance_chroma

<!-- source: EN PDF p137; unit 1430 -->

3\.enh_curve:La luminosité et le contraste de la zone noire peuvent être améliorés en abaissant le paramètre de zone sombre.

<!-- source: EN PDF p137; unit 1431 -->

##### 5.3.3 4.5.3.3 Déboguement du histuring {#533---4533-hist-debugging}

<!-- source: EN PDF p137; unit 1432 -->

Description

<!-- source: EN PDF p137; unit 1433 -->

Histogramme égalisation Hist recommande de régler par les deux paramètres suivants. Les deux paramètres suivants varient selon ISO. Pendant le processus de réglage, le cfg_alpha doit être réglé à 1.

<!-- source: EN PDF p137; unit 1434 -->

Membres

<!-- source: EN PDF p137; unit 1435 -->

| Nom du membre | Descriptif |
| --- | --- |
| cfg_gratio | Configuration du logiciel multiplicateur d'histogramme, facteur de contrôle d'égalisation de l'histogramme |

<!-- source: EN PDF p137; unit 1436 -->

Précautions

<!-- source: EN PDF p137; unit 1437 -->

cfg_gratio: En relation avec WT, la plus grande WT Gratio, la plus grande la GT, la plus petite la GRATIO, la plus petite la GT. Les paramètres sont trop grands pour rendre l'effet contre nature, la couleur globale est bleue, et quelques autres détails seront perdus à nouveau, gratio est un coefficient d'étirement de l'histogramme, sa taille est liée à wt, la plus grande gratio wt doit être ajustée de façon appropriée, la plus petite gratio wt, pour éviter wt est plus petite mais configurée avec une gratio relativement grande. (Comme le montre la figure ci-dessous, de gauche à droite, Hist_en = 0, Hist_en = 1 et cfg_gratio = 0,768, Hist_en = 1 et cfg_gratio= 2)

<!-- source: EN PDF p138; unit 1438 -->

![Original EN PDF figure 138](/docs/rockchip-isp30-tuning/assets/en-p138-X913.webp)

<!-- source: EN PDF p138; unit 1439 -->

Tableau de comparaison cfg_gratio

<!-- source: EN PDF p138; unit 1440 -->

### 6. 4.6 DPCC {#6---46-dpcc}

<!-- source: EN PDF p138; unit 1441 -->

#### 6.1 4.6.1 Description de la caractéristique {#61---461-description-of-the-feature}

<!-- source: EN PDF p138; unit 1442 -->

Le module DPCC comprend le PSI DPCC et le capteur DPCC.

<!-- source: EN PDF p138; unit 1443 -->

![Original EN PDF figure 138](/docs/rockchip-isp30-tuning/assets/en-p138-X914.webp)

<!-- source: EN PDF p138; unit 1444 -->

##### 6.1.1 4.6.1.1 PSI DPCC {#611---4611-isp-dpcc}

<!-- source: EN PDF p138; unit 1445 -->

Le module matériel ISP DPCC fournit six algorithmes de détermination des pixels morts, à savoir RK, LC, PG, RND, RG et RO, pour détecter les pixels morts et supprimer les pixels morts après détection. Chaque algorithme de décision a un réglage indépendant des paramètres de commutation et de seuil. Les six algorithmes de détermination des pixels morts peuvent détecter des points lumineux, des taches sombres et des pixels morts dynamiques, et les capacités de détection sont différentes pour différents pixels morts. RO et PG sont plus efficaces pour deux types de pixels morts de points lumineux et de taches sombres simples, et RK, RG et RND sont plus efficaces pour plusieurs pixels morts.

<!-- source: EN PDF p138; unit 1446 -->

Soutenir six algorithmes de détermination des pixels morts, sélectionner plusieurs activations d'algorithmes et combiner en un schéma de détermination des pixels morts. Lorsque tous les algorithmes de détermination des pixels morts activés par le schéma sont jugés être des pixels morts, le point est déterminé comme étant des pixels morts par le schéma. Par exemple, si les quatre algorithmes RK, LC, PG, RND peuvent être utilisés, les conditions des quatre algorithmes doivent être remplies pour déterminer que le point à mesurer est une valeur morte. Voici un schéma de détermination du pixel mort qui permet six algorithmes de détermination du pixel mort.

<!-- source: EN PDF p139; unit 1447 -->

<!-- source: EN PDF p139; unit 1448 -->

![Original EN PDF figure 139](/docs/rockchip-isp30-tuning/assets/en-p139-X921.webp)

<!-- source: EN PDF p139; unit 1449 -->

Le module DPCC de l'ISP prend en charge jusqu'à trois schémas de détermination du pixel mort configurables (Set1~3) et un schéma de décision du pixel mort (fix_set) qui ne supporte que la combinaison d'algorithme de détermination du pixel mort fixe activée par le commutateur, pour un total de quatre schémas de décision. Tant que le pixel à mesurer est jugé comme un pixel mort par tout schéma de détermination du pixel mort, il est jugé comme un pixel mort par le module DPCC et effectue une action de compensation du pixel mort.

<!-- source: EN PDF p139; unit 1450 -->

![Original EN PDF figure 139](/assets/localized/figures/en/cd459b250334e8730729.webp)

<!-- source: EN PDF p139; unit 1451 -->

###### 6.1.1.1   4.6.1.1.1 Expert_mode {#6111---46111-expert_mode}

<!-- source: EN PDF p139; unit 1452 -->

En mode Expert_mode, les utilisateurs peuvent configurer directement le matériel ISP DPCC, qui comprend principalement quatre systèmes de détermination de pixel morts : fix_set, set1, set2 et set3.

<!-- source: EN PDF p139; unit 1453 -->

<!-- source: EN PDF p139; unit 1454 -->

###### 6.1.1.2   4.6.1.1.2 Fast_mode {#6112---46112-fast_mode}

<!-- source: EN PDF p139; unit 1455 -->

Le mode Fast_mode est un mode de travail pour la différenciation du type de pixel mort organisé par RK sur la base de l'abstraction de chaque algorithme de détermination de pixel mort du module matériel ISP DPCC, qui comprend principalement les méthodes suivantes:

<!-- source: EN PDF p139; unit 1456 -->

Single_level: Pour le mode plus efficace pour un pixel mort isolé unique, seul le schéma de détermination du pixel mort Set1 est activé, ce qui permet six algorithmes de détermination du pixel mort, et à mesure que le niveau augmente, le nombre d'algorithmes utilisés diminue, le seuil change et la capacité de supprimer les pixels morts est plus forte;

<!-- source: EN PDF p140; unit 1457 -->

Double_level : Un motif valide pour deux pixels morts adjacents, comme un cluster de pixel mort de 1x2, 2x1. Parmi eux, seul le système de détermination du pixel mort Set2 est activé, ce qui permet de déterminer quatre algorithmes de détermination du pixel mort tels que RK, LC, PG, RND, RO et avec l'augmentation du niveau, les changements de seuil et la capacité d'enlever les pixels morts sont plus forts;

<!-- source: EN PDF p140; unit 1458 -->

Triple_leve: Les clusters de pixel morts pour trois pixels ou plus dans un quartier sont plus efficaces. Parmi eux, le schéma de détermination de pixel morts Set3 et fix_set sont activés, dans lequel set3 utilise RK, PG, RND, RO quatre algorithmes de détermination de pixel morts, avec l'augmentation du niveau, les changements de seuil et la capacité de supprimer les pixels morts est plus forte.

<!-- source: EN PDF p140; unit 1459 -->

Comme les trois modes ci-dessus ne sont pas dupliqués dans le système de détermination matérielle du pixel mort, ils sont autorisés à être activés en même temps, mais le Triple_level augmentera la résistance des Double_level et Single_level, et le Double_level augmentera la résistance du Single_level.

<!-- source: EN PDF p140; unit 1460 -->

![Original EN PDF figure 140](/docs/rockchip-isp30-tuning/assets/en-p140-X929.webp)

<!-- source: EN PDF p140; unit 1461 -->

##### 6.1.2 4.6.1.2 Capteur DPCC {#612---4612-sensor-dpcc}

<!-- source: EN PDF p140; unit 1462 -->

Le capteur DPCC est la fonction DPCC qui vient avec le côté capteur, et dans le cas de l'assistance de mise en œuvre du pilote de capteur, AIQ prend en charge le contrôle du module DPCC côté capteur à travers les paramètres sous le module dans le fichier de paramètres JSON.

<!-- source: EN PDF p140; unit 1463 -->

<!-- source: EN PDF p140; unit 1464 -->

#### 6.2 4.6.2 Paramètres clés {#62---462-key-parameters}

<!-- source: EN PDF p140; unit 1465 -->

##### 6.2.1 4.6.2.1 Activer {#621---4621-enable}

<!-- source: EN PDF p140; unit 1466 -->

Description

<!-- source: EN PDF p140; unit 1467 -->

Fonction de commutation DPCC

<!-- source: EN PDF p140; unit 1468 -->

0: Arrêt

<!-- source: EN PDF p140; unit 1469 -->

1: Ouvrir

<!-- source: EN PDF p140; unit 1470 -->

Membres

<!-- source: EN PDF p140; unit 1471 -->

Précautions

<!-- source: EN PDF p141; unit 1472 -->

##### 6.2.2   4.6.2.2 Fast_mode {#622---4622-fast_mode}

<!-- source: EN PDF p141; unit 1473 -->

Description

<!-- source: EN PDF p141; unit 1474 -->

Utilisez cette section pour ajuster les paramètres pertinents du Fast_mode.

<!-- source: EN PDF p141; unit 1475 -->

Membres

<!-- source: EN PDF p141; unit 1476 -->

| Nom du membre | Descriptif |
| --- | --- |
| Fast_mode_enable | Fonction de commutateur Fast_mode, 0: désactivé, 1: activé |
| ISO | ISO Environnement |
| Single_enable | Interrupteur de suppression de pixel mort, 0: éteint, 1: allumé |
| Single_level | Force d'enlèvement de pixel mort, plage de valeurs [0, 10] |
| Double_enable | Double interrupteur de suppression de pixel mort, 0: désactivé, 1: activé |
| Double_level | Force de suppression double mort du pixel, plage de valeurs [0, 10] |
| Triple_enable | Interrupteur de suppression multi-morts, 0: désactivé, 1: activé |
| Triple_level | Force d'enlèvement de pixel mort multiple, plage de valeurs [0, 10] |

<!-- source: EN PDF p141; unit 1477 -->

Précautions

<!-- source: EN PDF p141; unit 1478 -->

Fast_mode_enable : Lorsque la valeur est 0, la Fast_mode est désactivée et la Expert_mode est activée; Inversement, lorsque la valeur est 1, la Fast_mode est activée et la Expert_mode est désactivée.

<!-- source: EN PDF p141; unit 1479 -->

Les pixels morts doubles et les pixels morts multiples se réfèrent à plusieurs pixels morts l'un dans l'autre.

<!-- source: EN PDF p141; unit 1480 -->

Force de suppression du pixel mort, 0 signifie aucun traitement, 1 ~10 représente une force de suppression du pixel mort d'intensité différente, plus la valeur est élevée, plus la force est grande.

<!-- source: EN PDF p141; unit 1481 -->

Si vous n'utilisez pas le Fast_mode pour obtenir la pression souhaitée, utilisez Expert_mode.

<!-- source: EN PDF p141; unit 1482 -->

##### 6.2.3   4.6.2.3 Expert_mode {#623---4623-expert_mode}

<!-- source: EN PDF p141; unit 1483 -->

Description

<!-- source: EN PDF p141; unit 1484 -->

Utilisez cette section pour ajuster les paramètres pertinents du Expert_mode.

<!-- source: EN PDF p141; unit 1485 -->

Membres

<!-- source: EN PDF p142; unit 1486 -->

| Nom du membre | Descriptif |
| --- | --- |
| stage1_Enable | Valeur par défaut 1 |
| grayscale_mode | Interrupteur en mode noir et blanc, 0: éteint, 1: allumé |
| rk_out_sel | L'utilisation de ro_lim dans l'algorithme de pixel mort RK, 0:ro_lim1,1:ro_lim2,2:ro_lim3 |
| dpcc_out_sel | Mode de correction du pixel mort, 0: mode médian, 1: mode RK |
| stage1_rb_3x3 | Valeur par défaut : 0 |
| stage1_g_3x3 | Valeur par défaut : 0 |
| stage1_inc_rb_center | Lorsque le canal rouge/bleu est enlevé pour les pixels morts en mode médian, si inclure le point à supprimer, 0:Non, 1:Oui, la valeur par défaut est 1 |
| stage1_inc_g_center | Lorsque le canal vert supprime les pixels morts en mode médian, si vous devez inclure les points à supprimer, 0:Non, 1:Oui, la valeur par défaut est 1 |
| ensemble | Conditions du scénario |

<!-- source: EN PDF p142; unit 1487 -->

Précautions

<!-- source: EN PDF p142; unit 1488 -->

grayscale_mode: Lorsque le capteur est coloré, réglé à 0; Inversement, lorsque le capteur est noir et blanc, il est réglé à 1.

<!-- source: EN PDF p142; unit 1489 -->

###### 6.2.3.1 4.6.3.3.1 Mise en œuvre {#6231---46231-setenable}

<!-- source: EN PDF p142; unit 1490 -->

Description

<!-- source: EN PDF p142; unit 1491 -->

Quatre commutateurs de schéma dans le Expert_mode.

<!-- source: EN PDF p142; unit 1492 -->

Membres

<!-- source: EN PDF p142; unit 1493 -->

| Nom du membre | Descriptif |
| --- | --- |
| ISO | ISO Environnement |
| stage1_use_fix_set | Interrupteur de pixel mort intégré, 0: éteint, 1: allumé |
| stage1_use_set3 | Le troisième pixel mort de l'arrêt de la condition dans le set_cell, 0: désactivé, 1: ouvert |
| stage1_use_set2 | Le deuxième pixel mort condition de jugement interrupteur dans le set_cell, 0: désactivé, 1: sur |
| stage1_use_set1 | Le premier interrupteur mort de la condition de jugement pixel dans le set_cell, 0: désactivé, 1: sur |

<!-- source: EN PDF p142; unit 1494 -->

Précautions

<!-- source: EN PDF p142; unit 1495 -->

###### 6.2.3.2 4.6.2.3.2 ensemble {#6232---46232-set}

<!-- source: EN PDF p142; unit 1496 -->

Description

<!-- source: EN PDF p142; unit 1497 -->

Dans cette partie, le seuil des conditions de pixel morts peut être ajusté, notamment six conditions de jugement de RK, LC, PG, RND, RG et RO, et la relation entre les six conditions est et.

<!-- source: EN PDF p143; unit 1498 -->

![Figure 143 du document original EN PDF](/docs/rockchip-isp30-tuning/assets/en-p143-X944.webp)

<!-- source: EN PDF p143; unit 1499 -->

Schéma de bloc set_cell

<!-- source: EN PDF p143; unit 1500 -->

Membres

<!-- source: EN PDF p143; unit 1501 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK | Algorithme de détermination du pixel mort de RK |
| LC | LC algorithme de détermination du pixel mort |
| PG | Algorithme de détermination du pixel mort de PG |
| RNG | Algorithme de détermination des pixels morts RND |
| RG | Algorithme de détermination du pixel mort RG |
| RO | RO algorithme de détermination du pixel mort |

<!-- source: EN PDF p143; unit 1502 -->

Précautions

<!-- source: EN PDF p143; unit 1503 -->

###### 6.2.3.2.1 4.6.2.3.2.1 RK {#62321-462321-rk}

<!-- source: EN PDF p143; unit 1504 -->

Description

<!-- source: EN PDF p143; unit 1505 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RK dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p143; unit 1506 -->

Membres

<!-- source: EN PDF p143; unit 1507 -->

| Nom du membre | Descriptif |
| --- | --- |
| RK_red_blue_enable | RK mort pixel de détermination algorithme rouge / canal bleu interrupteur, 0: désactivé, 1: sur |
| RK_green_enable | RK pixel mort de détermination algorithme interrupteur canal vert, 0: désactivé, 1: sur |
| rb_sw_mindis | Algorithme de détermination du pixel mort RK rouge/bleu seuil 1, plage de valeurs [0,255] |
| g_sw_mindis | Le seuil du canal vert de l'algorithme de détermination du pixel mort de RK est 1, et la plage de valeurs est [0,255] |
| sw_dis_scale_min | Algorithme de détermination du pixel mort RK seuil 2, plage de valeurs [0,63] |
| sw_dis_scale_max | RK seuil de détermination du pixel mort 3, plage de valeurs [0,63] |

<!-- source: EN PDF p144; unit 1508 -->

Précautions

<!-- source: EN PDF p144; unit 1509 -->

###### 6.2.3.2.2 4.6.2.3.2.2 CL {#62322-462322-lc}

<!-- source: EN PDF p144; unit 1510 -->

Description

<!-- source: EN PDF p144; unit 1511 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme LC dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p144; unit 1512 -->

Membres

<!-- source: EN PDF p144; unit 1513 -->

| Nom du membre | Descriptif |
| --- | --- |
| LC_red_blue_enable | LC pixel mort algorithme de détermination interrupteur canal rouge/bleu, 0: désactivé, 1: sur |
| LC_green_enable | LC pixel mort de détermination algorithme interrupteur canal vert, 0: désactivé, 1: en marche |
| rb_line_thr | LC dat pixel determination algorithme rouge/bleu canal seuil, plage de valeurs [0,255], valeur par défaut 16 |
| g_line_thr | LC dat pixel determination algorithme vert canal seuil, plage de valeurs [0,255], valeur par défaut 12 |
| rb_line_mad_fac | LC d'algorithme de détermination du pixel mort coefficient canal rouge/bleu, plage de valeurs [0,63], valeur par défaut 34 |
| g_line_mad_fac | Le coefficient de canal vert de l'algorithme de détermination du pixel mort de la LC, plage de valeurs [0,63], valeur par défaut 16 |

<!-- source: EN PDF p144; unit 1514 -->

Précautions

<!-- source: EN PDF p144; unit 1515 -->

###### 6.2.3.2.3 4.6.2.3.2.3 PG {#62323-462323-pg}

<!-- source: EN PDF p144; unit 1516 -->

Description

<!-- source: EN PDF p144; unit 1517 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme PG dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p144; unit 1518 -->

Membres

<!-- source: EN PDF p144; unit 1519 -->

| Nom du membre | Descriptif |
| --- | --- |
| PG_red_blue_enable | PG mort pixel de détermination algorithme rouge / canal bleu interrupteur, 0: désactivé, 1: sur |
| PG_green_enable | PG mort pixel de détermination algorithme interrupteur canal vert, 0: désactivé, 1: sur |
| rb_pg_fac | PG dor pixel determination algorithme rouge/bleu canal coefficient, plage de valeurs [0,63], valeur par défaut 4 |
| g_pg_fac | PG dor pixel de détermination algorithme coefficient de canal vert, plage de valeurs [0,63], valeur par défaut 3 |

<!-- source: EN PDF p144; unit 1520 -->

Précautions

<!-- source: EN PDF p144; unit 1521 -->

###### 6.2.3.2.4 4.6.2.3.2.4 RND {#62324-462324-rnd}

<!-- source: EN PDF p144; unit 1522 -->

Description

<!-- source: EN PDF p144; unit 1523 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RND dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p145; unit 1524 -->

Membres

<!-- source: EN PDF p145; unit 1525 -->

| Nom du membre | Descriptif |
| --- | --- |
| RND_red_blue_enable | RND pixel mort algorithme de détermination rouge/bleu canal interrupteur, 0: désactivé, 1: sur |
| RND_green_enable | RND pixel mort de détermination algorithme interrupteur canal vert, 0: désactivé, 1: sur |
| rb_rnd_thr | Algorithme de détermination du pixel mort RND seuil de canal rouge/bleu, plage de valeurs [0,255], valeur par défaut 8 |
| g_rnd_thr | Le seuil de canal vert de l'algorithme de détermination du pixel mort RND, la plage de valeurs est [0,255] et la valeur par défaut est 8 |
| rb_rnd_offs | RND dor pixel de détermination algorithme rouge/bleu canal valeur offset, plage de valeurs [0,3], valeur par défaut 3 |
| g_rnd_offs | La valeur de décalage du canal vert de l'algorithme de détermination du pixel mort RND, la plage de valeurs est [0,3] et la valeur par défaut est 3 |

<!-- source: EN PDF p145; unit 1526 -->

Précautions

<!-- source: EN PDF p145; unit 1527 -->

###### 6.2.3.2.5 4.6.2.3.2.5 RG {#62325-462325-rg}

<!-- source: EN PDF p145; unit 1528 -->

Description

<!-- source: EN PDF p145; unit 1529 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme RG dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p145; unit 1530 -->

Membres

<!-- source: EN PDF p145; unit 1531 -->

| Nom du membre | Descriptif |
| --- | --- |
| RG_red_blue_enable | RG pixel mort algorithme de détermination rouge/bleu canal interrupteur, 0: désactivé, 1: sur |
| RG_green_enable | RG pixel mort de détermination algorithme interrupteur canal vert, 0: désactivé, 1: sur |
| rb_rg_fac | Algorithme de détermination du pixel mort RG coefficient canal rouge/bleu, plage de valeurs [0,63], valeur par défaut 8 |
| g_rg_fac | Le coefficient de canal vert de l'algorithme de détermination du pixel mort de RG, la plage de valeurs [0,63], la valeur par défaut est de 8 |

<!-- source: EN PDF p145; unit 1532 -->

Précautions

<!-- source: EN PDF p145; unit 1533 -->

###### 6.2.3.2.6 4.6.2.3.2.6 RO {#62326-462326-ro}

<!-- source: EN PDF p145; unit 1534 -->

Description

<!-- source: EN PDF p145; unit 1535 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RO dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p145; unit 1536 -->

Membres

<!-- source: EN PDF p146; unit 1537 -->

| Nom du membre | Descriptif |
| --- | --- |
| RO_red_blue_enable | RO pixel mort algorithme de détermination rouge/bleu interrupteur canal, 0: désactivé, 1: sur |
| RO_green_enable | RO down pixel de détermination algorithme interrupteur de canal vert, 0: désactivé, 1: activé |
| rb_ro_lim | RO dor pixel determination algorithme rouge/bleu canal seuil, plage de valeurs [0,3], valeur par défaut 1 |
| g_ro_lim | RO dat pixel determination algorithme vert canal seuil, plage de valeurs [0,3], valeur par défaut 1 |

<!-- source: EN PDF p146; unit 1538 -->

Précautions

<!-- source: EN PDF p146; unit 1539 -->

##### 6.2.4   4.6.2.5 sensor_dpcc {#624---4625-sensor_dpcc}

<!-- source: EN PDF p146; unit 1540 -->

Description

<!-- source: EN PDF p146; unit 1541 -->

Cette section vous permet de régler la force d'enlèvement du pixel mort du capteur lui-même.

<!-- source: EN PDF p146; unit 1542 -->

Membres

<!-- source: EN PDF p146; unit 1543 -->

| Nom du membre | Descriptif |
| --- | --- |
| sensor_dpcc_auto_en | Fonction de commande DPCC du capteur, 0: désactivé, 1: activé |
| max_level | Force maximale pour supprimer les pixels morts |
| ISO | ISO Environnement |
| level_single | Supprimer la force individuelle de pixel mort |
| level_multiple | Supprimer plusieurs forces de pixel morts |

<!-- source: EN PDF p146; unit 1544 -->

Précautions

<!-- source: EN PDF p146; unit 1545 -->

#### 6.3 4.6.3 Étapes de débogage {#63---463-debugging-steps}

<!-- source: EN PDF p146; unit 1546 -->

Le débogage DPCC comprend principalement trois parties : Fast_mode, Expert_mode et sensor_dpcc. Fast_mode et Expert_mode sont mutuellement exclusifs, déterminés par le Fast_mode_enable dans le débogage Fast_mode, lorsque la valeur Fast_mode_enable est 0, le Fast_mode est fermé et le Expert_mode est activé; Inversement, lorsque la valeur Fast_mode_enable est 1, le Fast_mode est activé et le Expert_mode fermé.

<!-- source: EN PDF p146; unit 1547 -->

Dans le processus de débogage réel, il est recommandé d'utiliser le Fast_mode pour enlever les pixels morts en premier, et si le Fast_mode ne peut pas obtenir la force de suppression de pixel morts souhaitée, alors utilisez Expert_mode.

<!-- source: EN PDF p147; unit 1548 -->

##### 6.3.1 4.6.3.1 Débogage Fast_mode {#631---4631-fast_mode-debugging}

<!-- source: EN PDF p147; unit 1549 -->

Description

<!-- source: EN PDF p147; unit 1550 -->

Dans Fast_mode, les pixels morts simples sont principalement enlevés par Single_level, deux pixels morts adjacents Double_level enlevés et plus de trois pixels morts adjacents Triple_level enlevés.

<!-- source: EN PDF p147; unit 1551 -->

Les trois fonctions ne s'affectent pas, mais Triple_level augmentera la force de la Double_level, et la Double_level augmentera la force de la Single_level.

<!-- source: EN PDF p147; unit 1552 -->

Membres

<!-- source: EN PDF p147; unit 1553 -->

| Nom du membre | Descriptif |
| --- | --- |
| Fast_mode_enable | Fonction de commutateur Fast_mode, 0: désactivé, 1: activé |
| Single_level | Force d'enlèvement de pixel mort, plage de valeurs [0, 10] |
| Double_level | Force de suppression double mort du pixel, plage de valeurs [0, 10] |
| Triple_level | Force d'enlèvement de pixel mort multiple, plage de valeurs [0, 10] |

<!-- source: EN PDF p147; unit 1554 -->

Précautions

<!-- source: EN PDF p147; unit 1555 -->

Force de suppression du pixel mort, 0 signifie aucun traitement, 1 ~10 représente une force de suppression du pixel mort d'intensité différente, plus la valeur est élevée, plus la force est grande.

<!-- source: EN PDF p147; unit 1556 -->

Lorsqu'un certain mode de pixel mort est activé, la force de suppression de pixel mort correspondante ne peut pas être 0. Par exemple, lorsque le Single_enable est activé, la valeur dans le Single_level ne peut pas être 0.

<!-- source: EN PDF p147; unit 1557 -->

##### 6.3.2 4.6.3.2 Débogage Expert_mode {#632---4632-expert_mode-debugging}

<!-- source: EN PDF p147; unit 1558 -->

Description

<!-- source: EN PDF p147; unit 1559 -->

Le Expert_mode est principalement enlevé par stage1_use_fix_set, stage1_use_set1, stage1_use_set2, stage1_use_set3 et set_cell pixels morts,

<!-- source: EN PDF p147; unit 1560 -->

Parmi eux, stage1_use_fix_set, stage1_use_set1, stage1_use_set2 et stage1_use_set3 sont quatre méthodes pour détecter les pixels morts, et les quatre méthodes ne s'affectent pas, c'est-à-dire que si les quatre méthodes sont activées, tant que l'une d'elles détecte un point comme un pixel mort, le point est un pixel mort.

<!-- source: EN PDF p147; unit 1561 -->

Les conditions de la méthode de détection stage1_use_fix_set sont fixées dans le matériel et les conditions des trois méthodes de stage1_use_set1, stage1_use_set2 et stage1_use_set3 correspondent respectivement à la cellule1, à la cellule2 et à la cellule3 dans la set_cell.

<!-- source: EN PDF p147; unit 1562 -->

Le set_cell contient six algorithmes de détermination du pixel mort de RK, LC, PG, RND, RG et RO, et la relation entre les six algorithmes est "et", c'est-à-dire que si les six conditions de jugement sont activées, le point à mesurer doit répondre à six conditions pour être jugé comme un pixel mort.

<!-- source: EN PDF p147; unit 1563 -->

Membres

<!-- source: EN PDF p148; unit 1564 -->

| Nom du membre | Descriptif |
| --- | --- |
| stage1_use_fix_set | Interrupteur de pixel mort intégré, 0: éteint, 1: allumé |
| stage1_use_set1 | Le premier interrupteur mort de la condition de jugement pixel dans le set_cell, 0: désactivé, 1: sur |
| stage1_use_set3 | Le troisième pixel mort de l'arrêt de la condition dans le set_cell, 0: désactivé, 1: ouvert |
| set_cell | Jugement pixel mort |

<!-- source: EN PDF p148; unit 1565 -->

Précautions

<!-- source: EN PDF p148; unit 1566 -->

Les six algorithmes de RK, LC, PG, RND, RG et RO sont divisés en canaux verts, rouges et bleus pour juger des pixels morts, et il est recommandé que les deux canaux soient activés et éteints synchronement.

<!-- source: EN PDF p148; unit 1567 -->

Les six algorithmes peuvent être activés et éteints indépendamment, et comme la relation entre les six algorithmes est "et", plus les algorithmes sont activés, moins il est probable qu'il s'agisse d'un pixel mort. Cependant, en raison de la présence de bruit, lorsque l'algorithme est activé moins, il peut y avoir "d'embranchement" dans l'image, c'est-à-dire, des lignes ondulées apparaissent sur les bords fixes de l'image, et il y a une différence entre les images. Par conséquent, dans l'utilisation réelle, il est recommandé d'activer au moins trois algorithmes sous chaque ensemble.

<!-- source: EN PDF p148; unit 1568 -->

###### 6.3.2.1 4.6.3.2.1 RK {#6321---46321-rk}

<!-- source: EN PDF p148; unit 1569 -->

Description

<!-- source: EN PDF p148; unit 1570 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RK dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p148; unit 1571 -->

Membres

<!-- source: EN PDF p148; unit 1572 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Interrupteur de l'algorithme de détermination du pixel mort RK, 0: désactivé, 1: activé |
| ro_lim | Valeur de compensation de l'algorithme de détermination du pixel mort RK, plage de valeurs [0,3] |
| sw_mindis | Algorithme de détermination du pixel mort RK seuil 1, plage de valeurs [0,255] |
| sw_dis_scale_min | Algorithme de détermination du pixel mort RK seuil 2, plage de valeurs [0,63] |
| sw_dis_scale_max | RK seuil de détermination du pixel mort 3, plage de valeurs [0,63] |

<!-- source: EN PDF p148; unit 1573 -->

Précautions

<!-- source: EN PDF p148; unit 1574 -->

ro_lim : Plus la valeur est grande, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p148; unit 1575 -->

sw_mindis : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p148; unit 1576 -->

sw_dis_scale_max : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p148; unit 1577 -->

sw_dis_scale_max : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p149; unit 1578 -->

###### 6.3.2.2.2 4.6.3.2.2 CL {#6322---46322-lc}

<!-- source: EN PDF p149; unit 1579 -->

Description

<!-- source: EN PDF p149; unit 1580 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme LC dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p149; unit 1581 -->

Membres

<!-- source: EN PDF p149; unit 1582 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | LC interrupteur de détermination du pixel mort, 0: désactivé, 1: activé |
| line_thr | LC seuil de canal de détermination du pixel mort, plage de valeurs [0,255], valeur par défaut 12 |
| line_mad_fac | LC valeur de l'algorithme de détermination du pixel mort coefficient de canal, plage de valeurs [0,63], valeur par défaut 16 |

<!-- source: EN PDF p149; unit 1583 -->

Précautions

<!-- source: EN PDF p149; unit 1584 -->

line_thr : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p149; unit 1585 -->

line_mad_fac : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p149; unit 1586 -->

###### 6.3.2.3.2.3 PG {#6323---46323-pg}

<!-- source: EN PDF p149; unit 1587 -->

Description

<!-- source: EN PDF p149; unit 1588 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme PG dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p149; unit 1589 -->

Membres

<!-- source: EN PDF p149; unit 1590 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Interrupteur de l'algorithme de détermination du pixel mort de PG, 0: désactivé, 1: activé |
| pg_fac | PG dor pixel de détermination algorithme coefficient de canal, plage de valeurs [0,63], valeur par défaut 3 |

<!-- source: EN PDF p149; unit 1591 -->

Précautions

<!-- source: EN PDF p149; unit 1592 -->

pg_fac : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p149; unit 1593 -->

###### 6.3.2.4 4.6.3.2.4 RND {#6324---46324-rnd}

<!-- source: EN PDF p149; unit 1594 -->

Description

<!-- source: EN PDF p149; unit 1595 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RND dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p149; unit 1596 -->

Membres

<!-- source: EN PDF p150; unit 1597 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Interrupteur de détermination du pixel mort RND, 0: désactivé, 1: activé |
| rnd_thr | RND dor pixel determination algorithme canal seuil, plage de valeurs [0,255], valeur par défaut 8 |
| rnd_offs | Valeur de décalage du canal, plage de valeurs [0,3], valeur par défaut 3 |

<!-- source: EN PDF p150; unit 1598 -->

Précautions

<!-- source: EN PDF p150; unit 1599 -->

rnd_thr : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p150; unit 1600 -->

rnd_offs : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p150; unit 1601 -->

###### 6.3.2.5 4.6.3.2.5 RG {#6325---46325-rg}

<!-- source: EN PDF p150; unit 1602 -->

Description

<!-- source: EN PDF p150; unit 1603 -->

Cette section vous permet d'ajuster les paramètres de l'algorithme RG dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p150; unit 1604 -->

Membres

<!-- source: EN PDF p150; unit 1605 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | Interrupteur de l'algorithme de détermination du pixel mort RG, 0: désactivé, 1: activé |
| rg_fac | RG dor pixel de détermination algorithme coefficient de canal, plage de valeurs [0,63], valeur par défaut 8 |

<!-- source: EN PDF p150; unit 1606 -->

Précautions

<!-- source: EN PDF p150; unit 1607 -->

rg_fac : Plus la valeur est petite, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p150; unit 1608 -->

###### 6.3.2.6 4.6.3.2.6 RO {#6326---46326-ro}

<!-- source: EN PDF p150; unit 1609 -->

Description

<!-- source: EN PDF p150; unit 1610 -->

Cette section vous permet d'ajuster les paramètres liés à l'algorithme RO dans l'algorithme de détection des pixels morts.

<!-- source: EN PDF p150; unit 1611 -->

Membres

<!-- source: EN PDF p150; unit 1612 -->

| Nom du membre | Descriptif |
| --- | --- |
| activer | RO dor pixel de détermination du canal de l'algorithme, 0: désactivé, 1: activé |
| ro_lim | RO dat pixel determination algorithm med seuil canal, plage de valeurs [0,3], valeur par défaut 1 |

<!-- source: EN PDF p150; unit 1613 -->

Précautions

<!-- source: EN PDF p151; unit 1614 -->

ro_lim : Plus la valeur est grande, plus il est facile de juger comme un pixel mort.

<!-- source: EN PDF p151; unit 1615 -->

##### 6.3.3 4.6.3.3 Débogage sensor_dpcc {#633---4633-sensor_dpcc-debugging}

<!-- source: EN PDF p151; unit 1616 -->

Description

<!-- source: EN PDF p151; unit 1617 -->

sensor_dpcc contrôle principalement la fonction de suppression des pixels morts du côté du capteur à travers max_level, level_single et level_multiple. Cette fonction exige que le capteur lui-même ait la fonction de suppression des pixels morts, et la configuration du pilote est terminée avant qu'il puisse être utilisé.

<!-- source: EN PDF p151; unit 1618 -->

Membres

<!-- source: EN PDF p151; unit 1619 -->

| Nom du membre | Descriptif |
| --- | --- |
| max_level | Force maximale pour supprimer les pixels morts |
| level_single | Supprimer la force individuelle de pixel mort |
| level_multiple | Supprimer plusieurs forces de pixel morts |

<!-- source: EN PDF p151; unit 1620 -->

Précautions

<!-- source: EN PDF p151; unit 1621 -->

max_level : Définir la valeur maximale de la force de retrait du pixel mort à l'extrémité du capteur, principalement pour subdiviser un seul niveau de force de retrait du pixel mort.

<!-- source: EN PDF p151; unit 1622 -->

L'intensité de level_single et level_multiple ne peut pas dépasser max_level.

<!-- source: EN PDF p151; unit 1623 -->

### 7. 4.7 Gamma {#7---47-gamma}

<!-- source: EN PDF p151; unit 1624 -->

#### 7.1 4.7.1 Description de l ' élément {#71---471-feature-description}

<!-- source: EN PDF p151; unit 1625 -->

Les courbes Gamma sont ajustées avec ce module, y compris trois courbes Gamma, curve_normal, curve_hdr et curve_night.

<!-- source: EN PDF p151; unit 1626 -->

<!-- source: EN PDF p151; unit 1627 -->

![Page originale EN PDF figure 151](/docs/rockchip-isp30-tuning/assets/en-p151-X977.webp)

<!-- source: EN PDF p151; unit 1628 -->

Diagramme de bloc GAMMA

<!-- source: EN PDF p152; unit 1629 -->

#### 7.2 4.7.2 Paramètres clés {#72---472-key-parameters}

<!-- source: EN PDF p152; unit 1630 -->

##### 7.2.1   4.7.2.1 Gamma_en {#721---4721-gamma_en}

<!-- source: EN PDF p152; unit 1631 -->

Description

<!-- source: EN PDF p152; unit 1632 -->

Fonction de commutateur gamma

<!-- source: EN PDF p152; unit 1633 -->

0: Arrêt

<!-- source: EN PDF p152; unit 1634 -->

1: Ouvrir

<!-- source: EN PDF p152; unit 1635 -->

Membres

<!-- source: EN PDF p152; unit 1636 -->

Précautions

<!-- source: EN PDF p152; unit 1637 -->

##### 7.2.2   4.7.2.2 Gamma_out_offset {#722---4722-gamma_out_offset}

<!-- source: EN PDF p152; unit 1638 -->

Description

<!-- source: EN PDF p152; unit 1639 -->

Fonction de correction de courbe de gamma, plage de valeurs [-2048, 2048], valeur par défaut 0.

<!-- source: EN PDF p152; unit 1640 -->

Membres

<!-- source: EN PDF p152; unit 1641 -->

Précautions

<!-- source: EN PDF p152; unit 1642 -->

La courbe gamma finale utilisée est Gamma_curve-Gamma_out_offset.

<!-- source: EN PDF p152; unit 1643 -->

##### 7.2.3   4.7.2.3 Gamma_curve {#723---4723-gamma_curve}

<!-- source: EN PDF p152; unit 1644 -->

Description

<!-- source: EN PDF p152; unit 1645 -->

Valeur de l'axe Y, plage de valeurs [0,4095], courbe Gamma 49 points.

<!-- source: EN PDF p152; unit 1646 -->

Membres

<!-- source: EN PDF p152; unit 1647 -->

Précautions

<!-- source: EN PDF p152; unit 1648 -->

Le point d'axe des X de la courbe Gamma est fixé à 49 points, c'est-à-dire

<!-- source: EN PDF p152; unit 1649 -->

```c
  int X_isp30[49] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 20, 24, 28, 32,
  40, 48, 56, 64, 80, 96, 112, 128, 160, 192, 224, 256, 320, 384, 448, 512, 640,
  768, 896, 1024, 1280, 1536, 1792, 2048, 2304, 2560, 2816, 3072, 3328, 3584, 3840,
  4095};
```

<!-- source: EN PDF p152; unit 1650 -->

#### 7.3 4.7.3 Étapes de débogage {#73---473-debugging-steps}

<!-- source: EN PDF p153; unit 1651 -->

### 8. 4.8 Débarquement {#8---48-debayer}

<!-- source: EN PDF p153; unit 1652 -->

#### 8.1 4.8.1 Description de la caractéristique {#81---481-feature-description}

<!-- source: EN PDF p153; unit 1653 -->

Puisque la plupart des caméras de couleur utilisent un seul capteur pour obtenir des informations d'image, et chaque surface du capteur est recouverte d'un CFA (Couleur Filter Array), de sorte que chaque pixel ne peut obtenir qu'une des trois couleurs primaires de R, G et B. Comme un seul composant de couleur par pixel du tableau de filtres de couleur est connu, pour obtenir une image de couleur, les deux autres composants de couleur manquants doivent être interpolés en utilisant les informations de couleur connues, un processus appelé démosaïque (Debayer ou Demosaic). Le module prend en charge quatre modes de configuration : RGGB, BGGR, GRBG et gbrg, et ne supporte pas le mode RGBIR.

<!-- source: EN PDF p153; unit 1654 -->

![Document original EN PDF figure 153](/docs/rockchip-isp30-tuning/assets/en-p153-X991.webp)

<!-- source: EN PDF p153; unit 1655 -->

Voir fig. 4-10-1 Schéma de la fonction Debayer

<!-- source: EN PDF p153; unit 1656 -->

#### 8.2 4.8.2 Paramètres clés {#82---482-key-parameters}

<!-- source: EN PDF p153; unit 1657 -->

##### 8.2.1 Activer {#821---enable}

<!-- source: EN PDF p153; unit 1658 -->

Description

<!-- source: EN PDF p153; unit 1659 -->

Module Debayer active bit, 0: désactivé, 1: activé.

<!-- source: EN PDF p153; unit 1660 -->

##### 8.2.2   debayer_filter1 {#822---debayer_filter1}

<!-- source: EN PDF p153; unit 1661 -->

Description

<!-- source: EN PDF p153; unit 1662 -->

Filtre à gradient de basse fréquence, plage de valeurs [-8,7].

<!-- source: EN PDF p154; unit 1663 -->

##### 8.2.3   debayer_filter2 {#823---debayer_filter2}

<!-- source: EN PDF p154; unit 1664 -->

Description

<!-- source: EN PDF p154; unit 1665 -->

Filtre à gradient haute fréquence, plage de valeurs [-8,7].

<!-- source: EN PDF p154; unit 1666 -->

##### 8.2.4   debayer_gain_offset {#824---debayer_gain_offset}

<!-- source: EN PDF p154; unit 1667 -->

Description

<!-- source: EN PDF p154; unit 1668 -->

La valeur de compensation du gradient lors de l'affinage du poids dans le coefficient d'interpolation des canaux G est calculée, et la plage de valeurs est [0,15].

<!-- source: EN PDF p154; unit 1669 -->

##### 8.2.5 ISO {#825---iso}

<!-- source: EN PDF p154; unit 1670 -->

Description

<!-- source: EN PDF p154; unit 1671 -->

La valeur ISO du fichier actuel, la plage de valeurs est [50 2048].

<!-- source: EN PDF p154; unit 1672 -->

##### 8.2.6   sharp_strength {#826---sharp_strength}

<!-- source: EN PDF p154; unit 1673 -->

Description

<!-- source: EN PDF p154; unit 1674 -->

La valeur maximale du poids d'affûtage de l'interpolation du canal G se situe dans la plage [0,4].

<!-- source: EN PDF p154; unit 1675 -->

##### 8.2.7   debayer_hf_offset {#827---debayer_hf_offset}

<!-- source: EN PDF p154; unit 1676 -->

Description

<!-- source: EN PDF p154; unit 1677 -->

La valeur de compensation lors du calcul du gradient est comprise entre [0,4095].

<!-- source: EN PDF p154; unit 1678 -->

##### 8.2.8   debayer_offset {#828---debayer_offset}

<!-- source: EN PDF p154; unit 1679 -->

Description

<!-- source: EN PDF p154; unit 1680 -->

Le décalage du clip de canal G peut être dans la plage de [0,15]. Plus la valeur est élevée, plus la plage de clip est grande.

<!-- source: EN PDF p154; unit 1681 -->

##### 8.2.9   debayer_clip_en {#829---debayer_clip_en}

<!-- source: EN PDF p154; unit 1682 -->

Description

<!-- source: EN PDF p154; unit 1683 -->

Interpolation du canal G, 0: désactivé, 1: allumé.

<!-- source: EN PDF p155; unit 1684 -->

##### 8.2.10   debayer_filter_g_en {#8210---debayer_filter_g_en}

<!-- source: EN PDF p155; unit 1685 -->

Description

<!-- source: EN PDF p155; unit 1686 -->

Interpolation du canal G, interrupteur de filtre, 0: désactivé, 1: allumé.

<!-- source: EN PDF p155; unit 1687 -->

##### 8.2.11   debayer_filter_c_en {#8211---debayer_filter_c_en}

<!-- source: EN PDF p155; unit 1688 -->

Description

<!-- source: EN PDF p155; unit 1689 -->

Interrupteur de filtre à aberration chromatique, 0: éteint, 1: allumé.

<!-- source: EN PDF p155; unit 1690 -->

##### 8.2.12   debayer_thed0 {#8212---debayer_thed0}

<!-- source: EN PDF p155; unit 1691 -->

Description

<!-- source: EN PDF p155; unit 1692 -->

Plus la valeur est élevée, plus la probabilité de choisir le poids à haute fréquence est faible et la plage de valeurs est [0,16.

<!-- source: EN PDF p155; unit 1693 -->

##### 8.2.13   debayer_thed1 {#8213---debayer_thed1}

<!-- source: EN PDF p155; unit 1694 -->

Description

<!-- source: EN PDF p155; unit 1695 -->

Plus la valeur est élevée, plus la probabilité de choisir le poids basse fréquence est faible et la plage de valeurs est [0,16].

<!-- source: EN PDF p155; unit 1696 -->

##### 8.2.14   debayer_dist_scale {#8214---debayer_dist_scale}

<!-- source: EN PDF p155; unit 1697 -->

Description

<!-- source: EN PDF p155; unit 1698 -->

Plus la valeur est élevée, plus la probabilité de choisir le poids à haute fréquence est faible et la plage de valeurs est [0,16].debayer_hf_offset

<!-- source: EN PDF p155; unit 1699 -->

##### 8.2.15   debayer_cnr_strength {#8215---debayer_cnr_strength}

<!-- source: EN PDF p155; unit 1700 -->

Description

<!-- source: EN PDF p155; unit 1701 -->

L'intensité du clip pendant le filtrage de l'aberration chromatique, la plage de valeur est [0,9].

<!-- source: EN PDF p155; unit 1702 -->

##### 8.2.16   debayer_shift_num {#8216---debayer_shift_num}

<!-- source: EN PDF p155; unit 1703 -->

Description

<!-- source: EN PDF p155; unit 1704 -->

Plus la valeur est petite, plus la gamme du clip d'aberration chromatique est grande, et plus on peut le prendre dans la plage de [0,4].

<!-- source: EN PDF p156; unit 1705 -->

#### 8.3 4.8.3 Explication des termes {#83---483-explanation-of-terms}

<!-- source: EN PDF p156; unit 1706 -->

| Abréviation | Descriptif |
| --- | --- |
| CFA | Tableau des filtres de couleur |
| Allez en mosaïque | Debayer ou Demosaic, le processus de conversion d'un monochrome monochrome de Bayer RGB en un RGB de trois couleurs |
| Filtre | Un ensemble de paramètres de filtrage pour supprimer les signaux indésirables de l'image numérique |
| Carte de l'aberration chromatique | L'image interpolée du canal G est inférieure à l'image brute originale |

<!-- source: EN PDF p156; unit 1707 -->

### 9. 4.10 CPG {#9---410-gic}

<!-- source: EN PDF p156; unit 1708 -->

#### 9.1 4.10.1 Description de la caractéristique {#91---4101-description-of-the-feature}

<!-- source: EN PDF p156; unit 1709 -->

Ce module permet d'ajuster les paramètres GIC. Les principaux paramètres de GIC sont divisés en deux parties : les paramètres GIC et les paramètres liés au bruit dans le GIC_ISO, dans lequel les paramètres liés au bruit sont obtenus par étalonnage, et les paramètres GIC peuvent ajuster la résistance GIC.

<!-- source: EN PDF p156; unit 1710 -->

#### 9.2 4.10.2 Principaux paramètres {#92---4102-key-parameters}

<!-- source: EN PDF p156; unit 1711 -->

##### 9.2.1 4.10.2.1 activer {#921---41021-enable}

<!-- source: EN PDF p156; unit 1712 -->

Description

<!-- source: EN PDF p156; unit 1713 -->

Fonction de commutation GIC

<!-- source: EN PDF p156; unit 1714 -->

0: Arrêt

<!-- source: EN PDF p156; unit 1715 -->

1: Ouvrir

<!-- source: EN PDF p156; unit 1716 -->

Membres

<!-- source: EN PDF p156; unit 1717 -->

Précautions

<!-- source: EN PDF p156; unit 1718 -->

##### 9.2.2   4.10.2.3 gr_ration {#922---41023-gr_ration}

<!-- source: EN PDF p156; unit 1719 -->

Description

<!-- source: EN PDF p156; unit 1720 -->

Déterminez les paramètres de compensation gr et GB, la plage de valeurs [0,3] et la valeur par défaut est 0.

<!-- source: EN PDF p156; unit 1721 -->

Membres

<!-- source: EN PDF p156; unit 1722 -->

Précautions

<!-- source: EN PDF p157; unit 1723 -->

##### 9.2.3 4.10.2.5 RéglageV21 {#923---41025-settingv21}

<!-- source: EN PDF p157; unit 1724 -->

Description

<!-- source: EN PDF p157; unit 1725 -->

Interpoler les paramètres pertinents selon l'ISO.

<!-- source: EN PDF p157; unit 1726 -->

Membres

<!-- source: EN PDF p158; unit 1727 -->

| Nom du membre | Descriptif |
| --- | --- |
| iso | Œuvres environnementales |
| min_busy_thre | Capacité de détection de zone occupée, plage de valeurs [0, 1023], valeur par défaut 160 |
| min_grad_thr1 | Le seuil de nombre des zones non bordées est 1, la valeur de contrôle d'intensité GIC, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| min_grad_thr2 | Le seuil de nombre des zones non bordées est 2, la valeur de contrôle d'intensité GIC, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| k_grad1 | Le seuil de réponse du bord ( gradient horizontal et vertical) est 1, la plage de valeurs est [0, 15], et la valeur par défaut est 5 |
| k_grad2 | Le seuil de réponse du bord ( gradient horizontal et vertical) est 2, la plage de valeurs est [0, 15], et la valeur par défaut est 1 |
| gb_thre | Facteur d'échelle pour l'échelle, plage de valeurs [0, 15], valeur par défaut 7 |
| maxCorV | Limiter la valeur de compensation maximale de GB dans la zone de bordure, la plage de valeurs est [0, 1023], et la valeur par défaut est 40 |
| maxCorVboth | Limiter la valeur de compensation maximale de GB dans les zones plates (non-côtées), la plage de valeurs est [0, 1023], et la valeur par défaut est 8 |
| dark_thre | Définir la valeur seuil de la zone sombre 1, la plage de valeurs [0,047], la valeur par défaut 120 |
| dark_threHi | Définir la valeur seuil de la zone sombre 2, la plage de valeurs [0, 2047], la valeur par défaut est 240 |
| k_grad1_dark | La valeur seuil du bord ( gradient horizontal et vertical) de la partie sombre de l'image est 1, la plage de valeurs est [0, 15], et la valeur par défaut est 6 |
| k_grad2_dark | Le seuil du degré de réponse du bord ( gradient horizontal et vertical) de la partie sombre de l'image est 2, la plage de valeurs est [0, 15], et la valeur par défaut est 1 |
| min_grad_thr_dark1 | Le seuil pour le nombre de zones non marginales dans la partie sombre de l'image est 1, la plage de valeurs est [0, 1023], et la valeur par défaut est 64 |
| min_grad_thr_dark2 | Le seuil de nombre du nombre de zones non marginales dans la partie sombre de l'image est 2, la plage de valeurs [0, 1023], et la valeur par défaut est 32 |
| noiseCurve_0 | Paramètres de courbe du bruit 1 |
| noiseCurve_1 | Paramètre de profil sonore 2 |
| globalStrength | Le contrôle global ajuste l'intensité de la valeur de compensation GB, la plage de valeurs [0, 2], la valeur par défaut 1 |
| BruitÉcaille | Selon la courbe du bruit, obtenir l'écart type du bruit de point courant et utiliser noise_std *noise_scale pour déterminer la valeur de compensation maximale GB |

<!-- source: EN PDF p159; unit 1728 -->

| Nom du membre | Descriptif |
| --- | --- |
| Base sonore | Seuil de réglage du bord de l'image, calculez le résultat en fonction du premier gradient et du second gradient plus noise_offset, puis comparez le gradx &gt; dans une seule direction 2*grady est considéré comme un bord, et aucun ajustement |
| diff_clip | Limiter la valeur maximale de compensation du GB maximal |

<!-- source: EN PDF p159; unit 1729 -->

Précautions

<!-- source: EN PDF p159; unit 1730 -->

#### 9.3 4.10.3 Étapes de débogage {#93---4103-debugging-steps}

<!-- source: EN PDF p159; unit 1731 -->

Dans le processus de débogage de GIC, les paramètres liés à GIC dans le GIC_ISO sont principalement ajustés.

<!-- source: EN PDF p159; unit 1732 -->

##### 9.3.1 4.10.3.1 Débogage GIC_ISO {#931---41031-gic_iso-debugging}

<!-- source: EN PDF p159; unit 1733 -->

| Nom du membre | Descriptif |
| --- | --- |
| min_busy_thre | Capacité de détection de zone occupée, plage de valeurs [16, 120], valeur par défaut 64 |
| min_grad_thr1 | Le nombre de zones non marginales est le seuil1, la valeur de contrôle de l'intensité GIC |
| min_grad_thr2 | Le seuil de nombre des zones non marginales est de 2, valeur de contrôle de l'intensité GIC |
| k_grad1 | Seuil de réactivité des bords (horizontale, gradients verticaux)1 |
| k_grad2 | Seuil de réactivité des bords (horizontale, gradients verticaux)2 |
| gb_thre | Facteur d ' échelle pour l ' échelle |
| maxCorV | Limiter la valeur de compensation maximale de GB dans la zone de bord |
| maxCorVboth | Limiter la valeur maximale de compensation de GB dans les zones plates (non bordées) |
| dark_thre | Définir le seuil pour les zones sombres1 |
| dark_threHi | Définir le seuil pour les zones sombres2 |
| k_grad1_dark | Le bord (horizontal, gradient vertical) de la partie sombre de l'image est sensible à un seuil de 1 |
| k_grad2_dark | Le bord (horizontal, gradient vertical) de la partie sombre de l'image est sensible à un seuil de 2 |
| min_grad_thr_dark1 | Le seuil de nombre des zones non marginales dans la partie sombre de l'image est 1 |
| min_grad_thr_dark2 | Le seuil pour le nombre de zones non marginales dans la partie sombre de l'image2 |

<!-- source: EN PDF p159; unit 1734 -->

min_busy_thre : Cette valeur corrige principalement la capacité de détection de la zone occupée de la zone sombre (comme la zone irrégulière et la zone à contraste élevé comme le texte), c'est-à-dire que la zone plus sombre est dotée d'un seuil d'intégration. Plus la valeur est élevée, plus les zones BUSY sont sombres et moins elles sont inverses. Pour la zone BUS, GIC ne traite pas. Par conséquent, plus les zones BUSY sont détectées, plus certains détails de bord peuvent être préservés, mais en même temps, les résidus de CPG seront causés pour les zones de détection erronée.

<!-- source: EN PDF p160; unit 1735 -->

min_grad_thr1. min_grad_thr2: Leur taille affecte directement le nombre de zones non marginales. Plus le nombre de zones non marginales est élevé, plus l'effet GIC est fort, plus l'image est dilapidée et moins les détails sont préservés. Plus le nombre de zones non marginales est faible, il peut y avoir des résidus GIC, manifestés par certaines textures GIC typiques (rayures horizontales et verticales de lumière et de noir, pseudo-arêtes) étant préservé. Plus cette valeur est élevée, plus il est probable qu'elle soit jugée comme une zone plate (non élagée) lorsqu'on fait des jugements directionnels.

<!-- source: EN PDF p160; unit 1736 -->

min_grad_thr_dark1. min_grad_thr_dark2 : La méthode de rôle et de débogage est la même que min_grad_thr1 et min_grad_thr2, et le rapport de valeur générale est plus grand que min_grad_thr.

<!-- source: EN PDF p160; unit 1737 -->

k_grad1. k_grad2 : ajuster le degré de réponse au bord ( gradient horizontal et vertical), plus cette valeur est grande, plus le seuil pour déterminer s'il s'agit d'un bord est élevé, et le résultat est de juger le bord faible comme une surface plate; Si vous diminuez ce paramètre, vous pouvez augmenter le nombre de bords.

<!-- source: EN PDF p160; unit 1738 -->

k_grad1_dark. k_grad2_dark : La méthode de rôle et de débogage est la même que k_grad1 et k_grad2, et généralement plus grande que k_grad, c'est-à-dire réduire la réponse de bord de la partie sombre de l'image.

<!-- source: EN PDF p160; unit 1739 -->

gb_thre: C'est un facteur d'échelle pour l'échelle, pas un seuil absolu pour le jugement direct. Plus il est grand, plus le GB est petit qui est autorisé à compenser, et vice versa. Il a beaucoup à voir avec les capteurs et les lentilles.

<!-- source: EN PDF p160; unit 1740 -->

maxCorV: En supposant que la valeur de compensation de gb a une limite supérieure, si la valeur calculée dépasse le seuil supposé, elle est considérée comme une erreur de calcul et, afin de réduire l'impact de l'erreur de calcul, la valeur de compensation de gb est intégrée dans le calcul.

<!-- source: EN PDF p160; unit 1741 -->

maxCorVboth: Le but est le même que maxCorV.

<!-- source: EN PDF p160; unit 1742 -->

dark_thre : Utilisé pour déterminer la limite inférieure entre la zone sombre de l'image et la zone normale.

<!-- source: EN PDF p160; unit 1743 -->

dark_threHi : Utilisé pour déterminer la limite supérieure entre la zone sombre de l'image et la zone normale.

{% endraw %}
