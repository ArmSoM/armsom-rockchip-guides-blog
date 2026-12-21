---
title: 'Tests de microphone ArmSoM : haut-parleurs, cohérence d''enregistrement et fonctions vocales'
description: Testez les microphones Rockchip pour le clipping, le THD, le SNR, le scellement, la cohérence des canaux et l'annulation de l'écho, avec neuf chiffres et une liste de contrôle d'acceptation de 12 éléments.
excerpt: Testez les microphones Rockchip pour le clipping, le THD, le SNR, le scellement, la cohérence des canaux et l'annulation de l'écho, avec neuf chiffres et une liste de contrôle d'acceptation de 12 éléments.
translation_key: rockchip-microphone-array-test
slug: rockchip-microphone-array-test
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
- Tableau des micros
- VQE
- RK3308
date: '2026-11-23'
last_modified_at: '2026-12-01'
image: /assets/microphone-array-test/figure-01.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

L'enregistrement du son n'est que le début du développement de la mise en réseau des microphones. Les terminaux voix, les appareils de conférence et les produits avec haut-parleur doivent également répondre à trois questions : le volume maximal de lecture clipse-t-il l'enregistrement, les canaux microphone ont-ils un gain et un retard constants, et le traitement peut-il supprimer l'écho de lecture tout en préservant la personne parlante ?

Ce guide transforme le flux de travail technique complet du Microphone Array Test Référence V1.1.0 de Rockchip (RK-KF-SF-002, 2025-05-08) en vérifications pratiques. Il couvre l'environnement, haut-parleur, microphones, fonctions vocales et liste de contrôle d'acceptation. La méthode source n'est pas liée à une version du noyau; les canaux de capture, les pilotes, les formats et les paramètres d'algorithme dépendent toujours du projet. Les seuils sont les exigences de référence du document source. Les illustrations sont des exemples sources, et non des mesures effectuées par ArmSoM.

## 1. Préparer l'environnement, les instruments et l'audio {#1-prepare-the-environment-instruments-and-audio}

### 1.1 Maintenir l'environnement cohérent {#11-keep-the-environment-consistent}

Le bruit de fond local doit être inférieur à **40 dB**, avec un temps de réverbération de **200–500 ms** et sans obstruction autour du dispositif soumis à l'essai. Les mesures du THD et du signal au bruit nécessitent une chambre semi-anéchoïque ou entièrement anéchoïque, comme décrit ci-dessous.

Pour les travaux reproductibles, enregistrez la révision de l'appareil et du matériel, le modèle de microphone et l'espacement, les ports de boîtier et acoustique, le firmware, le taux d'échantillonnage, la profondeur des bits, le nombre de canaux et les paramètres de gain. Maintenir ces conditions constantes tout au long d'un cycle d'essai. Enregistrer les enregistrements multicanaux non traités et, lors des tests fonctionnels, la sortie traitée. Cette pratique d'ingénierie supplémentaire aide à séparer les problèmes matériels des problèmes de traitement.

### 1.2 Instruments {#12-instruments}

- Haut-parleur haute fidélité : la source recommande la série Gènec G comme source de son externe.
- Sonomètre : Classe 2 ou mieux, mesuré à la position du microphone.
- Logiciel d'analyse audio : Adobe Audition pour les formes d'onde, spectres, valeurs RMS et délais de canal.

La pression acoustique et le dBFS numérique sont des quantités différentes. La pondération A est spécifiée uniquement lorsque la source utilise explicitement **dBA**. D'autres limites acoustiques conservent sa notation dB; documentent les paramètres de mesure utilisés dans vos propres mesures.

### 1.3 Essai audio {#13-test-audio}

