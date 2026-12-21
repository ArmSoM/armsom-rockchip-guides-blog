---
title: Quelle librknnrt.so Linux a-t-il chargée après la mise à jour de RKNN Runtime ?
description: Sur ArmSoM Sige7, l’application et le système peuvent chacun fournir RKNN Runtime. Lancez une inférence et identifiez le fichier chargé en mémoire par le processus qui l’a exécutée.
excerpt: Sur ArmSoM Sige7, l’application et le système peuvent chacun fournir RKNN Runtime. Lancez une inférence et identifiez le fichier chargé en mémoire par le processus qui l’a exécutée.
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: Deux segments utilisent le même fichier. La nouvelle copie sur disque a un autre inode.
---

## Choisir le bon processus

Un lanceur peut confier le modèle à un processus enfant. Saisissez le PID du processus que vous êtes autorisé à examiner. Dans un conteneur, utilisez les mêmes espaces de noms de PID et de montage. Notez l’heure de démarrage pour repérer une relance.

## Comparer mémoire et dépendances

Chaque ligne de maps indique les droits, le périphérique, l’inode et le chemin. Regroupez par périphérique et inode, car le code et les données occupent souvent des zones distinctes. `readelf` décrit les dépendances et chemins de l’exécutable. Un module peut charger la bibliothèque avec `dlopen` sans entrée `NEEDED` dans le programme principal.

![Deux segments utilisent le même fichier. La nouvelle copie sur disque a un autre inode.](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*Deux segments utilisent le même fichier. La nouvelle copie sur disque a un autre inode.*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

À la deuxième invite, saisissez le chemin absolu de maps sans le suffixe `(deleted)`. La séquence utilisant GNU stat affiche le numéro du périphérique en hexadécimal. Si le chemin a disparu, consignez ce résultat.

## Reconnaître une ancienne copie

Après remplacement, le processus peut conserver l’ancien fichier en mémoire. Relevez les lignes marquées `(deleted)` et comparez le périphérique et l’inode du fichier actuel. Après un redémarrage planifié, répétez le test avec la même entrée et relevez les fichiers et la version.

**Le même chemin garantit-il la même version ?**

Un chemin peut être réutilisé. Comparez la somme de contrôle du paquet et la version de l’API RKNN annoncée par l’application. Notez séparément la version du pilote.

## Documentation et articles associés

- [ArmSoM Sige7 · Page produit](https://www.armsom.org/sige7) · [Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — Plateformes, en-têtes et liens](/fr/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
