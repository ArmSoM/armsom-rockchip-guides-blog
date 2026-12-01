---
title: RKNN2 SDK V2.5.0 · Déploiement de modèle chiffré
description: RKNN2 SDK V2.5.0 · Déploiement de modèles chiffrés · Série complète de guides de développement
excerpt: Déploiement de modèle chiffré
translation_key: rknn-v250-sdk-guide-encryption
slug: rknn-v250-sdk-guide-encryption
lang: fr
date: '2026-10-29'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products: []
tags:
- RKNN
- Boîte à outils2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence plate-forme : cet article suit le guide de développement de Rockchip RKNN2 SDK V2.5.0, incluant seulement les combinaisons SoCs, Linux/Android Runtime et Toolkit indiquées par la source. Les fonctionnalités s'appliquent dans les conditions de puce, SDK, pilote et noyau dans chaque section, pas automatiquement à chaque carte ArmSoM. Vérifiez les versions BSP, NPU, Runtime et modèle avant le déploiement. Aucune validation matérielle ArmSoM n'a été effectuée; les journaux, les figures de performance et les exemples appartiennent à la source.

Sources et correction: le chinois suit le chinois V2.5.0 (182 pages); l'anglais, le russe et l'allemand suivent le français V2.5.0 (208 pages). Les informations techniques propres à une source sont conservées; le contenu de la version antérieure n'est pas présenté comme un fait nouveau. Les chiffres chinois proviennent du PDF chinois; les chiffres EN/RU/DE proviennent du PDF anglais, y compris les diagrammes de flux vectoriels extraits séparément. Les numéros de section et d'équation originaux demeurent. Certaines références croisées de sources utilisent encore des numéros de chapitres anciens; les exemples de capacité en forme dynamique contiennent -1224+140=264, TP_NORM les états de support conflit, et des noms tels que init()/rknn.val_perf() diffèrent des descriptions ultérieures de l'API. Ces problèmes de source sont conservés et doivent être vérifiés par rapport aux en-têtes/références API réels de V2.5.0 SDK avant l'exécution. Le code et les paramètres restent; les emballages PDF et les continuations de table sont réparés.

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

**RKNN2 SDK V2.5.0 · 18/22**

[1. Pile logicielle et concepts fondamentaux](/fr/articles/rknn-v250-sdk-guide-overview/)

[2. Environnement, versions et connexion à la carte](/fr/articles/rknn-v250-sdk-guide-environment/)

[3. Flux de développement et choix des interfaces](/fr/articles/rknn-v250-sdk-guide-workflow/)

[4. Conversion des modèles et édition ONNX](/fr/articles/rknn-v250-sdk-guide-conversion/)

[5. Quantification, quantification hybride et QAT](/fr/articles/rknn-v250-sdk-guide-quantization/)

[6. Évaluation de l’inférence, de la précision, des performances et de la mémoire](/fr/articles/rknn-v250-sdk-guide-evaluation/)

[7. Cycle de vie du runtime, dispositions des données et mémoire](/fr/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. Interfaces zéro copie et contraintes d’entrée-sortie](/fr/articles/rknn-v250-sdk-guide-zero-copy/)

[9. Déploiement avec l’API C et génération de code](/fr/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Déploiement Python avec Toolkit Lite2](/fr/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. API Matmul et dispositions des matrices](/fr/articles/rknn-v250-sdk-guide-matmul/)

[12. Configuration multicœur du NPU et performances](/fr/articles/rknn-v250-sdk-guide-multicore/)

[13. Modèles à formes dynamiques et déploiement](/fr/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. Inférence multibatch](/fr/articles/rknn-v250-sdk-guide-multi-batch/)

[15. SRAM du NPU RK3588/RK3576](/fr/articles/rknn-v250-sdk-guide-sram/)

[16. Cohérence du cache et inférence creuse](/fr/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. Opérateurs personnalisés : Python et API C](/fr/articles/rknn-v250-sdk-guide-custom-operators/)

**Déploiement de modèle chiffré**

[19. Diagnostic des problèmes de précision](/fr/articles/rknn-v250-sdk-guide-accuracy/)

[20. Analyse des performances et optimisation du réseau](/fr/articles/rknn-v250-sdk-guide-performance/)

