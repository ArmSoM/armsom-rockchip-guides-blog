---
title: Alerte sur /dev/sdb dans un NAS Sige7. Quelle baie SATA faut-il vérifier ?
description: Sur un NAS ArmSoM Sige7, comparez le WWN, le numéro de série et le chemin ID_PATH avant et après un redémarrage pour retrouver le disque signalé par Linux.
excerpt: Sur un NAS ArmSoM Sige7, comparez le WWN, le numéro de série et le chemin ID_PATH avant et après un redémarrage pour retrouver le disque signalé par Linux.
translation_key: sige7-nas-sata-drive-bay-mapping
slug: sige7-nas-sata-drive-bay-mapping
lang: fr
date: '2026-12-22'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NAS
- Linux
- PCIe
- SATA
- udev
image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image_alt: Dans la baie 03 du NAS Sige7 à quatre disques, le WWN W7 et le chemin P2 restent identiques au redémarrage tandis que le nom passe de sdb à sdc
---

Cette nuit, la supervision a signalé des erreurs de lecture sur `/dev/sdb`. Depuis, le NAS a redémarré. **Retrouvez le WWN ou le numéro de série unique enregistré au moment de l’alerte, puis comparez le chemin de connexion actuel au plan des baies.** Si vous ne disposez que de l’ancien nom, suspendez le remplacement. Aujourd’hui, `/dev/sdb` peut désigner un autre disque.

