---
title: 'Rockchip Android fourniture de clé à distance: extraction, téléchargement, tests et erreurs'
description: 'Fourniture de clé à distance Android Rockchip: Extraction, Téléchargement, Essais et erreurs — V1.1, RSE, KeyMint, GTS'
excerpt: 'Rockchip Android fourniture de clé à distance: extraction, téléchargement, tests et erreurs'
translation_key: 239-rockchip-android-remote-key-provisioning
slug: 239-rockchip-android-remote-key-provisioning
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
- RKP
- Mention clé
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android fourniture de clé à distance: extraction, téléchargement, tests et erreurs

Référence de la plate-forme ArmSoM: contenu technique complet de la clé de commande Android à distance chinois, document 747, ébauche V1.1, 16 pages. La couverture est bilingue mais l'organisme technique est chinois. Il n'existe pas de source anglaise distincte dans ce lot; l'anglais, le russe et l'allemand traduisent le chinois et les quatre utilisent neuf chiffres originaux. Aucun matériel ArmSoM ou compte Google en direct n'a été testé. Les politiques, API et outils actuels du GMS/VSR ne sont pas considérés comme correspondant à ce guide 2023. Vérifiez les exigences réelles du BSP, du matériel sécurisé et du partenaire autorisé.

## Ambiguïtés de la source et limites d'exploitation {#source-ambiguities-and-operating-boundaries}

- La règle de la page 15, « secure-boot/test-versus-production », est contestable et marquée en place. L'enregistrement `is_test=true` est permanent, et non pas occasionnel. L'allégation selon laquelle les dispositifs enregistrés obtiennent toujours des certificats de production doit être distinguée de l'enregistrement permanent d'essais.
- La page 10 appelle la clé de chiffrement une clé privée; la page 13 indique le chiffrement - dans la clé publique de l'appareil. Cette discussion porte sur les données à clé publique des appareils dans les RSE, et non sur l'autorisation d'exporter des clés privées des appareils. Android 14 supprimer le chiffrement HAL de ces données ne rend pas les clés privées lisibles.
- La charge utile de la boucle source ne contient pas les noms de propriété JSON cités. Il est conservé, non déclaré exécutable ; vérifiez le schéma d'API autorisé avant de le corriger. Vérifier le répertoire de travail pour le chemin `./data/local/tmp/...` relatif. Le pseudocode source mélange la syntaxe C/Python et le libellé confus ; il exprime les conditions et n'est pas compilable.
- Les wraps soft PDF ont été intégrés dans de longues commandes, des chaînes JSON, des chemins de reconnaissance et gtest_filter sans changer de drapeaux, hachages, porte-places ou codes d'erreur. La paternité Git reste comme historique de code, pas les coordonnées. Le consentement d'OAuth, les téléchargements, les mises à jour et l'enregistrement changent l'état externe; aucun n'a été exécuté ici.
- Le contenu à clé publique ne permet pas de modifier arbitrairement la RSE : restreindre les écrits et garder le stockage redondant. Protégez les identifiants OAuth, les clés de compte de service et les jetons en cache. N'utilisez pas `--cache-token` sur des ordinateurs partagés. Les racines de test ne doivent pas établir la confiance dans la production; la remise en fonction d'un appareil supprime les données utilisateur.
- - Chaque appareil X donne pas de X ; aucun taux d'échantillonnage n'est inventé. Les réclamations sans retard et les règles RemoteProvisioner/API/GMS décrivent la date de la source, et non les garanties de service.

## Aperçu {#overview}

La fourniture de clés à distance (RKP) introduit la gestion de clés qui déplace la fourniture de l'usine vers les airs. Il combine l'extraction de clés publiques en usine, la fourniture de certificats sans fil et des certificats de courte durée. Dans le cadre de l'infrastructure d'attestation Android, il renforce la chaîne de confiance et rend la confiance de l'appareil plus récupérable après les vulnérabilités.

