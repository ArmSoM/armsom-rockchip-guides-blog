---
title: 'PinDebug: inspectez les domaines Rockchip IOMUX, GPIO et tension'
description: PinDebug connecte la planification des fonctions de pin aux registres actuellement configurés sur une cible. Il est utile lorsqu'une interface échoue parce qu'un tampon reste assigné à GPIO ou à un autre périphérique.
excerpt: PinDebug connecte la planification des fonctions de pin aux registres actuellement configurés sur une cible. Il est utile lorsqu'une interface échoue parce qu'un tampon reste assigné à GPIO ou à un autre périphérique.
translation_key: rockchip-tool-pin-debug
slug: rockchip-tool-pin-debug
lang: fr
date: '2026-11-15'
author: ArmSoM
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- PinDebug
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![PinDebug](/assets/rockchip-tools/flows/pin-debug-en.svg)

## Déroulement complet du processus PinDebug V1.1 {#complete-pindebug-v11-workflow}

Le manuel énumère les RK3588, RK3566, RK3568, RV1126, RV1109, RV1106, RV1103 et RK3528. PinDebug interroge IOMUX et configure les propriétés de la broche ; les interfaces Windows 1.18 et Linux 1.11 fournies peuvent différer. Les sections suivantes couvrent les sources 1.1 à 1.11; les illustrations conservent l'interface originale chinoise.

### 1.1 Ouvrir un projet {#11-open-a-project}

Sélectionnez le SoC avant toute opération. La page Pin montre le multiplexage par pin/GPIO : recherche par fonction, clic droit sur une fonction pour imprimer sa commande de configuration, ou double-cliquez pendant que vous êtes connecté pour l'appliquer directement. Les colonnes Pin et IO sont triables. La page IOmux regroupe les signaux contrôlables par module.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f01.webp" alt="Sélectionnez la puce et ouvrez un projet" width="551" height="242" style="width:100%;max-width:551px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Sélectionnez la puce et ouvrez un projet</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f02.webp" alt="Pins et fonctions alternées dans la vue Pin" width="1026" height="380" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Pins et fonctions alternées dans la vue Pin</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f01.webp" alt="Parcourir IOmux par module fonctionnel" width="1026" height="425" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 3: Parcourir IOmux par module fonctionnel</strong></figcaption>
</figure>

### 1.2 Connecter l'appareil {#12-connect-the-device}

La communication utilise la BAD. Ouvrez le projet, activez ADB sur l'appareil, connectez l'hôte et cliquez sur l'icône de connexion de la barre d'outils.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f02.webp" alt="Connectez l'appareil" width="738" height="152" style="width:100%;max-width:738px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 4: Connectez l'appareil</strong></figcaption>
</figure>

### 1.3 Lire IOMUX {#13-read-iomux}

Lire tous les registres IOMUX pour mettre à jour les pages Pin et IOmux. Les définitions hors ligne ne remplacent pas le réinitialisation réelle de l'appareil.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f03.webp" alt="Lire IOMUX depuis l'appareil" width="879" height="149" style="width:100%;max-width:879px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 5: Lire IOMUX à partir de l'appareil</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f01.webp" alt="Fonctions actuelles dans la vue IOmux" width="1026" height="606" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 6: Fonctions actuelles dans la vue IOmux</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f02.webp" alt="Fonctions activées sur la vue Pin" width="1026" height="516" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 7 : Fonctions activées surlignées dans la vue Pin</strong></figcaption>
</figure>

### 1.4 Modifier IOMUX {#14-modify-iomux}

La vérification d'un OI fonctionnel dans IOmux sélectionne cette fonction; la compensation sélectionne GPIO. Une prompte de conflit permet l'annulation ou la confirmation.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f01.webp" alt="Conflit de fonctions alternatives prompt" width="554" height="249" style="width:100%;max-width:554px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 8 : Invitation de conflit avec une fonction de remplacement</strong></figcaption>
</figure>

### 1.5 Réglages de traction et de commande {#15-pull-and-drive-settings}

Sélectionnez un IO fonctionnel activé et faites un clic droit pour lire ou modifier la configuration de traction et la force de commande. Les chiffres originaux utilisent EMMC_CLKOUT; vérifiez si le contrôleur de stockage est actif l'utiliser avant les changements.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f02.webp" alt="Inspecter la force de traction et d'entraînement de EMMC_CLKOUT" width="897" height="276" style="width:100%;max-width:897px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 9: Inspecter la force de traction et d'entraînement de EMMC_CLKOUT</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f03.webp" alt="Configurer les propriétés EMMC_CLKOUT" width="557" height="271" style="width:100%;max-width:557px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 10: Configurer les propriétés EMMC_CLKOUT</strong></figcaption>
</figure>

### 1.6 Lire et modifier les données GPIO {#16-read-and-modify-gpio-data}

