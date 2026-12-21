---
title: 'Module SO-DIMM RK182X : architecture, sortie de 260 broches, puissance et intégration'
description: 'Module SO-DIMM RK182X : architecture, sortie de 260 broches, puissance et intégration'
excerpt: 'Module SO-DIMM RK182X : architecture, sortie de 260 broches, puissance et intégration'
translation_key: rk182x-sodimm-module-datasheet
slug: rk182x-sodimm-module-datasheet
lang: fr
date: '2026-11-02'
author: ArmSoM
category: ai
tags:
- RK182X
- RK1820
- RK1828
- RKNN3
- AI
image: /assets/rk182x/sodimm-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK182X est un coprocesseur d'IA** pour l'inférence et la vision de la machine. Ce guide utilise la fiche technique du module SODIMM RK182X fournie Rev 1.1 pour l'évaluation d'un hôte ArmSoM ou d'une carte porteuse personnalisé. Il ne s'agit pas d'un hôte autonome à usage général, et un contour SO-DIMM de 260 broches n'établit pas l'interchangeabilité avec AIM7, Jetson ou des prises mémoire.

[Télécharger le PDF original complet, 24 pages](/assets/rk182x/RK182X-SODIMM-Datasheet-V1.1.pdf)

Ce guide de lecture technique comprend la liste complète des signaux à 260 broches et les principales limites électriques. Consultez l'original pour tous les détails de la fonctionnalité et les conditions d'essai de l'interface. Aucune compatibilité ArmSoM ni aucune mesure de performance du modèle n'ont été effectuées.

## 1. Modèles, calcul et mémoire {#1-models-compute-and-memory}

| Module | Puce | DRAM intégré | Positionnement du modèle source |
|---|---|---|---|
| RM1820SA0 | RK1820 | 2.5GB | 3B |
| RM1828SA0 | RK1828 | 5GB | 7B |

Les trois carottes indépendantes RISC-V 64 bits sont SRV, VRV0 et VRV1. SRV implémente RV64GCB et les noyaux vectoriels RV64GCBV. Chacun possède un FPU H/F/D, un cache d'instructions 32KB, un cache de données 32KB et un cache de données 128KB L2. VRV0/VRV1 ajouter des unités vectorielles 128 bits. Une ligne source indique VR0; VRV0 est utilisée ici à partir du contexte, avec la différence enregistrée.

Le NPU est évalué jusqu'à **20 TOPS INT8**, en prenant en charge INT4/INT8/INT16/FP8/FP16/BF16. TensorFlow, MXNet, PyTorch, Caffe, Tflite, Onnx NN et Android NN sont listés dans la source. L'inscription d'un cadre ne garantit pas chaque version, opérateur ou modèle.

BootROM prend en charge le démarrage FSPI/eMMC/SD/MMC et le téléchargement USB0/UART0/PCIe0. Il y a le système 512KB SRAM et le module SPI Flash. Les modes SDMMC combinés sont exclusifs : eMMC4.51 prend en charge les bus HS200 et 1/4/8 bits, sans que la CMD soit prise en charge ; SD3.0/MMC4.51 prend en charge 1/4 bits.

## 2. Blocs de traitement des systèmes et des images {#2-system-and-image-processing-blocks}

L'unité d'horloge comprend quatre PLL et une entrée 24MHz, une mise à niveau individuelle et une remise à zéro de logiciels global/local. Les domaines PMU sont VDD_TOP, VDD_LOGIC et VDD_PMU. Il y a six minuteries 64 bits, trois chiens de garde 32 bits et douze boîtes aux lettres inter-core. DMA a deux canaux physiques, 24 canaux logiques et 22 groupes de requêtes périphériques, avec des transferts mémoire/périphéraux, des listes liées et multiblocs.

Interruption des entrées numéro 160 pour SRV et 64 pour VRV, avec interruptions de mode M/S, sensibilité de haut niveau et priorités programmables. Le moteur crypto liste AES-128/192/256, SM4, SHA-1, SHA-256/224, MD5, SM3, HMAC connexe, RSA jusqu'à 4096 bits, ECC jusqu'à 256 bits, SM2 et Key-ladder multistage. La présence n'est pas une recommandation pour adopter chaque algorithme hérité.

