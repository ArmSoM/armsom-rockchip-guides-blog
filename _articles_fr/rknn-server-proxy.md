---
title: 'Proxy de carte RKNN: configuration, déploiement et mini-runtime'
description: 'Proxy de carte RKNN: configuration, déploiement et mini-runtime'
excerpt: 'Proxy de carte RKNN: configuration, déploiement et mini-runtime'
translation_key: rknn-server-proxy
slug: rknn-server-proxy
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

Série de débogage des cartes · 1/3

**RKNN proxy de carte : configuration, déploiement et mini-exécution**

[Débogage de la carte RKNN : activer, inspecter et réinitialiser les journaux](/fr/articles/rknn-server-logging/)

[Dépannage RKNN : connexions, mémoire, stockage et permissions](/fr/articles/rknn-server-troubleshooting/)

</div>

{% raw %}

## 1. Introduction au débogage du conseil {#1-introduction-to-board-debugging}
Le débogage de la carte RKNN Toolkit2 nécessite généralement la mise à jour de rknn_server et librknnrt.so/librknnmrt.so sur la carte et le démarrage manuel de rknn_server.
Le proxy d'arrière-plan rknn_server reçoit le protocole envoyé par le PC sur USB, invoque les interfaces d'exécution de la carte correspondantes et renvoie les résultats au PC.

- librknnrt.so: bibliothèque RKNPU Runtime côté carte. La source chinoise dit littéralement qu'elle n'est pas applicable aux plateformes -RV1103/RV1106/RV1103B ; cela va à l'encontre des étapes de déploiement ultérieures. La contradiction est retenue ici pour vérifier contre le SDK réel.
- librknnmrt.so: la bibliothèque RKNPU Runtime spécifiquement pour RV1103/RV1106/RV1103B/RV1126B.

Après le démarrage, utilisez ps pour vérifier si rknn_server est déjà en cours d'exécution. Si c'est le cas, le démarrage manuel est inutile; sinon, démarrez manuellement.

## 2. Exigences environnementales {#2-environment-requirements}
### 2.1 Matériel {#21-hardware}
La source couvre les familles RV1103, RV1103B, RV1106, RV1126B, RK3562 et RK3566, RK3568, RK3576 et RK3588.

### 2.2 Logiciels {#22-software}
- Les modèles d'entrée RKNN en forme dynamique nécessitent rknn_server et RKNPU Durée >=1.5.0.
- Les modèles plus grands que 2GB nécessitent rknn_server >=2.0.0b0.
- Sur les plates-formes à petite mémoire telles que RV1103/RV1106/RV1103B, rknn_server >=2.1.0 est recommandé.

## 3. Emplacements rknn_server {#3-rknn_server-locations}
rknn_server est stocké sous l'exécution. Sélectionnez la version correspondant au système d'exploitation et à la puce du tableau.
### 3.1 Android {#31-android}

| Système | Chemin |
| --- | --- |
| Android 32 bits | durée d'exécution/Android/rknn_server/arm/rknn_server |
| 64 bits Android | durée/Android/rknn_server/arm64/rknn_server |

### 3.2 Linux {#32-linux}

| Puce | Système | Chemin |
| --- | --- | --- |
| RV1103/RV1106/RV1103B | Linux 32 bits | durée d'exécution/Linux/rknn_server/armhf-uclibc/usr/bin/rknn_server |
| Autres puces | Linux 32 bits | durée/Linux/rknn_server/armhf/usr/bin/rknn_server |
| Autres puces | Linux 64 bits | durée/Linux/rknn_server/aarch64/usr/bin/rknn_server |

## 4. Démarrage {#4-startup}
### 4.1 Android {#41-android}
Depuis la racine du projet rknpu2, exécutez ce qui suit sur le PC pour lancer le proxy.
1. Remonter la partition système pour qu'elle soit enregistrable.

```
adb root && adb remount
```

2. Mettre à jour le programme de proxy.

