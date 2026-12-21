---
title: 'Attestation d''identification du périphérique Android Rockchip : programmation de production et vérification'
description: 'Attestation d''identification de périphérique Android Rockchip: programmation et vérification de production — Android / Rockchip'
excerpt: 'Attestation d''identification de périphérique Android Rockchip: programmation et vérification de production — Android / Rockchip'
translation_key: 264-rockchip-device-id-attestation
slug: 264-rockchip-device-id-attestation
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

Référence de la plateforme pour les développeurs ArmSoM. Source: RK-YH-YF-780 V1.0.0. Faites correspondre le SoC, Android SDK/BSP, la configuration du noyau et les outils de fournisseur à votre carte avant l'utilisation; la source n'établit pas de support pour une carte ArmSoM spécifique ou la libération du noyau. Aucune validation matérielle ArmSoM n'a été effectuée. Les exemples et les captures d'écran proviennent de la source, et non des résultats des tests ArmSoM.

## Portée de la source {#source-scope}

V1.0.0 couvre RK3399, RK3326, RK3562, RK3568, RK3588 et RK3576 sous Android 14 ou une version ultérieure. Les outils SDK, TEE et de production doivent soutenir la procédure. Seul le PDF source chinois est disponible; ses trois chiffres originaux sont utilisés dans toutes les langues.

## 1 Aperçu général {#1-overview}

L'attestation d'identité permet à un appareil de prouver des identifiants matériels tels que son numéro de série ou IMEI. La preuve de l'identité de l'appareil rend les cas d'utilisation comme la fourniture à distance à zéro toucher plus sécurisée : la partie distante peut établir qu'elle parle à l'appareil prévu plutôt qu'à un imitateur.

Avant l'expédition, une copie des identifiants matériels est créée et n'est accessible qu'à l'environnement d'exécution fiable (TEE). Un utilisateur peut débloquer le chargeur de démarrage et modifier le logiciel système et les identifiants signalés par le cadre Android, mais ne peut pas manipuler la copie tenue TEE de cette manière. L'attestation prouve donc les identifiants matériels originaux et empêche l'identité d'être imitée. Ce guide décrit la programmation, la vérification et les précautions connexes.

## 2 Programmation et vérification {#2-programming-and-verification}

### 2.1 Identifiants matériels {#21-hardware-identifiers}

Les identifiants pris en charge sont:

1. Marque: `Build.BRAND`
2. Nom du périphérique : `Build.DEVICE`
3. Nom du produit: `Build.PRODUCT`
4. Fabricant: `Build.MANUFACTURER`
5. Modèle: `Build.MODEL`
6. Numéro de série
7. IMEI de chaque radio
8. MOYENNE de chaque radio

Tous les appareils Android ont les six premiers identifiants, qui sont nécessaires pour cette fonctionnalité. Les appareils équipés de radios cellulaires intégrées doivent également appuyer l'attestation de leur IMEI ou MEID. Chaque propriété est limitée à **32 octets**; observez cette limite lors de la configuration des propriétés du produit et de la fourniture des informations d'application GMS.

### 2.2 Séquence de programmation {#22-programming-sequence}

![Clavier typique et séquence de configuration de l'attestation d'identité](/assets/localized/figures/en/68a2679e5f62b51854c1.webp)

*Clavier classique et séquence de configuration de l'attestation d'identité — source chinoise PDF; figure originale, p. 4.*

Le numéro de série écrit avec `RKDevInfoWriteTool` et le numéro de série configuré dans l'attestation d'identité doivent être identiques sur le même périphérique. Les clients peuvent personnaliser les outils en utilisant les interfaces Rockchip correspondantes. La figure suivante est une séquence de programmation de référence.

![Séquence de programmation de production de référence](/assets/localized/figures/en/ac76666c3fd4425683dc.webp)

*Séquence de programmation de production de référence — source chinoise PDF; figure originale, p. 5.*

Dépendances:

- Générer un RKP CSR nécessite la propriété de numéro de série de l'appareil; programmez d'abord le numéro de série.
- Le service de génération RKP RSE fonctionne seulement après Android a commencé normalement.

La génération RKP CSR est déclenchée lorsque le numéro de série de stockage passe de vide à une valeur écrite, ou lorsque le numéro de série stocké diffère de celui utilisé pour le précédent CSR.

#### 2.2.1 Écrire une attestation d'identité {#221-write-id-attestation}

Utilisez `RKDevInfoTool-for-IDATTE-V1.0.0` ou `rk_vendor_storage`.

![Boîte de dialogue d'attestation d'identification d'outil RKDevInfo](/assets/localized/figures/en/4cc10f35d2cb1c59bbe7.webp)

* Boîte de dialogue d'attestation d'identité d'outil RKDevInfo — PDF source chinois; figure originale, p. 6.*

L'exemple de ligne de commande est ci-dessous. Consultez `vendorstorage-tutorial` pour l'utilisation des outils. **Toutes les propriétés d'attestation d'identité doivent être écrites ensemble en une seule opération; elles ne peuvent pas être écrites séparément sur plusieurs opérations.**

```text
rk_vendor_storage.exe -w -i 21 -v "rockchip;rk3562_tgo;rk3562_tgo;rockchip;rk3562_tgo;rk83991906;;;"
```

#### 2.2.2 Vérifier l'attestation d'identité {#222-verify-id-attestation}

Deux méthodes de vérification sont décrites. D'abord, inspecter le journal de série :

```text
write_id_attestation_to_secure_storage size=288
write id attestation : ret=0
```

Deuxièmement, exécutez le test VTS:

```sh
data/local/tmp/VtsAidlKeyMintTargetTest --gtest_filter=PerInstance/AttestKeyTest.EcdsaAttestationID/0_android_hardware_security_keymint_IKeyMintDevice_default
```

Construisez `VtsAidlKeyMintTargetTest` en exécutant `mm` dans le répertoire source `hardware/interfaces/security/keymint/aidl/vts/functional`. La source écrit le chemin exécutable sans un `/` de tête; cette transcription conserve ce chemin et rejoint la ligne PDF enveloppe dans l'option et le nom du test. Vérifier l'emplacement réel de la cible.

Pour éviter toute modification de l'utilisateur, l'attestation d'identification ne peut être modifiée après l'écriture. Un écriture répétée produit ce message de journal original:

```text
id attestation already exsit,you cannot update it!
```

Si un changement est nécessaire, la source donne des instructions à l'aide de l'outil clignotant du firmware **Erassez l'opération All** avant d'écrire à nouveau. C'est une effacement destructive, pas une mise à jour de propriété ordinaire.

## 3 Annexe {#3-appendix}

L'annexe originale ne contient que les éléments vides `1.` et `2.`; aucune référence ni aucun contenu technique ne les suivent. Rien n'a été reconstruit ou inventé.

Documentation officielle connexe: [ArmSoM](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

{% endraw %}
