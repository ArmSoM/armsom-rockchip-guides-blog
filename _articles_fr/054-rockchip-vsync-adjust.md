---
title: 'RK3588 Vsync Réglage: VOP, DSC, DSI et eDP VRR'
description: Terminer le chronométrage de la numérisation RK3588, les méthodes VFP/HFP/dclk, les exemples 120/60fps et les contraintes DPCD/EDID VRR.
translation_key: 054-rockchip-vsync-adjust
slug: 054-rockchip-vsync-adjust
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- RK3588
- Vsync
- VRR
- DSI
- eDP
- DSC
keywords: ArmSoM Rockchip RK3588 Vsync VRR DSI eDP
excerpt: Terminer le chronométrage de la numérisation RK3588, les méthodes VFP/HFP/dclk, les exemples 120/60fps et les contraintes DPCD/EDID VRR.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3588 Vsync Réglage: VOP, DSC, DSI et eDP VRR

Il s'agit d'une référence de plate-forme Rockchip RK3588 pour le noyau Linux 5.10, comme spécifié par la source. Pour un projet ArmSoM, vérifiez le SoC de la carte, l'interface d'affichage exposée, les capacités VRR du panneau/pont et les correctifs SDK/BSP. Cela n'établit pas de support sur chaque carte ArmSoM. Aucune validation matérielle ArmSoM n'a été effectuée ; les journaux, les formes d'onde, les photographies et les descriptions de tests sont des exemples de sources.

Source : Rockchip_RK3588_Developer_Guide_Vsync_Adjust_CN.pdf, V1.2.0, 11 pages. Seul l'original chinois a été fourni. Les trois articles utilisent leurs chiffres originaux ; L'anglais et le russe traduisent le corps complet et localisent les légendes/textes alternatifs, en conservant les étiquettes originales à l'intérieur des figures.

