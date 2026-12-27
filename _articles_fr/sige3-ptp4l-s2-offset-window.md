---
title: Pourquoi ptp4l peut-il afficher s2 avec plus de 6 µs de décalage ? Vérification sur Sige3
description: Deux journaux issus d’un RK3568 et d’un PC montrent comment vérifier l’horodatage matériel sur ArmSoM Sige3 et décider du début des acquisitions avec le P95 et le maximum.
excerpt: Deux journaux issus d’un RK3568 et d’un PC montrent comment vérifier l’horodatage matériel sur ArmSoM Sige3 et décider du début des acquisitions avec le P95 et le maximum.
translation_key: sige3-ptp4l-s2-offset-window
slug: sige3-ptp4l-s2-offset-window
lang: fr
date: '2026-12-27'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- PTP
- linuxptp
- Ethernet
- ptp4l
image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image_alt: Sur les 20 premières mesures, six dépassent 500 ns côté RK3568 et quatre côté PC. Les 20 suivantes respectent toutes la limite sur chaque client.
---

**Attendez plusieurs mesures consécutives dans la tolérance avant de déclencher la caméra.** Dans le journal de référence de Rockchip, le client RK3568 indique un décalage de 350 ns à la première apparition de `s2`. Dès la troisième mesure, il atteint 6221 ns, soit 6,221 µs. La boucle d’asservissement est verrouillée, mais le décalage estimé évolue encore. Avec une tolérance de 500 ns, un déclenchement dès le verrouillage serait prématuré.

