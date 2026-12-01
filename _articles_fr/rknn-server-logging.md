---
title: 'Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux'
description: 'Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux'
excerpt: 'Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux'
translation_key: rknn-server-logging
slug: rknn-server-logging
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

Série de débogage des cartes · 2/3

[RKNN proxy: configuration, déploiement et mini-exécution](/fr/articles/rknn-server-proxy/)

**Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux**

[Dépannage RKNN : connexions, mémoire, stockage et permissions](/fr/articles/rknn-server-troubleshooting/)

</div>

{% raw %}

## 5. Registres rknn_server détaillés {#5-detailed-rknn_server-logs}
La logation détaillée est désactivée par défaut. Permet de diagnostiquer les erreurs lors des connexions de la carte, en utilisant la procédure pour votre plateforme.
### 5.1 Android {#51-android}
1. Configurer la session détaillée et démarrer le proxy :

```
adb logcat -c
adb shell "killall rknn_server"
adb shell "setprop persist.vendor.rknn.server.log.level 5 && nohup /vendor/bin/rknn_server >/dev/null"&
```

2. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps -ef|grep rknn_server
```

3. Exécutez le programme d'inférence Python sur le PC.
4. Affiche le journal des résultats.

```
adb logcat
```

5. L'exploitation détaillée ralentit l'inférence. Restaurer le niveau de logage par défaut avec :

```sh
adb shell "killall rknn_server"
adb shell "setprop persist.vendor.rknn.server.log.level 0 && nohup /vendor/bin/rknn_server >/dev/null"&
```

### 5.2 Linux (à l'exclusion de RV1103/RV1106/RV1103B) {#52-linux-excluding-rv1103rv1106rv1103b}
1. Créer un répertoire pour les journaux proxy détaillés.

```
adb shell mkdir -p /userdata
```

2. Définir l'environnement de l'enregistrement et démarrer le proxy avec l'enregistrement détaillé.

```
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=5 && nohup /usr/bin/rknn_server >/userdata/server.log"&
```

3. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps -ef|grep rknn_server
```

Vérifiez un identifiant de processus pour `rknn_server`. Sa présence indique une startup réussie. Sinon, entrez le shell du tableau avec `adb shell` et démarrez le service manuellement comme suit.

```
export RKNN_SERVER_LOGLEVEL=5
nohup /usr/bin/rknn_server >/userdata/server.log&
exit
```

4. Exécutez le programme d'inférence Python sur le PC.
5. Regardez le journal.

```
adb shell cat /userdata/server.log
```

6. L'exploitation détaillée ralentit l'inférence. Restaurer le niveau de logage par défaut avec :

```sh
   adb shell "killall rknn_server"
   adb shell "export RKNN_SERVER_LOGLEVEL=0 && nohup /usr/bin/rknn_server >/userdata/server.log"&
```

### 5.3 Linux (RV1103/RV1106/RV1103B) {#53-linux-rv1103rv1106rv1103b}
1. Créer un répertoire pour les journaux proxy détaillés.

```
adb shell mkdir -p /userdata
```

2. Définir l'environnement de l'enregistrement et démarrer le proxy avec l'enregistrement détaillé.

```
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=5 && nohup  /oem/usr/bin/rknn_server >/userdata/server.log"&
```

3. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps|grep rknn_server
```

Vérifiez un identifiant de processus pour `rknn_server`. Sa présence indique une startup réussie. Sinon, entrez le shell du tableau avec `adb shell` et démarrez le service manuellement comme suit.

```
export RKNN_SERVER_LOGLEVEL=5
nohup /oem/usr/bin/rknn_server >/userdata/server.log&
exit
```

4. Exécutez le programme d'inférence Python sur le PC.
5. Regardez le journal.

```
adb shell cat /userdata/server.log
```

6. L'exploitation détaillée ralentit l'inférence. Restaurer le niveau de logage par défaut avec :

```sh
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=0 && nohup  /oem/usr/bin/rknn_server >/userdata/server.log"&
```

{% endraw %}
