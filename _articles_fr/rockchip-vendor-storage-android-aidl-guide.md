---
title: 'Rockchip VendorStorage: Android AIDL, données de persistance et de fabrication'
description: Distinguer le stockage persistant, les copies RAM GKI et les caches AIDL; vérifier l'intégration de service, les identifiants clients, les longueurs de réponse et l'acceptation du cycle de puissance.
excerpt: Distinguer le stockage persistant, les copies RAM GKI et les caches AIDL; vérifier l'intégration de service, les identifiants clients, les longueurs de réponse et l'acceptation du cycle de puissance.
translation_key: rockchip-vendor-storage-android-aidl-guide
slug: rockchip-vendor-storage-android-aidl-guide
lang: fr
date: '2026-11-17'
author: ArmSoM
category: android
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- FournisseurStorage
- Android
- AIDL
- GKI
- BSP
- ArmSoM
content_type: platform-reference
evidence_label: Référence de la plateforme
image: /assets/engineering-guides-20261117/vendor-storage-en.webp
social_image: /assets/engineering-guides-20261117/vendor-storage-en.webp
social_image_alt: 'VendeurStorage: identifiez le chemin de données'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**VendorStorage convient aux petits enregistrements d'identité, de calibrage et de fabrication, mais un appel API réussi ne prouve pas nécessairement la persistance.** D'abord distinguer l'accès réel au média, une copie RAM GKI et le cache de fichier d'un service Android.

Ce guide ArmSoM réorganise l'exemple fourni par Android 16 AIDL V2. Une implémentation SDK correspondante de ce service plus récent n'a pas été obtenue et compilée dans ce travail; ses noms sont des pistes d'intégration à vérifier contre votre branche. Pour les anciennes API, consultez l'article existant [Vendor Storage V1.3](/fr/articles/100-rockchip-vendor-storage-v13/).

![VendeurStorage: identifiez le chemin de données](/assets/engineering-guides-20261117/vendor-storage-en.svg)

## 1. Sélectionnez le chemin de données correct {#1-select-the-correct-data-path}

| Environnement | Point d'entrée typique | Établir d'abord |
| --- | --- | --- |
| U-Boot | `vendor_storage_read()` / `vendor_storage_write()` | Initialisation, mise en page du milieu de démarrage et de la branche |
| Noyau non-GKI | `rk_vendor_read()` / `rk_vendor_write()` | Gestion des moteurs de recherche et des erreurs enregistrés |
| Module RAM GKI | `ram_vendor_storage` | Indique s'il s'agit d'un instantané de démarrage et si les écrits atteignent les médias |
| Espace utilisateur Linux | `/dev/vendor_storage` et ioctl | ABI en noyau, limites de taille et autorisations |
| Service AIDL Android | `IVendorStorage`, `libvendor_storage` | Version, VINTF, support média et SELinux |
| cache de fichiers AIDL | `runWithCached()` | Chemin et cycle de vie du fichier, distincts de VendorStorage NVM |

L'implémentation [Rockchip develop-6.1](https://github.com/rockchip-linux/kernel/blob/develop-6.1/drivers/soc/rockchip/sdmmc_vendor_storage.c) est une référence pour un chemin de noyau plus ancien. Il ne prouve pas l'existence ou le support de médias identiques d'un service Android 16 AIDL.

## 2. Structure et ID : ce n'est pas un système de fichiers {#2-structure-and-ids-this-is-not-a-filesystem}

VendorStorage contient généralement un en-tête, un index d'entrée et des charges utiles. La version, les informations d'intégrité et les copies redondantes aident à sélectionner le contenu valide. La taille de la région, le nombre de créneaux, les décalages et la capacité dépendent des médias et du SDK : ne transférez pas une mise en page eMMC vers UFS, SPI NOR ou NAND, ou des secteurs d'écrasement qui semblent simplement inutilisés.

La succursale fournie décrit **156–256** comme des ID clients. La documentation antérieure ne définit pas toutes les gammes de façon identique. Confirmez les en-têtes cibles et l'accord de fournisseur avant de tenir un tableau d'allocation de projet.