![RKP 2](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p002-figure-01.webp)

Graphique 1. Déroulement du programme de travail RKP

L'usine OEM extrait une clé publique unique de chaque appareil; le fabricant la télécharge dans le moteur de Google. Un appareil demande des certificats de clé d'attestation en prouvant au serveur de fourniture qu'il possède sa propre clé privée. Le serveur vérifie la clé publique et signe les certificats pour l'appareil.

Selon cette source, les appareils qui lancent avec Android 13 ou plus tard sur des chipsets avec les exigences du logiciel fournisseur (VSR) 12 ou plus tard doivent prendre en charge RKP. Les trois étapes principales sont : configurer l'API partenaire Android, extraire les demandes de signature de certificat (RSC), et télécharger les RSE.

Démarrer rapidement : si l'API Android Partner est déjà configurée, remplissez le flux RKP avec les commandes suivantes. Extrait de la RSE :

```text
adb shell  rkp_factory_extraction_tool --output_format build+csr > csrs.json
```

Téléchargez le rapport sur la RSE :

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID
```

Exécutez le test GTS:

```text
run gts -m GtsGmscoreHostTestCases
```

Remarque: au moment de ce guide, RKP complète plutôt que de remplacer la clé d'attestation d'usine.

Vérifier si une clé d'attestation a été fournie comme suit :

```text
adb push VtsAidlKeyMintTargetTest /data/local/tmp/
adb shell chmod +x /data/local/tmp/VtsAidlKeyMintTargetTest
adb shell
su
./data/local/tmp/VtsAidlKeyMintTargetTest --gtest_filter=PerInstance/AttestKeyTest.RsaAttestedAttestKeys/0_android_hardware_security_keymint_IKeyMintDevice_default
```

Construisez VtsAidlKeyMintTargetTest en exécutant `mm` dans `hardware/interfaces/security/keymint/aidl/vts/functional`.

## 1. Configurer l'API partenaire Android {#1-configure-the-android-partner-api}

L'API partenaire Android est une API Google Cloud Project (GCP) qui supporte les comptes utilisateurs. Les identifiants existants enregistrés sous `cred.json` pour d'autres services API partenaires peuvent être réutilisés. Les utilisateurs doivent suivre la procédure de configuration de l'API pour Android Partner; après avoir créé un identifiant client OAuth 2.0 pour le projet GCP, téléchargez-le sous `cred.json`.

L'accès au matériel de configuration référencé est limité aux signataires MADA ou aux variantes telles que EMADA, TMADA et TADA avec des licences de distribution GMS. Suivez ces procédures avec soin. Pour une API nouvellement configurée, première demande d'activation de l'API Android Partner, puis l'activer dans GCP.

## 2. Extraire les demandes de signature de certificat {#2-extract-certificate-signing-requests}

À la fabrication, extraire de chaque appareil un RSE contenant sa clé publique. Ce SDK prend en charge une méthode en ligne de commande et une méthode d'outil en usine.

### 2.1. Méthode en ligne de commande {#21-command-line-method}

La référence de Google `rkp_factory_extraction_tool` est intégrée dans le firmware construit à partir du SDK. Écrivez sa sortie dans un fichier séparé. Extrait l'appareil RSE:

```text
adb shell  rkp_factory_extraction_tool --output_format build+csr > csrs.json
```

La source est `system/security/provisioner/rkp_factory_extraction_tool.cpp`; personnalisez-la si nécessaire.

#### Drapeaux de ligne de commande {#command-line-flags}

L'outil d'extraction d'usine accepte ces drapeaux :

| Drapeau | Descriptif |
| --- | --- |
| --test_mode | Exécuter en mode test; le composant IRemotelyProvisioned sous-jacent génère une clé éphémère. La charge utile résultante est inapte au téléchargement. |
| --self_test | Obtenez un CSR de test et validez-le avec la même logique que VTS utilise pour valider les chipsets. |
| --output_format | csr (par défaut): structure de la demande-certificat CBOR. build+csr: chaîne JSON contenant les empreintes digitales de construction et la demande de certificat CBOR, pour suivre de quel appareil est issu la RSE. |

#### Codes de sortie {#exit-codes}

L'outil d'extraction utilise ces codes de sortie:

| Code | Résultat |
| --- | --- |
| 0 | Succès |
| 1 | Erreur d'exécution inattendue; description sur stderr. |
| -1 | arguments en ligne de commande non valides; description sur stderr. |

### 2.2. Méthode de l'outil d'usine {#22-factory-tool-method}

Assurez-vous que les deux répertoires contiennent les commits suivants.

`hardware/rockchip/keymaster4`：

```text
commit 2a1c90a031f02964c05a66ba8aa971da528782e8
Author: Wu Liangqing <wlq@rock-chips.com>
Date:   Fri May 19 01:26:20 2023 +0000

    add rockchip_rkp_factory_extraction_tool arm32 version.

    Signed-off-by: Wu Liangqing <wlq@rock-chips.com>
    Change-Id: Id511b1e9277eec1073c0ae523e3065826811d9cd
