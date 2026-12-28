---
title: Pourquoi lsusb affiche-t-il 480M pour un adaptateur Wi-Fi 7 USB sur Sige7 ?
description: Retrouvez le périphérique USB de votre interface Wi-Fi sur ArmSoM Sige7 et comparez la vitesse négociée, le débit radio indiqué par iw et le débit TCP mesuré avec iperf3.
excerpt: Retrouvez le périphérique USB de votre interface Wi-Fi sur ArmSoM Sige7 et comparez la vitesse négociée, le débit radio indiqué par iw et le débit TCP mesuré avec iperf3.
translation_key: sige7-usb-wifi-7-480m-link-speed
slug: sige7-usb-wifi-7-480m-link-speed
lang: fr
date: '2026-12-28'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Linux
- Wi-Fi 7
- USB 3.0
- lsusb
- iperf3
image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image_alt: Le chemin part de wlan1, passe par l’interface USB 1-2:1.0 et aboutit au périphérique 1-2, où la vitesse peut indiquer 480M ou 5000M.
---

**Repérez d’abord la ligne qui indique `480M`.** Si elle correspond à l’adaptateur Wi-Fi externe, la liaison USB fonctionne en mode High-Speed à 480 Mbit/s bruts. Même avec une liaison radio Wi-Fi 7, un flux TCP dans un seul sens ne peut pas atteindre 1 Gbit/s en passant par ce segment USB. Si la valeur appartient à un périphérique Bluetooth distinct, la vitesse de l’adaptateur Wi-Fi reste à déterminer.