| Données | Règle de conception |
| --- | --- |
| Numéros de série, MAC, calibrage | Utiliser les ID attribués et préserver les données d'usine |
| Configuration personnalisée | Définir les règles de version, de taille, d'ordre octet et d'intégrité du format |
| Chaînes | Spécifier la sémantique du terminateur et l'honneur rendu longueur |
| Enregistrements binaires | Ne pas déduire la taille avec `strlen()` ou imprimer en tant que chaînes |
| Clés ou matériel DRM | Utiliser la conception de sécurité pertinente; le stockage ordinaire du fournisseur n'est pas automatiquement confidentiel ou isolé |

Plan de migration format. Une image plus ancienne doit rejeter ou interpréter en toute sécurité un enregistrement plus récent plutôt que de le lire avec une taille de structure obsolète.

## 3. Vérifiez quatre couches d'intégration de service Android {#3-check-four-layers-of-android-service-integration}

Confirmer la présence de la source, la version de l'interface, l'emballage et l'accessibilité des appareils :

```bash
export SDK_ROOT=/path/to/android-sdk
rg -n 'BOARD_VENDOR_STORAGE_SERVICE|IVendorStorage|runWithCached' \
  "$SDK_ROOT/vendor/rockchip" "$SDK_ROOT/device/rockchip"
rg -n 'vendorstorage-V2-ndk|libvendor_storage|AidlVendorStorageClient' \
  "$SDK_ROOT/vendor/rockchip"
adb shell ls -l /vendor/bin/hw/rockchip.aidl.vendorstorage-service
adb shell service check rockchip.aidl.vendorstorage.IVendorStorage/default
adb shell ls -l /dev/vendor_storage
```

Ce sont des recherches et des requêtes en lecture seule. Un service manquant peut signifier emballage, déclaration VINTF, un nom d'instance différent ou une architecture différente – pas de stockage endommagé. L'exemple fourni utilise ces composants:

| Composante | Exemple de nom | Rôle |
| --- | --- | --- |
| Services | `rockchip.aidl.vendorstorage-service` | Poignées Demandes de binder |
| Décision | `rockchip.aidl.vendorstorage.IVendorStorage/default` | Déclaration de découverte et déclaration VINTF |
| Bibliothèque de référence | `libvendor_storage` | Accès aux médias |
| Interface NDK | `rockchip.aidl.vendorstorage-V2-ndk` | Correspond à la version AIDL gelée |
| Exemple client | `AidlVendorStorageClient` | Inspection du développement |

Le SDK source utilise ce drapeau d'intégration. Cela ne fonctionne que si les règles de construction cible la consomment :

```makefile
BOARD_VENDOR_STORAGE_SERVICE := true
```

Vérifiez init, matrices de compatibilité, SEPolicy et bibliothèques aussi. `disabled` et `oneshot` peuvent être des comportements paresseux et HAL normaux; ne forcez pas la résidence permanente simplement parce que le processus n'est pas toujours visible. Évitez d'emballer des implémentations concurrentes de la même instance.

## 4. Le succès de la bible n'est pas la réponse complète {#4-binder-success-is-not-the-complete-response}

L'interface fournie contient:

```aidl
VendorStorageResponse run(in VendorStorageRequest request);
VendorStorageResponse runWithCached(in VendorStorageRequest request, String cachePath);
```

Les demandes contiennent `id`, `cmd`, `buf` et `buf_size`. L'exemple initialise avec `CMD_INIT` avant de lire ou d'écrire, et possède une sémantique de réponse spécifique à l'opération. Vérifiez chaque calque & #160;:

1. Le service est déclaré et accessible, avec attente limitée et traitement des défaillances.
2. La transaction Binder réussit; un seul mandataire non null est insuffisant.
3. `buf_size` est non négatif et dans la capacité réelle de vecteur et d'appelant.
4. `CMD_READ` retourne l'enregistrement attendu; gérez les lectures courtes explicitement.
5. Les formats de succès `CMD_WRITE` et `CMD_INIT` correspondent à la version cible. L'exemple fourni utilise un octet à valeur zéro; ne présumez pas que le contrat est conclu dans une autre version.