Le codage JPEG utilise Baseline/JFIF1.02 à16×16–65520×65520; le décodage commence à48×48. L'orthographe source `RG888` du décodeur est conservée plutôt que changée silencieusement en `RGB888`.

Listes RGA BT.601/709 conversion, dithering, 8192×8192 source/4096×4096 destination, 1/16–16 échelle, 0/90/180/270-degré de rotation, miroir XY, BitBLT, mélange alpha, YUV2YUV CSC et inversion OSD. L'augmentation de la taille utilise le filtrage bicuubique, mais la source passe à la bilinéaire pour la source>1992; conservez ce seuil en attendant la confirmation SDK. Plusieurs entrées 10 bits sont clippées à 8 bits, donc ce n'est pas une promesse d'un pipeline de sortie de bout en bout10 bits.

## 3. Interfaces et multiplexage {#3-interfaces-and-multiplexing}

![Multiplexage USB/PCIe, source Fig.1-1](/assets/rk182x/sodimm-mux.webp)

Deux PHY Combo servent deux contrôleurs PCIe2.1 et un contrôleur DRD USB3.0; USB SuperSpeed est multiplexé à un PHY. Chaque liaison PCIe est x1, RC/EP, 2.5/5.0Gbps par direction. Ne comptez pas toutes les fonctions USB/PCIe comme des ports simultanés inconditionnels.

| Interface | Capacité de production |
|---|---|
| Ethernet | Une MAC, RGMII, 10/100/1000Mbps, duplex plein/demi-duplex, TSO/USO, IEEE1588-2002/2008 |
| USB2.0 DRD | 480/12/1.5Mbps, EHCI1.0, OHCI1.0a |
| USB3.0 DRD | Appareil statique ou hôte statique xHCI |
| SPI | Deux contrôleurs, deux puces sélectionnent, maître/esclave configurable |
| I2C | Quatre maîtres, adresses 7/10 bits, 100k/400k/1M bits/s |
| Métabolisme | Un esclave, octet/mot/32-bit/bloc, PEC, Alerte, UDID, étirement de l'horloge |
| UART | Trois, 64 octets TX/RX FIFO, 5/6/7/8 bits, jusqu'à 4Mbps; UART2 régulateur de débit/RS485 |
| PWM | Trois, capture, continu/un-shot, diviseur à deux étapes, capture de la clé de puissance, compteur de fréquence, compteur |
| SAI | Un, 4 TX+4 RX, I2S/PCM/TDM, jusqu'à 128 fentes, fente 8-32 bits/longueurs valides |
| GPIO | Niveau/décollage/décollage/interruptions des deux bords, polarité, faible traction, force motrice |
| OTP | 8K bits, 6,5K pour les applications sécurisées; Programme/Lisez/Idle |

## 4. Connexions typiques de l'hôte {#4-typical-host-connections}

![Diagramme de bloc du module, Fig.1-2](/assets/rk182x/sodimm-block.webp)
![Connexion PCIe, Fig.1-3](/assets/rk182x/sodimm-pcie.webp)
![Connexion USB3.0, Fig.1-4](/assets/rk182x/sodimm-usb.webp)

L'exemple PCIe utilise le module PCIe0 EP et 12V/4A, avec une résistance de sélection de démarrage de 2,7k. L'exemple USB sélectionne USB0 avec0-. Revue de réinitialisation, CLKREQ, WAKE/PERST optionnel, SMBus, debug UART/JTAG et ventilateur PWM/tachymètre en fonction des diagrammes et de la conception de référence finale. Ne pas alimenter une carte porteuse non vérifié basé sur la seule prose.

## 5. Mécanique et liste de 260 broches {#5-mechanics-and-260-pin-list}

Le module mesure 69,6×45mm avec un connecteur SO-DIMM de 260 broches à 0.5mm pas. Dessins en cartes à barres montrant une épaisseur de PCB de 1,20 ± 0.12mm et une hauteur maximale de composant de 2 40mm/1.25mm sur les deux côtés. Prévoir le dissipateur et la prise de chaleur; les dimensions sont en mm.