| Nom du fichier | Objectif |
| --- | --- |
| `swp_48k_16b.wav` | Balayage, THD, réponse de fréquence, coupure et consistance d'amplitude |
| `white_noise.wav` | Contrôles de l'étanchéité, du rapport signal-bruit et de la pression acoustique |
| `Sine1k_48k_16b.wav` | 1 Onde sinusoïdale kHz pour la consistance de phase et de retard |
| `mute.wav` | Niveau sonore de référence lors de la lecture silencieuse |
| `human_voice_1_48k_2chan.wav` | Une source de parole pour les essais fonctionnels |
| `human_voice_2_48k_2chan.wav` | L'autre source de parole pour les essais fonctionnels |

Ce sont les noms de fichiers spécifiés par la source. Le PDF ne comprend pas les fichiers WAV. Obtenir les fichiers par le biais du SDK ou du canal de support approprié et vérifier leur format avant de tester; les noms ne sont pas des liens de téléchargement.

## 2. Essais de haut-parleur: protéger le chemin de capture {#2-loudspeaker-tests-protect-the-capture-path}

Sautez les tests d'enceinte si le produit n'a pas de fonction de lecture.

### 2.1 Puissance maximale et coupure {#21-maximum-power-and-clipping}

À la puissance maximale de l'enceinte, les données du microphone doivent rester non enclenchées et la pression acoustique mesurée au microphone ne doit pas dépasser **90 dB**.

1. Définissez le volume à **100%**, jouez à `swp_48k_16b.wav` et enregistrez l'enregistrement du microphone.
2. Inspectez la forme d'onde de balayage dans Audition et vérifiez chaque région de fréquence pour le clipping.
3. À 100% de volume, jouer `white_noise.wav` et confirmer que la pression sonore au microphone ne dépasse pas 90 dB.
4. Si le clippage se produit, identifiez le niveau auquel il commence et réduisez la puissance des haut-parleurs jusqu'à ce que la forme d'onde soit propre. Réduire également la puissance et répéter l'essai si la pression dépasse 90 dB.

[![Figure 1: forme d'onde coupée (gauche) et forme d'onde normale (droite)](/assets/microphone-array-test/figure-01.webp)](/assets/microphone-array-test/figure-01.webp)

*Figure 1: forme d'onde clippée (gauche) et forme normale d'onde (droite)*

Une seule fréquence ou un contrôle d'écoute peut manquer une surcharge dépendante de la fréquence. L'illustration de balayage montre comment l'amplitude enregistrée change avec le niveau de stimulus.

[![Figure 2: Signalisations de balayage à différents niveaux](/assets/microphone-array-test/figure-02.webp)](/assets/microphone-array-test/figure-02.webp)

*Figure 2 : signaux de balayage à différents niveaux*

### 2.2 Déformation harmonique totale du haut-parleur {#22-loudspeaker-total-harmonic-distortion}

La source spécifie ces exigences de THD au volume maximal de lecture:

| Fréquence d'essai | Exigences relatives au THD |
| --- | --- |
| 100 Hz | Moins de 10% |
| 200 Hz | Moins de 6 % |
| 350 Hz et plus | Moins de 5% |

Si la distorsion de basse fréquence dépasse 10 %, la source suggère d'envisager un filtre pour éliminer le composant de basse fréquence. Revérifier la réponse de fréquence et la qualité de la parole après ajustement, plutôt que de juger le changement uniquement par le numéro THD.

Calculer le THD à partir des amplitudes RMS des fondamentaux et des harmoniques:

```text
THD = sqrt(Σ(i=2…m) (Gi / G1)²)
THD(%) = THD × 100%
```

G1 est l'amplitude fondamentale du RMS, Gi est l'amplitude du RMS de l'harmonique i et m est l'harmonique le plus élevé inclus. Dans une chambre semi-anéchoïque ou entièrement anéchoïque, faites le balayage dans l'enceinte de l'appareil et enregistrez-le avec un microphone externe. Extraire les niveaux fondamentaux et harmoniques à chaque fréquence et calculer le THD. Si le résultat échoue, ajustez l'enceinte ou l'EQ et répétez.