N'utilisez pas `registerCallback()` comme substitut à une réponse synchrone. Interfaces générées par Match, service et client de test plutôt que de copier un `.so` isolé dans toutes les versions.

## 5. Valider un identifiant de client attribué {#5-validate-an-allocated-customer-id}

Voici l'exemple en lecture seule de la source CLI. Inspectez d'abord son utilisation; **lisez l'ID 156 seulement si c'est un dossier de test assigné et non sensible dans votre projet**. Suivez l'aide de votre branche si la syntaxe diffère.

```bash
adb shell AidlVendorStorageClient
adb shell AidlVendorStorageClient r156
```

Pour écrire, utilisez un appareil de test isolé, un ID attribué et l'API supportée par la branche. Enregistrez la valeur précédente, écrivez un enregistrement en version courte, lisez et comparez les octets, redémarrez et lisez, faites du cycle de puissance et lisez, puis restaurez l'original. Consigner les codes de déclaration et les longueurs à chaque étape. Ne jamais utiliser les champs de MAC, série, calibrage ou sécurité d'usine pour écrire.

| Symptôme | Première enquête |
| --- | --- |
| Lisible maintenant, perdu après redémarrage | Sauvegarde de mémoire vive ou cache temporaire |
| Survive au redémarrage chaud, pas à la perte de puissance | Chemin persistant, écriture et comportement médiatique |
| Contenu tronqué | tampon client, capacité d'entrée et longueur sémantique |
| Fonctionne depuis shell, échoue dans l'application | Découverte de service, domaines et journaux de déni de SELinux |
| Changements après OTA | Mise en page, migration ou un écrasement de mise à jour des données de fabrication |

## 6. Cycle de vie de cache, permissions et rancard U-Boot {#6-cache-lifecycle-permissions-and-u-boot-handoff}

Un fichier `runWithCached()` n'acquiert pas la persistance des données de fabrication uniquement en vivant sous `/data`. Définir la réinitialisation en usine, effacer les données utilisateur, l'application réinstaller et l'OTA séparément. Le service doit limiter les chemins de cache; les applications ne doivent pas obtenir un accès arbitraire au fichier système.

N'accordez que le service nécessaire et l'accès aux données au domaine d'affaires, pas l'accès global à l'écriture de shell ou à toutes les applications. Si U-Boot et Android partagent des champs, comparez la mise en page, les ID et l'initialisation des deux côtés:

```bash
rg -n 'vendor_storage_init|vendor_storage_read|vendor_storage_write' u-boot
rg -n 'rk_vendor_read|rk_vendor_write|ram_vendor_storage' kernel*
```

Fournir un registre d'identification, des versions format, des médias pris en charge, une version de service, une politique d'autorisation et des enregistrements de perte de puissance/OTA. Les diagrammes non chargés de la capture d'écran sont remplacés par un diagramme de flux original; la source et les paramètres non disponibles ne sont pas inventés. [Article fourni](https://mp.weixin.qq.com/s/hv_oSAa7SZSpjwOI16nBQw)

## Produits et lectures complémentaires {#products-and-further-reading}

Commencez une évaluation de ArmSoM avec le RK3588 -sur base [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7) ou [ LM7](https://www.armsom.org/lm7) ou RK3576 - basée sur [ CM5](https://www.armsom.org/cm5) et [Sige5](https://www.armsom.org/sige5) . Vérifiez les interfaces et les images disponibles dans le [Sige7](https://docs.armsom.org/armsom-sige7), [CM5](https://docs.armsom.org/armsom-cm5) et [Sige5](https://docs.armsom.org/armsom-sige5) documentation. Ces liens soutiennent la sélection des produits; ils ne certifient pas toutes les combinaisons SDK discutées ici.