![Haut et côté à barre, Fig.2-1/2-2](/assets/rk182x/sodimm-bare-top-side.webp)
![Fond et lavabo à sec, fig. 2-3 à 2-5](/assets/rk182x/sodimm-bottom-heatsink.webp)
![Bas de la résine, Fig.2-6](/assets/rk182x/sodimm-heatsink-bottom.webp)

Liste complète de 260 broches; conservez les noms de mux, RSVD, NC et la double barre oblique source sur pin195.

| Épingle | Nom du signal original |
|---|---|
| 1 | `GND` |
| 2 | `GND` |
| 3 | `RSVD` |
| 4 | `RSVD` |
| 5 | `RSVD` |
| 6 | `RSVD` |
| 7 | `GND` |
| 8 | `GND` |
| 9 | `RSVD` |
| 10 | `RSVD` |
| 11 | `RSVD` |
| 12 | `RSVD` |
| 13 | `GND` |
| 14 | `GND` |
| 15 | `RSVD` |
| 16 | `RSVD` |
| 17 | `RSVD` |
| 18 | `RSVD` |
| 19 | `GND` |
| 20 | `GND` |
| 21 | `3.3V OUT` |
| 22 | `RSVD` |
| 23 | `3.3V OUT` |
| 24 | `RSVD` |
| 25 | `GND` |
| 26 | `GND` |
| 27 | `1.8V OUT` |
| 28 | `RSVD` |
| 29 | `1.8V OUT` |
| 30 | `RSVD` |
| 31 | `GND` |
| 32 | `GND` |
| 33 | `VCCIO2_IN` |
| 34 | `RSVD` |
| 35 | `VCCIO3_IN` |
| 36 | `RSVD` |
| 37 | `GND` |
| 38 | `GND` |
| 39 | `RSVD` |
| 40 | `RSVD` |
| 41 | `RSVD` |
| 42 | `RSVD` |
| 43 | `GND` |
| 44 | `GND` |
| 45 | `RSVD` |
| 46 | `RSVD` |
| 47 | `RSVD` |
| 48 | `RSVD` |
| 49 | `GND` |
| 50 | `GND` |
| 51 | `RSVD` |
| 52 | `RSVD` |
| 53 | `RSVD` |
| 54 | `RSVD` |
| 55 | `GND` |
| 56 | `GND` |
| 57 | `RSVD` |
| 58 | `RSVD` |
| 59 | `RSVD` |
| 60 | `RSVD` |
| 61 | `GND` |
| 62 | `GND` |
| 63 | `RSVD` |
| 64 | `RSVD` |
| 65 | `RSVD` |
| 66 | `RSVD` |
| 67 | `GND` |
| 68 | `GND` |
| 69 | `RSVD` |
| 70 | `RSVD` |
| 71 | `RSVD` |
| 72 | `RSVD` |
| 73 | `GND` |
| 74 | `GND` |
| 75 | `RSVD` |
| 76 | `RSVD` |
| 77 | `RSVD` |
| 78 | `RSVD` |
| 79 | `GND` |
| 80 | `GND` |
| 81 | `RSVD` |
| 82 | `RSVD` |
| 83 | `RSVD` |
| 84 | `RSVD` |
| 85 | `GND` |
| 86 | `GND` |
| 87 | `USB0_DRD_VBUSDET` |
| 88 | `RSVD` |
| 89 | `ETH_TXD0/PCIE1_WAKEN_M2/PWM_CH0_M1/SPI0_MOSI_M2/GPIO1_A6_d` |
| 90 | `RSVD` |
| 91 | `ETH_TXCTL/PCIE1_CLKREQN_M2/SPI0_CLK_M2/GPIO1_B2_d` |
| 92 | `RSVD` |
| 93 | `ETH_TXD1/PCIE1_PERSTN_M2/SPI0_MISO_M2/GPIO1_A7_d` |
| 94 | `RSVD` |
| 95 | `ETH_RXD0/SPI0_CS0N_M2/GPIO1_B4_d` |
| 96 | `RSVD` |
| 97 | `ETH_RXD1/SPI0_CS1N_M2/GPIO1_B5_d` |
| 98 | `RSVD` |
| 99 | `SARADC_IN6/PCIE0_PERSTN_M1/I2C4_SCL_M0/SAI_SDI2_M2/UART2_TX_M0/PWM_CH6_M2/GPIO1_D6_d` |
| 100 | `RSVD` |
| 101 | `SARADC_IN7/PCIE0_WAKEN_M1/I2C4_SDA_M0/SAI_SDI3_M2/UART2_RX_M0/PWM_CH7_M2/GPIO1_D7_d` |
| 102 | `GND` |
| 103 | `RSVD` |
| 104 | `ETH_TXD2/SPI1_MOSI_M2/GPIO1_B0_d` |
| 105 | `RSVD` |
| 106 | `ETH_TXCLK/I2C1_SCL_M1/SPI1_CLK_M2/GPIO1_B3_d` |
| 107 | `GND` |
| 108 | `ETH_TXD3/SPI1_MISO_M2/GPIO1_B1_d` |
| 109 | `USB0_DRD_DM` |
| 110 | `ETH_RXD2/I2C1_SDA_M1/SPI1_CS0N_M2/GPIO1_B6_d` |
| 111 | `USB0_DRD_DP` |
| 112 | `ETH_RXD3/I2C4_SCL_M1/SPI1_CS1N_M2/GPIO1_B7_d` |
| 113 | `GND` |
| 114 | `RSVD` |
| 115 | `USB1_DRD_DM` |
| 116 | `RSVD` |
| 117 | `USB1_DRD_DP` |
| 118 | `SARADC_IN5/PCIE0_CLKREQN_M1/SAI_SDI1_M2/SPI0_CS1N_M1/GPIO1_D5_d` |
| 119 | `GND` |
| 120 | `RSVD` |
| 121 | `RSVD` |
| 122 | `RSVD` |
| 123 | `RSVD` |
| 124 | `ETH_RXCTL/PCIE0_WAKEN_M2/GPIO1_C0_d` |
| 125 | `GND` |
| 126 | `ETH_RXCLK/I2C4_SDA_M1/GPIO1_C1_d` |
| 127 | `USB0_DRD_ID` |
| 128 | `ETH_MDC/PCIE0_PERSTN_M2/GPIO1_C2_d` |
| 129 | `GND` |
| 130 | `ETH_MDIO/PCIE0_CLKREQN_M2/GPIO1_C3_d` |
| 131 | `PCIE0_RXN/USB0_DRD_SSRXN_M0` |
| 132 | `GND` |
| 133 | `PCIE0_RXP/USB0_DRD_SSRXP_M0` |
| 134 | `PCIE0_TXN/USB0_DRD_SSTXN_M0` |
| 135 | `GND` |
| 136 | `PCIE0_TXP/USB0_DRD_SSTXP_M0` |
| 137 | `RSVD` |
| 138 | `GND` |
| 139 | `RSVD` |
| 140 | `RSVD` |
| 141 | `GND` |
| 142 | `RSVD` |
| 143 | `RSVD` |
| 144 | `GND` |
| 145 | `RSVD` |
| 146 | `GND` |
| 147 | `GND` |
| 148 | `RSVD` |
| 149 | `RSVD` |
| 150 | `RSVD` |
| 151 | `RSVD` |
| 152 | `GND` |
| 153 | `GND` |
| 154 | `RSVD` |
| 155 | `RSVD` |
| 156 | `RSVD` |
| 157 | `RSVD` |
| 158 | `GND` |
| 159 | `GND` |
| 160 | `PCIE0_REFCLKN` |
| 161 | `PCIE1_RXN/USB0_DRD_SSRXN_M1` |
| 162 | `PCIE0_REFCLKP` |
| 163 | `PCIE1_RXP/USB0_DRD_SSRXP_M1` |
| 164 | `GND` |
| 165 | `GND` |
| 166 | `PCIE1_TXN/USB0_DRD_SSTXN_M1` |
| 167 | `RSVD` |
| 168 | `PCIE1_TXP/USB0_DRD_SSTXP_M1` |
| 169 | `RSVD` |
| 170 | `GND` |
| 171 | `GND` |
| 172 | `RSVD` |
| 173 | `PCIE1_REFCLKN` |
| 174 | `RSVD` |
| 175 | `PCIE1_REFCLKP` |
| 176 | `GND` |
| 177 | `GND` |
| 178 | `RSVD` |
| 179 | `I2C2_SCL_M0/UART1_CTSN_M0/PCIE0_WAKEN_M0/SMBUS_ALERT_M0/SAI_SDI0_M0/SAI_SDO3_M0/GPIO0_B5_d` |
| 180 | `PCIE0_CLKREQN_M0/SAI_LRCK_M0/GPIO0_B7_d` |
| 181 | `I2C2_SDA_M0/UART1_RTSN_M0/PCIE0_PERSTN_M0/SAI_SCLK_M0/GPIO0_B6_d` |
| 182 | `RSVD` |
| 183 | `RSVD` |
| 184 | `RSVD` |
| 185 | `ETH_CLK_25M_OUT/I2C2_SCL_M1/SAI_SDO2_M2/UART2_CTSN_M0/SPI1_CS1N_M1/GPIO1_C4_d` |
| 186 | `RSVD` |
| 187 | `ETH_MCLK/I2C2_SDA_M1/SAI_SDO1_M2/UART2_RTSN_M0/PWM_CH0_M2/SPI1_MOSI_M1/GPIO1_C5_d` |
| 188 | `RSVD` |
| 189 | `SARADC_IN2/SMBUS_SCL_M1/I2C3_SCL_M1/SAI_SDO3_M2/UART1_TX_M1/PWM_CH6_M1/SPI0_MOSI_M1/GPIO1_D2_d` |
| 190 | `RSVD` |
| 191 | `SARADC_IN3/SMBUS_SDA_M1/I2C3_SDA_M1/UART1_RX_M1/PWM_CH7_M1/SPI0_MISO_M1/GPIO1_D3_d` |
| 192 | `RSVD` |
| 193 | `SARADC_IN4/SMBUS_ALERT_M1/SAI_SDO0_M2/UART1_CTSN_M1/SPI0_CS0N_M1/GPIO1_D4_d` |
| 194 | `RSVD` |
| 195 | `PCIE1_CLKREQN_M0/SAI_SDI0_M2/UART1_RTSN_M1//SPI0_CLK_M1/GPIO1_D1_d` |
| 196 | `RSVD` |
| 197 | `ETH_PPSTRIG/PCIE1_PERSTN_M0/SAI_LRCK_M2/SPI1_CLK_M1/GPIO1_D0_d` |
| 198 | `RSVD` |
| 199 | `ETH_PPSCLK/PCIE1_WAKEN_M0/SAI_SCLK_M2/SPI1_CS0N_M1/GPIO1_C7_d` |
| 200 | `GND` |
| 201 | `GND` |
| 202 | `RSVD` |
| 203 | `JTAG_TCK_M0/UART1_TX_M0_d` |
| 204 | `RSVD` |
| 205 | `JTAG_TMS_M0/UART1_RX_M0_d` |
| 206 | `I2C3_SCL_M0/PWM_CH6_M0/SPI1_CLK_M0/SMBUS_SCL_M0/SAI_SDI2_M0/SAI_SDO1_M0/GPIO0_B3_d` |
| 207 | `RSVD` |
| 208 | `I2C3_SDA_M0/PWM_CH7_M0/SPI1_MOSI_M0/SMBUS_SDA_M0/SAI_SDI1_M0/SAI_SDO2_M0/GPIO0_B4_d` |
| 209 | `RSVD` |
| 210 | `RSVD` |
| 211 | `ETH_PTP_REFCLK/SAI_MCLK_M2/SPI1_MISO_M1/GPIO1_C6_d` |
| 212 | `RSVD` |
| 213 | `RSVD` |
| 214 | `SARADC_IN0_BOOT` |
| 215 | `RSVD` |
| 216 | `RSVD` |
| 217 | `NC(MODULE_ID)` |
| 218 | `PWR_CTRL1/PWM_CH0_M0/SPI1_CS1N_M0/GPIO0_A3_d` |
| 219 | `SDMMC_D0/SAI_SDO2_M1/UART1_CTSN_M2/GPIO0_D2_u` |
| 220 | `SDMMC_D7/I2C2_SDA_M2/SAI_SDO0_M1/UART2_RTSN_M2/PCIE1_WAKEN_M1/GPIO1_A1_u` |
| 221 | `SDMMC_D1/SAI_SDO3_M1/UART1_RTSN_M2/GPIO0_D3_u` |
| 222 | `SDMMC_D6/I2C2_SCL_M2/SAI_SDI0_M1/UART2_CTSN_M2/SMBUS_ALERT_M2/GPIO1_A0_u` |
| 223 | `SDMMC_D2/SAI_SDI2_M1/UART1_TX_M2/GPIO0_D4_u` |
| 224 | `SDMMC_D5/I2C4_SDA_M2/SAI_LRCK_M1/UART2_RX_M2/SMBUS_SDA_M2/GPIO0_D7_u` |
| 225 | `SDMMC_D3/SAI_SDI3_M1/UART1_RX_M2/GPIO0_D5_u` |
| 226 | `SDMMC_D4/I2C4_SCL_M2/SAI_SCLK_M1/UART2_TX_M2/SMBUS_SCL_M2/GPIO0_D6_u` |
| 227 | `SDMMC_CMD/GPIO1_A2_u` |
| 228 | `RSVD` |
| 229 | `SDMMC_CLK_OUT/SAI_SDO1_M1/GPIO1_A3_d` |
| 230 | `RSVD` |
| 231 | `GND` |
| 232 | `SDMMC_RSTN/I2C3_SCL_M2/SAI_SDI1_M1/PCIE1_PERSTN_M1/GPIO1_A4_u` |
| 233 | `RSVD` |
| 234 | `SDMMC_DETN/I2C3_SDA_M2/SAI_MCLK_M1/PCIE1_CLKREQN_M1/GPIO1_A5_u` |
| 235 | `RSVD` |
| 236 | `JTAG_TCK_M1/UART0_TX_u` |
| 237 | `POWER_EN_IN` |
| 238 | `JTAG_TMS_M1/UART0_RX_u` |
| 239 | `RESETN_IN_u` |
| 240 | `Sleep/Wake(GPIO0_A0)_d` |
| 241 | `GND` |
| 242 | `GND` |
| 243 | `GND` |
| 244 | `GND` |
| 245 | `GND` |
| 246 | `GND` |
| 247 | `GND` |
| 248 | `GND` |
| 249 | `GND` |
| 250 | `GND` |
| 251 | `VCC_IN` |
| 252 | `VCC_IN` |
| 253 | `VCC_IN` |
| 254 | `VCC_IN` |
| 255 | `VCC_IN` |
| 256 | `VCC_IN` |
| 257 | `VCC_IN` |
| 258 | `VCC_IN` |
| 259 | `VCC_IN` |
| 260 | `VCC_IN` |