```

`device/rockchip/common`：

```text
commit 5b2b3c61d51e93cee1ce42e937ee1cace5b258fd
Author: Bian Jin chen <kenjc.bian@rock-chips.com>
Date:   Sat May 6 15:48:30 2023 +0800

    gms : Add rockchip_rkp_factory_service for factory MP.

    Signed-off-by: Bian Jin chen <kenjc.bian@rock-chips.com>
    Change-Id: I86f8a7a78dad7e62e78ebc6e938e9259178d1e04
```

1. Écrivez d'abord le numéro de série du périphérique, puis redémarrez. Sur son premier démarrage avec un numéro de série, `rockchip_rkp_factory_service` génère le RKP CSR de l'appareil dans la partition du fournisseur; il n'est pas directement récupérable là.

2. Ouvrez KeyboxWriter-v1.55 de `RKTools\windows\KeyboxWriter-v1.55.7z` et sélectionnez la touche Google à écrire.

![RKP 5](/assets/localized/figures/en/7c63755cdfab75b11bd3.webp)

3. Ouvrez la configuration et sélectionnez le répertoire PC où les RKP RSE seront stockés.

![RKP 5](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p005-figure-02.webp)

4. Mettez le périphérique en mode clignotant, puis cliquez sur Démarrer.

![RKP 6](/assets/localized/figures/en/2d5e93bf177e61640859.webp)

Le RKP CSR de l'appareil est enregistré dans le dossier configuré, comme indiqué ci-dessous.

![RKP 6](/assets/localized/figures/en/0a85456cd6642ac0c980.webp)

Format de fichier RSE :

`serial-number-specific-time.json` (numéro de série suivi de l'horodatage).

Important:

1. L'écriture de la clé Google avant l'écriture d'un numéro de série provoque une erreur parce que le RKP RSE ne peut pas être lu, comme indiqué ci-dessous.

![RKP 7](/assets/localized/figures/en/ce5f34abc47bf28a85ba.webp)

2. Après avoir écrit le numéro de série, redémarrez normalement, réintroduisez le mode chargeur, puis récupérez le RKP CSR avec KeyboxWriter.

## 3. Télécharger les demandes de signature de certificat {#3-upload-certificate-signing-requests}

Cette section décrit le téléchargement de RSE dans le moteur de Google.

1. Préparez l'environnement. Installez les dépendances requises :

```text
pip3 install google-auth==2.13.0 requests==2.28
```

Télécharger `device_info_uploader.py`.

2. Utilisez le fichier `csrs.json` extrait.

3. Trouvez `COMPANY_ID` pour la commande de téléchargement : connectez-vous aux approbations des partenaires Android et inspectez les métadonnées de l'entreprise sous Builds > Métadonnées. Un exemple suit.

![RKP 7](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p007-figure-02.webp)

Graphique 2. ID de l'entreprise dans les approbations de partenaires

4. Télécharger les informations sur l'appareil. Utilisez `batchUpload` pour les nouveaux appareils et `batchUpdate` pour mettre à jour les enregistrements existants. Trois options d'invocation suivent : un compte utilisateur GCP avec `device_info_uploader.py`, un compte de service GCP avec ce script, ou des appels directs API partenaires Android en utilisant curl.

### Option 1: device_info_uploader.py avec un compte GCP {#option-1-device_info_uploaderpy-with-a-gcp-account}

Cette option utilise le script de téléchargement.

1. Exécutez le script comme dans cet exemple :

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID
```

