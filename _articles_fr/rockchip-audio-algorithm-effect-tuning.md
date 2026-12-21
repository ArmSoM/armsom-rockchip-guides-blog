---
title: 'Tuning audio ArmSoM : calibrage de gain, boucle de retour et Rockit VQE'
description: Étalonner la sortie audio propre, capturer les balayages, régler les gains ADC et inspecter les signaux VQE Rockit, avec six diagrammes, des commandes complètes et le JSON de réduction du bruit AI.
excerpt: Étalonner la sortie audio propre, capturer les balayages, régler les gains ADC et inspecter les signaux VQE Rockit, avec six diagrammes, des commandes complètes et le JSON de réduction du bruit AI.
translation_key: rockchip-audio-algorithm-effect-tuning
slug: rockchip-audio-algorithm-effect-tuning
lang: fr
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
reference_products:
- P2pro
tags:
- ArmSoM
- Rockchip
- Audio
- VQE
- AEC
- Rockit
- RV1106
- RV1103
date: '2026-11-23'
last_modified_at: '2026-12-01'
image: /assets/audio-effect-tuning/figure-01.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Le réglage audio commence par l'acoustique et le chemin de capture/jouage, puis passe à des algorithmes. L'entrée en circuit, une référence d'écho mal ajustée ou un haut-parleur déformé ne peuvent être résolus de façon fiable en modifiant à plusieurs reprises les réglages de réduction du bruit. Ce guide est issu des exigences du produit, par le biais d'un étalonnage de sortie propre, d'un enregistrement à balayage, d'un gain en CDA, de la configuration VQE et de données diagnostiques.

Le contenu technique suit le guide de tuning d'effet algorithme audio Rockchip fourni V1.0.0 (2024-08-12), conservant les six figures techniques, commandes, champs de configuration et exemples de paramètres. Les commandes décrivent la configuration source **RV1106/RV1103 + Rockit**. D'autres projets ArmSoM peuvent utiliser le flux de travail, mais les noms, chemins et mappages de gains ne sont pas des configurations par défaut pour P2 Pro ou d'autres cartes. L'oscilloscope et les résultats d'enregistrement sont des exemples sources, et non de nouvelles mesures matérielles ArmSoM.

## 1. Définir les objectifs du produit et de l'accord {#1-define-the-product-and-tuning-targets}

Déterminer si le produit est un CIP, un système de ramassage de conférence ou un autre appareil vocal, combien de microphones et haut-parleurs il a besoin et s'il supporte les appels bidirectionnels. La source décrit les IPC qui utilisent généralement au maximum deux microphones et systèmes de conférence qui utilisent plus d'énergie; ce sont des exemples, et non des limites. Pour quatre microphones, spécifiez une topologie linéaire ou circulaire.

| Article | Orientation des sources et bilan de projet |
| --- | --- |
| Prise et lecture | Définir la portée de la prise, par exemple de 3 à 10 m, et la sonorité de lecture. Il s'agit d'un exemple d'exigence, et non d'une revendication de capacité du conseil. |
| Microphones | Identifier les microphones analogiques ou numériques. La source discute des microphones analogiques électret et de la prise en charge par champ lointain |  sélectionner les pièces à l'aide des données des composants et des essais du système assemblé. |
| Paramètres des composantes | La source suggère que le microphone SNR est normalement ≥65 dB et qu'il est sensible aux analogues ≥−32 dBV pour un retrait au-delà de 5 m. Vérifier les conditions de référence de la fiche technique |  Ce n'est pas le test SNR du système assemblé. |
| Haut-parleur | Enregistrez la puissance et la charge, par exemple 2 W @ 8 ↓. |
| Structure et référence | Enregistrer le diamètre du port MIC, les positions MIC/SPK, l'espacement et la distribution. Identifier la capture de référence matérielle ou logicielle |  la capture de logiciels de notes sources est courante. |
| Taux d'échantillonnage | Les paramètres de source typiques sont 8 kHz ou 16 kHz. Sa réduction du bruit AI et sa détection de pleurs nécessitent 16 kHz ou plus. |