```
// 64-bit Android系统
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
// 32-bit Android系统
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
```

3. Mettre à jour la bibliothèque d'exécution RKNPU.

```
// 64-bit Android系统
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64
// 32-bit Android系统
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib
```

4. Changez les permissions exécutables proxy.

```
adb shell chmod +x /vendor/bin/rknn_server
```

5. Démarrez le service de proxy.

```
adb shell "killall rknn_server"
adb shell "nohup /vendor/bin/rknn_server >/dev/null"&
```

6. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps -ef|grep rknn_server
```

Vérifiez un identifiant de processus pour `rknn_server`. Sa présence indique une startup réussie. Sinon, entrez le shell du tableau avec `adb shell` et démarrez le service manuellement comme suit.

```
nohup /vendor/bin/rknn_server > /dev/null&
```

### 4.2 Linux, à l'exclusion de RV1103/RV1106/RV1103B {#42-linux-excluding-rv1103rv1106rv1103b}
1. Mettre à jour le programme de proxy.

```
// 64-bit Linux系统
adb push runtime/Linux/rknn_server/aarch64/usr/bin/rknn_server /usr/bin/
// 32-bit Linux系统
adb push runtime/Linux/rknn_server/armhf/usr/bin/rknn_server /usr/bin/
```

2. Mettre à jour la bibliothèque d'exécution RKNPU.

```
// 64-bit Linux系统
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib
// 32-bit Linux系统
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

3. Changez les permissions exécutables proxy.

```
adb shell chmod +x /usr/bin/rknn_server
```

4. Démarrez le service de proxy.

```
adb shell "killall rknn_server"
adb shell "nohup /usr/bin/rknn_server >/dev/null"&
```

5. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps -ef|grep rknn_server
```

Vérifiez un identifiant de processus pour `rknn_server`. Sa présence indique une startup réussie. Sinon, entrez le shell du tableau avec `adb shell` et démarrez le service manuellement comme suit.

```
nohup /usr/bin/rknn_server > /dev/null&
```

### 4.3 Linux sur RV1103/RV1106/RV1103B {#43-linux-on-rv1103rv1106rv1103b}
Ces plateformes utilisent librknnmrt.so et rknn_server depuis armhf-uclibc.
1. Mettre à jour le programme de proxy.

```
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/rknn_server /oem/usr/bin
```

2. Mettre à jour la bibliothèque d'exécution RKNPU.

```
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib
```

3. Changez les permissions exécutables proxy.

```
adb shell chmod +x /oem/usr/bin/rknn_server
```

4. Démarrez le service de proxy.

```
adb shell "killall rknn_server"
adb shell "nohup /oem/usr/bin/rknn_server >/dev/null"&
```

5. Vérifiez que le service proxy a commencé avec succès.

```
adb shell ps |grep rknn_server
```

Vérifiez un identifiant de processus pour `rknn_server`. Sa présence indique une startup réussie. Sinon, entrez le shell du tableau avec `adb shell` et démarrez le service manuellement comme suit.

```
nohup /oem/usr/bin/rknn_server > /dev/null&
```

### 4.4 Utilisation d'un mini-runtime {#44-using-mini-runtime}
La source fournit également une assistance mini-runtime pour RV1126B. Pour l'utiliser sur RV1126B, activez mini-rknn dans rknn-toolkit2 lors de la conversion du modèle:

```python
rknn.config(target_platform=_target_platform, mini_rknn=True)
```

Poussez librknnmrt.so sur la carte :

```shell
// 64-bit Linux系统
adb push runtime/Linux/librknn_api/aarch64/librknnmrt.so /oem/usr/lib
// 32-bit Linux系统
adb push runtime/Linux/librknn_api/armhf/librknnmrt.so /oem/usr/lib
```

Appuyez et démarrez la rknn_server correspondante comme ci-dessus pour activer le débogage de la carte. Si la connexion du serveur échoue, mettez à jour adbd; voir la FAQ.

{% endraw %}