L'authentification `--credentials` nécessite un navigateur compatible avec JavaScript installé localement. Pour les sessions de terminal distantes comme SSH, utilisez un compte de service : créez-le dans Google Cloud, lisez-le, téléchargez sa clé JSON et authentifiez-vous avec `--credentials-keyfile keyfile.json`.

Remplacer `/secure/storage/cred.json` par votre chemin de fichier de reconnaissance. `--cache-token` stocke le jeton d'autorisation sur disque local. Ne l'utilisez pas là où le stockage peut être incertain, comme un ordinateur partagé.

Format `csrs.json` comme ci-dessous; c'est le format stdout de `rkp_factory_extraction_tool --output_format build+csr`.

```text
{"build_fingerprint":"YOUR_FINGERPRINT","csr":"YOUR_CERTIFICATE_REQUEST"}
```

2. Attendez que le script imprime l'URL de connexion.

3. Copiez cette URL dans un nouvel onglet de navigateur pour ouvrir la connexion à Google. Sélectionnez votre compte d'entreprise, au format `android-partner-api@company.com`, comme indiqué.

![RKP 8](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p008-figure-01.webp)

Graphique 3. Sélectionnez un compte

4. Sélectionnez Autoriser à accorder l'accès à l'application de test pour afficher et gérer les informations sur l'appareil partenaire, comme indiqué.

![RKP 9](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p009-figure-01.webp)

Graphique 4. Permettre l'accès au compte Google

### Option 2: device_info_uploader.py avec un compte de service GCP {#option-2-device_info_uploaderpy-with-a-gcp-service-account}

Exécutez `device_info_uploader.py` avec `csrs.json` et le fichier clé `my-project-0000000000-ffffffffffff.json` téléchargé des identifiants de compte de service, comme suit :

```text
./device_info_uploader.py --credentials-keyfile /secure/storage/my-project-0000000000-ffffffffffff.json --json-csr csrs.json --company-id COMPANY_ID
```

### Option 3: appel direct de l'API partenaire Android en utilisant curl {#option-3-direct-android-partner-api-call-using-curl}

Utilisez curl pour invoquer l'API et télécharger le fichier, comme dans cet exemple source :

```text
curl -s -X POST -H "Content-Type: application/json" -H "$(oauth2l header --json /secure/storage/cred.json androidPartner)" -H "X-GFE-SSL: yes" -d '{company_id: COMPANY_ID, device_payloads: [{certificate_payloads: [{certificate_signing_request: "CERTIFICATE_SIGNING_REQUEST"}]}]}' https://androidpartner.googleapis.com/v1/devices:batchUpload
```

Remplacer `/secure/storage/cred.json` par votre chemin d'identification, `COMPANY_ID` par votre ID de société partenaire Android et `CERTIFICATE_SIGNING_REQUEST` par la demande de certificat codée par le CBOR produite par l'outil d'extraction.

## 4. Essai et validation {#4-test-and-validation}

Validation du périphérique : la source recommande de connecter chaque périphérique échantillonné (le texte indique -Each X devices, - sans spécifier X) à un réseau externe et de lancer GTS `AttestationRootHostTest`. Un test réussi indique l'enregistrement et la réception correctes des certificats d'attestation Google valides. Chargez les clés publiques avant que les appareils n'atteignent la station d'essai.

