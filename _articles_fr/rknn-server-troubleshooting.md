---
title: 'RKNN dépannage : connexions, mémoire, stockage et permissions'
description: 'RKNN dépannage : connexions, mémoire, stockage et permissions'
excerpt: 'RKNN dépannage : connexions, mémoire, stockage et permissions'
translation_key: rknn-server-troubleshooting
slug: rknn-server-troubleshooting
lang: fr
date: '2026-10-28'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products:
- CM7S
- Sige7S
- Sige7
- AIM7
- LM7
- W3
- Sige5
- CM5
- AIM5
- Sige3
- CM3
- AIM3
tags:
- Rockchip
- RKNN
- Boîte à outils2
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plateforme ArmSoM pour l'évaluation sur CM7S/Sige7S (RK3588S), Sige7/AIM7/LM7/W3 (RK3588), Sige5/CM5/AIM5 (RK3576) et les plateformes RK3568 pertinentes. Correspondez à l'OS de la carte, au pilote NPU, au SDK, au Runtime et à la Toolkit2. Aucune combinaison BSP/kernel spécifique ou ArmSoM test matériel n'a été vérifié pour cet article. Les mentions de validation dans la source ne se rapportent qu'à son environnement d'origine.

Source: chinois local rknn_server_proxy.md, sans original anglais ni chiffres; l'anglais, le russe et l'allemand sont des traductions complètes. La section 1 contredit la section 4 sur l'applicabilité de librknnrt.so. FAQ 4 utilise /usr/bin alors que la section 4.3 utilise /oem/usr/bin; vérifier les chemins d'installation réels. Le niveau de cap 4.4 et la clôture mal formée du code de repositionnement des déboîtes ont été réparés sans modifier les commandes. La source comprend le remplacement Runtime/Adbd, les services d'arrêt, le redémarrage et la désactivation de l'application de SELinux; évaluer ces derniers dans un environnement de développement isolé, et non comme conseils de configuration de production.

[ArmSoM Docs](https://docs.armsom.org/) · [Source de puces](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/CN/rknn_server_proxy.md)


<div class="series-navigation" aria-label="Board debugging series" markdown="1">

Série de débogage des cartes · 3/3

[RKNN proxy: configuration, déploiement et mini-exécution](/fr/articles/rknn-server-proxy/)

[Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux](/fr/articles/rknn-server-logging/)

**RKNN dépannage : connexions, mémoire, stockage et permissions**

</div>

{% raw %}

## 6. FAQ {#6-faq}
### Numéro 1 {#issue-1}
Sur Debian, rknn_server est déjà en arrière-plan, mais l'inférence de la carte rapporte toujours :

```
D NPUTransfer: ERROR: socket read fd = 4, n = -1: Connection reset by peer
D NPUTransfer: Transfer client closed, fd = 4
E RKNNAPI: rknn_init,  server connect fail!  ret = -9(ERROR_PIPE)!
E build_graph: The rknn_server on the concected device is abnormal, please start the rknn_server on the device according to:
               https://github.com/airockchip/rknn-toolkit2/blob/master/doc/rknn_server_proxy.md
```

**Solution dans la source:** c'est généralement parce que adbd dans le firmware Debian n'écoute pas sur le port 5037. Vérifiez sur le tableau avec:

```
netstat -n -t -u -a
```

Si le port 5037 est absent, téléchargez et mettez à jour adbd en utilisant les commandes suivantes et redémarrez le tableau. Sinon, sautez ces étapes.

```
wget -O adbd.zip https://ftzr.zbox.filez.com/v2/delivery/data/7f0ac30dfa474892841fcb2cd29ad924/adbd.zip
unzip adbd.zip
adb push adbd/linux-aarch64/adbd /usr/bin/adbd
```

Utilisez le shell du périphérique pour ajouter la permission d'exécution à adbd:

```sh
adb shell "chmod +x /usr/bin/adbd"
adb reboot
```

Après le redémarrage, démarrez rknn_server en utilisant la procédure de démarrage et essayez à nouveau l'inférence du tableau.
### Numéro 2 {#issue-2}
Sur RV1103/RV1106/RV1103B, l'erreur est `E RKNN: failed to allocate fd, ret: -1, errno: 12` ou OOM.
**Solution:** exécuter RkLunch-stop.sh sur le périphérique, arrêter d'autres applications utilisant la mémoire, et mettre à niveau rknn_server à >=2.1.0 avant d'essayer de nouveau l'inférence de la carte.
### Numéro 3 {#issue-3}
L'interface Python init_runtime sur RV1103/RV1106/RV1103B ne fournit pas de chronométrage par couche.
Raison : ces plateformes **ne supportent pas** perf_debug=True.
### Numéro 4 {#issue-4}
Sur RV1103/RV1106/RV1103B, accuracy_analysis échoue car le modèle est trop grand pour le stockage disponible.
**Solution:** inspecter le stockage sur l'appareil avec df -h. Exemple de sortie :

```sh
Filesystem                Size      Used Available Use% Mounted on
ubi0:rootfs              17.0M     14.1M      2.9M  83% /
devtmpfs                 27.4M         0     27.4M   0% /dev
tmpfs                    27.5M         0     27.5M   0% /dev/shm
tmpfs                    27.5M      8.0K     27.5M   0% /tmp
tmpfs                    27.5M     84.0K     27.4M   0% /run
/dev/ubi5_0              20.6M     14.5M      6.1M  70% /oem
/dev/ubi6_0              52.8M     24.5M     28.2M  46% /userdata

```

Dans cet exemple /userdata/ a l'espace le plus libre. Utilisez-le pour les fichiers d'analyse de précision intermédiaires, puis redémarrez rknn_server. Exécuter sur le PC :

```
adb shell "killall rknn_server"
adb shell "export RKNN_DUMP_DIR=/userdata/dumps && nohup /usr/bin/rknn_server >/dev/null"&
```

Sur RV1103/RV1106/RV1103B, les résultats intermédiaires sont enregistrés dans /tmp/pumps par défaut. Pour restaurer cette valeur par défaut, exécutez :

```
adb shell "killall rknn_server"
adb shell "unset RKNN_DUMP_DIR && nohup /usr/bin/rknn_server >/dev/null"&
```

Si le stockage de l'appareil est insuffisant et que le firmware RV1103/RV1106/RV1103B prend en charge les montages NFS, monter le répertoire des dumps sur NFS avant l'analyse de précision. Supposons que le serveur IP 192.168.1 et le répertoire du serveur /data0/nfs_shared, fonctionnent sur le périphérique pour le monter à /userdata/promps:

```
# 以241为例
mkdir -p /userdata/dumps
mount -t nfs -o nolock 192.168.1.1:/data0/nfs_shared /userdata/dumps
```

### Numéro 5 {#issue-5}
Mettre à jour la bibliothèque Runtime avec adb n'a aucun effet.
**Solution:** redémarre rknn_server après la mise à jour de la bibliothèque; la prochaine inférence de la carte utilise ensuite la mise à jour. Sur RV1103/RV1106/RV1103B, assurez-vous que librknnmrt.so est dans /oem/usr/lib. Si une bibliothèque du même nom est présente dans /usr/lib/, la source demande de supprimer /usr/lib/librknnmrt.so et de redémarrer rknn_server.
### Numéro 6 {#issue-6}
Le service proxy rencontre des problèmes de permission lors du démarrage sur Android.
**Solution dans la source:** utiliser `adb shell setenforce 0` pour désactiver l'application de SELinux.

{% endraw %}