La préférence de la source pour les microphones analogiques dans le travail sur terrain lointain est le guidage d'application, pas la preuve que chaque microphone analogique surpasse chaque numérique. Évaluer la sensibilité, le bruit des composants, le gain frontal et l'acoustique ensemble.

## 2. Comprendre l'AEC : fin proche, fin lointaine et référence {#2-understand-aec-near-end-far-end-and-reference}

[![Figure 1: flux de travail d'annulation d'écho acoustique](/assets/audio-effect-tuning/figure-01.webp)](/assets/audio-effect-tuning/figure-01.webp)

*Figure 1: flux de travail acoustique d'annulation d'écho*

Par rapport à l'appareil à l'essai, une personne qui parle dans son MIC est l'entrée ** presque en bout**, envoyée sur le réseau à l'appareil distant. Le discours du participant éloigné est joué par l'enceinte locale. Un logiciel ou un matériel de capture de ces données de lecture entre dans un autre canal d'enregistrement comme référence AEC. Le discours presque final ne doit pas être confondu avec l'écho à supprimer.

| Scénario | État et vérification du périphérique |
| --- | --- |
| Témoignage unique lointain | Près de la fin est silencieuse, appareil joue la parole à distance et MIC reçoit écho plus bruit. Parlez naturellement dans le téléphone/interphone à distance dans une pièce séparée et écoutez-y pour la parole retournée. Vérifiez d'abord après avoir validé le chemin. |
| Témoignage en un seul bout | Les participants éloignés et les haut-parleurs locaux sont silencieux. Le MIC capture les discours et l'environnement proches de la fin |  vérifier la rétention de la parole et la réduction du bruit. |
| Double-parler | Les deux participants prennent la parole. La source note une divergence adaptative-filtre possible et une annulation de l'écho plus faible. Valider ceci en même temps que les deux cas de simple conversation. |

## 3. Étalonner la sortie de lecture maximale propre {#3-calibrate-maximum-clean-playback-output}

### 3.1 Mesure avec une onde sinusoïdale 0 dBFS, 1 kHz {#31-measure-with-a-0-dbfs-1-khz-sine-wave}

Commencez par établir la puissance et l'impédance des haut-parleurs, désactiver AO VQE et jouer le signal de test non traité. Mesurer la tension PA ou le point d'enceinte avec un oscilloscope. La sortie Class-D contient un support de plusieurs centaines de kHz ; ses pics de commutation ne sont pas l'amplitude audio. La source utilise un passe-bas de premier ordre **500 ↓ + 10 nF**RC dans chaque branche de mesure, avec une coupure autour de**32 kHz**, pour réduire la carte porteuse au-dessus de la gamme sonore d'environ 20 kHz.

[![Figure 2: Mesure des haut-parleurs différentiels et branches RC](/assets/audio-effect-tuning/figure-02.jpg)](/assets/audio-effect-tuning/figure-02.jpg)

*Figure 2: mesure différentielle des haut-parleurs et des branches RC*

Le réseau RC est dans les branches de mesure, pas une résistance de 500 Φ en série avec la charge de l'enceinte. Les deux terminaux P/N d'une sortie pontée peuvent être entraînés. Vérifier la mise à la terre de l'oscilloscope et l'arrangement de mesure différentielle avant de se connecter; mettre à la terre un terminal entraîné peut le raccourcir. Commencez à faible rendement et augmentez jusqu'à la cible.

