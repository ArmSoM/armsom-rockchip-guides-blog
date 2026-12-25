---
title: 'CSI-2 sur Sige5 : pourquoi 12 µs par ligne de pixels et 33 ms par image ?'
description: Calculez le temps de transfert RAW10 sur ArmSoM Sige5 avec le RK3576. Utilisez V4L2 et un oscilloscope pour distinguer durée utile, période de ligne et cadence des images.
excerpt: Calculez le temps de transfert RAW10 sur ArmSoM Sige5 avec le RK3576. Utilisez V4L2 et un oscilloscope pour distinguer durée utile, période de ligne et cadence des images.
translation_key: sige5-csi2-raw10-line-timing
slug: sige5-csi2-raw10-line-timing
lang: fr
date: '2026-12-25'
author: ArmSoM Editorial
category: camera
products:
- Sige5
tags:
- RK3576
- Linux
- V4L2
- CSI-2
- D-PHY
- RAW10
image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image_alt: Deux voies D-PHY transmettent une ligne RAW10 en 12 ou 30 microsecondes dans deux exemples. La ligne suivante commence après 29,63 microsecondes.
---

**Les 12 µs correspondent au transfert des pixels actifs d’une ligne. Les 33,33 ms séparent les débuts de deux images.** Multiplier la courte rafale visible à l’oscilloscope par 1080 laisse de côté les intervalles entre transferts. Placez d’abord les curseurs aux mêmes points de deux lignes voisines, puis élargissez la fenêtre temporelle pour repérer les débuts de deux images successives.