Voici comment effectuer ce contrôle sur un [ArmSoM Sige3](https://www.armsom.org/sige3) équipé du RK3568B2 sous Linux 6.1. Nous avons recalculé les chiffres à partir des journaux de référence. Nous n’avons pas mesuré la précision du Sige3 pour cet exemple. Le seuil de 500 ns illustre le calcul. Fixez le vôtre selon la marge d’erreur admise pour l’acquisition.

## Quelle horloge fournit la date de capture ?

Deux postes horodatent le passage d’une pièce sur un convoyeur. Avec l’horodatage matériel, `ptp4l` ajuste l’horloge PTP matérielle (PHC) du port réseau client. Si le logiciel appelle `clock_gettime(CLOCK_REALTIME, ...)`, vérifiez [le sens de synchronisation et les échelles de temps de phc2sys](https://www.linuxptp.org/documentation/phc2sys/), puis mesurez séparément l’écart entre l’horloge système et la PHC. Si la caméra possède sa propre horloge, identifiez la source des horodatages du déclenchement et de l’exposition.

Repérez le port câblé dans la [documentation de la carte](https://docs.armsom.org/armsom-sige3). Remplacez `eth0` par son nom réel et relevez les versions du noyau et de linuxptp.

```bash
uname -r
ptp4l -v
ip -br link
nic=eth0
ethtool -T "$nic"
```

Vérifiez l’horodatage matériel en émission et en réception, la prise en charge des horodatages matériels bruts et un indice `PTP Hardware Clock` positif ou nul. Si un élément manque, examinez le [pilote Ethernet](/fr/articles/063-rockchip-linux-gmac/) et le [raccordement sur la carte](/fr/articles/rk3568-ethernet-rgmii-qsgmii-hardware/). Répétez ce contrôle pour chaque port. Analysez séparément les mesures avec horodatage logiciel.

## Enregistrer deux essais indépendants côté client

Dans l’essai A, le PC fournit l’heure et le RK3568 la suit. Pour B, inversez les rôles et conservez le journal du PC client. Accordez le domaine PTP, le transport et le mécanisme de mesure du délai. Utilisez le [guide de configuration PTP de GMAC](/fr/articles/062-rockchip-gmac-ptp1588/) pour établir une source stable. Vérifiez qu’un seul client tourne et que l’identité du maître sélectionné reste constante pendant chaque fenêtre.

Privilégiez les mesures individuelles du service existant. La commande suivante suppose un réseau d’essai isolé, UDPv4/E2E, le domaine 0 et l’absence de tout autre processus qui règle cette PHC. Un saut d’horloge est possible au démarrage. Travaillez dans un nouveau répertoire et arrêtez la commande avec Ctrl+C après avoir recueilli assez de mesures. Pour B, choisissez le port du nouveau client et remplacez le nom du fichier par `client-B.log`.

```bash
sudo ptp4l -i "$nic" -H -s -m -q 2>&1 | tee client-A.log
```

D’après le [manuel de ptp4l](https://www.linuxptp.org/documentation/ptp4l/), `-H` active l’horodatage matériel, `-s` impose le rôle de client et `-m -q` envoie les messages à la console en désactivant syslog. Lisez le décalage signé en nanosecondes après `master offset`. Le champ `path delay` estime le délai du trajet. Les valeurs monotones entre crochets servent à vérifier les intervalles sur une seule machine. Les deux hôtes ont des origines de temps différentes.

## Comment une moyenne de 81 ns masque six dépassements

Les [états de l’asservissement](https://github.com/richardcochran/linuxptp/blob/master/servo.h) et le [code de journalisation](https://github.com/richardcochran/linuxptp/blob/master/clock.c) de linuxptp distinguent `s0` sans verrouillage, `s1` pour une correction par saut et `s2` après verrouillage. Avec un critère de stabilité configuré, `s3` peut également apparaître. Prenons 40 mesures consécutives à partir de la première mesure verrouillée et séparons les rangs 1–20 et 21–40. À 1 Hz, environ 19 secondes séparent le premier et le dernier point de chaque fenêtre.

![Sur les 20 premières mesures, six dépassent 500 ns côté RK3568 et quatre côté PC. Les 20 suivantes respectent toutes la limite sur chaque client.](/assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp)

*Chaque bloc représente la valeur absolue d’un décalage. Une marque blanche sur fond orange signale un dépassement. Les deux colonnes correspondent à deux fenêtres successives du même essai.*

La moyenne signée de A1 vaut `1621 / 20 = 81,05 ns`. Les écarts de signes opposés se compensent. Classez plutôt les valeurs absolues de chaque fenêtre par ordre croissant. Par la méthode du rang le plus proche, le P95 occupe le rang `ceil(0,95 × 20) = 19` et le maximum le rang 20. Les deux valeurs sont en ns. La dernière colonne compte les mesures strictement supérieures à 500 ns.

| ID | P95 | Max | >500 |
|---|---:|---:|---:|
| A1 | 1875 | 6221 | 6/20 |
| A2 | 142 | 150 | 0/20 |
| B1 | 1422 | 1832 | 4/20 |
| B2 | 280 | 326 | 0/20 |

Seules A2 et B2 respectent la limite à chaque mesure. Le P95 écarte la valeur la plus élevée. Ces deux fenêtres ne suffisent pas pour recommander une attente fixe de 20 secondes après chaque démarrage.

## Refaire le calcul en Python

Enregistrez le code sous `windows.py`. Chaque fichier doit contenir un essai sur un seul port, avec des lignes de la forme `ptp4l[secondes.fraction]: master offset … s2 …` à environ 1 Hz. Si vous ne disposez que de résumés `rms`, recommencez la capture. Ces résumés ne permettent pas de reconstruire le percentile. Le script accepte les mesures successives `s2` et `s3`, signale toute perte de verrouillage ou tout intervalle hors de la plage 0,5–1,5 seconde et s’arrête à la quarantième mesure verrouillée. Contrôlez manuellement les changements de maître et les redémarrages.

```python
import re
import sys

row = re.compile(
    r'ptp4l\[(\d+\.\d+)\]:\s+master offset\s+'
    r'([+-]?\d+)\s+s(\d+)\b'
)
values = []
last = None
for line in sys.stdin:
    if 'master offset' not in line:
        continue
    match = row.search(line)
    if not match:
        sys.exit('Unexpected offset format')
    stamp, offset, state = match.groups()
    if state not in ('2', '3'):
        if values:
            sys.exit('Lock lost or unknown state')
        if state in ('0', '1'):
            continue
        sys.exit('Unknown state')
    t = float(stamp)
    if last is not None and not 0.5 <= t - last <= 1.5:
        sys.exit('Check sample interval')
    last = t
    values.append(abs(int(offset)))
    if len(values) == 40:
        break

if len(values) != 40:
    sys.exit('Need 40 locked samples')
print('window p95_ns max_ns over_500')
for i in (0, 20):
    x = sorted(values[i:i + 20])
    print(i // 20 + 1, x[18], x[19], sum(v > 500 for v in x))
```

```bash
python3 windows.py < client-A.log
python3 windows.py < client-B.log
```

Chaque ligne donne le numéro de fenêtre, le P95, le maximum et le nombre de dépassements. Pour une autre période de synchronisation, relevez la cadence réelle du journal avant d’adapter le contrôle des intervalles. Gardez les essais discontinus dans des fichiers distincts.

## Donner le feu vert à l’acquisition

Fixez au préalable la durée d’observation et le nombre de dépassements tolérés. Dans cet exemple, autorisez la capture après 20 mesures consécutives dans la tolérance. Reprenez le décompte à zéro en cas de perte de verrouillage, de changement de source, de mesure manquante ou de dépassement. En production, surveillez une fenêtre glissante en continu. Le script hors ligne se limite à deux fenêtres.

Si les journaux semblent corrects mais que les événements restent décalés, contrôlez l’horloge de l’application, puis cherchez un biais lié à l’asymétrie des trajets aller et retour. Envoyez une même impulsion externe aux entrées de capture adaptées des deux appareils, compensez le retard des câbles et comparez les horodatages sous la charge réseau habituelle. Vous testez ainsi toute la chaîne d’acquisition.

Les données proviennent de Rockchip, *ptp1588测试.pdf*, pages 1–4, sections 1.1–1.2. Le document ne porte pas de numéro de version. Les mesures des clients figurent aux pages 2 et 4.