La fiabilité de l'extraction/chargement doit être de 100%: sans sa clé publique téléchargée sur Google, un appareil ne peut pas récupérer les clés d'attestation. Conservez les données extraites avec redondance pour préserver l'intégrité avant le téléchargement.

Sécurité des données : la source décrit les données extraites comme chiffrées avec une clé accessible uniquement au moteur de Google et dit que le contenu chiffré est des données à clé publique, ne nécessitant pas de stockage haute confidentialité. Ce libellé est ambigu; voir l'avertissement rédactionnel. Restriction de l'accès à l'écriture pour que les attaquants ne puissent pas insérer de faux dispositifs clés publiques dans la base de données de l'usine. Restreindre et protéger les identifiants API partenaires utilisés pour authentifier les téléchargements.

## 5. Erreurs d'API RKP {#5-rkp-api-errors}

Les erreurs de téléchargement suivantes aident à diagnostiquer les tests RKP.

### Erreurs spécifiques {#specific-errors}

#### Autorisation d'utilisation refusée pour l'ID de la société {#user-permission-denied-for-company-id}

Se produit lorsque l'utilisateur n'a pas la permission de télécharger pour la société spécifiée. Message : ce CSR n'a pas été téléchargé ; l'utilisateur `{USER}` ne peut pas télécharger les informations de l'appareil pour la société `{COMPANY_ID}`. Déposez un problème ou contactez votre TAM pour obtenir un accès.

Code 7 (autorisation refusée), HTTP 403 Interdit.

#### La clé existe déjà {#key-already-exists}

Le téléchargement d'un RSE dont la clé publique a été téléchargée précédemment échoue : -Ce RSE n'a pas été téléchargé. La clé publique du périphérique existe déjà. Veuillez appeler BatchUpdate pour modifier les données d'une clé existante. - Code 6 (il existe déjà), HTTP 400 Mauvaise Demande. Utilisez l'API de mise à jour pour modifier les informations de l'appareil associées à la clé.

#### La clé n'existe pas {#key-does-not-exist}

Mettre à jour une clé absente échoue : RSE non téléchargé; périphérique clé publique introuvable; appeler BatchUpload en premier. Code 5 (non trouvé), HTTP 400.

#### Version RSE manquante {#missing-csr-version}

Une RSE sans sa version échoue : RSE non téléchargée ; version manquante ; s'assurer que les champs corrects sont présents. Code 3 (argument invalide), HTTP 400. La version détermine si la validation du fabricant est effectuée.

#### Fabricant non trouvé {#manufacturer-not-found}

Le fabricant ne peut pas être extrait. La version 1 de la RSE est téléchargée avec succès avec un avertissement : les informations du fabricant sont optionnelles pour VSR12 mais requises de VSR13 ; préparer des outils d'usine pour le configurer sur les futurs chipsets. C'est le succès HTTP 200. La version 2 ou ultérieure de la RSE n'est pas téléchargée : les informations du fabricant sont requises de VSR13; code 3, HTTP 400.

#### Autorisation du fabricant refusée {#manufacturer-permission-denied}

L'utilisateur n'a pas la permission de ce fabricant. Les téléchargements de la version 1 de la RSE avec un avertissement : aucune autorisation pour `{MANUFACTURER}`, mais les téléchargements de la VSR12 sont toujours acceptés ; acquérir les autorisations correctes pour VSR13+. Le succès HTTP 200. La version 2 ou ultérieure de la RSE n'est pas téléchargée : la permission de `{MANUFACTURER}` est refusée ; enregistrez et téléchargez un rapport pour ce fabricant dans Android Partner Approbations. Code 7, HTTP 403. Lors du premier téléchargement pour un fabricant nouveau ou non enregistré, soumettre un rapport contenant ses informations à ce portail.

