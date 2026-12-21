---
title: Linux démarre avec des réglages vides. Enregistrer la configuration sur Forge1
description: Si la passerelle Forge1 monte la partition mais lit un fichier vide, vérifiez la troncature à l’ouverture. La récupération du système de fichiers peut laisser une écriture applicative inachevée.
excerpt: Si la passerelle Forge1 monte la partition mais lit un fichier vide, vérifiez la troncature à l’ouverture. La récupération du système de fichiers peut laisser une écriture applicative inachevée.
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: Chaque étape apporte une garantie distincte sur le fichier ou son nom.
---

## Séparer montage et contenu

Sur une copie de test, conservez résultats des écritures, journaux et taille du fichier. Le chemin correspond-il à un support persistant, à un espace temporaire ou à une couche réinitialisée au démarrage ? En cas d’erreur matérielle, préservez les données.

## Conserver l’ancienne version

Cet exemple Python utilise un fichier de démonstration dans le répertoire courant. Un seul processus crée un fichier temporaire à côté de la cible, vide le tampon puis synchronise le fichier. Il remplace le nom de façon atomique sur le même système de fichiers et synchronise le répertoire parent avant de signaler le succès.

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![Chaque étape apporte une garantie distincte sur le fichier ou son nom.](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*Chaque étape apporte une garantie distincte sur le fichier ou son nom.*

## Vérifier trois moments

Dans un dossier de test, arrêtez le processus avant remplacement et relisez la version initiale. Après remplacement, rouvrez le fichier et vérifiez la révision. Si la synchronisation du dossier échoue, le nom peut avoir changé sans garantie de persistance. Signalez l’échec et inspectez le résultat. Arrêter un processus ne simule pas une coupure électrique.

Passez de la révision 2 à 3 pendant qu’un processus garde le fichier ouvert. Il peut encore lire 2 alors qu’une nouvelle ouverture donne 3. À la notification de rechargement, le service doit rouvrir le fichier et vérifier son contenu.

**Peut-on appliquer cet exemple aux fichiers système ?**

Tenez compte des droits du fichier temporaire, du propriétaire, des étiquettes, des écritures concurrentes et des lecteurs ouverts. Testez sur un support récupérable.

## Documentation et articles associés

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · p. 4–6, 8–10
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Documentation matérielle](https://docs.armsom.org/armsom-forge1)
- [Protection contre les pertes de puissance de puces de roche: guide complet eMMC/UFS, seuil de protection et de remise en marche du PCIC](/fr/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
