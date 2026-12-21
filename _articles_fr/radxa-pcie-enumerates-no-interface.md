---
title: Carte réseau PCIe visible dans lspci sur Radxa, mais sans interface réseau
description: Le bus PCIe peut lire l'identification du périphérique, ce qui prouve seulement que le lien a effectué une énumération partielle.
excerpt: Le bus PCIe peut lire l'identification du périphérique, ce qui prouve seulement que le lien a effectué une énumération partielle. Pour que Linux puisse générer une interface réseau, le pilote qui prend en charge le périphérique doit également être lié et initialisé avec succès. Lorsque la carte réseau d'extension ROCK ou ArmSoM n'apparaît pas, conservez d'abord deux ensembles de preuves du périphérique et du pilote.
translation_key: radxa-pcie-enumerates-no-interface
slug: radxa-pcie-enumerates-no-interface
lang: fr
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Pour que Linux puisse générer une interface réseau, le pilote qui prend en charge le périphérique doit également être lié et initialisé avec succès. Lorsque la carte réseau d'extension ROCK ou ArmSoM n'apparaît pas, conservez d'abord deux ensembles de preuves du périphérique et du pilote.

## Vérifier la relation de liaison

Utilisez lspci -nnk pour enregistrer les identifiants de périphérique et de fournisseur, les modules de noyau candidats et les pilotes réellement utilisés. Utilisez ensuite ip -br link pour vérifier si des interfaces avec des noms différents sont générées. Si le pilote est manquant, effectuez un dépannage en fonction de la configuration actuelle du noyau de l'image et de la version du module. S'il a été lié, vérifiez le journal d'initialisation et la demande de micrologiciel.

## Exclure uniquement l'interface en cours de suppression

Sur les appareils exécutant des conteneurs ou des réseaux virtuels, les interfaces peuvent avoir été attribuées à d'autres espaces de noms de réseau. Identifiez d'abord la nouvelle carte réseau sur le système propre, puis restaurez la configuration métier. Faites également la distinction entre « aucune interface » et « l'interface existe mais aucun câble réseau n'est branché ».

## Confirmer la vitesse et la stabilité à long terme

Branchez des câbles et des commutateurs en bon état et lisez le débit négocié, le nombre d'erreurs et les résultats de transmission à long terme. Enregistrez le type de carte, l'ID de la puce de la carte réseau, la version du pilote et du noyau à la livraison, afin de disposer d'une base pour le remplacement ultérieur des cartes réseau de vente au détail portant le même nom.

## Vérifiez la carte réseau PCIe et le pilote

~~~sh
lspci -nnk
ip -br link
journalctl -k -b
~~~

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface clé PCIe E du Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Interface de périphérique PCI du noyau Linux](https://docs.kernel.org/PCI/sysfs-pci.html)

## Questions connexes

- [Choisir un module sans fil M.2 E Key pour le Radxa ROCK 5A](/fr/articles/radxa-rock5a-m2-e-key-wifi/)
- [Choisir un SSD M.2 pour le NanoPi R5S : protocole, longueur et espace disponible](/fr/articles/friendlyelec-r5s-nvme-length-bus/)