Sans équipement professionnel, l'Audition peut fournir une estimation approximative des harmoniques fondamentales et des premières. L'exemple source suppose un fondamental de **−30 dB**, une seconde harmonique de **−64 dB**, et une troisième harmonique de **−46 dB**, ignorant les harmoniques restantes:

```text
THD = sqrt(10^((-64 − (-30))/10) + 10^((-46 − (-30))/10))
    = sqrt(10^-3.4 + 10^-1.6)
    ≈ 0.16 ≈ 16%
```

C'est un exemple de calcul, pas un résultat de passage. Répéter à plusieurs fréquences et connecter les valeurs pour obtenir une courbe de THD et identifier les bandes gênantes.

[![Figure 3: Analyse harmonique et spectre d'un balayage](/assets/microphone-array-test/figure-03.webp)](/assets/microphone-array-test/figure-03.webp)

*Figure 3: analyse harmonique et spectre d'un balayage*

### 2.3 Plancher de bruit de référence pour la lecture {#23-playback-reference-noise-floor}

La référence de lecture est le signal fourni pour l'annulation d'écho. Vérifiez séparément les deux états d'exploitation:

- Jouez à `mute.wav`, enregistrez le canal de référence et confirmez un plancher sonore en dessous **−65 dBFS**.
- Arrêtez la lecture, enregistrez à nouveau le canal de référence et confirmez un plancher sonore en dessous **−65 dBFS**.

Garder des résultats séparés évite le bruit manquant qui n'apparaît que lorsque le chemin de lecture est actif.

## 3. Tests de base du microphone : clippage, SNR et scellement {#3-basic-microphone-tests-clipping-snr-and-sealing}

### 3.1 Sources sonores internes et externes {#31-internal-and-external-sound-sources}

Avec l'enceinte interne au volume maximal, le balayage ne doit pas produire de coupures de microphone et la pression sonore au microphone ne doit pas dépasser 90 dB. Positionner ensuite un haut-parleur externe **1 m** du tableau. À une pression de position du microphone mesurée ne dépassant pas 90 dB, vérifier que son enregistrement reste également non embrayé.

Tester les deux chemins : une source interne et externe peut exciter l'enceinte et capturer la chaîne différemment.

### 3.2 Rapport signal-bruit à bande complète {#32-full-band-signal-to-noise-ratio}

Cet essai évalue les conditions de capture du système assemblé. Son résultat ne doit pas être directement assimilé à la fiche de données SNR d'un composant micro.

1. Dans une chambre semi-anéchoïque ou entièrement anéchoïque, jouer le bruit blanc à travers le haut-parleur haute fidélité.
2. Régler la pression acoustique de position du microphone à **63 dBA**et enregistrer**10 s**.
3. Arrêtez la source et enregistrez une autre **10 s**.
4. Comparer les énergies du segment actif et silencieux en Audition pour déterminer la bande complète SNR. La source nécessite une valeur **ci-dessus 20 dB**.

[![Figure 4: Analyse SNR des segments actifs et silencieux](/assets/microphone-array-test/figure-04.webp)](/assets/microphone-array-test/figure-04.webp)

*Figure 4: Analyse SNR des segments actifs et silencieux*

### 3.3 Joints acoustiques et atténuation {#33-acoustic-sealing-and-attenuation}

Ce test mesure la forte chute du signal reçu lorsque le port du microphone est bloqué, aidant à évaluer l'étanchéité acoustique.

1. Positionner l'enceinte externe **1 m** du microphone et jouer du bruit blanc.
2. Réglez la pression acoustique au microphone à environ **80 dB**.
3. Continuez à lire et bloquez chaque port MIC à son tour avec du matériau adhésif noir ou de caoutchouc, pour environ **10 s** par port.
4. Comparer les niveaux enregistrés de RMS avant et après le blocage. La source nécessite **au moins 15 dB** d'isolement.

Identifier chaque port et son canal d'enregistrement. Bloquer l'ensemble de l'enceinte et enregistrer un résultat global ne remplace pas la vérification par microphone.

[![Figure 5: Essai d'étanchéité avec des ports micro bloqués à leur tour](/assets/microphone-array-test/figure-05.webp)](/assets/microphone-array-test/figure-05.webp)

*Figure 5: essai d'étanchéité avec des ports micro bloqués à leur tour*

## 4. Constance de l'array : amplitude, retard et ordre du canal {#4-array-consistency-amplitude-delay-and-channel-order}

### 4.1 Amplitude et réponse en fréquence {#41-amplitude-and-frequency-response}

Les microphones recevant le même signal devraient produire des amplitudes approximativement égales. Jouez `swp_48k_16b.wav` au volume **100%** et comparez tous les canaux MIC simultanément. La figure 6 est un exemple défaillant de consistance d'amplitude.

[![Figure 6: Exemple de cohérence d'amplitude défaillant](/assets/microphone-array-test/figure-06.webp)](/assets/microphone-array-test/figure-06.webp)

*Figure 6: exemple de cohérence d'amplitude défaillante*

Si des bandes de fréquences particulières diffèrent, mesurer la réponse de chaque microphone. La source exige des différences entre les microphones pour rester dans **±1 dB**. Il s'agit d'une exigence de cohérence des canaux; la courbe d'exemple ci-dessous n'est pas une réponse cible complète pour chaque produit.

[![Figure 7: exemple de réponse à la fréquence du microphone](/assets/microphone-array-test/figure-07.webp)](/assets/microphone-array-test/figure-07.webp)

*Figure 7: exemple de réponse à la fréquence du microphone*

### 4.2 Cohérence de la phase et du délai {#42-phase-and-delay-consistency}

Différents angles d'arrivée peuvent produire différents retards entre les microphones. Une fois les positions source et tableau fixes, ces retards devraient rester stables.

La source utilise un tableau linéaire à deux micros avec un espacement **3,5 cm**. Les angles sont référencés à l'axe du tableau:

| Direction de l'arrivée | Écart de temps prévu | Retard à 48 kHz |
| --- | --- | --- |
| 90°, face au centre de la chaîne | Environ 0 ms | Environ 0 échantillons |
| 0°, arrivant d'un côté | Environ 0.103 ms | Environ 5 échantillons |

Placez la source **1 m**loin, d'abord face au centre puis du côté. Jouer une onde sinusoïdale**1 kHz**et calculer les retards intercanaux. La figure 8 illustre comment lire un délai de la forme d'onde; ses intervalles d'échantillonnage marqués**4** sont illustratifs et ne remplacent pas les valeurs géométriques du tableau.

[![Figure 8: consistance de la phase et retard de la forme d'onde](/assets/microphone-array-test/figure-08.webp)](/assets/microphone-array-test/figure-08.webp)

*Figure 8: consistance de la phase et retard de la forme d'onde*

### 4.3 Ordre des canaux {#43-channel-order}

Pour une séquence de gauche à droite MIC 1, 2, 3, 4 et des références de lecture 5, 6, la source permet l'ordre de MIC vers l'avant ou vers l'arrière, avec le groupe de référence avant ou après celui-ci:

```text
[MIC1, MIC2, MIC3, MIC4, REF5, REF6]
[MIC4, MIC3, MIC2, MIC1, REF5, REF6]
[REF5, REF6, MIC1, MIC2, MIC3, MIC4]
[REF5, REF6, MIC4, MIC3, MIC2, MIC1]
```

Choisissez et documentez une disposition et correspondez à la configuration de l'algorithme. Le simple comptage de six canaux est insuffisant : distinguer les microphones des références de lecture et préserver la séquence physique du microphone.

[![Figure 9 : lecture-référence et ordre des canaux MIC](/assets/microphone-array-test/figure-09.png)](/assets/microphone-array-test/figure-09.png)

*Figure 9 : lecture-référence et ordre des canaux MIC*

## 5. Tests fonctionnels : pick-up, localisation, mot de réveil et états de conversation {#5-functional-tests-pickup-localization-wake-word-and-talk-states}

Démarrer les tests d'algorithme après les vérifications du microphone et de l'enceinte. Utilisez `human_voice_1_48k_2chan.wav` et `human_voice_2_48k_2chan.wav` : l'enceinte externe représente la parole proche de la fin, tandis que l'enceinte de l'appareil représente le participant distant.

### 5.1 Plage de ramassage et AGC {#51-pickup-range-and-agc}

Ce test établit la région de collecte utile et les paramètres de contrôle automatique de gain. Jouer la parole ou le stimulus approprié de mot-sake à travers l'enceinte externe. Aux distances, niveaux et angles spécifiés pour le produit, enregistrer le signal et vérifier que le traitement fournit le gain de la parole prévu.

Les exigences du produit définissent ces positions et niveaux; la source ne prescrit pas de distance de collecte universelle. Si la parole est supprimée ou n'est pas correctement amplifiée dans la région spécifiée, ajuster `agc` en fonction de la documentation de l'algorithme correspondant. Fournir des enregistrements bruts lors de la demande d'aide Rockchip.

### 5.2 Direction d'arrivée {#52-direction-of-arrival}

Si le produit nécessite une localisation, effectuer ce test en même temps que le pick-up. Jouer la parole ou un stimulus de mot de sillage à la distance, au niveau et à l'angle requis, et comparer la direction rapportée avec la position réelle.

Pour des directions nettement incorrectes, vérifiez d'abord les dimensions du microphone, l'espacement, l'assemblage et la cartographie des canaux. Si la direction est généralement correcte mais que la précision est insuffisante, accordez `DOA` à l'aide de la documentation pertinente. La source limite ce test aux configurations avec au moins deux microphones**. Conserver les données brutes pour le support.

### 5.3 Reconnaissance des mots-clés {#53-wake-word-recognition}

Si la fonctionnalité de mot-symbole est nécessaire, l'enceinte externe joue le mot-symbole et l'enceinte externe deux joue l'interférence. Reconnaissance des essais aux distances, niveaux et angles spécifiés par le produit. Ne placez pas les deux sources externes à la même azimut : cela saperait la discrimination spatiale évaluée.

L'implémentation du mot de départ de la source n'a aucun paramètre à régler par cette procédure; fournir des échantillons de défaillance brute à Rockchip. Cette déclaration décrit cette mise en œuvre, pas tous les mots-symboles SDK.

### 5.4 Un seul et deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux deux fois deux fois deux fois deux fois deux deux deux deux fois deux fois deux fois deux fois deux deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux deux fois deux deux deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux fois deux {#54-single-talk-and-double-talk}

Après les essais de ramassage, exécutez ces trois étapes dans l'ordre suivant dans une séance d'essai :

| Étape | Haut-parleur externe | Haut-parleur de périphérique | Quoi inspecter |
| --- | --- | --- | --- |
| Témoignage en un seul bout | Un discours pur | Silencieux; enregistrement de l'appareil uniquement | Rétention et gain de la parole presque final |
| Témoignage unique lointain | Silencieux | Le discours pur deux | Suppression de l'écho de lecture |
| Double-parler | Discours un | Discours deux simultanément | Discours presque final retenu pendant la suppression de l'écho |

La source priorise l'annulation d'échos à un seul langage, puis conserve autant de discours à deux langages que possible. -L'annulation d'échos à un seul langage se réfère à l'écho de lecture lointain, sans supprimer le discours proche du langage. Si la parole double-parle est supprimée ou que le gain est insuffisant dans la région de collecte requise, ajuster `aes` en utilisant la documentation de l'accompagnement et enregistrer des enregistrements bruts pour le diagnostic.

## 6. Liste de contrôle réutilisable pour l'acceptation des 12 éléments {#6-reusable-12-item-acceptance-checklist}

Le tableau conserve les 12 éléments et champs de stimulation de la source. Laisser les résultats vides jusqu'à l'essai et enregistrer PASS/FAIL. Un exemple d'illustration ou un test non effectué n'est pas un succès.

| Élément d ' essai | Test audio | PASS/FAIL de résultat |
| --- | --- | --- |
| Essai de puissance | `swp_48k_16b.wav` `white_noise.wav` |  |
| Haut-parleur THAD | `swp_48k_16b.wav` |  |
| Clippage de canal MIC | `swp_48k_16b.wav` |  |
| Rapport signal-bruit | `white_noise.wav` |  |
| Joints acoustiques | `white_noise.wav` |  |
| Constance d'amplitude | `swp_48k_16b.wav` |  |
| Cohérence de la phase | `Sine1k_48k_16b.wav` |  |
| Commande de canaux de microphone |  |  |
| MIC/canal de référence offset DC |  |  |
| Plancher de bruit de référence de lecture |  |  |
| Interactions à fréquence fixe |  |  |
| Vibrations/résonance/bruit anormal de montage |  |  |

La source énumère les vibrations, la résonance et le bruit anormaux sans limites numériques. Définir les critères d'acceptation dans le plan d'essai du projet. La ligne de bruit de référence de lecture originale a un champ de stimulus vide; exécutez-la en utilisant les états de lecture silencieuse et de lecture stoppée dans la section 2.3.

Enregistrez également les conditions, les mesures par canal, l'enregistrement des noms de fichiers, les symptômes d'échec, les changements et les résultats de retest. Le `需求模板语音算法rk3xxx_xx客户.xlsx` référencé n'est pas inclus dans ce PDF; le tableau modifiable ci-dessus fournit un point de départ pour vos propres enregistrements.

## 7. Appliquer le flux de travail à un projet ArmSoM {#7-applying-the-workflow-to-an-armsom-project}

ArmSoM P2 Pro utilise RK3308B-S. Sa documentation énumère les connexions MIC et PDM/I2S sur l'en-tête 40 broches, ce qui en fait une plateforme de référence pour les projets de capture. Vérifiez les [définitions officielles de broches](https://docs.armsom.org/armsom-p2pro), les exigences électriques et la configuration de capture avant de connecter un tableau.

Organiser le développement en trois étapes : vérifier l'enregistrement et la cartographie des canaux sur la carte filaire; adapter le tableau et l'enceinte et tester l'étanchéité, la réponse et le bruit mécanique; ajouter ensuite l'enceinte et le traitement pour les contrôles de canal de référence, AEC, AGC, localisation et double-parleur. Répéter les essais touchés après avoir changé de microphone, d'amplification, de boîtier ou de gain. Il s'agit d'une recommandation de mise en oeuvre, et non d'une allégation selon laquelle le conseil a dépassé ces limites d'acceptation.

Ressources de produits et lectures complémentaires:

- [Interaction vocale P2 Pro et audio réseau](/fr/articles/p2pro-voice-audio-applications/)
- [Conception du matériel audio et de la mise en réseau de microphones RK3308](/fr/articles/rk3308-audio-array-hardware-design/)
- [Rockchip VQE: modules, interfaces et paramètres](/fr/articles/178-rockchip-audio-vqe/)
- [Développement de module Android 3A](/fr/articles/231-rockchip-android-3a-module/)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)

La source fait également référence à `Rockchip_Developer_Guide_Audio_Algorithm_Effect_Tuning_CN.pdf` et `Rockchip_Developer_Guide_Audio_Algorithm_VQE_Introduction_CN.pdf` pour les détails des paramètres. Correspondez à ces instructions aux interfaces et à la version réelles du SDK. Ce guide établit ce qu'il faut mesurer, comment le mesurer et comment consigner le résultat.

- [Alignement audio ArmSoM : étalonnage de gain, boucle de retour et Rockit VQE](/fr/articles/rockchip-audio-algorithm-effect-tuning/)