La source utilise GPIO1C3. La case à cocher GPIO indique le mode GPIO; la direction provient de GPIO `ddr`, le niveau de sortie de `dr`, la tension IO de PMU `vsel` et le niveau de port de `ext_port`. Ici `ddr` est un registre de direction, pas une mémoire DDR.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f01.webp" alt="État et niveaux de signal du GPIO" width="1026" height="315" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 11: État et niveaux de signal du GPIO</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f02.webp" alt="Configurer les propriétés GPIO1C3" width="533" height="401" style="width:100%;max-width:533px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 12: Configurer les propriétés GPIO1C3</strong></figcaption>
</figure>

### 1.7 Lire régulateurs {#17-read-regulators}

L'outil lit le nœud de régulateur-résumé avec `cat` et analyse tous les domaines. Le manuel ne précise pas le chemin complet du noeud.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f03.webp" alt="Lire les informations sur le régulateur" width="1026" height="292" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 13 : Lisez les renseignements sur les régulateurs</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f01.webp" alt="Information sur l'autorité de régulation et le domaine d'activité" width="1026" height="413" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 14: Renseignements sur les régulateurs et le domaine de l'alimentation électrique</strong></figcaption>
</figure>

### 1.8 Lecture de la sélection du domaine tension {#18-read-voltage-domain-selection}

L'outil analyse le registre de sélection de tension dans une liste de domaines. La section 1.8 l'épelle `vesl`, alors que la section 1.6 indique `vsel`; cette différence de source est conservée. Une valeur de sélection n'est pas une tension mesurée.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f02.webp" alt="Lecture de la sélection du domaine tension" width="566" height="160" style="width:100%;max-width:566px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 15: Sélection du domaine de tension de lecture</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f03.webp" alt="Valeurs Vsel du domaine de puissance" width="252" height="340" style="width:100%;max-width:252px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 16: Valeurs Vsel du secteur de puissance</strong></figcaption>
</figure>

### 1.9 Vérifier l'IOmux {#19-check-iomux}

Imprimer les IO sélectionnés par module pour déterminer quel ensemble d'IO est actif lorsqu'un module offre plusieurs modes.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f04.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f04.webp" alt="Vérifiez la configuration d'IOmux" width="635" height="136" style="width:100%;max-width:635px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 17: Vérifier la configuration d'IOmux</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f01.webp" alt="Contrôle des résultats en mode IOmux par module" width="1026" height="503" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 18: Contrôle des résultats en mode IOmux par module</strong></figcaption>
</figure>

### 1.10 Configuration GPIO d'exportation {#110-export-gpio-configuration}

Après avoir ouvert un projet, exportez la configuration GPIO vers une table Excel. Enregistrez le SoC sélectionné et différenciez les définitions statiques des valeurs de lecture de l'appareil.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f02.webp" alt="Tableau de configuration GPIO exporté" width="1026" height="571" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 19: Tableau de configuration des GPIO exportés</strong></figcaption>
</figure>

### 1.11 Recherche de commande hors ligne GPIO {#111-offline-gpio-command-lookup}

Avec le projet ouvert, recherchez IOMUX, tirez, force de commande et Schmitt-trigger commandes sans connecter un appareil. Entrez `help` pour la syntaxe; le manuel montre `gpio0a0`. Les commandes produites ne permettent pas de déterminer si le câblage de la carte porteuse est adapté.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f01.webp" alt="Aide de commande hors ligne GPIO" width="1026" height="243" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 20: Aide de commande hors ligne GPIO</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f02.webp" alt="Rechercher les commandes de registre pour un GPIO" width="1026" height="211" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 21 : Recherchez les commandes de registre pour un GPIO</strong></figcaption>
</figure>

### Syntaxe de recherche hors ligne transcrite à partir de la capture d'écran {#offline-lookup-syntax-transcribed-from-the-screenshot}

Entrez ces éléments dans la boîte de recherche d'outil, pas un shell. Les expressions régulières sont prises en charge. Exporter et rechercher les captures d'écran sont des projets d'exemple et afficher différentes adresses de registre; ne pas les combiner en une seule configuration de tableau.

```text
gpio [mux|pull|ds|smt|ddr|dr]
gpio0a0
gpio0a0 mux
gpio0a0 pull
gpio0a0 ds
gpio0a0 smt
gpio0a0 ddr
gpio0a0 dr
gpio0a0 ddr|dr
```

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/pin-debug)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 1.11 | `pin_debug_tool_v1.11_for_linux.tar.gz` | `16cb25b8fc2533e8f730a790c7486ab5042baa964b3bdb95a161ddce143c4a34` |
| Fenêtres / 1.18 | `pin_debug_tool_v1.18_20250322_win.zip` | `88c550ee9a578eaa451a9b8a05b3d088247dc63dd9bd426b832191994dc6a7d5` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- PinDebug_UserManual.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Rockchip Linux Pinctrl: Complet GPIO, IOMUX, Drive Strength and DTS Guide](/fr/articles/116-rockchip-linux-pinctrl/)
- [USB SQ Tool 1.5: du diagnostic de l'oeil à la configuration PHY](/fr/articles/rockchip-tool-usb-sq-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