#### Dupliquer la clé dans la même requête {#duplicate-key-in-the-same-request}

Le téléchargement de la même clé plus d'une fois produit : clé publique dupliquée de l'appareil trouvée dans la requête ; clé déjà téléchargée. Code 3, HTTP 400.

#### Nombre maximal de cas de RSE {#maximum-csr-count}

Le téléchargement de plus de 5000 RSE par demande produit : le nombre maximum atteint ; ne téléchargez pas plus de 5000 RSE par DevicePayload. Code 3, HTTP 400.

#### Ne peut déséquilibrer la RSE {#cannot-deserialize-csr}

RSE invalide: non téléchargé; ne peut pas désérialiser la demande de signature du certificat pendant l'enregistrement; s'assurer qu'il n'est pas corrompu. Code 3, HTTP 400.

### Erreurs générales {#general-errors}

**La limite dépassée :** trop de clés font expirer le délai. Message: délai dépassé; réessayer avec moins de RSE par demande; contacter Google TAM si persistant. Code 4, HTTP 504 Délai d'attente de la passerelle.

** Erreur interne :** la source appelle cela une erreur non plafonnée nécessitant une enquête d'ingénierie de Google. Message : erreur interne. Code 13.

**L'authentification utilisateur est manquante; voir Configuration de l'API partenaire. Message : non authentifié. Code 16, HTTP 401.

**Ressource épuisée :** par exemple, quota d'utilisateur atteint ou espace du système de fichiers épuisé. Recommence plus tard. Code 8 (RESOURCE_EXHAUSTED), HTTP 429 Trop de requêtes.

**Service non disponible :** probablement transitoire; réessayer avec le recul. Message: service indisponible. Code 14 (UNDISPONIBLE), HTTP 503.

**Avorté :**

Une opération a été interrompue, habituellement en raison de la concordance, comme une vérification du séquenceur ou une transaction interrompue. Message : Avorté. Code 10 (ABORTED), HTTP 409 Conflit.

#### Service Google Cloud Platform désactivé {#google-cloud-platform-service-disabled}

Créer un projet GCP avec un compte de domaine partenaire peut produire - -Veuillez contacter votre administrateur pour activer le service sur la console G Suite Admin.- La source interdit les comptes de domaine partenaire pour la création de projet : utilisez votre compte d'entreprise. Les utilisateurs de Google Workspace devraient demander à leur administrateur informatique d'activer GCP pour le compte.

## 6. Questions fréquemment posées par le RKP {#6-rkp-frequently-asked-questions}

### Téléchargement/mise à jour de l'information sur le périphérique {#device-information-uploadupdate}

**1. Pourquoi recevoir une erreur HTTP 500 - Internal ?** Certaines requêtes de format d'implémentations TEE sont incorrectes, empêchant l'analyse de la charge utile du moteur et causant HTTP 500. Recommencez et faites rapport sur le problème.

**2. Pourquoi le même appareil produit-il des CSR différents ? Est-ce que sa clé publique change ?** Dans Android 13 et plus tôt, la HAL crypte une partie de la RSE contenant les données de clé publique. Le caractère aléatoire fait que chaque chiffre V1/V2 HAL RSE est différent. La clé en texte simple doit rester identique. La source dit que la vérification RSE nécessite l'équipe de backend Google capable de déchiffrer la demande.

**3. Comment puis-je visualiser la clé de périphérique en texte clair ?** Dans Android 13 et plus tôt, les données de clé de périphérique sont cryptées à l'intérieur du HAL. La source indique que seul le moteur de Google peut le déchiffrer, même pas le personnel de Google peut y accéder directement, de sorte qu'il ne peut pas être consulté sur Android 13. A partir d'Android 14, le chiffrement HAL de ces données n'est plus nécessaire, simplifiant l'architecture et les tests. Cela fait référence aux données à clé publique de la RSE, et non à l'autorisation d'exporter une clé privée.