## 6. Puissance, commande et conditions de fonctionnement {#6-power-control-and-operating-conditions}

VCC_IN occupe des pins251-160. POWER_EN_IN237 est haut / bas, avec 100k-. 5V à VCC_IN. RESETN_IN239 est actif-faible avec 1k- 3V - Oui. Sommeil/Wake240 est un option3. 3V - le domaine GPIO. SARADC_IN0_BOOT214 a10k. , la traction est de 1. 8V. MODULE_ID217 est réservé et inutilisé.

Pins21/23 output3.3V et sortie27/291.8V, principalement pour VCCIO2/VCCIO3 et périphériques associés; pins33/35 sont leurs entrées. Les charges externes augmentent la demande de VCC_IN. Les broches GPIO0 pertinentes utilisent des valeurs fixes3.3V; le groupe SDMMC GPIO0_D2 à GPIO1_A5 utilise des valeurs de VCCIO2; le groupe GPIO1_A6–GPIO1_D7 utilise des valeurs de VCCIO3. Vérifiez l'adhésion complète au tableau source2-4.

| Paramètres/conditions | Min. | Tapez | Max. | Unité |
|---|---|---|---|---|
| Tension de fonctionnement | 8.0 | 12.0 | 14.4 | V |
| Taux d'approvisionnement | 4.0 | - | 5.0 | A |
| courant de pointe de sortie 3.3V | - | - | 0.8 | A |
| courant de pointe de sortie 1.8V | - | - | 0.3 | A |
| Domaine VCCIO1.8V | 1.62 | 1.8 | 1.98 | V |
| Domaine VCCIO3.3V | 2.97 | 3.3 | 3.63 | V |
| Température de stockage | -20 | - | 70 | °C |
| Humidité de stockage, non condensée | 30 | - | 70 | % |
| Température ambiante de fonctionnement | TBD | 25 | TBD | °C |
| Température recommandée de jonction | - | - | 95 | °C |
| VCC_IN absolu | -0.3 | - | 18 | V |
| VCCIO absolu | -0.3 | - | 3.8 | V |
| Température absolue de jonction | NA | - | 105 | °C |
| Précision de la tension de sortie | -3 | - | 3 | % |