Prenons un [ArmSoM Sige7](https://www.armsom.org/sige7) avec RK3588 sous Linux 6.1. L’adaptateur nécessite un pilote et un micrologiciel compatibles avec le noyau. Les valeurs ci-dessous proviennent des spécifications et de conversions. Nous avons vérifié le script sur des répertoires de périphériques simulés. Nous n’avons pas mesuré les débits de ces modules sur le Sige7.

## Identifier le bus du module

La [documentation du Sige7](https://docs.armsom.org/armsom-sige7) indique un module AP6275P intégré compatible Wi-Fi 6. Une fois l’adaptateur USB branché, deux interfaces sans fil peuvent coexister. Les noms `wlan0` et `wlan1` ne suffisent pas à identifier l’adaptateur externe.

Rockchip répertorie deux modules Wi-Fi 7 qui utilisent des bus différents. Vérifiez le bus et le niveau de prise en charge avant de comparer les débits maximaux.

| Module | Bus | État |
|---|---|---|
| AP6684P | PCIe | SS |
| MWH701S | USB 3.0 | DS |

La page 1 indique jusqu’à 1200 Mbit/s pour le couple SYN4384 / AP6684P. SS désigne une prise en charge par le SDK. La page 2 indique jusqu’à 1785 Mbit/s pour MT7925AUN / MWH701S. DS indique une prise en charge selon la fiche technique. Ces deux valeurs concernent la radio. La mention DS ne garantit pas la présence d’un pilote fonctionnel dans une image Linux donnée. Aucune de ces lignes ne valide le remplacement du module intégré du Sige7.

## Remonter de l’interface réseau au périphérique USB

Préparez `usbutils`, `iw`, `iproute2`, Python 3 et `iperf3`. Comparez les périphériques avant et après le branchement. Si vous administrez la carte par Wi-Fi, ouvrez d’abord une console série ou une liaison de gestion indépendante.

```bash
uname -r
iw dev
ip -br link
lsusb
lsusb -t
```

Dans [l’arborescence de lsusb](https://man7.org/linux/man-pages/man8/lsusb.8.html), `root_hub` désigne un concentrateur racine. Même si cette ligne indique `5000M`, recherchez celle de l’adaptateur. Si un périphérique USB apparaît sans nouvelle interface sans fil, vérifiez son identifiant, le pilote associé et les messages de chargement du micrologiciel. Consultez le [guide Wi-Fi et Bluetooth sous Linux](/fr/articles/208-rockchip-linux-wifi-bt/). À ce stade, un test sur la radio intégrée mesurerait un autre appareil.

Enregistrez le code dans `usb_link.py`. Il suit le lien `device` de l’interface réseau et s’arrête au premier périphérique USB rencontré en remontant, avant le concentrateur en amont. La [documentation de sysfs pour USB sous Linux 6.1](https://github.com/torvalds/linux/blob/v6.1/Documentation/ABI/stable/sysfs-bus-usb) définit `speed` en Mbit/s.

```python
import sys
from pathlib import Path

if len(sys.argv) != 2 or "/" in sys.argv[1]:
    sys.exit("Usage: python3 usb_link.py wlan1")
link = Path("/sys/class/net") / sys.argv[1] / "device"
try:
    start = link.resolve(strict=True)
    for node in (start, *start.parents):
        if not (node / "idVendor").is_file():
            continue
        if "DEVTYPE=usb_device" not in (node / "uevent").read_text().splitlines():
            continue
        def get(key):
            return (node / key).read_text().strip()
        print("netdev", sys.argv[1], "path", start)
        print("USB", node.name, "bus", get("busnum"), "dev", get("devnum"))
        print("ID", get("idVendor") + ":" + get("idProduct"))
        print("speed", get("speed"), "Mbit/s")
        break
    else:
        sys.exit("No USB device found in this interface path")
except OSError as exc:
    sys.exit(str(exc))
```

Remplacez `wlan1` par le nom réel. Comparez les numéros de bus et de périphérique ainsi que les identifiants du fabricant et du produit avec `lsusb`. Le numéro du périphérique peut changer à chaque branchement.

```bash
nic=wlan1
python3 usb_link.py "$nic"
iw dev "$nic" link
ip -4 -br addr show dev "$nic"
```

![Le chemin part de wlan1, passe par l’interface USB 1-2:1.0 et aboutit au périphérique 1-2, où la vitesse peut indiquer 480M ou 5000M.](/assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp)

*Les noms sont donnés à titre d’exemple. Lisez la vitesse sur le premier périphérique USB rencontré en remontant depuis l’interface réseau. Les deux débits illustrent deux connexions possibles.*

Si le script ne trouve aucun périphérique USB, vérifiez si vous avez sélectionné une interface intégrée ou virtuelle. Vous pouvez lire la vitesse USB même lorsque `iw` signale une déconnexion. Connectez-vous au point d’accès avant de mesurer le débit.

## Tester en connexion directe pour expliquer les 480M

Le Sige7 possède un port hôte USB 3.0 et un port hôte USB 2.0. Vérifiez le chemin dans le [guide USB du RK3588](/fr/articles/169-rockchip-rk3588-usb/). Utilisez le même adaptateur pour les deux premiers essais et identifiez-le à chaque changement.

1. Notez `speed` et les concentrateurs sur le trajet initial. À `480M`, le calcul en unités décimales donne `480 / 8 = 60 MB/s`, soit 60 Mo/s bruts avant les surcoûts des protocoles.
2. Retirez la station d’accueil, les convertisseurs et la rallonge. Branchez l’adaptateur directement au port hôte USB 3.0. Si vous obtenez `5000M`, le débit brut équivaut à `625 MB/s`. Remettez les éléments un par un pour identifier le moment où la vitesse baisse.
3. Si la connexion directe reste à `480M`, testez ce port avec un périphérique connu pour fonctionner à 5 Gbit/s. Essayez ensuite l’adaptateur sur un autre hôte. Vérifiez le câblage des paires SuperSpeed dans le produit fini et recherchez une éventuelle limitation du pilote ou du mode de fonctionnement.

## Vérifier que le trafic passe par l’adaptateur externe

La [documentation de iw](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html) décrit `tx bitrate` comme le dernier débit d’émission radio utilisé. Il varie selon le signal, la largeur de canal et la modulation. Lancez `iperf3 -s` sur un poste relié au réseau local par câble. Remplacez les deux adresses d’exemple par l’adresse IPv4 de l’adaptateur externe puis par celle du serveur.

```bash
src=192.0.2.20
peer=192.0.2.10
ip -4 route get "$peer" from "$src"
# Check the route and interface before running the next lines.
iperf3 -c "$peer" -B "$src" -t 20
iperf3 -c "$peer" -B "$src" -t 20 -R
```

Commencez par exécuter uniquement la consultation de route. Le champ `dev` doit indiquer l’interface sans fil identifiée précédemment. Si le trafic passe par Ethernet, la radio intégrée ou un VPN, corrigez le routage avant la mesure. Parmi les [options de iperf3](https://software.es.net/iperf/invoking.html), `-B` fixe l’adresse locale. Par défaut, le Sige7 envoie les données au serveur. Avec `-R`, le serveur envoie les données au Sige7. Comparez les moyennes côté réception dans les deux sens.

## Poursuivre le diagnostic selon le résultat

**L’USB atteint 5000M mais le débit TCP reste faible.** Gardez le même emplacement et le même point d’accès. Vérifiez le signal, le débit radio, la liaison filaire du serveur et la charge du processeur. Si vous visez plus de 1 Gbit/s, un port Gigabit entre le point d’accès et le serveur limitera aussi le test. Le [guide des performances USB](/fr/articles/159-rockchip-usb-performance/) propose d’autres vérifications.

**L’USB reste à 480M mais la mesure dépasse 480 Mbit/s.** Contrôlez de nouveau le numéro de périphérique, la route et les unités. Le débit utile d’un flux TCP unidirectionnel traversant ce même segment USB 2.0 ne peut pas dépasser le débit brut du bus.

Consignez sur une ligne l’interface, l’identifiant du périphérique, la vitesse USB, le point d’accès et les deux résultats TCP. Après une mise à jour de l’image ou un changement de concentrateur, vous pourrez identifier la valeur qui a changé.

Les données des modules proviennent de *Rockchip Wi-Fi BT Situation*, Ver2.2 (2026-07-09), pages 1–2. La page 1 définit les états et décrit l’AP6684P. La page 2 mentionne le MWH701S.