**4. Puis-je utiliser un nom de modèle non-production?** Le modèle et le fabricant dans les informations sur l'appareil doivent correspondre à l'enregistrement de votre entreprise dans Android Partner Approbations.

### Envoi de RSE {#uploading-csrs}

**1. Une RSE corrompue produit-elle une erreur?** Oui. L'API renvoie les erreurs documentées; le moteur vérifie les opérations cryptographiques dans le RSE.

**2. Puis-je annuler ou modifier un CSR incorrect?**

Oui. `device_info_uploader` met automatiquement à jour les appareils en utilisant les dernières informations, donc redirigez-le pour mettre à jour l'appareil.

**3. Que se passe-t-il sur un téléchargement en double de RSE?** Un appel d'API de téléchargement normal renvoie une erreur déjà téléchargée. Un appel de mise à jour modifie les métadonnées associées, comme le fabricant et le modèle.

**4. Y a-t-il une limite par mise à jour?** Au plus 5 000 RSE par appel API. Le téléchargeur classe automatiquement toutes les entrées en groupes de 2 000. Par exemple, 100 000 RSE deviennent 50 lots d'API de 2000.

**5. Combien de temps entre le téléchargement et la disponibilité de l'appareil?** La source dit qu'il n'y a pas de retard: RKP fonctionne dès que le CSR atteint le moteur de Google. Il s'agit d'un énoncé de source, et non d'une garantie de service mesurée.

**6. Puis-je inspecter les RSE enregistrés dans le backend de Google?** À la date du guide, non; Google était en train de considérer cette fonctionnalité. Une mise à jour peut révéler une erreur de périphérique inexistante, mais les changements persistent. Vous pouvez également télécharger le même CSR, ou un nouveau CSR depuis le même périphérique, avec `device_info_uploader.py --no-update`:

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID --no-update
```

Une réponse similaire à celle qui suit est retournée :

```text
"status": {
        "code": 6,
        "message": "This CSR was not uploaded. Device public key already exists. Please call BatchUpdate to modify an existing key's data."
      }
