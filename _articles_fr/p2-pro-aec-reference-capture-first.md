---
title: Pourquoi la référence AEC du P2 Pro est-elle muette quand la capture démarre en premier ?
description: Inversez l’ordre de démarrage des flux ALSA et cherchez deux tonalités de durées différentes pour contrôler l’horloge, le gain et les canaux avant de régler l’AEC.
excerpt: Inversez l’ordre de démarrage des flux ALSA et cherchez deux tonalités de durées différentes pour contrôler l’horloge, le gain et les canaux avant de régler l’AEC.
translation_key: p2-pro-aec-reference-capture-first
slug: p2-pro-aec-reference-capture-first
lang: fr
date: '2026-12-23'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308B-S
- Linux
- ALSA
- AEC
- Audio
image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image_alt: Les deux flux durent huit secondes chacun. Les tonalités de référence commencent vers 5 et 7 secondes en A, vers 1 et 3 secondes en B.
---

Un terminal vocal commence à écouter dès la mise sous tension. Quelques secondes plus tard, il diffuse une annonce. Le microphone la capte et le correspondant entend un écho. Si la lecture commence en premier, l’écho disparaît. **Examinez séparément le signal du microphone et la référence de lecture à l’entrée de l’annuleur d’écho acoustique (AEC).** Si la référence manque seulement quand la capture démarre en premier, comparez les fréquences d’échantillonnage actives, les sources d’horloge et les gains de lecture avant de régler le filtre.