```sh
rk_mpi_ao_test -i /data/sine1000_16khz_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

La source fournit également cette alternative pour les systèmes avec des outils ALSA. Utilisez un seul chemin de lecture, pas plusieurs lecteurs simultanément:

```sh
aplay -Dhw:0,0 /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -f S16_LE
```

La commande originale de minusculeplay est conservée pour comparaison de version:

```text
tinyplay /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -b 2 -D 0
```

Le courant [source TinyALSA](https://github.com/tinyalsa/tinyalsa/blob/master/utils/tinyplay.c) définit `-b` comme la profondeur de bits; `-b 2` n'est pas un réglage général 16 bits. Le format WAV provient de son en-tête. Vérifiez l'aide locale et la sélection des cartes avant d'utiliser:

```sh
tinyplay /data/sine1000_16khz_2ch.wav -D 0 -d 0
```

### 3.2 Calculer la puissance à partir de la tension différentielle {#32-calculate-power-from-differential-voltage}

[![Figure 3: Onde sinusoïdale maximale propre après filtrage RC](/assets/audio-effect-tuning/figure-03.webp)](/assets/audio-effect-tuning/figure-03.webp)

*Figure 3: onde sinusoïdale maximale après filtrage RC*

Le jaune et le vert sont les formes d'onde terminales P/N; le rose est leur différence calculée par l'oscilloscope. La source utilise environ **9.8 V pic-to-peak**dans**8 ↓**pour vérifier une cible de conception**1.5 W**. Pour une vague sinusoïdale :

```text
Vrms = Vpp / (2 × sqrt(2))
P = Vrms² / R = Vpp² / (8 × R)
P = 9.8² / (8 × 8) ≈ 1.50 W
```

Ne pas insérer de tension de pointe à pointe directement dans `V²/R`. Ce calcul explique l'onde et la charge sinusoïdales illustrées, et non la puissance moyenne pour un programme audio arbitraire ou un essai de fiabilité/thermique terminé.

## 4. Balayer la lecture/enregistrement et le gain de Codec {#4-sweep-playbackrecording-and-codec-gain}

### 4.1 Configurer le retour numérique en boucle RV1106/RV1103 {#41-configure-rv1106rv1103-digital-loopback}

Ces exemples permettent le retour en boucle numérique interne de SoC. Confirmez que le firmware expose le contrôle, puis utilisez l'un ou l'autre outil. Ne présumez pas que `Mode2` s'applique à d'autres plateformes. La source se réfère à `Rockchip_Developer_Guide_Linux_RV1106_ACodec_CN.pdf` pour les détails du chemin.

```sh
rk_mpi_amix_test --control "I2STDM Digital Loopback Mode" --value "Mode2"
```

```sh
tinymix set "I2STDM Digital Loopback Mode" "Mode2"
```

Correspondez également à la syntaxe `tinymix` à la version installée. Avec le traitement désactivé, utilisez le balayage pour ajuster le gain matériel ADC/DAC pour la plus grande amplitude d'enregistrement propre, plutôt que de forcer chaque forme d'onde à pleine échelle.

### 4.2 Enregistrer l'enregistrement non traité {#42-save-the-unprocessed-recording}

La source note une limite **1 MB** pour la sortie par défaut de l'exemple Rockit `/tmp/cap_out.pcm`. Pour un enregistrement plus long, définissez le chemin de largage dans l'environnement utilisé pour lancer la capture, puis commencez la capture sans VQE. Confirmez l'espace disponible `/tmp` et arrêtez-vous après avoir obtenu le segment requis.

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 2 --output /tmp
```

Dans un autre terminal, jouer le balayage 0 dBFS avec AO VQE toujours désactivé :

```sh
rk_mpi_ao_test -i /data/sweep_16k_20_8000_16b_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

[![Figure 4: balayage de l'auto-joueur dans les domaines du temps et de la fréquence](/assets/audio-effect-tuning/figure-04.png)](/assets/audio-effect-tuning/figure-04.png)

*Figure 4: balayage de l'auto-jouage dans les domaines du temps et de la fréquence*

L'exemple d'enregistrement a **2ch**: gauche est la capture MIC et droite est le retour numérique. Dans cette configuration, le PCM de référence correspond au PCM envoyé pour lecture. Cet ordre appartient à l'exemple; vérifier à nouveau la cartographie sur d'autres images.

[![Figure 5: Découpage dans l'enregistrement de balayage](/assets/audio-effect-tuning/figure-05.webp)](/assets/audio-effect-tuning/figure-05.webp)

*Figure 5 : coupure dans l'enregistrement de balayage*

[![Figure 6: forme d'onde clippée amplifiée](/assets/audio-effect-tuning/figure-06.webp)](/assets/audio-effect-tuning/figure-06.webp)

*Figure 6 : forme d'onde découpée agrandie*

Le criblage rejette les informations de forme d'onde que le traitement ultérieur ne peut pas restaurer. Confirmez d'abord la lecture propre, puis réduisez le gain analogique front-end de Codec , tel que décrit dans la source et répétez la mesure.

### 4.3 Gain ALC ADC: lire, ajuster et répéter {#43-adc-alc-gain-read-adjust-and-repeat}

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume"
```

