---
title: L’exposition change-t-elle sur la Sige7 ? Vérifier le RAW du RK3588
description: Sur ArmSoM Sige7, capturez trois images RAW via RKCIF à gain fixe. La médiane des pixels verts aide à distinguer la réponse du capteur du traitement de l’ISP.
excerpt: Sur ArmSoM Sige7, capturez trois images RAW via RKCIF à gain fixe. La médiane des pixels verts aide à distinguer la réponse du capteur du traitement de l’ISP.
translation_key: sige7-rk3588-raw-exposure-test
slug: sige7-rk3588-raw-exposure-test
lang: fr
date: '2026-12-24'
author: ArmSoM Editorial
category: camera
products:
- Sige7
tags:
- RK3588
- Linux
- V4L2
- Bayer
- RKCIF
image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image_alt: À gain fixe, les réglages d’exposition 100, 200 et 100 donnent dans cet exemple des médianes de 224, 384 et 226
---

Vous passez `exposure` de 100 à 200. Le pilote renvoie bien 200, mais la charte grise semble toujours aussi sombre dans l’aperçu. **Fixez le gain et capturez trois images RAW via RKCIF avec une pose courte, une pose longue, puis la même pose courte.** Si la deuxième image s’éclaircit et que la troisième retrouve le niveau initial, le capteur réagit. Examinez ensuite l’exposition automatique et la courbe de tonalité de l’aperçu.

L’exemple prend pour cible le RK3588 de l’[ArmSoM Sige7](https://www.armsom.org/sige7) avec le BSP Rockchip sous Linux 5.10. Vérifiez le connecteur et l’image système dans la [documentation Sige7](https://docs.armsom.org/armsom-sige7). Il faut une seule caméra en mode Bayer linéaire avec exposition manuelle et capture RAW indépendante via CIF. Le calcul ci-dessous exclut les webcams USB, les modules à sortie YUV et le HDR à expositions multiples.

## Identifier le capteur et le nœud de capture

Utilisez `v4l-utils` pour examiner tous les périphériques multimédias. Suivez les liens actifs du capteur à travers le D-PHY et le récepteur CSI-2 jusqu’à l’entité `stream_cif_mipi_id*` correspondante. Le sous-périphérique du capteur reçoit la consigne. Le nœud vidéo CIF fournit les pixels. Le flux NV12 de `rkisp_mainpath` a déjà traversé l’ISP.

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Remplacez les exemples `S` et `C` par les chemins de votre carte. Restez dans la même session Bash. Si le capteur manque, [vérifiez le graphe multimédia](/fr/articles/pi-camera-to-rk-media-graph/) avant de toucher aux réglages.

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls
v4l2-ctl -d "$C" --list-formats-ext
v4l2-ctl -d "$C" --get-fmt-video
```

Relevez les limites et le pas de `exposure`, les valeurs de `analogue_gain` et `vertical_blanking`, le FourCC actif, les dimensions et le champ Bytes per Line. Vérifiez que les trois commandes sont disponibles et que la caméra fournit des images dans le mode voulu. La valeur 100 ne signifie pas forcément 100 microsecondes. Vérifiez les unités du pilote et relisez les limites après tout changement de mode ou de suppression verticale.

## Revenir au temps de pose initial

Placez une charte grise mate et immobile sous un éclairage stable sans scintillement. Centrez une zone uniforme. Sur le banc d’essai, suspendez l’aperçu et les processus AIQ ou d’exposition automatique susceptibles d’écrire les réglages. Fixez l’ouverture, les gains analogique et numérique et la période de trame. Prenez plusieurs clichés à A pour évaluer la dispersion habituelle.

![À gain fixe, les réglages d’exposition 100, 200 et 100 donnent dans cet exemple des médianes de 224, 384 et 226](/assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp)

*Le retour au réglage initial permet de vérifier que la luminosité suit l’exposition. Les valeurs illustrent le calcul.*

Choisissez deux valeurs autorisées sans saturation. L’exemple suppose que 100 et 200 conviennent et ignore les 8 premières images à chaque démarrage du flux. Augmentez ce nombre si la réponse est lente. Travaillez dans un nouveau dossier accessible en écriture. Le sous-shell crée `raw-aba` et tente de rétablir l’exposition d’origine à la sortie.

```bash
(
  set -eu
  A=100
  B=200
  get_exp() {
    v4l2-ctl -d "$S" --get-ctrl=exposure | awk '$1=="exposure:" {print $2}'
  }
  old=$(get_exp)
  case "$old" in ''|*[!0-9]*) exit 1 ;; esac
  mkdir raw-aba
  cd raw-aba
  trap 'v4l2-ctl -d "$S" --set-ctrl="exposure=$old"' EXIT
  shot() {
    v4l2-ctl -d "$S" --set-ctrl="exposure=$2"
    test "$(get_exp)" = "$2"
    v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
      --stream-skip=8 --stream-count=1 --stream-to="$1.raw"
    test -s "$1.raw"
    v4l2-ctl -d "$S" --get-ctrl=exposure,analogue_gain,vertical_blanking
    test "$(get_exp)" = "$2"
  }
  shot A1 "$A"
  shot B "$B"
  shot A2 "$A"
)
```

Comparez les trois réglages après chaque prise. Écartez la série si le gain ou la suppression verticale varie ou si la relecture échoue. Le pilote peut renvoyer une valeur en cache et recharger les registres au démarrage du flux. En cas de doute, relisez les commandes pendant une acquisition continue et vérifiez l’ordre des écritures. Contrôlez le retour à l’exposition d’origine avant de relancer les services.

## Mesurer le vert sans inclure les octets de remplissage

Avec le [format BG10 standard](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb10.html), chaque échantillon occupe les 10 bits de poids faible d’un mot de 16 bits en petit-boutiste. Adaptez le lecteur pour du RAW10 compacté, des bits alignés à gauche, un en-tête de fichier ou un autre motif Bayer. À 1920 pixels, une ligne contient 3840 octets utiles. Un pas de 4096 ajoute 256 octets de remplissage. Pour 1080 lignes, le fichier occupe `4096 × 1080 = 4423680` octets.

Lancez Python 3 depuis le dossier parent de `raw-aba`. Indiquez la largeur, la hauteur et le pas de ligne en octets. Le script sélectionne les deux positions vertes du motif Bayer au centre sur 128 × 128 pixels. Il affiche le nom de la prise, la médiane de 8192 échantillons verts et le nombre de valeurs à 1023. Les contrôles de longueur et des bits de poids fort ne détectent qu’une partie des erreurs de format.

```python
from pathlib import Path
from statistics import median
from struct import unpack_from