Prenons un [ArmSoM P2 Pro](https://www.armsom.org/p2pro) équipé du RK3308B-S. La [documentation matérielle](https://docs.armsom.org/armsom-p2pro) décrit les entrées MIC, PDM/I²S et les sorties ligne du connecteur à 40 broches. Le montage doit déjà acheminer une prise analogique du signal de sortie ou une copie numérique de la lecture vers un canal de capture. Un micro et un haut-parleur seuls ne fournissent pas cette référence indépendante. Le guide Rockchip couvre Linux 4.19, 5.10 et 6.1. Il faut ALSA en duplex intégral, les fichiers d’état PCM accessibles en lecture, Bash, alsa-utils, diff et Python 3.

## 1. Identifier le canal de référence

Suivez les voies du micro et du retour sur le schéma et dans la configuration du pilote. Lorsque la lecture est arrêtée, parler dans le micro devrait laisser la référence numérique silencieuse. Pendant la lecture, le micro peut aussi capter les tonalités par voie aérienne. Deux formes d’onde semblables ne suffisent donc pas à identifier le retour.

```bash
uname -r
cat /proc/asound/cards
arecord -l
aplay -l
```

L’exemple utilise 48 kHz, S16_LE, deux canaux en lecture et quatre en capture. Adaptez ces valeurs au matériel. Avec plusieurs DAI, `capture,channel-mapping = <2 2>` donne quatre canaux de capture au total sans indiquer lequel porte la référence. En cas de message `Channels count non available`, vérifiez d’abord la répartition des canaux et les limites du pilote.

## 2. Inverser l’ordre avec le même fichier

Dans un répertoire vide, générez huit secondes de PCM stéréo. Une tonalité de 1 kHz démarre à 3 s pendant une seconde, puis reprend à 5 s pendant une demi-seconde. La crête de 2048 correspond à environ −24 dBFS. Commencez à faible volume, vérifiez que le signal est propre et sans écrêtage, puis conservez le même volume et le même routage.

```bash
python3 - <<'PY'
import math, struct
fs = 48000
with open("probe.raw", "wb") as f:
    for n in range(8 * fs):
        t = n / fs
        on = 3 <= t < 4 or 5 <= t < 5.5
        phi = 2 * math.pi * 1000 * t
        v = round(2048 * math.sin(phi)) if on else 0
        f.write(struct.pack("<hh", v, v))
PY
```

![Les deux flux durent huit secondes chacun. Les tonalités de référence commencent vers 5 et 7 secondes en A, vers 1 et 3 secondes en B.](/assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp)

*L’axe supérieur part du démarrage du premier flux de chaque essai. Les temps inscrits dans les barres vertes partent du début de chaque enregistrement. Le vert clair indique les positions attendues hors latence.*

Enregistrez le bloc suivant dans `ab.sh`. Indiquez les numéros de carte et de périphérique de capture dans `C,D`, ceux de lecture dans `P,Q` et le nombre de canaux de capture dans `N`. Lancez `bash ab.sh`. Les périphériques `hw:` doivent être libres et accepter directement ces paramètres. Avant de fermer l’application en défaut, relevez ses paramètres pour les comparer à ceux de cet essai à fréquence fixe.

```bash
set -eu
C=0 D=0
P=0 Q=0
N=4
record() {
  arecord -D "hw:$C,$D" -t raw -f S16_LE -r 48000 \
    -c "$N" -d 8 "$1.raw"
}
play() {
  aplay -D "hw:$P,$Q" -t raw -f S16_LE -r 48000 \
    -c 2 probe.raw
}
run() {
  if [ "$1" = A ]; then
    record A & a=$!
    sleep 2
    play & b=$!
  else
    play & a=$!
    sleep 2
    record B & b=$!
  fi
  sleep 3.4
  for p in /proc/asound/card"$C"/pcm"$D"c/sub* \
           /proc/asound/card"$P"/pcm"$Q"p/sub*; do
    echo "$p"
    cat "$p/status" "$p/hw_params"
  done > "$1.pcm"
  amixer -c "$P" contents > "$1.mix"
  wait "$a"
  wait "$b"
}
run A
sleep 2
run B
cat A.pcm B.pcm
diff -u A.mix B.mix || test "$?" -eq 1
```

Chaque essai conserve les échantillons bruts, les paramètres PCM et l’état du mixeur de lecture. Dans `A.pcm` et `B.pcm`, repérez les flux de capture (`c`) et de lecture (`p`) simultanément en état `RUNNING`. Comparez `rate`, `format` et `channels`. Si vous ne voyez que `closed`, si un xrun survient ou si une commande échoue, corrigez d’abord le fonctionnement des flux et recommencez.

## 3. Retrouver les deux tonalités

Les flux se chevauchent pendant environ six secondes. En A, la capture précède la lecture de deux secondes. Les tonalités devraient démarrer vers 2 + 3 = 5 s et 7 s dans le fichier. En B, la lecture a deux secondes d’avance. Cherchez les débuts vers 1 s et 3 s. Le démarrage et les tampons ajoutent un léger décalage. Comparer les fichiers à 1 s ferait passer le silence normal de A pour une panne.

Le lecteur suivant affiche la valeur absolue maximale par canal et par tranche de 0,25 s. Remplacez `4` sur la première ligne par la valeur de `N`. Pour quatre canaux, on attend 48 000 × 8 × 4 × 2 = 3 072 000 octets. La taille ne renseigne que sur la quantité de données.

```bash
python3 - 4 <<'PY'
from array import array
from pathlib import Path
import sys
nc, step = int(sys.argv[1]), 12000
for name in ("A.raw", "B.raw"):
    x = array("h")
    x.frombytes(Path(name).read_bytes())
    if sys.byteorder != "little":
        x.byteswap()
    if len(x) != 8 * 48000 * nc:
        raise SystemExit("Check size: " + name)
    for ch in range(nc):
        s = x[ch::nc]
        peaks = []
        for k in range(0, len(s), step):
            chunk = s[k:k+step]
            peaks.append(max(map(abs, chunk)))
        print(name, "ch", ch + 1, *peaks)
PY
```

Chaque numéro de canal est suivi de 32 valeurs. En comptant à partir de un, une référence numérique idéale monte dans les fenêtres 21–24 et 29–30 en A, puis 5–8 et 13–14 en B. Pour un retour analogique, recherchez une plage longue et une courte au-dessus du bruit de fond. Une valeur non nulle ne suffit pas.

## 4. Choisir la vérification suivante

| Observation | Contrôle |
|---|---|
| Seul A perd la référence et le micro fonctionne | Si l’horloge I²S est commune, vérifier si le second flux change la fréquence. Garder une fréquence matérielle commune et rééchantillonner en amont si nécessaire. Deux fréquences affichées identiques ne prouvent pas que l’horloge est la même. |
| Le gain de lecture varie | Comparer les commutateurs et gains dans les deux fichiers `.mix`. Le niveau du retour analogique peut être trop faible. Refaire les essais au même gain sans écrêtage. |
| La référence manque dans les deux cas | Vérifier l’ordre des canaux, la prise analogique ou la commande de bouclage numérique. Confirmer que les tonalités arrivent bien à la sortie choisie. |
| Le motif apparaît dans les deux cas mais l’écho persiste | Refaire une capture à l’entrée AEC de l’application. Vérifier le mixage, le rééchantillonnage, le retard de la référence et la dérive à long terme. |

**Pour valider le trajet du signal**, nous proposons trois essais par ordre de démarrage. Les deux tonalités doivent être identifiables à chaque fois sur la référence, avec un micro indépendant et sans débordement ni sous-alimentation des tampons. Évaluez ensuite l’annulation avec de la parole réelle, d’abord dans un seul sens puis avec les deux interlocuteurs parlant en même temps.

## 5. Références et essais complémentaires

- Rockchip, *Rockchip\_Developer\_Guide\_AEC\_Audio\_CN*, V1.0.0 (2026-05-06), p. 1, 3–4, 7, 12, 27–28, en particulier les sections 4.2–4.4.
- [Fichiers d’état ALSA sous Linux](https://docs.kernel.org/sound/designs/procfile.html) · [Options d’arecord et d’aplay](https://manpages.debian.org/bookworm/alsa-utils/arecord.1.en.html)
- [Canaux micro du P2 Pro](/fr/articles/p2pro-alsa-input-channel-map/) · [Mesurer la dérive avec deux repères](/fr/articles/p2-pro-audio-clock-drift-two-markers/) · [Étalonnage du gain et réglage VQE](/fr/articles/rockchip-audio-algorithm-effect-tuning/)
