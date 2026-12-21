---
title: 'Audit des magasins de confiance Android CA : eMudhra et le flux de travail de maintenance du firmware ArmSoM'
description: Navigateur séparé, système Android, Conscrypt APEX et les magasins de fiducie d'application, puis plan d'identification de certificat, examen des patchs et régression en OTA.
excerpt: Navigateur séparé, système Android, Conscrypt APEX et les magasins de fiducie d'application, puis plan d'identification de certificat, examen des patchs et régression en OTA.
translation_key: android-ca-trust-store-emudhra-audit
slug: android-ca-trust-store-emudhra-audit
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
- Android
- TLS
- CA
- Sécurité
- ArmSoM
content_type: platform-reference
evidence_label: Référence de la plateforme
image: /assets/engineering-guides-20261117/android-trust-en.webp
social_image: /assets/engineering-guides-20261117/android-trust-en.webp
social_image_alt: 'Android TLS: quatre chemins à vérifier'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Maintenir la confiance Android est sur l'identification du magasin de confiance derrière chaque connexion d'affaires et la livraison du remède aux appareils—pas simplement supprimer deux fichiers.** Chrome, système TLS et une application avec son propre paquet de certificats peut suivre différents chemins de mise à jour sur le même appareil Android ArmSoM.

Ce guide est pour les équipes de maintien du firmware Android personnalisé. Les commandes inspectent les appareils autorisés et les SDK; elles ne documentent pas un test de sécurité terminé sur une image ArmSoM. L'article fourni est un chef de file d'enquête, tandis que les avis, la branche cible et les dépendances de l'application déterminent le recours.

![Android TLS: quatre chemins à vérifier](/assets/engineering-guides-20261117/android-trust-en.svg)

## 1. Établir l'incident et la portée d'un recours {#1-establish-the-incident-and-the-scope-of-a-remedy}

Google a confirmé l'incident eMudhra clé intermédiaire et décrit des mécanismes de blocage séparés pour Chrome et Android. Cela n'établit pas que chaque application Android a mis à jour. L'avis a reçu des modifications ultérieures de la politique; vérifiez-le à nouveau avant d'expédier le firmware. [Avis de sécurité Google](https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/)

Des racines distinctives, des certificats intermédiaires, des clés publiques et des certificats de feuilles. La signalisation croisée peut placer la même clé dans différentes chaînes. Le blocage d'un SPKI à clé publique et l'élimination d'une racine ont des effets différents et des coûts de compatibilité différents.

La capture d'écran propose de supprimer `b74d2bd5.0` et `75680d2e.0`, identifiant emSign ECC Root CA - G3 et AAA Certificat Services dans cet environnement. **Ces noms de fichiers ne sont pas une liste universelle de suppression.** La racine AAA peut supporter d'autres chaînes légitimes; le responsable BSP doit examiner à la fois le blocage effectif et l'impact collatéral.

## 2. Dispositifs d'inventaire et connexions d'application {#2-inventory-devices-and-application-connections}

```bash
adb devices
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.security_patch
adb shell pm list packages com.google.android.gms
adb shell ls -ld /system/etc/security/cacerts
adb shell ls -ld /apex/com.android.conscrypt/cacerts
```