Prenons une [ArmSoM Sige5](https://www.armsom.org/sige5) équipée du RK3576 et du BSP Linux 6.1. La [documentation de la carte](https://docs.armsom.org/armsom-sige5) indique deux entrées MIPI CSI à quatre voies chacune. Pour le calcul, la caméra utilise deux voies de données sur une entrée. Nous supposons du RAW10 linéaire, un seul canal virtuel, un paquet long par ligne active et un départ à intervalle fixe. Vérifiez les modes disponibles dans la fiche du module.

## Identifier le mode transmis

Avec `v4l-utils`, suivez les liens actifs du capteur jusqu’au nœud de capture CIF en passant par le D-PHY et le récepteur CSI-2. Sur un montage à plusieurs caméras, commencez par [associer chaque canal VICAP à son connecteur](/fr/articles/rockchip-vicap-camera-channel-mapping/).

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

Remplacez ces chemins par le sous-périphérique du capteur et le nœud vidéo correspondant. Gardez la même session de terminal pour la capture.

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls-menus
v4l2-ctl -d "$C" --get-fmt-video
```

Relevez la profondeur des pixels dans le format du bus à la sortie du capteur. En mémoire, un tampon peut contenir un mot de 16 bits par pixel ou des données converties en NV12. Son pas de ligne donnerait alors un calcul erroné du trafic sur le bus. Comparez le nombre de voies avec le [routage de la carte](/fr/articles/rk3576-camera-hardware-design/), les points de connexion de l’arbre de périphériques et le mode actif du capteur.

Si V4L2 affiche `link_frequency` sous forme de menu d’entiers, cherchez la valeur en Hz correspondant à l’indice courant. À défaut, consultez le tableau des modes du capteur. Selon la [formule du D-PHY](https://docs.kernel.org/driver-api/media/tx-rx.html), une fréquence de liaison de 400 MHz donne 800 Mb/s par voie. Distinguez cette fréquence de l’horloge de référence du capteur et de la cadence de lecture de la matrice.

## La ligne suivante peut-elle partir à temps ?

Prenons 1920 × 1080 à 30 images/s avec 1125 lignes au total, intervalle de suppression verticale compris. En RAW10, quatre pixels occupent cinq octets. Chaque ligne transporte `1920 ÷ 4 × 5 = 2400` octets. Avec un débit total de 1600 Mb/s sur deux voies, les 19200 bits utiles prennent 12 µs.

Une image dure `1 ÷ 30` seconde. En divisant par 1125, on obtient une période de ligne proche de 29,63 µs. Le mode du capteur fixe le nombre total de lignes. La hauteur de sortie seule exclut la suppression verticale. En cas de recadrage ou de regroupement de pixels, vérifiez longueur de ligne, intervalles de suppression et cadence de lecture avec le [modèle temporel du capteur](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html).

![Deux voies D-PHY transmettent une ligne RAW10 en 12 ou 30 microsecondes dans deux exemples. La ligne suivante commence après 29,63 microsecondes.](/assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp)

*La période de ligne reste identique. En haut, il reste 17,63 µs. En bas, les pixels seuls dépassent le délai de 0,37 µs.*

Essayons une fréquence théorique de 160 MHz. Le débit cumulé de 640 Mb/s dépasse la moyenne de 622,08 Mb/s des pixels actifs. Pourtant, il faut 30 µs par ligne. La ligne suivante aurait déjà dû partir. À cette cadence fixe, les pixels seuls exigent `19200 × 1125 × 30 = 648 Mb/s`. Les en-têtes, les sommes de contrôle et les transitions en mode haute vitesse prennent du temps supplémentaire.

Exécutez ce calcul en Python 3 sur un ordinateur. Une valeur `margin` négative élimine la combinaison. Une valeur positive indique le temps disponible pour le protocole et les pauses.

```python
w, h, fps, vtotal = 1920, 1080, 30, 1125
lanes, bpp = 2, 10
assert w % 4 == 0 and vtotal >= h
line_bits = w * bpp
line_us = 1e6 / (fps * vtotal)
print("bytes/line", line_bits // 8)
print("payload Mb/s", line_bits * h * fps / 1e6)
print("line us", round(line_us, 3))
print("frame ms", round(1000 / fps, 3))

for link_mhz in (400, 160):
    total_mbps = 2 * link_mhz * lanes
    payload_us = line_bits / total_mbps
    print(f"{total_mbps} Mb/s  {payload_us:.2f} us  "
          f"margin {line_us - payload_us:+.3f} us")
```

## Faire trois mesures à l’oscilloscope

1. Sur une voie de données, commencez à 5 µs par division et repérez une rafale à haute vitesse. Son enveloppe inclut généralement des données de service et dépasse la durée utile calculée. Une horloge continue seule ne marque pas les limites de ligne.
2. Dans la zone active de l’image, mesurez du début du premier paquet au début du onzième paquet comparable. Divisez par 10 pour obtenir la moyenne de dix intervalles. Évitez la suppression verticale.
3. Passez à 10 ms par division et mesurez l’écart entre deux débuts d’image du même canal virtuel. En cas de doute, repérez les paquets de début d’image avec un décodeur de protocole. La largeur de la rafale seule ne permet pas d’identifier le type de données.

Une fois la chaîne configurée et le nœud de capture libre, enregistrez le journal du noyau avant le test. Capturez 300 images et comparez les nouveaux messages. À 30 images/s, comptez environ 10 secondes plus le délai de démarrage et d’ordonnancement.

```bash
v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
  --stream-count=300 --stream-to=/dev/null
dmesg | grep -Ei 'rkcif|csi.?2|dphy|sot|ecc|crc' | tail -n 40
```

## Choisir la prochaine vérification

| Observation | Priorité |
| --- | --- |
| Rafale longue | Profondeur et voies actives |
| Période de ligne élevée | Longueur et cadence des pixels |
| Lignes stables, images plus lentes | Suppression verticale et exposition automatique |
| Périodes correctes, erreurs | Récepteur et qualité du signal |

Si de nouvelles erreurs SoT, ECC ou CRC apparaissent, comparez le débit émis à la configuration du récepteur et vérifiez le raccordement de la nappe. Pour essayer un débit inférieur, sélectionnez un mode complet du capteur et accordez les deux extrémités. Modifier le récepteur seul ne change pas le débit émis.

Consignez le mode, le nombre de voies, les deux périodes, les images reçues et les nouvelles erreurs. Répétez la capture. Les périodes doivent respecter les tolérances du module et chaque série doit fournir 300 images sans nouvelle erreur de liaison. Si seule l’application perd des images, vérifiez les [tampons et la mémoire disponible](/fr/articles/rk3576-camera-memory-budget/).

## Périmètre et sources

Rockchip, *MIPI CSI2 Waveform Analysis (FAE)*, v1.0 (2022-09-04), version de travail, p. 1, 4–9 et 11–14. Les valeurs proviennent d’un calcul illustratif, sans mesure sur carte. Pour le C-PHY, le HDR à expositions multiples, les canaux virtuels entrelacés ou les ponts à mémoire tampon, adaptez le calcul à la séquence réelle des paquets.
