---
title: Quand un pipeline zéro copie sur Rockchip peut-il restituer un DMA-BUF ?
description: Un descripteur de fichier peut transmettre une référence au même tampon entre les modules, mais cela ne signifie pas que tous les utilisateurs ont terminé la lecture et l'écriture.
excerpt: Un descripteur de fichier peut transmettre une référence au même tampon entre les modules, mais cela ne signifie pas que tous les utilisateurs ont terminé la lecture et l'écriture. Lorsque la caméra, le RGA et l'écran fonctionnent en parallèle, le retour anticipé du tampon dans la file d'attente d'acquisition peut écraser les données qui sont encore affichées dans l'image suivante.
translation_key: rockchip-dmabuf-buffer-lifetime
slug: rockchip-dmabuf-buffer-lifetime
lang: fr
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lorsque la caméra, le RGA et l'écran fonctionnent en parallèle, le retour anticipé du tampon dans la file d'attente d'acquisition peut écraser les données qui sont encore affichées dans l'image suivante.

## Dessinez un cycle de vie pour chaque tampon

Livraison de la collection d'enregistrements, accélérateur d'importation, soumission, achèvement, publication en aval et remise en file d'attente. Le retour de soumission asynchrone prouve uniquement que la tâche est entrée dans le flux de traitement. Vérifiez la notification d'achèvement, la clôture de synchronisation et l'accord de propriété de l'API actuelle. La lecture et l'écriture du processeur doivent également être conformes aux exigences de synchronisation correspondantes.

## Trouver l'opportunité de réutilisation avec le numéro de série

Ajoutez un motif reconnaissable à la trame de test et le journal est enregistré en fonction de l'index du tampon et du numéro de trame de service. Si la prochaine mise en file d'attente du même tampon se produit avant l'achèvement en aval de la trame précédente, la priorité est donnée à la correction de la condition de libération. L'augmentation du nombre de tampons peut réduire la fréquence des occurrences, mais n'élimine pas les conditions de concurrence.

## Décider où copier

Si un consommateur lent n'enregistre des captures d'écran qu'occasionnellement, il peut être plus rentable de copier ses données seul plutôt que d'occuper le pool de collecte principal pendant une longue période. Utilisez la mémoire maximale, les images perdues sur le canal principal et la latence de queue pour évaluer les changements, afin que zéro copie puisse fournir une sortie stable.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Synchronisation et partage DMA-BUF du noyau Linux](https://docs.kernel.org/driver-api/dma-buf.html)
- [Interface et contraintes de la bibliothèque Rockchip](https://github.com/airockchip/librga)

## Questions connexes

- [Calculer la mémoire des tampons de deux caméras sur Rockchip RK3576](/fr/articles/rk3576-camera-memory-budget/)
- [Continuer à enregistrer sur Rockchip quand l’envoi des captures ralentit](/fr/articles/rockchip-snapshot-vs-recording-queue/)