L'entrée en courant d'approvisionnement4-5A n'est pas une revendication de consommation constante dans tous les modes. La source recommande 12V en considérant une cote de contact de prise de courant typique de 0,5A, et dit que chaque contact doit rester en dessous de 0,5A lorsque la capacité d'approvisionnement dépasse 40W. La puissance moyenne d'inférence est insuffisante pour le calibrage de l'alimentation.

## 7. Questions de révision, SARADC et limites thermiques {#7-revision-issues-saradc-and-thermal-limits}

- Date du nom de fichier20251016, couverture Rev1.1/Août2025, historique de révision seulement2025-08-20 Rev1.0: aucune date de publication ou historique de révision complète n'est déduit.
- Les caractéristiques SARADC disent sept canaux, y compris la sélection de démarrage, 13 bits, jusqu'à 2MS/s; diagramme dit×6; le tableau3-6 indique huit canaux et typique1MS/s, ENOB11.2 maximum typique/13. Toutes les déclarations restent distinctes en attendant des éclaircissements.
- Gamme analogique est 0–1.8V avec une liste distincte3.3V maximum, pas une plage de mesure garantie. DNL est ±1/±3LSB et INL±2/±6LSB typique/maximum; SINAD69.2dB, THD77.3dB. Les conditions comprennent fS=1MS/s, fclk=24MHz; SINAD liste également fOUT=1.17KHz.
- Tableau3-7 paires `Tx de-emphasis level ratio` avec 80–120ohm; rédaction/unit besoin de confirmation. Le couplage AC75–200nF et UI399.88–400.12ps nécessitent un contexte de mode, et non une application à tous les taux.
- La jonction recommandée est maximale de 95°C; la cote absolue est 105°C. Les limites d'exploitation ambiantes sont à déterminer. La température de stockage n'est pas la température de fonctionnement.
- Le chapitre4 ne fait référence qu'au Guide de conception thermique, non fourni ici. La sélection détaillée du refroidissement et les modes de puissance ne peuvent pas être reconstruits à partir de celui-ci.

## 8. Avant l'intégration ArmSoM {#8-before-armsom-integration}

Confirmez l'hôte RC/USB Hôte, connecteur et niveaux, puis les pilotes, le firmware, RKNN3, la conversion et le refroidissement du modèle. Ne pas assimiler le déploiement de RKNN-Toolkit2/RK3588 à RK182X. AIM7/Sige7/LM7 sont des indications d'évaluation, des allégations de compatibilité avec les modules rechargeables non vérifiées.


## Documentation connexe {#related-documentation}

- [Module RK182X M.2: modèles 20 TOPS, 3B/7B et entrées à double puissance](/fr/articles/rk182x-m2-module-guide/)
- [ArmSoM Docs](https://docs.armsom.org/)