w, h, stride = 1920, 1080, 4096
if stride < 2*w or min(w, h) < 128 or stride % 2:
    raise ValueError("Check BG10 geometry")
x0, y0 = (w//2 - 64) & ~1, (h//2 - 64) & ~1
for name in ("A1", "B", "A2"):
    data = Path("raw-aba", name + ".raw").read_bytes()
    if len(data) != stride*h:
        raise ValueError("Check frame length and stride")
    green = []
    for dy in range(128):
        row = unpack_from("<128H", data, (y0+dy)*stride + 2*x0)
        if max(row) > 1023:
            raise ValueError("Check packing or bit alignment")
        green.extend(row[1-(dy % 2)::2])
    print(name, median(green), green.count(1023))
```

Avec un niveau de noir hypothétique de 64, les médianes 224, 384 et 226 donnent 160, 320 et 162 après correction. Le rapport entre B et A1 vaut 2 et A2 dépasse A1 de 2 unités. Pour attendre un doublement, il faut connaître le niveau de noir réel, avoir une consigne proportionnelle au temps d’intégration et rester en régime linéaire. Ces données synthétiques illustrent le calcul sans fixer de seuil de réception.

## Choisir la prochaine vérification

| Observation | Vérification |
| --- | --- |
| B augmente et A2 revient dans la plage de A | Si le NV12 reste identique, examiner la prise de contrôle par AIQ et la courbe de tonalité de l’ISP. |
| Le RAW varie à peine | Écarter les ombres profondes, la saturation et une erreur de nœud. Vérifier les unités et les registres de démarrage. |
| A2 reste hors de la plage initiale | Vérifier le scintillement, le gain automatique et le délai de réponse. Ignorer davantage d’images. |
| Taille incorrecte ou valeur supérieure à 1023 | Suspendre le calcul. Vérifier le pas de ligne, le compactage et l’alignement des bits. |

Répétez la série. L’écart à B doit dépasser nettement la dispersion à A et A2 doit revenir dans cette plage. Selon le résultat, consultez les [commandes du pilote du capteur](/fr/articles/182-rockchip-camera-driver/) ou le [fonctionnement de l’exposition automatique et des algorithmes 3A](/fr/articles/077-rockchip-isp30-3a/).

## Périmètre et références

Rockchip, *Rockchip Quick Start For Camera*, V1.0.0 (2024-04-07), p. 1, 8–10, 11–12, 14 et 17–19. Le guide traite de plusieurs plateformes Rockchip à partir de Linux 4.19. La [documentation Linux sur les capteurs](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html) explique le lien entre la suppression verticale et la période de trame. Ce test de réponse ne remplace pas un étalonnage complet.