[Notes éditoriales](/docs/rockchip-vsync-adjust/EDITORIAL-NOTES.md) · [Documentation ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. Calendrier de numérisation {#1-scan-timing}

Une trame est normalement envoyée à l'écran en utilisant le timing de numérisation illustré ci-dessous :

![Réglage des balayages et zone d'affichage active](/docs/rockchip-vsync-adjust/assets/cn-p4-1.webp)

*Minutage de numérisation et zone d'affichage active*

Chaque ligne se compose de hsync, hback porch, hactive et hfront porch. Chaque cadre se compose de vsync, vback porch, vactive et vfront porch.

htotal est défini comme suit :

```text
htotal = hsync + hbackporch + hactive + hfrontporch
```

vtotal est défini comme suit :

```text
vtotal = vsync + vbackporch + vactive + vfrontporch
```

Pour la sortie de balayage avec horloge pixel pixel_clk et le taux de rafraîchissement fps, la relation suivante doit tenir:

```text
pixel_clk = htotal * vtotal * fps
```

Le diagramme de balayage montre qu'une période Vsync est égale à 1/fps. Changer la période Vsync signifie donc changer fps, ce qui peut être fait en changeant pixel horloge, htotal ou vtotal. Pour une résolution fixe,

hactive et vactive restent inchangés. Dans htotal, seul hbank (hsync + hback porch + hfront porch) peut être ajusté ; dans vtotal, seule vbank (vsync + vback porch + vfront porch) peut être ajustée.

Pour les panneaux rencontrés dans la source, l'ajustement hbank signifie généralement l'ajustement du HFP (hfront porch), tandis que l'ajustement vbank signifie généralement l'ajustement du VFP (vfront porch). Sur le RK3588, le réglage de l'horloge pixel correspond au réglage du taux dclk.

La discussion suivante sur l'ajustement de la période Vsync couvre uniquement les taux VFP, HFP et dclk.

## 2. Afficher les chemins {#2-display-paths}

Les chemins d'affichage RK3588 sont affichés ci-dessous :

![RK3588 voies d'affichage et DSC optionnel](/docs/rockchip-vsync-adjust/assets/cn-p5-1.webp)

*RK3588 voies d'affichage et DSC optionnelle*

Les sorties HDMI, DSI, DP et eDP sont prises en charge. La sortie HDMI et DSI peuvent utiliser DSC. Lors de l'évaluation du réglage de la période Vsync pour DSI et HDMI, considérez séparément les opérations compatibles avec DSC et les opérations désactivées avec DSC.

## 3. Ajustement VOP {#3-vop-adjustment}

Les registres VOP RK3588 permettent de régler le taux de VFP, HFP ou dclk. Les modifications VFP peuvent être configurées pour prendre effet immédiatement ou à une limite de cadre. Les modifications de taux de HFP et de dclk ne peuvent prendre effet qu'à une limite de cadre.

La modification de la période Vsync via le taux dclk présente les restrictions suivantes :

1\. Seul VP0 et VP2 peuvent changer la période Vsync en changeant la source dclk.

2\. VP0 peut basculer entre dclk0 et dclk1; VP2 peut basculer entre dclk2 et dclk1.

![commutation de source dclk pour VP0/VP2](/docs/rockchip-vsync-adjust/assets/cn-p5-2.webp)

*Contrôle de source de cclk pour VP0/VP2*

Par exemple, DSI connecté à VP2 peut mettre en œuvre la commutation dynamique de 120/60fps. Les informations de résolution sont les suivantes:

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
Video Port0: DISABLED
Video Port1: DISABLED

Video Port2: ACTIVE
   Connector: DSI-1
      bus_format[1018]: RGB101010_1X30
      overlay_mode[0] output_mode[f] color_space[0], eotf:0
   Display mode: 3024x2016p120
      clk[1187744] real_clk[1187744] type[48] flag[a]
      H: 3024 4416 4432 4532
      V: 2016 2042 2044 2184
   Variable refresh rate info:
      Min refresh rate: 60
      Max refresh rate: 120
      Current refresh rate: 60

      Type: DCLK
      Current pixel clock:593872
   Cluster1-win0: ACTIVE
      win_id: 2
      format: AB24 little-endian (0x34324241)[AFBC] SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 0
      src: pos[0, 0] rect[3024 x 2016]
      dst: pos[0, 0] rect[3024 x 2016]
      buf[0]: addr: 0x00000000ef7b9000 pitch: 12096 offset: 0
Video Port3: DISABLED
```

Pour le commutation 120/60fps, connectez dclk1 et dclk2 à v0pll. Leurs fréquences diffèrent par un facteur de deux, permettant une division exacte tout en maintenant la LPL parent stable. La relation de l'horloge est :

```text
cat /sys/kernel/debug/clk/clk_summary

...

   pll_v0pll          1  1  0 1187743988 0 0  50000
     v0pll            2  2  0 1187743988 0 0  50000
       dclk_vop2_src  1  2  0  296935997 0 0  50000
         dclk_vop2    1  2  0  296935997 0 0  50000
       dclk_vop1_src  1  2  0  148467999 0 0  50000
         dclk_vop1    1  2  0  148467999 0 0  50000
...
```

## 4. Ajustement DSC {#4-dsc-adjustment}

DSC prend en charge l'ajustement de VFP et HFP, mais les deux ne peuvent prendre effet qu'immédiatement. Le mode DSC accepte également le timing fourni par VOP après un ajustement dclk.

## 5. Ajustement DSI {#5-dsi-adjustment}

Les modifications du registre DSI prennent effet immédiatement, y compris VFP et HFP. DSI dispose de modes de calcul manuel et automatique. En mode de calcul automatique, le contrôleur extrait toutes les informations et paramètres de synchronisation requis des interfaces IPI et PPI pour satisfaire la synchronisation des images en mode vidéo. Les trames IPI peuvent changer dynamiquement et le contrôleur adapte ses trames de sortie. DSI peut donc ajuster automatiquement la sortie PHY au timing VOP reçu sans reconfigurer les registres DSI. Les méthodes de réglage prises en charge diffèrent selon les modes.

### 5.1 Ajustement du VFP {#51-vfp-adjustment}

DSI peut modifier sa période Vsync en ajustant VFP.

En mode manuel, lorsque l'interruption Vsync arrive, modifiez les registres VFP de VOP, DSC (si activé) et DSI avec effet immédiat. Cela change le VFP pour la trame actuelle. Les limitations du registre DSI limitent le VFP à un maximum de 1 023.

Pour obtenir un VFP plus grand, il est possible de modifier uniquement les registres VFP de VOP et DSC (si la compression DSC est utilisée). Cependant, laisser DSI VFP inchangé affecte la transmission de paquets pendant VFP, comme indiqué ci-dessous:

![Forme d'onde source: paquets manquants de synchronisation lorsque DSI VFP est inchangé](/docs/rockchip-vsync-adjust/assets/cn-p7-1.webp)

*Forme d'onde source : paquets de synchronisation manquants lorsque DSI VFP est inchangé*

Les paquets de synchronisation sont manquants. Si le panneau n'accepte pas cette forme d'onde, des anomalies d'affichage peuvent survenir. Il n'est donc pas recommandé de laisser DSI VFP non configuré.

En mode de calcul automatique, seuls VOP et DSC (si activés) doivent être modifiés ensemble avec effet immédiat lorsque l'interruption Vsync arrive. DSI VFP est toujours limité à 1023.

### 5.2 Ajustement du HFP {#52-hfp-adjustment}

Risques liés à la mise en œuvre de fréquences d'images dynamiques en configurant le registre DSC HFP :

Les registres de synchronisation DSC prennent effet immédiatement, contrairement au mécanisme de limite de trame de VOP. La modification des registres DSC à la fin d'une trame perturbe le timing de la trame actuelle et introduit une erreur de temps de trame. Le mode vidéo DSC nécessite que les timings de balayage VOP et DSC correspondent le plus possible ; sinon, le tampon DSC interne déborde.

La forme d'onde anormale MIPI DPHY suivante montre une erreur DSC sans données transmises :

![Aucune transmission de données MIPI DPHY après une erreur DSC](/docs/rockchip-vsync-adjust/assets/cn-p8-1.webp)

*Aucune transmission de données MIPI DPHY après une erreur DSC*

En mode manuel, RK3588 DSI ne supporte pas actuellement le changement de Vsync par HFP. Le test local en mode DSC de la source a produit l'anomalie d'affichage ci-dessous; ce n'est pas un test ArmSoM.

![Photographie source d'une anomalie d'affichage après réglage HFP en mode DSC](/docs/rockchip-vsync-adjust/assets/cn-p8-2.webp)

*Photo source d'une anomalie d'affichage après réglage HFP en mode DSC*

En mode de calcul automatique sans DSC, seul VOP HFP doit être modifié et DSI prend en charge cette méthode. Lorsque DSC est activé, les registres VOP et DSC doivent tous deux être modifiés, mais il n'y a aucune garantie que les modifications HFP prennent effet sur la même ligne. L’ajustement HFP n’est donc pas pris en charge dans ce cas.

### 5.3 Ajustement du taux de clk {#53-dclk-rate-adjustment}

Le mode manuel ne prend pas en charge la modification de la période Vsync via l'ajustement du taux de dclk VOP.

Le mode de calcul automatique prend en charge l'ajustement de la période Vsync via le taux dclk, que DSC soit activé ou non. Le contrôleur DSI adapte automatiquement sa sortie.

Les deux jeux de timing 120/60 ips A/B dans le rectangle rouge ci-dessous illustrent la commutation de fréquence d'images :

![Deux ensembles de temps 120/60fps; rectangle rouge: 10 bits 3,75x A/B](/assets/localized/figures/en/e0cbcf9e1830503be9a4.webp)

*Deux jeux de synchronisation 120/60 ips ; rectangle rouge : 10 bits 3,75x A/B*

| Paramètre | Unité | 10 bits 3x A | 10 bits 3x B | 10 bits 3,75x A | 10 bits 3,75x B |
| --- | --- | --- | --- | --- | --- |
| Calendrier | 120 (FPP) + 60 (doigt) | A | B | A | B |
| Fréquence d'images | Hz | 120 | 60 | 120 | 60 |
| VSA | Ligne | 2 | 2 | 2 | 2 |
| VBP | Ligne | 140 | 140 | 140 | 140 |
| Vadr | Ligne | 2016 | 2016 | 2016 | 2016 |
| VFP | Ligne | 26 | 26 | 26 | 26 |
| HAS | Pixels | 10 | 10 | 10 | 10 |
| HBP | Pixels | 20 | 306 | 38 | 332 |
| Hadr | Pixels | 3024 | 3024 | 3024 | 3024 |
| HFP | Pixels | 30 | 308 | 38 | 334 |
| Vitesse MIPI | Mbit/s | 1108 | 1108 | 928 | 928 |
| Interface | MIPI | Dphy 2 ports 8 voies + DSC | Dphy 2 ports 8 voies + DSC | Dphy 2 ports 8 voies + DSC | Dphy 2 ports 8 voies + DSC |

#### 5.3.1 Détails de la commutation de trame via le débit dclk {#531-details-of-frame-switching-through-dclk-rate}

Dans la figure ci-dessous, le signal rouge représente les informations HSYNC décodées à l'intérieur du circuit intégré du panneau. Un changement de fréquence d'images basé sur dclk prend effet à une limite de trame. A la transition, après avoir compté 26 lignes VFP de la trame précédente, le panneau attend VSYNC, suivi de 140+2 lignes de VBP+VSA avant DATA. Le panneau IC utilise la largeur moyenne des 4 premières lignes après VSYNC et le temps de transition pour déterminer le commutateur de fréquence d'images.

![Source 60→120fps forme d'onde. Les étiquettes vertes identifient le HSYNC interne, une bascule par hsync, 26 lignes du cadre précédent, 142 lignes avant DATA, et la largeur moyenne de la ligne sur quatre lignes.](/docs/rockchip-vsync-adjust/assets/cn-p9-2.webp)

*Source 60→120fps forme d'onde. Les étiquettes vertes identifient le HSYNC interne, un basculement par hsync, 26 lignes du cadre précédent, 142 lignes avant DATA et la largeur moyenne de la ligne sur quatre lignes.*

#### 5.3.2 De 120 ips à 60 ips {#532-from-120fps-to-60fps}

![120→60fps: interrupteur réel de fréquence externe et interrupteur détecté par le IC interne](/docs/rockchip-vsync-adjust/assets/cn-p10-1.webp)

*120 → 60 ips : commutateur de fréquence externe réel et commutateur détecté par le circuit intégré interne*

#### 5.3.3 De 60 ips à 120 ips {#533-from-60fps-to-120fps}

![60→120fps: interrupteur réel de fréquence externe et interrupteur détecté par le CI interne](/docs/rockchip-vsync-adjust/assets/cn-p10-2.webp)

*60 → 120 ips : commutateur de fréquence externe réel et commutateur détecté par le circuit intégré interne*

## 6. Réglage eDP/DP {#6-edpdp-adjustment}

Le VRR sur eDP et DP nécessite le support du contrôleur ainsi que les descriptions DPCD/EDID pertinentes. Le support de VRR eDP/DP est également appelé Adaptive-Sync.

### 6.1 Prise en charge du DPCD VRR {#61-dpcd-vrr-support}

Les paquets MSA contiennent des informations sur le calendrier utilisées par l'Essai pour reconstruire le calendrier vidéo-stream. Ces paramètres de chronométrage sont destinés à un chronométrage vidéo statique. Si le calendrier du flux change dynamiquement, le Sink ne peut pas utiliser l'information de calendrier MSA. La source lit MSA_TIMING_PAR_IGNORED dans DOWN_STREAM_PORT_COUNT (adresse de la DDPCD 00006h, bit6) pour déterminer si le Sink prend en charge les changements de chronométrage sans faille (VRR). Si supporté et

la Source a besoin de cette fonctionnalité, le texte source se réfère à MSA_TIMING_PAR_IGNORE_EN dans DOWNSPREAD_CTRL (adresse DPCD 00107h, bit7) ; la Sink ignore les paramètres MSA indiqués ci-dessous. La phrase originale omet l'opération/la valeur exacte d'écriture ; elle n'est pas fournie par inférence ici.

![Tableau original des paramètres de chronométrage MSA qui peuvent être ignorés](/docs/rockchip-vsync-adjust/assets/cn-p11-1.webp)

*Tableau original des paramètres de synchronisation MSA qui peuvent être ignorés*

| HTotal[15:0] | HDémarrer[15:0] | HSyncPolarité (HSP) | HSyncLargeur[14:0] (HSW) |
| --- | --- | --- | --- |
| VTotal[15:0] | VDémarrer[15:0] | VSyncPolarité (VSP) | VSyncLargeur[14:0] (VSW) |

### 6.2 Prise en charge du VRR EDID {#62-edid-vrr-support}

EDID définit le descripteur de limite de plage d'affichage pour décrire la prise en charge du VRR, comme indiqué ci-dessous :

![Extrait de descripteur des limites d'affichage d'origine; les octets ultérieurs ne sont pas entièrement visibles au bas de l'image source](/docs/rockchip-vsync-adjust/assets/cn-p11-2.webp)

*Extrait du descripteur des limites de plage d'affichage d'origine ; les octets ultérieurs ne sont pas entièrement visibles au bas de l'image source*

| Octet | Valeur / bits | Descriptif |
| --- | --- | --- |
| 0, 1 | (00 00)h | Identifie ce descripteur de 18 octets en tant que descripteur d'affichage. |
| 2 | 00h | Réservé : défini sur 00h lorsqu'il est utilisé comme descripteur d'affichage. |
| 3 | FDh | Afficher la balise de descripteur des limites de plage. |
| 4 | bits 7 6 5 4 3 2 1 0 | Afficher les drapeaux de décalage de plage. |
| 4 | 0000 --00 | Les décalages de taux verticaux sont nuls. |
| 4 | 0000 --10 | Fréquence verticale maximale +255 Hz ; minimum inchangé. |
| 4 | 0000 --11 | Fréquences verticales maximales et minimales +255 Hz. |
| 4 | 0000 00-- | Les compensations de taux horizontales sont nulles. |
| 4 | 0000 10-- | Taux horizontal maximal +255 kHz; minimum inchangé. |
| 4 | 0000 11-- | Taux horizontaux maximum et minimum +255 kHz. |
| 4 | 01h, 04h → 07h, 09h, 0Dh, 10h → FFh | Réservé ; ne pas utiliser. L'original omet un séparateur entre 0Dh et 10h ; les valeurs sont conservées. |
| 5 | 01h → FFh | Taux vertical minimum (taux de trame pour entrelacé) |
| 5 | Octet 4, bits 1, 0 ≠ 11 | Taux entier codé en binaire, plage 1 Hz ~ 255 Hz |
| 5 | Octet 4, bits 1, 0 = 11 | Taux entier codé en binaire, plage 256 Hz ~ 510 Hz |
| 5 | 00h | Réservé ; ne pas utiliser. |
| 6 | 01h → FFh | Débit vertical maximum (taux de trame pour entrelacé) |
| 6 | Octet 4, bits 1 ≠ 1 | Taux entier codé en binaire, plage 1 Hz ~ 255 Hz |
| 6 | Octet 4, bits 1 = 1 | Taux entier codé en binaire, plage 256 Hz ~ 510 Hz |
| 6 | Remarque | Le tarif minimum doit être inférieur ou égal au tarif maximum. |
| 6 | 00h | Réservé ; ne pas utiliser. |
| 7 | 01h → FFh | Tarif horizontal minimum |
| 7 | Octet 4, bits 3, 2 ≠ 11 | Taux entier codé binaire, plage 1 kHz ~ 255 kHz |
| 7 | Octet 4, bits 3, 2 = 11 | Taux entier codé binaire, plage 256 kHz ~ 510 kHz |
| 7 | 00h | Réservé ; ne pas utiliser. |
| 8 | 01h → FFh | Taux horizontal maximum |
| 8 | Octet 4, bits 3 ≠ 1 | Taux entier codé binaire, plage 1 kHz ~ 255 kHz |
| 8 | Octet 4, bits 3 = 1 | Taux entier codé binaire, plage 256 kHz ~ 510 kHz |
| 8 | Remarque | Le tarif minimum doit être inférieur ou égal au tarif maximum. |
| 8 | 00h | Réservé ; ne pas utiliser. |

Ce descripteur spécifie la plage VRR prise en charge.

La source indique que les définitions de la date EDID utilisent le vblank minimum et le hblank minimum. Par exemple, si EDID donne une plage de VRR de 30 ~ 100 Hz, un timing avec un taux d'image de 60Hz

prend en charge le VRR de 30 à 60 Hz, alors qu'une synchronisation de 24 Hz ne prend pas en charge le VRR. Pour atteindre des fréquences d'images inférieures dans la plage VRR spécifiée, étendez vbank.

### 6.3 Réglage du VRR eDP {#63-edp-vrr-adjustment}

eDP prend en charge le réglage Vsync via VFP. Seul VOP VFP doit être modifié; configurer analogiquex, force-stream-valid dans le eDP DTS de sorte que eDP s'adapte automatiquement au timing envoyé par VOP.

Un panneau eDP peut ne pas supporter EDID. Dans ce cas, définissez la plage de VRR supportée dans DTS.

{% endraw %}