Prenons un [ArmSoM Sige7](https://www.armsom.org/sige7) équipé du RK3588. La [documentation de la carte](https://docs.armsom.org/armsom-sige7) indique que le connecteur M.2 Key M fournit une liaison PCIe 3.0 ×4. Cet exemple suppose que vous avez validé séparément le contrôleur PCIe vers SATA, son pilote, les câbles et l’alimentation des disques. Un câble passif ne convertit pas le protocole. Il faut un système Linux avec systemd-udev, util-linux et Python 3.8 ou ultérieur, ainsi qu’un contrôleur qui présente chaque disque individuellement.

## 1. Distinguer le disque de son emplacement

Rockchip décrit des puces SATA raccordées à plusieurs contrôleurs PCIe. Lorsque leur initialisation se déroule en parallèle, l’ordre de mise en service peut changer et modifier les noms de groupes entiers de disques. Le plan des baies reste utile avec une seule carte. Un changement de nom ne suffit pas à diagnostiquer une panne du contrôleur.

![Dans la baie 03 du NAS Sige7 à quatre disques, le WWN W7 et le chemin P2 restent identiques au redémarrage tandis que le nom passe de sdb à sdc](/assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp)

*W7 et P2 sont abrégés pour cet exemple. Le numéro 03 est inscrit sur le boîtier. Seule la vérification du câblage permet de l’associer au chemin P2.*

Avant de créer la grappe, vérifiez chaque baie avec un disque de réserve dont le numéro de série est lisible. Arrêtez proprement le système et coupez l’alimentation avant chaque déplacement. Reportez le numéro de la baie sur le tiroir et aux deux extrémités du câble. Une fois les disques définitifs installés, conservez sur une autre machine les numéros de série complets, les WWN, les chemins, les numéros de baie et une photo du câblage.

- **Quel disque ?** Vérifiez `ID_WWN` et le lien correspondant sous `/dev/disk/by-id/`. À défaut de WWN, assurez-vous que `ID_SERIAL_SHORT` est unique et correspond à l’étiquette. Le clonage d’un système de fichiers peut dupliquer son UUID.
- **Quel raccordement ?** Consultez `ID_PATH` et `/dev/disk/by-path/`. Vérifiez de nouveau après un changement de connecteur, de carte ou de câble. Permuter deux câbles côté boîtier peut modifier la correspondance des baies même si les chemins restent identiques sous Linux.

## 2. Relever l’inventaire en lecture seule à chaque démarrage

Attendez que tous les disques attendus soient alimentés et détectés. Remplacez `sdb` par le nom actuel du disque entier. Les commandes donnent la liste des périphériques, les propriétés udev puis le chemin vers le contrôleur parent dans sysfs.

```bash
udevadm settle && lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,WWN,TRAN
udevadm info --query=property --name=/dev/sdb
readlink -f /sys/class/block/sdb
```

`udevadm settle` attend que la file d’événements en cours se vide. D’autres disques peuvent encore apparaître. Enregistrez le script sous `bays.py`. Il interroge les disques entiers de type `sdX` et ignore les partitions et les disques NVMe. Des disques USB ou SAS peuvent figurer dans le relevé. Sélectionnez les chemins du contrôleur concerné lors de la lecture. Si un RAID matériel ne présente que des volumes logiques, consultez son propre inventaire des baies.

```python
from datetime import datetime, timezone
from pathlib import Path
import re
import subprocess

subprocess.run(["udevadm", "settle"], check=True)
boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
stamp = datetime.now(timezone.utc).isoformat()
rows = []
for node in Path("/sys/class/block").glob("sd*"):
    if not re.fullmatch(r"sd[a-z]+", node.name):
        continue
    dev = "/dev/" + node.name
    raw = subprocess.check_output(
        ["udevadm", "info", "--query=property", "--name=" + dev],
        text=True
    )
    props = dict(s.split("=", 1) for s in raw.splitlines() if "=" in s)
    keys = ("ID_PATH", "ID_WWN", "ID_SERIAL_SHORT")
    rows.append([props.get(k) or "-" for k in keys] + [dev])

if not rows:
    raise SystemExit("No sd disks found")
print("#", stamp, boot)
print("PATH", "WWN", "SERIAL", "DEVICE", sep="\t")
for row in sorted(rows):
    print(*row, sep="\t")
```

Dans un répertoire de confiance, choisissez des noms de fichiers encore disponibles. Conservez une copie du premier relevé hors du NAS. La première ligne indique l’heure UTC et l’identifiant de démarrage pour le rapprochement avec les alertes.

```bash
python3 bays.py > boot-A.tsv && cat boot-A.tsv
```

Au prochain redémarrage planifié, laissez le câblage en place et attendez que tous les disques soient prêts. Si une commande échoue ou qu’un périphérique apparaît ou disparaît pendant le relevé, écartez ce résultat et recommencez.

```bash
python3 bays.py > boot-B.tsv && diff -u boot-A.tsv boot-B.tsv
```

Les premières lignes seront différentes. Le code de retour 1 de `diff` indique la présence de différences. Comparez les lignes de données. Un tiret signale une propriété absente et ne permet pas d’identifier un disque.

## 3. Comparer les relevés dans les deux sens

Prenons le relevé `03 / P2 / W7 / sdb` au moment de l’alerte. Cherchez d’abord W7, puis vérifiez quel disque occupe P2.

| Observation actuelle | Vérification suivante |
|---|---|
| W7 sur P2, désormais sdc | Si le câblage est inchangé et l’identifiant unique, examinez l’historique des erreurs du disque de la baie 03. Le nouveau nom ne prouve pas la disparition du défaut. |
| W7 sur P4 | Consultez les interventions sur les câbles et le contrôleur. Vérifiez de nouveau la correspondance entre ports et tiroirs. |
| W9 sur P2 | Consultez le journal des remplacements et cherchez W7 sur tous les chemins. |
| W7 absent ou identifiants en double | Suspendez le remplacement. Vérifiez l’alimentation, les liaisons, la transmission des identifiants par le contrôleur et les étiquettes. |

Même avec quatre disques visibles, un membre d’origine peut manquer. Si W1, W3, W5, W7 deviennent W1, W3, W5, W9, la soustraction du nouvel ensemble à l’ancien laisse W7. La comparaison inverse fait ressortir W9. Le simple décompte masque ces deux changements.

## 4. Dernières vérifications avant le retrait

Recoupez l’heure de l’alerte et l’identifiant de démarrage avec le nom du disque à cet instant. Une déconnexion suivie d’une reconnexion peut modifier ce nom sans redémarrage. Configurez la supervision pour consigner le WWN, le numéro de série et le chemin à chaque alerte. Comparez l’étiquette physique, l’historique des interventions et le chemin actuel. Si le disque est hors ligne, vérifiez aussi les enregistrements de la grappe et le repère du tiroir.

Contrôlez les sauvegardes, la redondance et l’état de la reconstruction. Suivez la procédure de maintenance du système de stockage. Si le remplacement à chaud n’est pas validé sur toute la chaîne, arrêtez proprement le système et coupez l’alimentation.

## 5. Sources et lectures complémentaires

- Rockchip, *Rockchip Linux PCIe Trouble Shooting Guide*, RK-KF-YF-C63, V1.0.0 (2026-03-05), §2.6.1, p. 50–51. Le guide explique l’ordre de détection. Le plan des baies et le script sont des exemples conçus pour cet article.
- Manuels Linux de [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) et [udevadm](https://man7.org/linux/man-pages/man8/udevadm.8.html).
- [Ressources PCIe Rockchip et dépannage](/fr/articles/107-rockchip-pcie/) · [Câblage d’un NAS Sige7 à deux disques](/fr/articles/pi5-sige7-nas-wiring/).