Conserver les erreurs : la permission refusée et un chemin manquant ne sont pas des constatations de sécurité par eux-mêmes. Version Android et date de patch identifient une construction mais ne prouvent pas son état de module ou backport. Android 14 et plus tard nécessitent également l'attention sur le magasin racine de Conscrypt, au lieu d'inspecter seulement `/system`. [AOSP Conscrypt](https://source.android.com/docs/core/ota/modular-system/conscrypt)

| Connexion | Quoi inspecter | Essai d'acceptation |
| --- | --- | --- |
| Une page Web dans Chrome | Version du navigateur, politique racine et mises à jour de blocage | Tester le navigateur cible |
| Système Java/Kotlin TLS | Fournisseur de sécurité, configuration du réseau APEX et app | Demande via l'application réelle |
| Composante native ou multiplateforme | Bibliothèque TLS, bundle CA intégré et révision de dépendance | Tests positifs et négatifs avec cette bibliothèque |
| Services aux entreprises privées | CA privé, mécanisme de mise en place et de rotation | Certificats de production et de sauvegarde |

La présence de `com.google.android.gms` ne prouve ni la mise à jour de la livraison ni la couverture de chaque pile TLS indépendante. Firebase guide exige également d'inspecter les dépendances de l'application, et pas seulement les mises à jour de l'OS. [Guide Firebase](https://firebase.google.com/support/guides/compromised-emudhra-intermediate-ca)

## 3. Identifier les certificats par empreinte digitale et clé publique {#3-identify-certificates-by-fingerprint-and-public-key}

Inspecter les certificats de candidat prélevés sur le SDK cible ou ses répertoires de certificat de système public sur un poste de travail. `candidate.pem` est le fichier sous enquête, pas une instruction pour installer une nouvelle racine.

```bash
openssl x509 -in candidate.pem -noout \
  -subject -issuer -serial -dates -fingerprint -sha256
openssl x509 -in candidate.pem -noout -subject_hash_old
openssl x509 -in candidate.pem -pubkey -noout |
  openssl pkey -pubin -outform DER |
  openssl dgst -sha256
```

La première commande imprime une empreinte digitale SHA-256; la troisième calcule SHA-256 sur le SPKI à clé publique. Ne les échangez pas. Comparer avec la liste précise des conseillers ou des responsables. Un nom de fichier sujet-hash n'est pas une identité unique : il faut tenir compte des sujets correspondants, des collisions et des suffixes numériques. [OpenSSL x509 reference](https://docs.openssl.org/3.0/man1/openssl-x509/)

Localiser les certificats SDK avant de les analyser. La recherche de noms de fichiers pour `emudhra` est insuffisante :

```bash
export SDK_ROOT=/path/to/android-sdk
find "$SDK_ROOT/system/ca-certificates" \
  "$SDK_ROOT/external/conscrypt" \
  -type f \( -name '*.0' -o -name '*.pem' -o -name '*.crt' \) -print
```

Régler les répertoires manquants à la disposition de la branche. Inspectez l'image construite et le module actif aussi : changer une copie source inutilisée ne change pas la confiance de l'appareil.

## 4. Mettre le remède dans un chemin de mise à jour durable {#4-put-the-remedy-into-a-maintainable-update-path}

1. Geler l'identité du firmware et la liste de connexion affectée; conserver les empreintes digitales du certificat public et créer des dossiers.
2. Préférez le correctif correspondant du fournisseur ou la mise à jour de la composante sécurité. Consigner si elle change de racines, bloque des intermédiaires ou met à jour une dépendance d'application.
3. Système de vérification, APEX et paquets indépendants, avec signature, AVB et intégration OTA.
4. Régression sur les dispositifs d'essai, déploiement par étapes et maintien des procédures de récupération et de suivi des versions.

Désactivation du certificat ou de la vérification du nom d'hôte n'est pas une correction de compatibilité. La mise en place de la broche nécessite une rotation, des clés de sauvegarde et une gestion des défaillances; un certificat épinglé n'est pas une solution permanente. [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config) peut définir des ancrages de confiance d'application, mais ne répare pas les processus non liés.

## 5. Valider les connexions après inspection des fichiers {#5-validate-connections-after-inspecting-files}

Observez la chaîne envoyée par votre propre serveur depuis un poste de travail :

```bash
openssl s_client -connect your-server.example:443 \
  -servername your-server.example -showcerts \
  -verify_hostname your-server.example -verify_return_error </dev/null
```

Remplacez le détenteur de place par un service que vous gérez. Les serveurs omettreont généralement les racines; l'ordre affiché ou le dernier émetteur ne prouve pas seulement la chaîne qu'un périphérique sélectionne. Un résultat de poste de travail ne peut pas remplacer un test d'application Android.

| Vérifier | Preuves à conserver |
| --- | --- |
| Légitative HTTPS | App, bibliothèque TLS, nom d'hôte, heure et résultat |
| Chaîne invalide contrôlée ou nom d'hôte incorrect | Rejet dans un laboratoire; la disparition de fichier est insuffisante |
| Mettre à jour et redémarrer | Un recours actif persiste sans retomber dans une vieille confiance |
| Récupération et compatibilité | Réinitialisation de l'usine, certificat de sauvegarde, service OTA et synchronisation d'horloge |

Il n'est pas nécessaire d'attaquer une fonction publique. L'absence de site en direct affecté ne limite pas la validation aux noms de fichiers : les responsables peuvent construire des tests contrôlés de politique et la gestion des défaillances dans l'application réelle. Les produits hors ligne ont également besoin d'un plan pour le réseautage, le service et les mises à jour futurs.

Ce guide réutilise l'article [fourni par Android CA](https://mp.weixin.qq.com/s/URwEId_RlZYRRrHSUy5Jig), corrigeant la règle générale de suppression, la couverture GMS et les limites de vérification par rapport aux sources officielles. Aucun certificat de dispositif n'a été retiré et aucun firmware particulier n'est déclaré être fixe.

## Produits et lectures complémentaires {#products-and-further-reading}

Commencez une évaluation de ArmSoM avec le RK3588 -sur base [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7) ou [ LM7](https://www.armsom.org/lm7) ou RK3576 - basée sur [ CM5](https://www.armsom.org/cm5) et [Sige5](https://www.armsom.org/sige5) . Vérifiez les interfaces et les images disponibles dans le [Sige7](https://docs.armsom.org/armsom-sige7), [CM5](https://docs.armsom.org/armsom-cm5) et [Sige5](https://docs.armsom.org/armsom-sige5) documentation. Ces liens soutiennent la sélection des produits; ils ne certifient pas toutes les combinaisons SDK discutées ici.