```

Cela indique que le CSR de l'appareil a déjà été téléchargé.

### Essais {#testing}

**1. Comment tester RKP avec des appareils de préproduction ?** Les appareils de production obtiennent des certificats d'attestation réels utilisés par Google pour signer des demandes de certificat. Les dispositifs de préproduction précoce ne devraient donc pas être enregistrés comme dispositifs de production. Set request `is_test` to `true`; ce qui enregistre en permanence la clé de l'appareil comme un dispositif d'essai, qui ne peut pas être converti en production en mettant à jour ses informations. Les appareils d'essai reçoivent des certificats enchaînés à une racine d'essai. Si des certificats de production sont requis, par exemple par GTS, un appareil peut plutôt être enregistré comme production au départ. Passez `--is-test` au téléchargeur pour marquer un appareil de test.

**Modèle de la source nécessitant une vérification :** -Marquez les appareils avec démarrage sécurisé activés comme dispositifs de test ; marquez les appareils avec démarrage sécurisé désactivés comme dispositifs de production. Il est conservé comme une déclaration de source d'ébauche non résolue, et non comme une instruction pour désactiver les dispositifs sécurisés de démarrage ou de registre non sécurisés pour la production. Confirmer la bonne politique avec le propriétaire autorisé de la plateforme avant l'enregistrement irréversible.

**2. Les tests de débogage sont-ils différents de la production?** Pour les appareils non enregistrés exécutant des debugs d'utilisateur ou des eng, fournir des certificats de test de fournitures sans téléchargement. Ces chaînes à une racine d'essai qui ne doit pas être fiable pour l'attestation de production mais est adapté pour l'essai. La source dit alors que les appareils enregistrés reçoivent toujours des certificats de production quel que soit le type de construction; cela doit être lu en parallèle avec la distinction antérieure d'enregistrement permanent, et non pas comme l'emporter.

**3. Puis-je télécharger des CSR pour des appareils qui ne sont pas assujettis aux exigences d'expédition?** Oui; les téléchargements pour des tests internes ou tiers sont autorisés par la source.

**4. Est-ce que l'attestationRootHostTest laisse des traces?** Oui, mais effacer les données utilisateur supprime tout ce qui reste à ce test. Erasure détruit également les données utilisateur ; sauvegardez d'abord.

**5. Quelles sont les exigences minimales? La SIM est-elle obligatoire dans les procédures GTS?** La source ne liste qu'une connexion réseau atteignant le moteur de Google et la clé de périphérique déjà téléchargée là-bas; elle ne liste pas une SIM comme une exigence minimale.

**6. La mise à niveau d'un appareil lancé sur Android 12 à Android 13 cause-t-elle une défaillance RKP GTS ?** La source dit non : les appareils cibles requis lancés avec Android 13. Sa logique d'admissibilité exacte est présentée sous la forme de pseudocode ci-dessous.

```text
bool is_rkp_supported() {  # not supported on CN-GMS devices  if
has_feature("cn.google.services") AND has_package("com.google.android.gms"):
return false  # supported on T+ with VSR S+  if ro.product.first_api_level >= 33
AND ro.vendor.api_level >= 31:    return true  # otherwise unsupported  return
false}
```

**7. Pourquoi testFallback ou AttestationRootHostTest.testFallbackKey échoue-t-il?** Ces tests vérifient si Keymint peut revenir aux clés fournies en usine lorsque les clés distantes ne sont pas disponibles. Sans clé d'attestation locale, keystore ne peut pas créer une clé de signature certifiée parce qu'il n'y a pas de clé de sauvegarde pour l'attester. On s'attend à un échec; s'assurer qu'il existe une clé d'attestation locale, puis reessayer.

**8. Pourquoi tous mes tests RKP GTS échouent-ils ?**

Une cause commune est l'omission de RemoteProvisioner APK à partir de l'image système. La source dit que les images génériques du POSA ne les incluent pas; elles doivent être explicitement incluses pour les appareils GMS parce que RKP est une exigence GMS plutôt que CDD. `AttestationRootTest.testRemoteProvisionerInstalled` vérifie l'installation. Si elle est absente, inclure-la dans l'image système.

**9. Que signifie com.android.remoteprovisionner.RemoteProvisioningException: statut d'erreur HTTP rencontré: 444?**

Comme défini par RemoteProvisioningException dans cette source, 444 signifie que l'appareil n'est pas enregistré avec le moteur de Google.

## Liens de référence source (un accès au partenaire peut être nécessaire) {#source-reference-links-partner-access-may-be-required}

- [Authentification Google Cloud](https://cloud.google.com/docs/authentication/?hl=zh-cn)

- [API du partenaire Android](https://docs.partner.android.com/gms/building/integrating/att-keys/Setting-Up-Partner-API?hl=zh-cn)

- [Compte de service GCP](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp?hl=zh-cn#create-service-account)

- [device_info_uploader.py](https://docs.partner.android.com/static/common/device_info_uploader.py?hl=zh-cn)

- [batchUpload](https://developers.google.com/android-partner/reference/rest/v1/devices/batchUpload?hl=zh-cn)

- [batchUpdate](https://developers.google.com/android-partner/reference/rest/v1/devices/batchUpdate?hl=zh-cn)

- [Exception.java de remplacement](https://cs.android.com/android/platform/superproject/+/master:packages/apps/RemoteProvisioner/src/com/android/remoteprovisioner/RemoteProvisioningException.java;l=43;drc=b45a2ea782074944f79fc388df20b06e01f265f7?hl=zh-cn)

[Rockchip](https://www.rock-chips.com/) · [Android](https://source.android.com/) · [ArmSoM](https://docs.armsom.org/)

{% endraw %}
