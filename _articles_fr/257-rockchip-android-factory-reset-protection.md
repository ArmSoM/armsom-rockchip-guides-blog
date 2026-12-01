---
title: Protection de réinitialisation de Rockchip Android Factory
description: Protection de réinitialisation de Rockchip Android Factory
excerpt: Protection de réinitialisation de Rockchip Android Factory
translation_key: 257-rockchip-android-factory-reset-protection
slug: 257-rockchip-android-factory-reset-protection
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- Rockchip
- ArmSoM
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Protection de réinitialisation de Rockchip Android Factory

Compléter la page technique 6 de RK-SM-YF-206 V1.0 bilingue. Android 8.1 et plus tard est la portée de source historique, pas l'assurance de compatibilité actuelle. Chinois/Anglais suivre leurs passages sources; Russe/Allemand sont des traductions complètes. Le qualificatif chinois -someone autre que le propriétaire du compte - est explicitement conservé dans les autres langues. Il n'existe pas de chiffres/tableaux techniques. Les dates de couverture, les avertissements, les contacts, l'audience et l'historique des révisions sont supprimés. Aucun flash, aucune modification de configuration de sécurité ou aucun test matériel n'ont été effectués.

Sécurité et vérification : FRP protège contre l'utilisation non autorisée d'un appareil. La notice de retour en usine est conservée uniquement comme source historique, et non comme méthode universellement valide; aucune procédure de contournement de vérification des comptes n'est fournie ou étendue. Le recouvrement de compte devrait utiliser le recouvrement officiel dirigé par le propriétaire ou le service autorisé. Flashing peut effacer les données et affecter la protection. La section 2.1 mentionne l'invalidation, mais le corps ne montre que de faux→vraie activation; aucune procédure d'invalidation manquante n'est inventée. La deuxième ligne -Google Service et frp superlay-uplay-uplight manque # dans la source et est conservée, pas une déclaration de make autonome valide. Les exigences du GMS et le nom de fichier de référence demeurent.

<!-- source:bilingual p6 unit:0 -->

## 1 Aperçu général {#1-overview}

<!-- source:bilingual p6 unit:1 -->

Ce document décrit la personnalisation de FRP Android pour soutenir Google Factory Reset Protection. Si activé, après la connexion d'un compte Google et que quelqu'un d'autre que le propriétaire du compte entre en récupération en utilisant une combinaison de boutons et effectue une réinitialisation en usine, l'absence de Wi-Fi ou l'incapacité de se connecter au compte Google empêche l'achèvement de l'assistant de configuration.

<!-- source:bilingual p6 unit:2 -->

La source indique que le misc clignotant peut formater le compte utilisateur pour la récupération usine-retour.

<!-- source:bilingual p6 unit:3 -->

Pour une utilisation rapide, se reporter au chapitre 2, Méthode de démarrage rapide.

<!-- source:bilingual p6 unit:4 -->

## 2 Méthode de démarrage rapide {#2-quick-start-method}

<!-- source:bilingual p6 unit:5 -->

### 2.1 Activer et désactiver {#21-enable-and-disable}

<!-- source:bilingual p6 unit:6 -->

La fonction FRP décrite ici nécessite GMS (Google service framework). Pour d'autres exigences, veuillez consulter [FactoryResetProtectionforPartners.pdf] pour personnaliser et modifier les fonctions requises.

<!-- source:bilingual p6 unit:7 -->

Activer la méthode : modifier les deux valeurs suivantes dans device/rockchip/rk3xxx/BoardConfig.mk :

<!-- source:bilingual p6 unit:8 -->

```text
#Google Service and frp overlay
BUILD_WITH_GOOGLE_MARKET := false
BUILD_WITH_GOOGLE_FRP := false
```

<!-- source:bilingual p6 unit:9 -->

Pour :

<!-- source:bilingual p6 unit:10 -->

```text
Google Service and frp overlay
BUILD_WITH_GOOGLE_MARKET := true
BUILD_WITH_GOOGLE_FRP := true
```

<!-- source:bilingual p6 unit:11 -->

Cela permet de faire des FRP.

{% endraw %}