[21. Analyse, partage et réutilisation de la mémoire](/fr/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ, traitement des erreurs et références](/fr/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.2.2 Déploiement du chiffrement du modèle {#422-model-encryption-deployment}

Le SDK RKNN prend en charge le chiffrement hors ligne des modèles RKNN et le décryptage à l'exécution.

Le chiffrement des modèles n'est qu'une partie de la protection des modèles et ne peut éliminer complètement le risque de fissuration; il est conseillé aux utilisateurs d'éviter autant que possible l'accès direct de tiers à leurs modèles et de renforcer la protection globale au niveau du système.

Note: Le système rknn.export_encrypted_rknn_model() / crypt_level est toujours compatible mais n'est plus recommandé. Veuillez utiliser le schéma de chiffrement hybride décrit dans cette section.

Ce schéma adopte une architecture de chiffrement hybride:

AES-256-CTR: chiffrement symétrique, utilisé pour chiffrer le corps du modèle (haute performance, supporte le déchiffrement à accès aléatoire), seulement 256bit

RSA-OAEP: chiffrement asymétrique, utilisé pour protéger la clé AES (distribution de clé sécurisée)

Système clé :

| Clé | Tapez | Propriétaire | Objectif |
| --- | --- | --- | --- |
| Clé utilisateur | AES-256 clé symétrique | Produit par l'utilisateur | Chiffrer/décrypter le corps du modèle |
| Paire de clés RK | Paire de touches asymétriques RSA-2048 | Préinstallé par RK | La clé publique crypte la clé utilisateur; la clé privée intégrée dans la puce crypte la clé utilisateur |

Format de fichier chiffré & #160;:

| Décalage | Longueur | Contenu |
| --- | --- | --- |
| 0 – 63 | 64 octets | En-tête de fichier RKNN (en texte clair), avec l'indicateur de chiffrement RKCE écrit en offset 24–47 |
| 64+ | corps | AES-256-CTR corps de modèle chiffré |

Le fichier d'enveloppe de clé ( user_key_iv.enc ) a l'en-tête de format RKKE (16 octets) + RSA- OAEP(AES key - - AES IV) .

#### 4.2.2.1 ENCRYPTION SUR PC/SERVEUR {#4221-encryption-on-pcserver}

Pour le script de conversion, exemples et clé publique RK, référez-vous à l'exemple de chiffrement du projet rknpu2 : rknpu2/exemples/rknn_encrypt_demo .

Utilisez rknn_model_encrypt.py pour chiffrer un modèle .rknn converti :

```text
python3 rknn_model_encrypt.py --model model.rknn \
                                --rk-pubkey rk_public_key.pem \
                                [--output-dir ./encrypted] \
                                [--aes-bits 256]
```

Fichiers de sortie & #160;:

| Fichier | Descriptif |
| --- | --- |
| model.rknn | Modèle chiffré (en-tête RKNN en-tête + indicateur RKCE + chiffre AES-CTR) |
| model_key.bi n | L'enveloppe de clé cryptée RSA-OAEP (avec en-tête RKKE), déployée à côté du modèle |

Clé publique: rk_public_key.pem est fourni par Rockchip. Une fois la clé utilisateur cryptée par la clé publique RK, seule la clé privée RSA intégrée dans la puce peut la déchiffrer.

#### 4.2.2.2 PRESCRIPTIONS DES MODÈLES ENCRYPTÉS À OFFRE {#4222-loading-encrypted-models-on-board}

Au moment de l'exécution, l'enveloppe de la clé est passée par rknn_init_extend.user_key , et rknn_init() effectue le décryptage en interne. Le flux d'inférence subséquent est identique à celui d'un modèle en texte simple. Un modèle chiffré peut être chargé soit à partir d'un chemin de fichier (taille définie à 0), soit comme tampon mémoire.

```text
#include "rknn_api.h"

/* 1. Load the key envelope into memory */
size_t key_env_size = 0;
void* key_env = load_file("model_key.bin", &key_env_size);
if (!key_env) {
    printf("load key envelope failed!\n");
    return -1;
}

/* 2. Pass the key envelope via rknn_init_extend.user_key */
rknn_init_extend init_ext;
rknn_decrypt_key_mem key_mem;
memset(&init_ext, 0, sizeof(rknn_init_extend));
key_mem.key_data = key_env;
key_mem.key_size = (uint32_t)key_env_size;
init_ext.user_key = &key_mem;

/* 3. rknn_init decrypts internally; subsequent usage is the same as a plaintext
model */
rknn_context ctx = 0;
int ret = rknn_init(&ctx, (void*)"model.rknn", 0, 0, &init_ext);
if (ret < 0) {
    if (ret == RKNN_ERR_KEY_INVALID)
        printf("key envelope invalid / RSA unwrap failed\n");
    else if (ret == RKNN_ERR_DECRYPT_FAILED)
        printf("AES-CTR model body decryption failed\n");
    else if (ret == RKNN_ERR_SOC_BIND_FAILED)
        printf("current SoC is not in the bound platform list\n");
    memset(key_env, 0, key_env_size);
    free(key_env);
    return -1;
}

/* 4. The user-side key memory can be released after rknn_init returns */
memset(key_env, 0, key_env_size);
free(key_env);

/* 5. Proceed with the normal inference flow: rknn_query / rknn_inputs_set /
rknn_run / ... */
```

Propriété de la mémoire : La structure rknn_decrypt_key_mem et le tampon pointé par key_data sont la propriété de l'appelant. L'exécution copie l'enveloppe de la clé à l'intérieur de rknn_init() , de sorte que l'appelant peut la publier après le retour de rknn_init(). Il est recommandé de zéro la mémoire clé (memset à 0) avant de la libérer pour réduire le risque de fuite de clé.

Plateformes prises en charge: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B/RV1106/RV1103B

#### 4.2.2.3 COMPATIBILITÉ DES MODÈLES ENCRYPTÉS AVEC ALLOCATION/REUSE DE MÉMOIRE EXTERNE {#4223-compatibility-of-encrypted-models-with-external-memory-allocationreuse}

Lors de l'initialisation du contexte, les modèles chiffrés ne sont compatibles qu'avec la réutilisation de la mémoire interne (allocation externe de la mémoire interne) : initialisez avec le drapeau RKNN_FLAG_INTERNAL_ALLOC_OUTSIDE et définissez la mémoire interne par rknn_set_internal_mem() . Plusieurs modèles peuvent réutiliser le même bloc de mémoire interne. Pour plus de détails, voir la section Réutilisation de la mémoire interne du chapitre 5.3.3.

Les modèles chiffrés ne sont pas compatibles avec les caractéristiques suivantes:

Partage du poids : l'initialisation avec le drapeau RKNN_FLAG_SHARE_WEIGHT_MEM n'est pas prise en charge.

Répartition externe des poids : la mise en place de la mémoire de poids externe par rknn_set_weight_mem() n'est pas prise en charge.

Réutilisation du contexte : la réutilisation des contextes par l'interface rknn_dup_context() n'est pas prise en charge.

{% endraw %}
