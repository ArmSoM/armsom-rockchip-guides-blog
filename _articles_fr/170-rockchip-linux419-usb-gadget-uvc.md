---
title: Rockchip Linux 4.19 USB Gadget Dépannage UVC
description: Rockchip Linux 4.19 USB Gadget Dépannage UVC — V1.0.0
excerpt: Rockchip Linux 4.19 USB Gadget Dépannage UVC
translation_key: 170-rockchip-linux419-usb-gadget-uvc
slug: 170-rockchip-linux419-usb-gadget-uvc
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UVC
- Linux
- Gadget
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux 4.19 USB Gadget Dépannage UVC

Référence de plate-forme ArmSoM basée sur chinois RK-PC-YF-165 V1.0.0, qui énumère RK1808, RK3399, RV1109, RV1126 et RK356X avec Linux 4.19. Vérifier la carte ArmSoM, BSP, port USB et SDK UVC. Cela ne s'applique pas à tous les noyaux ni à chaque carte. Aucune source en anglais n'a été fournie; l'anglais, le russe et l'allemand sont des traductions complètes utilisant les trois chiffres chinois-PDF. Les mesures des cas sources ne sont pas des résultats d'essai ArmSoM. Aucune commande exécutée ou matériel testé.

Préalables: ConfigFS suppression/relien et lier/débrancher les services Gadget actifs. La procédure de récupération numérotée est un texte d'instruction source, pas un script shell directement exécutable; vérifier les noms de périphérique et la configuration en premier. L'identificateur de correctif source est conservé; vérifiez-le dans le SDK réel avant utilisation. Ces exemples ne sont pas garantis pour les nouveaux noyaux.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Linux 4.19 Flux de communication UVC {#1-linux-419-uvc-communication-flow}

La figure 1 montre le flux de données UVC dans Linux 4.19. Le côté gauche identifie les modules UVC USB Device et leurs chemins de code du noyau; le côté droit montre les équivalents USB Host. Ce guide concerne le dépannage côté périphérique USB. Ses méthodes sont basées sur Rockchip Linux 4.19, ne s'appliquent pas à chaque version du noyau et ne couvrent pas le dépannage d'application UVC.

![Chiffre technique tiré de la source chinoise](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p004-figure-01.webp)

Graphique 1. Linux 4.19 Flux de communication UVC.

## 2. Méthodes courantes de débogage UVC {#2-common-uvc-debugging-methods}

### 2.1 Analyseur de protocole USB {#21-usb-protocol-analyzer}

Un analyseur de protocole USB capte le trafic de bus en temps réel pour l'analyse des paquets et des protocoles. La figure 2 montre une connexion USB 2.0 typique : insérez l'analyseur entre le périphérique USB et l'hôte et installez son logiciel d'analyse sur l'ordinateur. C'est la façon la plus directe et efficace de déterminer si une faute provient du côté de l'appareil ou de l'hôte.

![Chiffre technique tiré de la source chinoise](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p005-figure-01.webp)

Graphique 2. Connexion de l'analyseur USB. Un analyseur aide à étudier ces problèmes courants de UVC:

1. Impossible d'ouvrir l'aperçu.

2. Prévisualiser la latence.

3. Aperçu gelé.

4. Statistiques sur les taux de trame et décodage des données d'image.

5. Défauts de charge du pilote UVC.

Un analyseur de protocole USB ne convient pas pour étudier ces problèmes:

1. Qualité du signal USB.

2. Débranchement inattendu des UVC.

3. Erreurs de contrôle USB EMI lors de la communication UVC.

Utilisez un oscilloscope à bande haute pour mesurer la qualité des yeux USB, les signaux de poignées de main à grande vitesse et les baisses de tension VBUS lors de l'étude des problèmes de signal, de déconnexion et d'EMI.

### 2.2 Outils de capture et d'analyse USB {#22-usb-capture-and-analysis-tools}

Les outils de cette section fonctionnent sur un ordinateur et surveillent les données du bus USB. Ils ne peuvent pas remplacer un analyseur pour observer chaque transaction USB, mais suffisent pour de nombreuses applications.

#### 2.2.1 Outils Windows {#221-windows-tools}

Bus Hound capture le trafic USB et est facile à installer/utiliser, mais manque de décodage détaillé et intuitif du protocole. Wireshark capte le trafic USB et fournit un décodage plus détaillé, y compris UVC PROBE_CONTROL(SET_CUR) et COMMIT_CONTROL(SET_CUR). Usbview affiche des descripteurs détaillés de l'appareil; adresse de téléchargement source: www.uwe-sieber.de.

#### 2.2.2 Outils Linux {#222-linux-tools}

usbmon capture le trafic USB; vousb-analyseur analyse les captures usbmon; lsusb affiche des descripteurs détaillés de périphérique USB.

#### 2.2.3 Outils macOS {#223-macos-tools}

Wireshark capte le trafic de bus USB.

### 2.3 Interfaces de débogage UVC en noyau {#23-kernel-uvc-debugging-interfaces}

#### 2.3.1 Interface de contrôleur USB DWC2 OTG {#231-usb-dwc2-otg-controller-interface}

`/sys/kernel/debug/[dwc2_controller_base_addr].usb`

Exemple: Linux 4.19 RK3328 DWC2 OTG [1].

```text
rk3328_box:/sys/kernel/debug/ff580000.usb # ls
ep0   ep2out ep4out ep6out ep8in  ep9in  fifo    state
ep1in ep3in  ep5in  ep7in  ep8out ep9out regdump testmode
```

`ep*in/out`: état du point final en mode périphérique. `fifo`: configuration matérielle FIFO, y compris la taille RXFIFO, NPTXFIFO Taille et TXFIFO Taille pour chaque paramètre. `state`: interrompre les registres de commande/configuration en mode MASK et de périphérique. `regdump` : tous les états du registre de contrôleur. `testmode`: mode de test USB, principalement pour les tests de diagramme oculaire.

#### 2.3.2 Interface de contrôleur USB DWC3 OTG {#232-usb-dwc3-otg-controller-interface}

`/sys/kernel/debug/[dwc3_controller_base_addr].dwc3`

Exemple: Linux 4.19 RV1109/RV1126 DWC3 OTG [1–4].

```text
[root@RV1126_RV1109:/sys/kernel/debug/ffd00000.dwc3]# ls
ep0in   ep1in   ep2in   ep3in   ep4in   ep5in   ep6in       lsp_dump  regdump
ep0out  ep1out  ep2out  ep3out  ep4out  ep5out  link_state  mode      testmode
```

Nœuds communs : le contrôleur d'impression `regdump` enregistre chaque terminal TXFIFOSIZ ; `link_state` imprime l'état de liaison USB3 ; `mode` imprime le mode contrôleur ; `testmode` entre en mode test HighSpeed pour les tests oculaires.

Le pilote DWC3 implémente également des traces de trace-cadre du noyau [5], permettant ainsi l'activation et l'enregistrement dynamiques des informations clés du pilote. Activer ces options de traçage du noyau :

```text
Kernel hacking  --->
    [*] Tracers  --->
        [*]   Trace process context switches and events
        [*]   Enable uprobes-based dynamic events
        [*]   Trace gpio events
```

DWC3 fournit ces événements de trace:

```text
/sys/kernel/debug/tracing/events/dwc3# ls
dwc3_alloc_request  dwc3_event              dwc3_gadget_generic_cmd  enable
dwc3_complete_trb   dwc3_free_request       dwc3_gadget_giveback     filter
dwc3_ctrl_req       dwc3_gadget_ep_cmd      dwc3_prepare_trb
dwc3_ep_dequeue     dwc3_gadget_ep_disable  dwc3_readl
dwc3_ep_queue       dwc3_gadget_ep_enable   dwc3_writel
```

Pour l'utilisation, voir `/sys/kernel/debug/tracing/README`.

#### 2.3.3 Interface de base USB UDC {#233-usb-udc-core-interface}

Les points de trace UDC suivent le flux de données de demande USB entre le pilote de fonction UVC et le pilote de contrôleur USB. Activer le traçage du noyau tel que décrit dans la sous-section DWC3. Le noyau de l'UDC soutient ces événements :

```text
/sys/kernel/debug/tracing/events/gadget# ls
enable                usb_ep_free_request           usb_gadget_disconnect
filter                usb_ep_queue                  usb_gadget_frame_number
usb_ep_alloc_request  usb_ep_set_halt               usb_gadget_giveback_request
usb_ep_clear_halt     usb_ep_set_maxpacket_limit    usb_gadget_set_selfpowered
usb_ep_dequeue        usb_ep_set_wedge              usb_gadget_vbus_connect
usb_ep_disable        usb_gadget_activate           usb_gadget_vbus_disconnect
usb_ep_enable         usb_gadget_clear_selfpowered  usb_gadget_vbus_draw
usb_ep_fifo_flush     usb_gadget_connect            usb_gadget_wakeup
usb_ep_fifo_status    usb_gadget_deactivate
```

Voir `/sys/kernel/debug/tracing/README`. Prêtez une attention particulière aux événements liés à la demande `usb_ep_alloc_request`, `usb_ep_free_request`, `usb_ep_queue` et `usb_ep_dequeue`.

#### 2.3.4 Interface du pilote UVC {#234-uvc-driver-interface}

Le pilote de fonction UVC dispose d'une interface système-module pour tracer dynamiquement les demandes de contrôle: `/sys/module/usb_f_uvc/parameters/trace`. La recherche est désactivée par défaut. Activez-le avec `echo 4 > /sys/module/usb_f_uvc/parameters/trace`. Les messages utilisent KERN_DEBUG; lisez-les avec `dmesg`. L'exemple source suivant capture le démarrage de l'aperçu RV1109 :

```text
[root@RV1126_RV1109:/]# dmesg
[  426.441316] uvcvideo: setup request a1 81 value 0100 index 0003 001a
[  426.450280] uvcvideo: uvc_send_response: req len 26
[  426.450444] uvcvideo: event_setup_out 0, data len 26
[  426.451545] uvcvideo: setup request 21 01 value 0100 index 0003 001a
[  426.460862] uvcvideo: uvc_send_response: req len 26
[  426.461014] uvcvideo: event_setup_out 1, data len 26
[  426.461173] uvcvideo: setup request a1 81 value 0100 index 0003 001a
[  426.485791] uvcvideo: uvc_send_response: req len 26
[  426.486672] uvcvideo: event_setup_out 0, data len 26
[  426.487145] uvcvideo: setup request a1 83 value 0100 index 0003 001a
[  426.496529] uvcvideo: uvc_send_response: req len 26
[  426.496655] uvcvideo: event_setup_out 0, data len 26
[  426.497485] uvcvideo: setup request a1 82 value 0100 index 0003 001a
[  426.506737] uvcvideo: uvc_send_response: req len 26
[  426.507195] uvcvideo: event_setup_out 0, data len 26
```

#### 2.3.5 Interface V4L2 {#235-v4l2-interface}

Linux 4.19 UVC utilise V4L2 pour les opérations de buf/dequeue en file d'attente avec l'application. Les traces V4L2 suivent la file d'attente buf, laqueue buf et buf fait. Activer le traçage comme dans la sous-section DWC3. Événements disponibles:

```text
/sys/kernel/debug/tracing/events/vb2# ls
enable  filter  vb2_buf_done  vb2_buf_queue  vb2_dqbuf  vb2_qbuf

/sys/kernel/debug/tracing/events/v4l2]# ls
enable  v4l2_dqbuf  vb2_v4l2_buf_done   vb2_v4l2_dqbuf
filter  v4l2_qbuf   vb2_v4l2_buf_queue  vb2_v4l2_qbuf
```

Voir `/sys/kernel/debug/tracing/README` pour l'utilisation.

#### 2.3.6 État de la connexion du périphérique {#236-device-connection-status}

Vitesse de dénombrement actuelle: `/sys/class/udc/[usb_controller_name]/current_speed`. État de dénombrement actuel (par exemple, non attaché/configuré): `/sys/class/udc/[usb_controller_name]/state`. Remplacer `[usb_controller_name]` par le nom de contrôleur USB de périphériques.

#### 2.3.7 Réinitialisation dynamique du contrôleur {#237-dynamic-controller-reinitialization}

Interfaces : `/sys/bus/platform/drivers/[usb_controller_name]/bind` et `unbind`; remplacez le nom du contrôleur. Si un transfert anormal ne peut pas se rétablir automatiquement, la réinitialisation manuelle du contrôleur peut aider à déterminer s'il est responsable. La procédure de récupération du SDK UVC SDK RV1109/RV1126 est la suivante:

```text
1. kill uvc_app /* 杀掉 uvc 应⽤*/
2. rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/f* /* 移除已绑定的 usb function */
3. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/unbind /* unbind usb 控制器 */
4. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/bind /* bind usb 控制器 */
5. cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1 /* 绑定 usb function */
   ln -s ../../functions/rndis.gs0 f1
   ln -s ../../functions/uvc.gs6/ f2
6. echo ffd00000.dwc3 > /sys/kernel/config/usb_gadget/rockchip/UDC /* 使能 usb 控制器连接 */
7. restart uvc_app /* 重新启动 uvc 应⽤ */
```

#Les sept étapes de la source sont : arrêter l'application UVC ; supprimer les liens de fonction liés ; débrancher le contrôleur ; reliure-le ; recréer les liens RNDIS/UVC ; activer UDC ; redémarrer l'application. Les commentaires originaux sont conservés dans le code ci-dessus.

### 2.3.8 Gadget USB ConfigFS {#238-usb-gadget-configfs}

Linux 4.19 implémente et configure la fonction UVC par ConfigFS. Pour les Gadgets ConfigFS, voir:

```text
Documentation/ABI/testing/configfs-usb-gadget-xxxx.txt
Documentation/filesystems/configfs/configfs.txt
Documentation/usb/gadget_configfs.txt
Documentation/usb/gadget-testing.txt
```

Voir aussi Interface de Configfs Gadget USB Kernel. Exemple d'interface de configuration à partir du SDK UVC RV1109/RV1126 :

```text
[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip]# ls
UDC              bDeviceSubClass  bcdUSB     idProduct  strings
bDeviceClass     bMaxPacketSize0  configs    idVendor
bDeviceProtocol  bcdDevice        functions  os_desc

[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip/functions/uvc.gs6]#
control    streaming_bulk      streaming_maxburst   uvc_num_request
streaming  streaming_interval  streaming_maxpacket
```

Paramètres importants : `uvc_num_request` définit le nombre de requêtes/ tampons échangés entre les pilotes UVC et USB-controller ; `streaming_maxpacket` définit des octets par micro-frame USB 2.0, au plus 3072 ; `streaming_bulk` sélectionne les transferts en vrac au lieu de l'isoc par défaut.

### 2.4 Dépannage des UVC courants {#24-common-uvc-troubleshooting}

#### 2.4.1 Le pilote ne se charge pas {#241-driver-fails-to-load}

Les défaillances de chargement se produisent généralement sur Windows, sous deux formes courantes:

1. Si Windows signale un périphérique USB non reconnu, la qualité du signal peut être responsable. Essayez d'abord un autre câble USB; pour une analyse plus approfondie, mesurez le diagramme des yeux USB avec un oscilloscope.

2. S'il n'y a pas de message non reconnu, mais le Gestionnaire de périphériques affiche une marque d'exclamation jaune pour les UVC, les descripteurs composites ne répondent généralement pas aux exigences de Windows. Les UVC peuvent généralement être combinés avec le RNDIS, l'ADB et l'UAC, mais l'ordre de liaison ConfigFS (`ln -s`) doit être respecté: pour les UVC/RNDIS/ADB, utiliser le RNDIS, UVC, ADB, placer les descripteurs RNDIS en premier; pour les UVC/UAC, utiliser l'UAC, UVC, placer l'UAC en premier. Sinon, le chargement du pilote USB de Windows peut échouer.

#### 2.4.2 Débranchement imprévu {#242-unexpected-disconnection}

Il y a trois causes communes:

1. La tension tombe sur USB VBUS ou la puce OTG_VBUS pin. Sous le seuil de validité de PHY, le PHY affirme être déconnecté. Surveillez VBUS en temps réel avec un oscilloscope. Sur les appareils DWC3 tels que RV1109/RV1126/RK1808/RK3399/RK356X, un journal de série contenant `dwc3 ffd00000.dwc3: dwc3 device disconnect` pendant l'événement indique cette classe de problème.

Fixer le circuit matériel pour éliminer la chute de tension. Le logiciel peut réduire la consommation d'énergie sous haute charge ou ajuster le seuil de validité de PHY PHY USB; RV1109/RV1126 ne supporte pas le réglage Bvalid-Shind.

2. L'application de périphérique reconfigure/enable USB via ConfigFS. `/sys/kernel/config/usb_gadget/rockchip/UDC` actionne directement le contrôleur via `udc_start()`/`udc_stop()`, ce qui provoque une déconnexion UVC sans signal de déconnexion PHY. Vérifiez la logique d'application et évitez de reconfigurer/soutenir USB pendant la communication UVC.

3. L'Host déconnecte activement les UVC. Analyser le comportement de l'hôte à l'aide d'un analyseur ou d'outils de capture de l'hôte avec les journaux de l'hôte.

#### 2.4.3 L'aperçu ne s'ouvre pas {#243-preview-fails-to-open}

Cinq causes communes suivent:

1. Défaillance de la poignée de main à grande vitesse. UVC nécessite une vitesse élevée ou une vitesse supérieure; les problèmes de signal provoquant un repli à pleine vitesse empêchent l'aperçu normal. Vérifiez les journaux de dénombrement série pour `configfs-gadget gadget: full-speed config #1: b`, ou la vitesse de requête via l'interface connexion-status. Analysez les signaux de poignée de main avec un oscilloscope, déterminez la cause et corrigez le matériel.

2. Négociation de bande passante incorrecte par le contrôle de la sonde/contrôle de l'engagement. Avant l'aperçu, l'hôte et l'appareil négocient la bande passante [6], comme le montre la figure 3.

![Chiffre technique tiré de la source chinoise](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p012-figure-01.webp)

Graphique 3. Négociation des paramètres UVC. (1) L'hôte envoie les paramètres souhaités (PROBE). (2) L'appareil les ajuste à ses capacités et réponses (PROBE). (3) L'hôte les accepte avec COMMIT. (4) Les paramètres de l'appareil sont format, résolution et bande passante à partir des valeurs engagées.

Cas source : macOS 10.14 et antérieur ne peut pas utiliser correctement la configuration RV1109 3KB/microframe. Négociation de capture avec un analyseur ou un Wireshark. Le descripteur de fin de produit a wMaxPacketSize = 3 * 1024 octets, mais le Device répond avec dwMaxPayloadTransferSize = 1024 pendant PROBE_CONTROL(GET_CUR). macOS demande donc 1KB/microframe et l'aperçu échoue. La réponse de la sonde doit correspondre à la configuration micro-cadre du descripteur. RV1109 L'APP UVC par défaut dwMaxPayloadTransferSize à 1024. Correction de la logique d'application pour lire la taille maximale du paquet et retourner 3072 dans dwMaxPayloadTransferSize pendant PROBE_CONTROL(GET_CUR).

3. Défaut de contrôle USB. Le contrôleur de périphériques échange les requêtes de contrôle et la vidéo avec l'hôte; la défaillance empêche l'aperçu. Capturer le trafic anormal des autobus avec un analyseur et inspecter le code de pilote. Si un analyseur n'est pas pratique, activez le traçage du contrôleur à travers les interfaces UVC du noyau et inspectez l'état du registre du contrôleur en cas de défaillance.

Voir les sous-sections d'interface USB DWC2 OTG et USB DWC3 OTG.

4. L'application de périphérique mal gère les requêtes de classe. Le noyau du périphérique transmet les requêtes Host via les événements V4L2 vers l'espace utilisateur. Après analyse et traitement, l'application utilise ioctl sur le pilote UVC pour retourner une réponse. Une manipulation incorrecte peut empêcher le dénombrement. Un seul analyseur peut montrer la réponse manquante de l'appareil, mais ne peut pas distinguer les défauts d'application et de contrôleur. Activer le traçage des demandes de contrôle UVC. Si `setup request` n'est pas suivi de `uvc_send_response`, l'application est impliquée. Corriger sa logique de demande de classe pour répondre correctement et rapidement.

5. Défaut d'hôte. Les transactions USB 2.0 sont initiées par l'hôte; un périphérique ne peut pas envoyer spontanément. Si l'hôte omet de diffuser en continu SetInterface, ou n'envoie aucun paquet IN au point final de diffusion, aucun flux d'image ne peut être transféré. Capturer les transactions avec un analyseur. Sans un, utilisez des outils de capture USB côté Host; sur les périphériques DWC3 (RV1109/RV1126/RK1808/RK3399/RK356X), collectez également les informations du contrôleur-pilote de périphérique via son interface de débogage. Les corrections côté hôte sont en dehors de ce guide.

#### 2.4.4 Aperçu surgelé {#244-frozen-preview}

Les gels dépendent fortement des scénarios; leur reproduction et la construction d'un environnement de débogue sont difficiles à localiser. Le symptôme visible est que le contrôleur USB cesse de produire un flux d'image continu, mais le contrôleur n'est pas nécessairement en faute. Analysez le cas réel. Trois causes communes sont:

1. Défaut dans le module de codage d'image du périphérique.

2. Gestion de la file d'attente de l'application par défaut, laissant le pilote UVC sans tampons en attente.

3. Défaut de contrôle UVC.

Pour les causes 2 et 3, utilisez le traçage V4L2 pour suivre la file d'attente buf, la commande de queue buf et buf fait; utilisez le noyau UDC et le traçage DWC3 pour suivre le pilote du contrôleur. Il n'y a pas de solution universelle. Si aucune correction efficace n'est disponible, l'interface de réinitialisation dynamique peut être utilisée pour la récupération.

#### 2.4.5 Latence de prévision {#245-preview-latency}

Le chemin d'image UVC est long et chaque module peut ajouter du retard. Capturer le flux d'images complet au démarrage avec un analyseur pour localiser la source large. Pour le délai côté appareil, mesurez ensuite chaque étape séparément : Capteur -&gt; ISP -&gt; UVC APP -&gt; V4L2 -&gt; pilote UVC -&gt; contrôleur USB de périphérique.

1. Le pilote transmet un premier cadre tout-zéro. Au démarrage, l'application peut faire la file d'attente d'un tampon avant que sa première image soit prête, avec octetsus = 0 pour indiquer des données vides. V4L2 remplace normalement zéro par la taille du cadre calculée à partir de la résolution, puis le contrôleur USB transmet un cadre tout-zéro. Cela coûte des dizaines à des centaines de millisecondes. Les contrôleurs de périphérique Rockchip peuvent envoyer un paquet de longueur zéro; le réglage allow_zero_bytesused = 1 dans le pilote UVC évite de transmettre le cadre rempli de zéro. Le commit source Linux 4.19 est le suivant :

```text
commit 124b7feb0eeff964978842322f0b1e6faab1f742
Author: William Wu <william.wu@rock-chips.com>
Date:   Thu Jun 18 18:26:35 2020 +0800

    usb: gadget: uvc: allow zero bytesused for rockchip uvc

    For rockchip platforms, the userspace uvc application use
    bytesused == 0 as a way to indicate that the data is all
    zero and unused. In that case, the uvc driver should use
    the allow_zero_bytesused flag to keep bytesused 0 rather
    than use the buf actual size instead. This can help to
    preview 1080P@MJPG faster.

    Change-Id: Ic4d561f18e85d759b5a2405db4f6fb48533e1781
    Signed-off-by: William Wu <william.wu@rock-chips.com>
```

2. Le tamponnage d'image se produit sur le périphérique ou l'hôte.

Cas source 1: RV1109 utilise 3KB/microframe et l'aperçu de PotPlayer d'hôte a une latence élevée; le changement à 1KB/microframe l'améliore. L'analyse identifie le tampon d'hôte. Le projet iq par défaut est 0, donc ISP sort d'abord son pilote par défaut 60fps, puis passe à 30fps après avoir reçu le réglage UVC 30fps dans les 1s. Chez 3KB/microframe, un cadre prend 13ms et l'hôte reçoit plus de 30fps tandis que PotPlayer affiche seulement 30fps, accumulant le délai. Chez 1KB/microframe, un cadre prend environ 33ms, limitant la livraison à 30fps sans tampon ni délai évident. Correction : modifier la valeur par défaut de l'iq pour obtenir exactement 30fps comme spécifié par UVC.

Cas source 2: une commande d'output continu vers un module de lumière structurée introduit le délai.

L'expérience source a trouvé environ 180ms délai supplémentaire pour l'opération à un/trois canaux avec la commande d'output continu versus sans elle. Le module synchronise trois canaux vidéo après la commande, retardant le cadre suivant par environ 180ms; CIF tamponne quatre cadres complets, provoquant la latence. Si la synchronisation à trois canaux est inutile, désactiver la synchronisation du module ou omettre la commande dans l'APK. Si une synchronisation est nécessaire, gérer les images tamponnées par CIF pour régler le retard à sa source.

Cas de la source 3: latence MJPEG 1080P légère structurée. L'opération monocanale sans la commande à 1080P est environ 180ms plus lente qu'à 480P. Hôte APK libuvc memcpy-copies a reçu les données du noyau dans sa propre file d'attente de cadre, asynchrone avec le noyau , 10 rotations recevoir URBs. Le décodage/affichage du logiciel 1080P est lent; par le premier cadre affiché, la file d'attente du noyau et de la libuvc a reçu 6 à 7 cadres. Ces cadres tamponnés causent la latence. Améliorer l'efficacité du logiciel de décodage d'hôte et éviter le tamponnage. Ce sont des expériences sources, pas des mesures ArmSoM.

#### 2.4.6 Problèmes d'IMI UVC {#246-uvc-emi-problems}

Les problèmes EMI concernent souvent la conception du circuit de l'appareil et peuvent empêcher l'aperçu ou le geler. Un hôte Linux rapporte généralement `usb usb1-port1: disabled by hub (EMI?), re-enabling...`. Le pilote en déduit l'IMI possible parce qu'un contrôleur comme EHCI permet de faire des sondages à plusieurs reprises et voit qu'il change de activé à désactivé pendant que l'attachement reste signalé. Le journal est donc une direction utile pour les enquêtes, et non une preuve de l'IME. Les recours sont les suivants:

1. Mesurez le diagramme des yeux USB et fournissez le rapport aux ingénieurs du matériel et du lecteur USB. Utilisez-le pour améliorer les réglages du circuit et du registre PHY USB, améliorer la qualité des signaux et réduire les problèmes EMI.

2. Mesurer le bruit en mode commun avec un oscilloscope. L'excès de bruit dégrade DP/DM et peut déclencher des erreurs EMI. Les étouffements en mode commun de série sur DP/DM et l'amélioration de la base commune peuvent le réduire.

## 3. Références {#3-references}

1. Rockchip_Developer_Guide_USB_CN

2. kernel/Documentation/devicetree/bindings/usb/generic.txt

3. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

4. noyau/Documentation/devicetree/liants/usb/puce à roche,dwc3.txt

5. kernel/Documentation/trace/trace.rst

6. Classe vidéo USB v1.1

### Liens techniques dans la source {#technical-links-in-the-source}

- [1](https://www.uwe-sieber.de/usbtreeview_e.html)
- [2](https://events.static.linuxfound.org/sites/events/files/slides/USB%20Gadget%20Configfs%20API_0.pdf)
- [3](https://usb.org/document-library/video-class-v11-document-set)

{% endraw %}