Exemple de sortie de source :

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : (null)
list controls        : 0
list contents        : 0
Get current control value: 22
List the control values:
22 (range 0->31)
```

Dans la source , RV1106 ACodec mapping, **22 → +24 dB**, avec **1.5 dB**étapes. Réduire à**14 → +12 dB**réduit le gain de**12 dB** et supprime le clipping dans cet exemple. La valeur 14 est un résultat de calibrage, et non une recommandation matérielle universelle.

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume" --value "14"
```

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : 14
list controls        : 0
list contents        : 0
```

## 5. Vérifiez les bibliothèques VQE, JSON et le modèle de bruit AI {#5-check-vqe-libraries-json-and-the-ai-noise-model}

Intégrer le traitement après avoir obtenu une entrée propre. Le SDK source utilise ces chemins par défaut ; l'existence du fichier à elle seule ne prouve pas les versions correspondantes, ABI ou configuration.

```text
/oem/usr/lib/librkaudio_vqe.so
/oem/usr/lib/librkaudio_common.so
/oem/usr/share/vqefiles/config_aivqe.json
```

Pour la réduction du bruit d'IA, le fichier modèle réel doit correspondre à `ainr.model_path` dans `config_aivqe.json`. Les éléments suivants conservent chaque champ et valeur de l'objet source `ainr`, avec des accoudoirs extérieurs pour former un exemple JSON valide. Il ne remplace pas le fichier de configuration entier.

```json
{
  "ainr": {
    "status": "enable",
    "mode": 1,
    "datrs_optm": 2,
    "pregain": "float:8.00",
    "mini_gain": "float:0.006",
    "alpha1": "float:0.6",
    "alpha2": "float:0.8",
    "preserve1": "float:1.05",
    "preserve2": "float:5.0",
    "preserve3": "float:0.6",
    "preserve4": "float:0.95",
    "sfs_enable": 1,
    "Sup_Freq1": 6000,
    "Sup_Freq2": -3588,
    "Sup_Energy1": "float:100000.0",
    "Sup_Energy2": "float:100000.0",
    "eq_enable": 1,
    "speech_eq": 1,
    "eq_frqs_hz": "0 800 1500 4000 4100 4200 8000 -1 -1 -1 -1",
    "eq_gains": "1.0 1.0 1.0 1.0 0.36 0.1786 0.1786 0 0 0 0",
    "model_path": "/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn"
  }
}
```

`Sup_Freq2: -3588`, les chaînes `float:` et les tableaux EQ sont conservés tel quel. Ne pas déduire les plages valides des noms de champs ou des valeurs de changement silencieusement. Le chemin réel du modèle est:

```text
/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn
```

## 6. Signalisations de décharge et paramètres d'exécution {#6-dump-signals-and-runtime-parameters}

Définir les variables avant de lancer l'application. Choisissez ceux supportés par la version Rockit/library; les variables de chemin hérité et les nouveaux noms automatiques ne doivent pas être activés. Les explications à l'origine après `//` sont déplacées dans la prose de sorte que le shell ne les traite pas comme des arguments supplémentaires.

