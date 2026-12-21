---
title: 'Double tampon DRM/KMS : quand peut-on redessiner dans l’ancien framebuffer ?'
description: Avec un CRTC, un plan et deux mémoires distinctes, suivez le changement de propriétaire jusqu’à l’événement de fin.
excerpt: Avec un CRTC, un plan et deux mémoires distinctes, suivez le changement de propriétaire jusqu’à l’événement de fin.
translation_key: linux-drm-page-flip-buffer-reuse
slug: linux-drm-page-flip-buffer-reuse
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- DRM
- KMS
- page flip
image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image_alt: Le basculement passe de A à B ; A redevient disponible après l’événement correspondant.
---

## Nommer les deux tampons

Supposons que A soit en cours de balayage et que B soit prêt. Demandez un basculement normal sur B synchronisé au rafraîchissement avec DRM_MODE_PAGE_FLIP_EVENT. Un retour réussi confirme la prise en compte. Écrire dans A peut encore modifier l’image visible ; écrire dans B peut altérer la suivante.

## Attendre la bonne notification

Associez un numéro de trame à la demande et traitez l’événement correspondant à cette demande et à ce CRTC. Dans cet exemple B alimente maintenant l’affichage et A redevient disponible. Les mémoires doivent être distinctes. Un autre CRTC, un plan ou un accélérateur peut encore utiliser A.

![Le basculement passe de A à B ; A redevient disponible après l’événement correspondant.](/assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp)

*Le basculement passe de A à B ; A redevient disponible après l’événement correspondant.*

```text
t0     scanout(A)     render(B) complete
t1     flip(B, event requested) -> accepted
t2     flip-complete(B, same CRTC)
t3     render(A)
```

## Rechercher une déchirure intermittente

Notez numéro de demande, tampons, résultat, réception de l’événement et écriture suivante dans A. Si l’écriture précède la notification, corrigez la gestion de propriété. À 60 Hz une période vaut environ 16,67 ms, mais un rafraîchissement peut être manqué. Une attente fixe ne prouve pas l’achèvement de ce basculement.

Si la soumission échoue, gardez A marqué comme affiché, consignez l’erreur et suivez les demandes effectivement mises en attente. Avancer l’indice malgré l’échec peut corrompre la trame suivante.

**Les traces de deux bascules s’entremêlent. Laquelle est terminée ?**

À la soumission, consignez l’identifiant de requête, le CRTC, l’ancien tampon et le nouveau. Associez le même identifiant au rappel. Si la trace indique seulement « flip done », ajoutez cette association avant de rendre un tampon au moteur de rendu.

## Sources et lectures complémentaires

- [Linux · KMS page flipping](https://docs.kernel.org/gpu/drm-kms.html)
- [Linux · DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [DRM KMS Multi Display Faire monter sur Rockchip RK3588 et RK3576](/fr/articles/007-drm-kms-multi-display/)