### 6.1 Chemins de décharge de Rockit legs {#61-legacy-rockit-dump-paths}

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
export rt_debug_skv_out_file=/tmp/dbg_skvout.pcm
export rt_debug_skv_ao_out_file=/tmp/dbg_ao_skvout.pcm
export rt_debug_playback_file=/tmp/dbg_playback_out.pcm
```

| Variable | Signal exporté |
| --- | --- |
| `rt_debug_cap_file` | Capture avant traitement. |
| `rt_debug_skv_out_file` | Capture après AI VQE. |
| `rt_debug_skv_ao_out_file` | Données après AO VQE. |
| `rt_debug_playback_file` | Données après tout traitement AO, attendu pour correspondre à l'en boucle numérique dans la configuration source. |

### 6.2 Registres de paramètres et décharges plus récentes {#62-parameter-logs-and-newer-dumps}

```sh
export rt_dump_skv_param=true
export RKAUDIO_SKV_DUMP_CONF=true
export rt_dump_skv_inout=true
export rt_dump_skv_ao_inout=true
```

La source liste `rt_dump_skv_param` pour la logarithme général de Rockit AI VQE et `RKAUDIO_SKV_DUMP_CONF` pour les bibliothèques d'algorithmes plus récentes. Le nouveau Rockit utilise `rt_dump_skv_inout` et `rt_dump_skv_ao_inout` pour les dumps d'entrée/sortie AI et AO dans `/tmp`, avec ces noms de fichiers exemples :

```text
/tmp/dbg-skv-in-2ch-16000.pcm
/tmp/dbg-skv-out-1ch-16000.pcm
/tmp/dbg-skv-ao-in-2ch-16000.pcm
/tmp/dbg-skv-ao-out-1ch-16000.pcm
```

## 7. Activer AI VQE et vérifier la lecture d'AO {#7-enable-ai-vqe-and-check-ao-playback}

Ici **AI signifie Entrée audio et AO signifie Sortie audio**; -AI VQE , ne signifie pas automatiquement réduction du bruit du réseau neuronal. L'exemple prend deux canaux et produit un, donc `--out_ch 1`:

```sh
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 1 --output /tmp --vqe_enable 1 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aivqe.json
```

En même temps, jouez le discours à distance préparé sur le côté lecture. Choisissez l'une des options suivantes : la première laisse AO VQE désactivée; la seconde permet sa configuration de lecture.

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aovqe.json --vqe_enable=1
```

Enregistrer les journaux de paramètres avec PCM avant et après le traitement de l'IA/AO. Importez-le dans Audacity avec le taux d'échantillonnage réel, le nombre de canaux et le format d'échantillon. PCM n'a pas d'en-tête WAV, de sorte que les mauvais paramètres d'importation peuvent déformer la vitesse, le pas ou l'interprétation du canal. Marquez les horodatages de problèmes et comparez les données de référence, les MIC bruts et les sorties traitées pour l'écho résiduel, la parole près de la fin endommagée et la suppression de double langage.

## 8. Recréer l'accord dans un projet ArmSoM {#8-make-tuning-reproducible-in-an-armsom-project}

Les projets de voix tels que ceux basés sur P2 Pro peuvent suivre la séquence acoustique/hardware → capture/playback brut → référence → traitement. Vérifiez les interfaces produit et BSP avant de choisir le cadre de capture. Les tracés RV1106/RV1103 `ADC ALC` et Rockit ne remplacent pas la configuration spécifique à la carte. Tester l'audio, les modèles et les bibliothèques ne sont pas intégrés dans ce PDF; obtenir les ressources SDK correspondantes.

Changer un groupe de paramètres par itération et enregistrer les versions hardware/image, haut-parleur et microphones, gains, JSON, version modèle, variables d'environnement, fichiers bruts et horodatages de défaillance. Retestez les conversations en un seul bout, les conversations en un seul bout et les conversations en deux. Un appel sans écho sonore n'est pas un test d'acceptation complet. Continuer avec le guide de mise en garde ci-dessous pour les vérifications acoustiques d'acceptation.

- [Test et acceptation de la mise à l'essai de microphones](/fr/articles/rockchip-microphone-array-test/)
- [Guide de codec RV Rockchip](/fr/articles/024-rockchip-rv-acodec/)
- [Modules, interfaces et paramètres VQE](/fr/articles/178-rockchip-audio-vqe/)
- [Interfaces d'exécution et multimédia Rockit](/fr/articles/194-rockchip-rockit-runtime/)
- [P2 Pro voix et audio réseau](/fr/articles/p2pro-voice-audio-applications/)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
