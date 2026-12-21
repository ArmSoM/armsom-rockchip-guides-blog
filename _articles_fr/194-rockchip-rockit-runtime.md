---
title: Rockchip Rockit Guide du développeur de la bibliothèque Runtime
description: 'Rockchip Rockit Guide de développement de la bibliothèque - V2.28.0: RRT, VALLOC, VLOG, VSYS, VENC, IVS, VRGN, VRGA'
excerpt: Rockchip Rockit Guide du développeur de la bibliothèque Runtime
translation_key: 194-rockchip-rockit-runtime
slug: 194-rockchip-rockit-runtime
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- Rockit
- VENC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Rockit Guide du développeur de la bibliothèque Runtime

D'après les documents fournis par Rockchip Chinese et English V2.28.0 (2025-04-27), en conservant les chapitres techniques 3-13. Le contenu technique chinois fournit des ajouts manquants en anglais, avec des écarts identifiés. Il s'agit d'une référence de plate-forme ArmSoM : vérifiez le tableau réel, SoC, SDK/BSP, noyau et périphériques individuellement. Il n'établit pas de soutien pour chaque carte ArmSoM. Aucune commande ni aucun test matériel n'ont été exécutés.

| Jeu de puces | Version du noyau |
| --- | --- |
| RV1106/RV1103 | Linux 5.10 |
| RV1103B/RV1106B | Linux 5.10 |
| RK3308 | Linux6.1 |
| RK3506 | Linux 6.1 / filetage rt 4.1 |
| RV1126B | Linux6.1 |

## 3. Cadre {#3-framework}

Afin de faciliter le portage de Rockit, une nouvelle bibliothèque d'exécution a été développée dans le noyau. Ci-après dénommé RRT. Le diagramme de bloc de RRT dans le noyau est le suivant:

![Rockchip Rockit Guide de développement de la bibliothèque Runtime - RRT](/docs/rockchip-rockit-runtime/assets/en-p004-figure-01.webp)



```text
.
├── isp.ko   ---- isp module, corresponding to the /dev/mpi/rkisp-vir0 node
├── valloc.ko  --- buffer manager, corresponding to the /dev/mpi/valloc node
├── venc.ko    --- Encoder module, corresponding to the /dev/mpi/venc
├── vmpi.ko    --- media framework, corresponding to the /dev/mpi/vmpi
├── vpss.ko    --- vpss module, corresponding to the /dev/mpi/vpss
├── vrga.ko    --- rga module, corresponding to the /dev/mpi/vrga
├── vrgn.ko    --- rgn module, corresponding to the /dev/mpi/vrgn
├── vsys.ko    --- system module, corresponding to the /dev/mpi/vsys
└── vvi.ko     --- vi module, corresponding to the /dev/mpi/vvi
```



Avant d'utiliser l'interface rockit, le ko ci-dessus doit être chargé, et le mode de chargement est le suivant (note: tous les ko ci-dessus ont été fusionnés en un ko):



```text
insmod rockit.ko
```



Utilisez la commande suivante pour vérifier si le chargement est réussi



```text
# lsmod
Module                  Size  Used by    Tainted: G
rknpu                  21535  1
rockit                 90530 14
mpp_vcodec            350020  4 rockit
rga3                   76968  3 rockit
sc4336                  8940  2
phy_rockchip_csi2_dphy     7657  0
phy_rockchip_csi2_dphy_hw     7644  0
video_rkisp           138585  3 rockit,[permanent]
video_rkcif           107889  4
rk_dvbm                 5813  2 mpp_vcodec,video_rkisp
```



Après avoir été chargé avec succès, vous pouvez exécuter des programmes connexes qui dépendent de rockit.so.

### 3.1 Paramètres supportés par KO {#31-parameters-supported-by-ko}

#### 3.1.1 mcu_fw_path {#311-mcu_fw_path}

Le chemin du firmware d'emballage MCU, il est vide par défaut, ne charge pas le firmware MCU.



```text
insmod rockit.ko mcu_fw_path=/oem/usr/ko/hpmcu_wrap.bin
```



#### 3.1.2 mcu_fw_addr {#312-mcu_fw_addr}

L'adresse du firmware d'emballage MCU, il est 0xff6ff000(rv1106)/0x210f6000(rv1103b) par défaut.



```text
insmod rockit.ko mcu_fw_addr=0xff6ff000
```



#### 3.1.3 isp_max_h {#313-isp_max_h}

C'est la hauteur de l'entrée avant du FSI. Si VICAP a configuré la fonction de recadrage, il devrait être configuré la largeur après le recadrage. Si le paramètre secondaire est configuré incorrectement, cat /dev/mpi/vlog demandera la valeur correcte.

```text
mpi_log_err("isp input height config err, config h= %d, real h = %d", isp_max_h, isp_h);
```





```text
insmod rockit.ko isp_max_h=1920
```



#### 3.1.4 isp_max_w {#314-isp_max_w}

Réservé

#### 3.1.5 en_mcu {#315-en_mcu}

Indique s'il faut activer le pilote MCU. Il est activé(rv1106)/désactivé(rv1103b) par défaut. Le pilote MCU ne sera pas chargé après avoir été désactivé.



```text
insmod rockit.ko en_mcu=0
```



#### 3.1.6 rk_dma_heap_base {#316-rk_dma_heap_base}

La première adresse de la MMZ publiée par RK_MPI_SYS_RelasePhyMemory doit être alignée 4K et plus grande que l'adresse de départ de la MMZ. La méthode de calcul de l'adresse de départ MMZ est : mémoire physique totale - taille MMZ.



```text
insmod rockit.ko rk_dma_heap_base=0x40000
```



#### 3.1.7 rk_dma_heap_size {#317-rk_dma_heap_size}

La taille du MMZ libéré par RK_MPI_SYS_RelasePhyMemory doit être inférieure ou égale à la taille du MMZ.



```text
insmod rockit.ko rk_dma_heap_size=0x40000
```



## 4. Portage en multiplateforme {#4-cross-platform-porting}

Le RRT a été amélioré avec l'ajout d'OSAL (Operating System Abstraction Layer) et réécrit sur la base d'OSAL, ce qui lui permet de fonctionner non seulement en mode noyau Linux mais aussi en mode utilisateur Linux et sur RTOS (Real-Time Operating Systems). Actuellement, il y a deux instances de RRT dans RV1103B/RV1126B, l'une fonctionnant en mode utilisateur et l'autre en mode noyau. Pour afficher les nœuds liés à /dev/mpi/xxx en mode utilisateur LINUX et RTOS, la commande dumpsys doit être préfixée à la commande originale.

```text
dumpsys cat /dev/mpi/valloc
dumpsys cat /dev/mpi/vsys
dumpsys cat /dev/mpi/vlog
dumpsys cat /dev/mpi/vrgn
```



## 5. Cross - plate-forme Communication {#5-cross---platform-communication}

Plusieurs RRT peuvent fonctionner sur un seul SOC. Pour réduire les coûts de communication pour les développeurs de modules, la RRT a atteint l'interopérabilité entre les plateformes. Plus précisément, le module VALLOC est utilisé pour gérer le nombre de références des plates -formes BUFFER, et le module VSYS est utilisé pour mettre en œuvre la liaison entre les plates -formes et le transfert des plates -formes BUFFER. Il existe donc une condition préalable à la communication entre les plates -formes: les RRT de chaque plate -forme peuvent partager des BUFFER par la mémoire physique. Le tableau suivant montre les TRR supportés par chaque SOC et les modules inclus dans chaque TRR.

| SOC | RRT (mode noyau Linux) | RRT (mode utilisateur Linux) | TRR (t - fil) |
| --- | --- | --- | --- |
| RV1106/RV1103 | VI / VPSS / VENC / AVS / VRGN / VALLOC / VSYS | Non pris en charge | Non pris en charge |
| RV1103B/RV1106B | VI / VPSS / VENC / AVS / VRGN / VALLOC / VSYS | VDEC / VO / VRGN / AI / AO / AENC / ADEC / AMIX / AF / TDE / VALLOC / VSYS / TDE | Non pris en charge |
| RK3308 | Non pris en charge | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO | Non pris en charge |
| RK3506 | Non pris en charge | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE |
| RV1126B | VI / VPSS / VENC / AVS / VRGN / VALLC / VSYS / GDC / IVS | VI / VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE | Non pris en charge |

## 6. VALLOC {#6-valloc}

L'algorithme de mémoire du cadre médiatique, qui est chargé d'attribuer et de gérer la mémoire requise par le cadre médiatique. Vous pouvez utiliser la commande suivante pour vérifier l'état de la mémoire actuelle :



```text
cat /dev/mpi/valloc
```



Renseignements détaillés :

| Article | Descriptif | Remarques |
| --- | --- | --- |
| modules | Informations sur les modules | Nom du module |
| version | Informations sur la version | Nom du dépôt: commit: numéro de version |
| construire | Construisez l'information | Date de compilation et de compilation |
| liste de mpi buf | Séparateur de liste de tampons | Les informations suivantes sont liées au BUF |
| buf_id | ID unique de cette plateforme | Utilisé pour identifier le MPI BUF, équivalent à HANDLE. Il affichera deux IDs, l'ID entre parenthèses étant l'ID unique de la plateforme. |
| piscine | ID du réservoir tampon | Le buf pool auquel le mpi buf appartient, -1 signifie pas de pool |
| ref | Nombre d'utilisations du buf MPI | +1 avant utilisation, -1 après utilisation; si le nombre est 0 et il n'y a pas de piscine, mpi buf est libéré (le libellé chinois; anglais dit 0 signifie pas de piscine) |
| Dma | Nombre d'utilisations de la DMA | +1 avant utilisation, -1 après utilisation, 0 signifie que dma_buf sera libéré |
| Utilisation | Nombre de références ajouté par non - cette RRT | Quand ref - utiliser == 0, il indique que ce RRT n'utilise pas ce BUF. |
| basefd | Base du DMA | Pour RRT en mode noyau Linux, basefd = -1 |
| État | Situation actuelle du buf | bit0: 1 - indique que l'objet a été enregistré, 0 - la ressource a été libérée bit1: 1 - indique que l'objet est accessible, 0 - inaccessible bit2: 1 - indique que l'objet a été supprimé, 0 - non supprimé bit3: 1 - indique que l'objet n'est pas autorisé à être supprimé, 0 - autorisé à être supprimé bit4: 1 - indique un objet privé, 0 - un objet public bit5: 1 - indique que l'identifiant est conservé lorsque l'objet est supprimé, 0 - non conservé bit6: 1 - indique que l'objet peut être surveillé, 0 - ne peut pas être surveillé bit7-9: Réservé bit10: 1 - indique que le BUFFER a été supprimé bit11-31: Réservé |
| taille | Taille du tampon | Unité: BYTE, 0 signifie qu'il est en mode d'emballage |
| poignée | Poignée tampon | Pour RV1106, c'est l'adresse physique |
| - Oui. | Adresse vitrulienne | RTOS Adresse virtuelle (même adresse physique) |
| pliant | Adresse physique | Adresse périphérique sur le bus IC |
| memtype | Type de mémoire | cma: mémoire contiguë; système: mémoire non contiguë; memfd: mémoire partagée entre les processus utilisateurs Linux |
| créer | Créateur de tampons | Enregistre la distribution de BUFFER, "supprimé" signifie que le créateur de ce BUFFER a été supprimé. |
| utilisateur | Utilisateur tampon | Pour tous les BUFFERS rotatifs, l'utilisateur actuel sera enregistré. et il y aura des POOLs dans les BUFFERS rotatifs. |
| Total général | Mémoire totale | Unité: BYTE |
| liste de pools de mpi | Séparateur de liste de piscine tampon | Les renseignements suivants sont liés à la POOL |
| poïde | ID unique mondial | pool_id = poïde signifie que ce BUFFER appartient à cette POOL |
| NKID | ID personnalisé | Si cette POOL a été importée du mode utilisateur, cet ID est l'identifiant de POOL en mode utilisateur |
| Total général | Nombre total de BUFFERS |  |

| Article | Descriptif | Remarques |
| --- | --- | --- |
| gratuit | Nombre de BUFFERS restant | Actuellement disponibles BUFFERS |
| min | Reste minimum | -1 indique la perte de cadre |
| taille | TAILLE BUFFER dans la piscine | Toutes les tailles BUFFER doivent être supérieures à cette valeur |
| niveau de référence | Pool Idle BUF REFCNT Filigrane | MPI BUF est considéré comme inactif lorsque son REFCNT est inférieur ou égal à cette valeur |
| État | État actuel du pool | bit0: 1-Indique l'objet est enregistré, 0-Resource est libéré bit1: 1-Indique l'objet est accessible, 0-Inaccessible bit2: 1- Indique l'objet est supprimé, 0-Non supprimé bit3: 1-Indique que l'objet n'est pas autorisé à être supprimé, 0-Délétion autorisée bit4: 1-Indique un objet privé, 0-Objet public bit5: 1-Indique que l'identifiant est conservé lors de la suppression, 0-Non retenu bit6: 1-Indique le support pour la surveillance, 0-Non monitorable bit7-31: Réservé |
| créer | Créateur de piscine |  |
| utilisateur | Utilisateur du pool |  |

## 7. VLOG {#7-vlog}

Gestionnaire de LOG du cadre médiatique.

### 7.1 LOG des noyaux {#71-kernel-log}



```text
cat /dev/mpi/vlog
```



### 7.2 Comment définir le niveau de sortie du module LOG {#72-how-to-set-the-log-output-level-of-the-module}

La commande `echo module=level > /tmp/rt_log_level` est utilisée pour modifier le niveau de sortie du module LOG, et cette commande affecte rockit so et ko en même temps. module = all cmpi mb sys vdec vend rgn vpss vgs tde avs wbc vo vi ai ao aenc adec level=0,1,2,3,4,5,6; 2 est ERR (rouge), 3 WRN (jaune), 4 INF (vert).

```text
echo module=level > /tmp/rt_log_level
```



### 7.3 Définir le chemin de sortie et la taille du logiciel SO LOG {#73-set-the-output-path-and-size-of-so-log}



```text
echo rt_log_path=/tmp/rockit.log > /tmp/rt_log_level

echo rt_log_size=1024000 > /tmp/rt_log_level
```



### 7.4 Effacer le LOG {#74-clear-log}



```text
echo 0 > /dev/mpi/vlog
```



## 8. VSYS {#8-vsys}

Le gestionnaire de relations médias, vous pouvez vérifier la relation de liaison actuelle et les informations de taux de cadre par la commande suivante:

```text
cat /dev/mpi/vsys
```



| Projet | Descriptif | Remarques |
| --- | --- | --- |
| modules | informations sur le module | nom du module |
| version | informations sur la version | nom de l'entrepôt: commit: numéro de version |
| construire | Informations sur la compilation | Date de compilation |
| mpi liste des nœuds | ligne de division de la liste des nœuds | Les informations suivantes sont liées aux nœuds |
| id | ID unique au niveau mondial | Utilisé pour identifier le noeud MPI, équivalent à HANDLE |
| nom | Le nom du périphérique utilisé pour créer le NODE | Plusieurs NODE peuvent avoir le même nom |
| poignée | Poignée NODE | Pointeur de mémoire vers la structure du noeud |
| Nid | ID personnalisé rockit | ID personnalisé pour faciliter la gestion de ROCKIT NODE |
| uiid | ID du noeud de flux de données | Cet ID est utilisé pour interroger le tableau d'utilisateurs MPI BUF, permettant de déterminer le propriétaire actuel du BUF. |
| ref | Nombre d'utilisations | +1 avant utilisation, -1 après utilisation, 0, libération |
| infa_cnt | Nombre de cadres reçus | Nombre total de cadres de nœuds reçus |
| L'article 1er est modifié comme suit: | Nombre de pertes de cadre reçues | Perte de cadre causée par l'incapacité de traiter ou de traiter une défaillance, le contrôle de la vitesse de cadre n'est pas dans cette plage |
| Frêne | Taux de référence | Statistiques en S, le réglage n'est pas pris en charge |
| fbase | Taux de perte de cadre reçu | Recevoir le cadre fbase, prendre le premier cadre, et perdre le reste |
| Pays | Nombre réel d'images dans la file d'attente de l'utilisateur destinataire | L'utilisateur définit la taille de la file d'attente de l'utilisateur à travers la profondeur, et les cadres qui ne sont pas libérés après que l'utilisateur les obtient sont également comptés |
| profondeur | La profondeur de la file d'attente des utilisateurs sur la fin de réception | Ne peut pas dépasser la taille totale de la file d'attente avant-boutique, sinon l'avant-boutique peut être coincé |
| temps mort | Délai à la fin de la réception pour obtenir les données de la file d'attente de l'utilisateur | Unité: ms |
| onfa_cnt | Nombre de cadres envoyés | Nombre total de cadres de nœud envoyés |
| L'article 1er est modifié comme suit: | Nombre de pertes de cadre envoyées | Perte de cadre causée par l'incapacité de traiter ou de traiter une défaillance, le contrôle de la vitesse de cadre n'est pas dans cette plage |
| Frêne | Taux d'encadrement envoyé | Statistiques en s, la mise en place n'est pas prise en charge |
| fbase | Rapport de perte de cadre envoyé | Envoyer les cadres fbase, envoyer le premier cadre, et perdre le reste |
| Pays | Nombre réel d'images dans la file d'attente de l'utilisateur | L'utilisateur définit la taille de la file d'attente de l'utilisateur à travers la profondeur, et les cadres qui ne sont pas libérés après que l'utilisateur les obtient sont également inclus |
| profondeur | La profondeur de la file d'attente des utilisateurs sur la fin d'envoi | Ne peut pas dépasser la taille totale de la file d'attente avant-boutique, sinon l'avant-boutique peut être coincé |
| temps mort | Délai de fin d'envoi pour obtenir les données de la file d'attente utilisateur | Unité: ms |
| itimime | Temps nécessaire pour recevoir 1 cadre | Unité: nous |

| Projet | Descriptif | Remarques |
| --- | --- | --- |
| otemps | Temps nécessaire pour envoyer 1 image | Unité: nous |
| État | État actuel des nœuds | bit0: 1-Indique que l'objet est enregistré, 0-Resource est publiée bit1: 1-Indique que l'objet est accessible, 0-Inaccessible bit2: 1- Indique que l'objet est supprimé, 0-Non supprimé bit3: 1-Indique que l'objet n'est pas autorisé à être supprimé, 0- Suppression autorisée bit4: 1-Indique qu'un objet privé, 0-Objet public bit5: 1- Indique que l'identifiant est conservé lors de la suppression, 0-Non retenu bit6: 1-Indique la prise en charge de la surveillance, 0-Non monitorable bit7-9: Réservé bit10: 1-En processus de suppression... bit11: 1-Rafraîchissement BUF... bit12: 1-En fonctionnement... bit13: 1-A une liaison avec une étape précédente... bit14: 1-Automatically oppose sur la liaison avec une étape précédente... bit15-31: Réservé |
| noeud suivant | Numéro suivant | Prise en charge 1 NODE liant plusieurs NODE |
| mpi contrôle du cadre des nœuds | Tableau de contrôle de la vitesse de la trame du nœud | Les informations suivantes sont liées au contrôle de la vitesse de la trame NODE |
| id | ID unique au niveau mondial | Utilisé pour identifier le noeud MPI, équivalent à HANDLE |
| nom | Le nom du périphérique utilisé pour créer le NODE | Plusieurs NODE peuvent avoir le même nom |
| Tableau | Tableau des pertes de renommée | La taille est égale à la vitesse de l'image; n conserve n images, 0 images gouttes (source chinoise). Anglais dit plutôt 0 conserve, 1 gouttes; vérifier le SDK. |
| liste dev mpi | Liste des périphériques ROCKIT | Voici les informations de l'appareil |
| id | ID du périphérique | Identifiant unique au niveau mondial |
| nom | Nom du périphérique | Utilisé pour une différenciation facile des appareils |
| poignée | Poignée du périphérique | Adresse mémoire de la structure du dispositif |
| ref | Numéro de référence | Augmentation de 1 pour chaque référence ouverte |
| noeud | NODE sur le périphérique | Liste tous les NODE sur le périphérique par leurs IDs |

## 9. VENC {#9-venc}

Les paramètres d'encodage peuvent être obtenus par la commande suivante :

```text
cat /proc/vcodec/enc/venc_info
```


### `venc thread status` {#venc-thread-status}

| Paramètre | Descriptif |
| --- | --- |
| last_runing (EN: last_running) | Le moment où le fil est le plus récent |
| run_cnt | Nombre de fois que le fil a fonctionné |
| que_cnt | Nombre de fois que le thread a été déclenché |

### `venc chn running status` {#venc-chn-running-status}

| Paramètre | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| (EN: courant) | Indique si le canal est actif |
| combo_run | Indique si le codage combiné JPEG dans un canal est actif |
| cfg_gap | Consommation de temps des registres de configuration d'un canal(en ms) |
| strm_cnt | Nombre de flux mis en cache dans un canal |
| strm_out | Nombre de flux envoyés à la demande dans un canal |
| gap_time | Intervalle entre les deux dernières heures de début d'encodage d'un canal (en ms) |
| cb_gap_time | Intervalle de temps entre deux opérations d'encodage combinées JPEG |
| last_cb_start | L'heure de début la plus récente du JPEG combiné encodage. |
| last_cb_end | La dernière fin du JPEG a combiné l'encodage. |
| queue_size | Taille de la file d'attente tampon dans le canal |
| pkt_total_cnt | Le nombre total de paquets dans un canal |
| pkt_user_get | Nombre de paquets acquis par l'application dans le canal |
| pkt_user_put | Nombre de paquets libérés par l'application dans le canal |
| seq_user_get | Seq du flux actuel acquis par la demande |
| seq_user_put | Séq du flux actuel publié par la demande |
| seq_encoded | Séq du contenu encodé actuel dans le canal |
| seq_encoding | Séq du contenu actuellement encodé dans le canal |

### `venc chn attr 1` {#venc-chn-attr-1}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Largeur | La largeur du canal d'encodage |
| Hauteur | La hauteur du canal d'encodage |
| Tapez | Le type de canal d'encodage |
| Par cadre | Get stream ID by frame n: get by package(actuellement non supporté) y: get by frame |
| Séquence | ID de séquence C'est l'ID de séquence de cadre quand il est acquis par frame, et c'est l'ID de séquence de paquet quand il est acquis par paquet |
| GOMMODE | Mode GOP |
| Prio | La valeur de la priorité de canal |
| MaxWidth | La largeur maximale du canal d'encodage |
| Hauteur maximale | La hauteur maximale du canal d'encodage |
| En ligne | Activer l'option d'enroulement |
| RefShare | Indique si la reconstruction/référence est partagée |

### `venc chn attr 2` {#venc-chn-attr-2}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Vestre | Indique s'il faut activer l'encodage |
| Fr.Src. | Le taux de la trame source du contrôle de la fréquence de la trame VENC, c'est-à-dire le taux de la trame d'entrée |
| TarFr | Taux de réglage du taux de la trame VENC |
| Timeref | Heure de début du VENC |
| PixFmt | Le format de l'encodage du cadre actuel |
| Réel | Taux réel de cadre VENC |
| Rotation | Indique si VENC permet la rotation |
| Miroir | Indique si VENC permet le miroir |

### `ring buf status` {#ring-buf-status}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| w_pos | Écrire la position du flux de code buf |
| r_pos | Lire la position du flux de code buf |
| used_len | Espace utilisé par le buf de ruisseau |
| total_len | La taille totale de l'espace du flux de code buf |
| min_size | Espace libre minimum nécessaire pour l'attribution d'un cadre (source chinoise; l'anglais dit la dernière fois) |
| l_w_pos | Dernière mise à jour de la position d'écriture |
| l_r_pos | Dernière mise à jour de la position de lecture |
| max_use_len | L'espace maximal utilisé par le flux de code buf |

### `hw status` {#hw-status}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| hw_run | Le canal actuel est en cours d'exécution |
| enc_status | enc statut: 0: ENC_STATUS_CFG_IN, 1: ENC_STATUS_CFG_DONE, 2: ENC_STATUS_START_IN, 3: ENC_STATUS_START_DONE, 4: ENC_STATUS_RUN_TASK_IN, 5: ENC_STATUS_RUN_TASK_DONE, 6: ENC_STATUS_INT_IN, 7: ENC_STATUS_INT_DONE, 8: ENC_STATUS_SLICE_INFO_IN, 9: ENC_STATUS_SLICE_INFO_DONE |
| pkt_fail_cnt | Les temps de requêtes enc pannes de pool de paquets |
| ring_fail_cnt | Temps de défaillance de l'allocation des bufs |
| cfg_fail_cnt | Temps de production des défaillances d'informations de configuration matérielle |
| start_fail_cnt | Temps de déclenchement des défaillances de codage matériel |
| pkt_full_cnt | Le nombre de chutes de cadre causées par PACKET dépasse 100. |

### `hw param` {#hw-param}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| qp_dlt_row_i | La valeur d'amplitude maximale du réglage QP au niveau de la ligne pour les images I |
| qp_dlt_row | Valeur maximale d'amplitude du réglage QP au niveau de la ligne pour les images P |
| qbias_en | Interrupteur de réglage des biais |
| qbias_i | Valeur partiale du bloc I |
| qbias_p | Valeur partiale du bloc P |
| flt_str_i | Résistance au filtre des cadres I |
| flt_str_p | Résistance au filtre des cadres P |
| thrd_i | Tableau de seuil de madi pour les cadres I |
| thrd_p | Tableau de seuil madi pour les cadres P |
| step_i | Tableau utilisé pour la recherche AQ basée sur thrd_i pour les images I |
| step_p | Tableau utilisé pour la recherche AQ basée sur thrd_p pour les images P |
| qbias_arr | Configuration partiale |
| aq_rnge_arr | Configuration de la plage de contraintes AQ |

### `fine tunning param` {#fine-tunning-param}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| scene_mode | Mode scène |
| md_swth_en | Interrupteur statique de mouvement |
| deblur_str | Force du déblur |
| atr_str | Résistance de l'anti-anneau |
| atl_str | Résistance de l'anti-ligne |
| lambda_idx | Indice de Lambda pour les cadres P |
| lambda_i_idx | Indice de Lambda pour les images I |
| atf_str | Résistance du anti-flècheur |
| static_frm_num | Valeur seuil des cadres pour déterminer le blocage |
| madp16_th | Seuil de madp16 pour le silence de bloc |
| skip16_wgt | Effet d'amélioration du biais skip16 |
| skip32_wgt | Effet d'amélioration du biais skip32 |
| lgt_chg_lvl | Niveau de paramètre d'optimisation pour les scènes avec des changements d'éclairage |

### `venc roi attr` {#venc-roi-attr}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Roi | Indice du ROI |
| x | Coordonnées de départ dans la direction horizontale |
| y | Coordonnées de départ dans la direction verticale |
| w | Largeur du ROI |
| h | Hauteur du ROI |
| qualité | Valeur QP des macroblocs ROI |
| intra | Indique si les macroblocs ROI sont obligés de coder |
| abs_qp | Activer le commutateur QP absolu |

### `hw session infos` {#hw-session-infos}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| dispositif | Nom du périphérique |
| hw_running | État de fonctionnement du matériel |
| en ligne | Activer l'option d'enroulement |
| wrap_ovfl | Nombre de débordements d'enveloppes |
| bs_ovfl | Nombre de dépassements du tampon de flux |
| wrap_src_mis | Nombre d'erreurs de répartition de la source d'emballage |
| enc_err_cnt | Nombre d'erreurs d'encodeur |
| enc_err_irq | Interruption de la valeur d'enregistrement lorsque l'erreur encodeur |
| enc_err_st | État de la valeur d'enregistrement lorsque l'erreur encodeur |

### `bitstream buffer addr` {#bitstream-buffer-addr}

| Paramètres | Descriptif |
| --- | --- |
| haut | Haut de la pile tampon de flux |
| bot | Le bas de la pile tampon de flux |
| wr | Ecrire l'adresse du tampon de flux |
| rd | Lire l'adresse du tampon de flux |

### `h264e chn attr` {#h264e-chn-attr}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Largeur | Largeur en pixels |
| Hauteur | Hauteur en pixels |
| Profil | Profil du canal d'encodage Base: base Mp:profil principal Hp:haut profil |

### `Syntax INFO1` {#syntax-info1}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Slcsptten | Indique s'il faut utiliser la tranche |
| Découpe | slice mode 1 : splited par octet 2 : splited par macroblock |
| Taille des selles | La taille de la tranche, lorsque le split_mode est différent, les significations de slice_size sont différentes |
| IntraRefraîchissement | Indique s'il faut activer le cadre P pour rafraîchir les macroblocs I |
| Rafraîchir le mode | Le mode de rafraîchissement de la ligne I macroblocs : Rafraîchir par colonne de ligne : Rafraîchir par colonne |
| RafraîchirNum | Rafraîchir le nombre de lignes ou de colonnes de macroblocs I dans chaque cadre |

### `Syntax INFO2` {#syntax-info2}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Profil | Le type de profil du canal d'encodage Base : Base MP : Profil principal HP : Profil élevé |
| Cabac | Mode d'encodage entropie, cavlc ou camac |
| Trans8 | Mode de transformation utilisé Seul le mode trans4x4 est activé par défaut Y: active le mode trans8x8 |
| Mode d'escalade | Mode de liste d'échelle |
| Poc | La valeur de l'élément syntaxique pic_order_cnt_type |
| Alpha | La valeur de l'élément syntaxique slice_alpha_c0_offset_div2 |
| Bêta | La valeur de l'élément syntaxique slice_beta_offset_div2 |

### `h265e chn attr` {#h265e-chn-attr}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Largeur | Largeur en pixels |
| Hauteur | Hauteur en pixels |
| Profil | Profil de la chaîne principale d'encodage : profil principal |

### `Syntax INFO1` {#syntax-info1-1}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Slcsptten | Indique s'il faut utiliser la tranche |
| Découpe | slice mode 1 : splited par octet 2 : splited par macroblock |
| Taille des selles | La taille de la tranche, lorsque le split_mode est différent, les significations de slice_size sont différentes |
| IntraRefraîchissement | Indique s'il faut activer le cadre P pour rafraîchir les macroblocs I |
| Rafraîchir le mode | Le mode de rafraîchissement de la ligne I macroblocs : rafraîchissement par colonne de ligne : rafraîchissement par colonne |
| RafraîchirNum | Rafraîchir le nombre de lignes ou de colonnes de macroblocs I dans chaque cadre |

### `Syntax INFO2` {#syntax-info2-1}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| Dblken | Valeur négligée de l'élément syntaxique slice_deblocking_filter_disabled_flag |
| Tc | La valeur de l'élément syntaxique slice_tc_offset_div2 |
| Bêta | La valeur de l'élément syntaxique slice_beta_offset_div2 |
| Saoluma | La valeur de l'élément syntaxique slice_sao_luma_flag |
| Saochroma | La valeur de l'élément syntaxique slice_sao_chroma_flag |
| Lissage intra-smoothing | La valeur de l'élément syntaxique strong_intra_smoothing_enabled_flag |
| Mode d'escalade | Mode de liste d'échelle |
| TmvpEn | Activer le commutateur TMVP |

### `Trans Info` {#trans-info}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| CbQpoffset | La valeur de l'élément syntaxique pps_cb_qp_offset |
| CrQpoffset | La valeur de l'élément syntaxique pps_cr_qp_offset |

### `jpege chn attr` {#jpege-chn-attr}

| Paramètres | Descriptif |
| --- | --- |
| ID | Encodage de l'ID du canal |
| largeur | Largeur de l'image en Pixel |
| hauteur | Hauteur de l'image en Pixel |
| Quantité | Quantification des canaux qp |
| qfacteur | Le qfactor utilisé par le canal |
| qfmax | La valeur maximale de qfactor utilisée par le canal |
| - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - | La valeur minimale du qfactor utilisé par le canal |

### `RC base param1` {#rc-base-param1}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| Gop | Groupe d'images encodage (GOP) |
| StatTm | Temps statistique de contrôle des taux en secondes |
| Cf. | VI (entrée vidéo) taux de trame |
| Fr. | Taux de calibrage cible |
| RcMode | Mode de régulation de vitesse (cbr/fixqp/vbr/avbr/smart) |
| Br(kbps) | Débit en kbps |
| IQp | QP des images I, valide en mode FixQp |
| PQp | QP des images P, valide en mode FixQp |

### `RC base param2` {#rc-base-param2}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| Les | QP minimum pour les images P |
| MaxQp | QP maximum pour les images P |
| Les | QP minimum pour les images I |
| Les données sont disponibles sur le site internet de l'Agence. | QP maximum pour les images I |
| ActiverIdr | Activer le commutateur d'IDR Y: Activer N: Désactivé |

### `RC run comm param1` {#rc-run-comm-param1}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| bLost | Indique s'il faut déposer des images lorsque le débit instantané dépasse le seuil fixé |
| Pertes | Le seuil de chute du cadre |
| Perte de Frmstr | Statistiques du nombre de cases |
| EncGap | Écart entre les images d'encodage |

### `RC run comm param2` {#rc-run-comm-param2}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| C'est un peu comme si c'était le cas. | Mode de traitement des cadres de super-taille |
| SPRIFRM | Seuil de super-cadres I |
| SprPFrm | Seuil de super-cadres P |
| RCPriorit | Débit prioritaire de contrôle des taux : Priorité de seuil de seuil de seuil de la super-dimension |

### `RC gop mode attr` {#rc-gop-mode-attr}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| GopMode | Type de gop_mode |
| IpQpDelta | La valeur Qp Delta du cadre IP. Pour le mode SmartP, il affiche la valeur Qp Delta des cadres Bg et P-. Gamme: [10, 30] |
| BgIntervalle | Intervalle des images P spéciales : Moins ou égal à Gop |
| VQpDelta | La valeur de Qp Delta des images virtuelles I et P-frames Gamme: [-10, 30] |

### `RC run vbr common param` {#rc-run-vbr-common-param}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| ChgPs | Le rapport du débit au début du réglage VBR QP au débit maximal. Cette valeur est calculée par débit/max_bitrate * 100 |
| - C'est pas vrai. | Le ratio minimum de débit de cadre IP. Portée : [1100]. Valeur par défaut : 1 |
| C'est un peu trop. | Le rapport maximal de débit de cadre IP. Gamme: [MinIprop, 100]. Valeur par défaut : 100 |
| MaxQp | La valeur QP maximale des cadres P. Gamme: [0, 51]. Valeur par défaut : 51 |
| Les | La valeur minimale de QP des cadres P. Gamme : [0, MaxQp]. Valeur par défaut : 24 |
| Les données sont disponibles sur le site internet de l'Agence. | La valeur QP maximale des images I. Gamme: [0, 51]. Valeur par défaut : 51 |
| Les | La valeur minimale de QP des cadres I. Gamme : [0, MaxIQp]. Valeur par défaut : 24 |
| FrmMaxQp | QP maximum pour les images P au niveau du cadre |
| Les données de l'enquête sont disponibles sur le site web de la Commission. | QP minimum pour les cadres P au niveau du cadre |
| Les données de base sont disponibles sur le site web de la Commission. | QP maximum pour les images I au niveau du cadre |
| Les données de base sont disponibles sur le site web de la Commission. | QP minimum pour les images I au niveau du cadre |
| MaxReEncTimes | Nombre de temps de réencodage par cadre. 0 signifie qu'il n'y a pas de réencodage. Plage : [0, 3] Valeur par défaut : 1 |

### `RC run cbr param` {#rc-run-cbr-param}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| - C'est pas vrai. | Le rapport minimal des cadres IP. Gamme: [1, 100] |
| C'est un peu trop. | Le rapport maximal des cadres IP. Gamme: [MinIprop, 100] |
| MaxQp | Le QP maximum des cadres P, utilisé pour la qualité de serrage. Portée: [0, 51] |
| Les | Le QP minimum des cadres P, utilisé pour bloquer la fluctuation du débit. Portée : [0, MaxQp] |
| Les données sont disponibles sur le site internet de l'Agence. | Le QP maximal des I-frames, utilisé pour contrôler le nombre minimum de bits pour les I-frames. Portée: [0, 51] |
| Les | Le QP minimum des I-frames, utilisé pour contrôler le nombre maximum de bits pour les I-frames. Portée : [0, MaxIQp] |
| FrmMaxQp | QP maximum pour les images P au niveau du cadre |
| Les données de l'enquête sont disponibles sur le site web de la Commission. | QP minimum pour les cadres P au niveau du cadre |
| Les données de base sont disponibles sur le site web de la Commission. | QP maximum pour les images I au niveau du cadre |
| Les données de base sont disponibles sur le site web de la Commission. | QP minimum pour les images I au niveau du cadre |
| MaxReEncTimes | Nombre de temps de réencodage par cadre. 0 signifie qu'il n'y a pas de réencodage. Portée: [0, 3] |

### `RC run avbr param` {#rc-run-avbr-param}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| MaxStillQP | Maximum toujours QP |
| MotionSensi | Sensibilité au mouvement |
| Min. | Pourcentage minimal de la durée de vie |

### `RC HierarchicalQp INFO` {#rc-hierarchicalqp-info}

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| bEnable | Indique si QP en couches est activé |
| Nombre de cadres[0] | Nombre de cadres de QP dans la couche 1 |
| FrameNum[1] | Nombre de cadres de QP dans la couche 2 |
| Nombre de cadres[2] | Nombre de cadres de QP dans la couche 3 |
| Nombre de cadres[3] | Nombre de cadres de QP dans la couche 4 |
| QpDelta[0] | QpDelta des cadres dans la couche 1 |
| QpDelta[1] | QpDelta des cadres dans la couche 2 |
| QpDelta[2] | QpDelta des cadres dans la couche 3 |
| QpDelta[3] | QpDelta des cadres dans la couche 4 |

RC debreath_effect info

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| bEnable | Indique s'il faut activer l'élimination de l'haleine |
| Force0 | Résistance à l'ablation respiratoire 0 |
| DeBrthEfctCnt | Temps de suppression de l'haleine qui est appliqué à l'image |

RC exécuter CBR/VBR info1

| Paramètre | Descriptif |
| --- | --- |
| C'est pourquoi, | Encodage de l'ID du canal |
| InsBr(kbps) | Débit instantané en kbps |
| En fr. | Taux instantané d'images |
| WatL | Seuil de débit |
| CfgBt(kb) | Taille de la cible du cadre précédent en kb |
| RealBt(kb) | Taille réelle du cadre précédent en kb |
| DPIatio | Le rapport entre la taille moyenne des cadres I et des cadres P |
| DémarrerQp | Démarrer QP |
| Les | PQ minimum |
| MaxQp | QP maximum |

### `mpp_packet pool` {#mpp_packet-pool}

| Paramètre | Descriptif |
| --- | --- |
| unused_cnt | Nombre de paquets inutilisés |
| used_cnt | Nombre de paquets utilisés |
| total_cnt | Nombre total de paquets |
| max_cnt | Nombre maximal de paquets |

### `mpp_buffer pool` {#mpp_buffer-pool}

| Paramètre | Descriptif |
| --- | --- |
| unused_cnt | Nombre de tampons inutilisés |
| used_cnt | Nombre de tampons utilisés |
| total_cnt | Nombre total de tampons |
| max_cnt | Nombre maximal de tampons |

### `mpp_frame pool` {#mpp_frame-pool}

| Paramètre | Descriptif |
| --- | --- |
| unused_cnt | Nombre de cadres inutilisés |
| used_cnt | Nombre de cadres utilisés |
| total_cnt | Nombre total de cadres |
| max_cnt | Nombre maximal de cadres |

## 10. Relation de cartographie entre venc_info et l'API rockit {#10-mapping-relationship-between-venc_info-and-rockit-api}

venc_info est les paramètres de configuration encodeur imprimés par le noyau. Actuellement, seuls les paramètres RV1103B/RV1106B et RV1103/RV1106 sont pris en charge.Ce chapitre se concentre principalement sur les configurations clés, mettant l'accent sur les effets subjectifs et les paramètres objectifs liés à la compression.

| venc_info | rockit api | membre rockit api | Remarque |
| --- | --- | --- | --- |
| qbias_en qbias_i qbias_p | RK_MPI_VENC_SetH264Qbias RK_MPI_VENC_SetH265Qbias | bEnable u32QbiasI u32QbiasP | RV1103/RV1106 supporté, RV1103B/RV1106B non supporté |
| qbias_en qbias_arr[18] | RK_MPI_VENC_SetH264Qbias2 RK_MPI_VENC_SetH265Qbias2 | bEnable u32Qbias2[18] | RV1103/RV1106 non pris en charge, version de mise à niveau RV1103B/RV1106B |
| DébutQp MaxQp MinQp MaxIQp MinIQp IpQpDelta MaxReEncTimes FrmMaxQp FrmMinQp FrmMaxIQp FrmMinIQp md_switch_qp | RK_MPI_VENC_SetRcParam | s32FirstFrameStartQp u32MaxQp u32MinQp u32MaxIQp u32MinIQp s32DeltIpQp s32MaxReEncodeTimes u32FrmMaxQp u32FrmMinQp u32FrmMaxIQp u32FrmMinIQp u32MotionSwitch statiqueFrmQp | QP inial,QP de niveau de verrouillage, configuration QP de niveau de ligne,QP de niveau de cadre, Nombre de réencoder |
| thrd_i[16] thrd_p[16] step_i[16] step_p[16] qp_dlt_row_i qp_dlt_row | RK_MPI_VENC_SetRcParam2 | Les données de l'enquête sont disponibles sur le site web de la Commission. | Paramètres AQ, réglage QP au niveau de la ligne |
| aq_rnge_arr[10] | RK_MPI_VENC_SetRcParam3 | u32AqRange[10] | RV1103/RV1106 non pris en charge, version de mise à niveau RV1103B/RV1106B |
| scene_mode | RK_MPI_VENC_SetSceneMode | enSceneMode | Mode scène |
| flt_str_i flt_str_p | RK_MPI_VENC_SetFilter | u32StrengthI u32StrengthP | Résistance au filtre |
| md_swth_en | RK_MPI_VENC_EnableMotionStaticSwitch | bEnable | Activer un fonctionnement à très faible débit statique (interrupteur de mouvement/statique) |
| deblur_str | RK_MPI_VENC_SetMotionDeblurStrength | u32Résistance | Supprimer la trace / flou de mouvement |
| atr_str | RK_MPI_VENC_SetAntiRing | u32AntiRing | Résistance de l'anti-anneau |
| atl_str | RK_MPI_VENC_SetAntiLine | u32AntiLine | Résistance de l'anti-ligne |
| atf_str | RK_MPI_VENC_SetAntiFlick | u32AntiFlick | Supprimer le bruit et le bruit (anti-flèche) |
| lambda_i_idx lambda_idx | RK_MPI_VENC_SetLambda | La Commission a adopté une décision sur la base de l'article 3 du règlement (CE) no 726/2008. | Configuration de Lambda |
| static_frm_num madp16_th skip16_wgt skip32_wgt | RK_MPI_VENC_SetStaticWeight | u32FrmNum u32Madp16Th u32Skip16Poids u32Skip32Poids | Scène statique saut tendance |

| venc_info | rockit api | membre rockit api | Remarque |
| --- | --- | --- | --- |
| lgt_chg_lvl | RK_MPI_VENC_SetLightChange | Niveau u32 | RV1103/RV1106 non pris en charge, RV1103B/RV1106B pris en charge |
| DblkEn alpha bêta | RK_MPI_VENC_SetH264Dblk | disable_deblocking_filter_idc slice_alpha_c0_offset_div2 slice_beta_offset_div2 | H.264 Filtre de déblocage |
| DblkEn Tc Beta | RK_MPI_VENC_SetH265Dblk | slice_deblocking_filter_disabled_flag slice_tc_offset_div2 slice_beta_offset_div2 | H.265 Filtre de déblocage |
| Saoluma Saochroma | RK_MPI_VENC_SetH265Sao | slice_sao_luma_flag slice_sao_chroma_flag | Paramètres de l'OAS |
| Lissage intra-smoothing | RK_MPI_VENC_SetH265PredUnit | strong_intra_smoothing_enabled_flag | H.265 filtrage solide intra-cadre |
| TmvpEn | RK_MPI_VENC_EnableTmvp | bEnable | Interrupteur de la TVMP H.265 |
| StatTm GopMode Gop | RK_MPI_VENC_SetChnAttr | u32StatTime enGopMode u32Gop | Temps statistique de contrôle des taux, mode GOP, longueur GOP |
| DécouplageMode CbQpOffset CrQpOffset | RK_MPI_VENC_SetH265Trans | bScalingListEnabled cb_qp_offset cr_qp_offset | Paramètres de quantification H.265 |
| trans8 DécoupageMode CbQpOffset CrQpOffset | RK_MPI_VENC_SetH264Trans | u32TransMode bScalingListValid chroma_qp_index_offset | Réutilisation de CbQpOffset et CrQpOffset de H.264 chroma_qp_index_offset |
| RcMode MinBr(kbps) MaxBr(kbps) | RK_MPI_VENC_SetChnAttr RK_MPI_VENC_EnableSvc | enRcMode u32MinBitRate u32MaxBitRate | Définir enRcMode à VBR, configurer u32MinBitRate et u32MaxBitRate, permettre SVC de déclencher le mode intelligent |
| bEnable Résistance0 | RK_MPI_VENC_SetDeBreathEffect | bEnable s32Strength0 | paramètres de la désinfectation |
| cu_dqp | RK_MPI_VENC_SetH265CuDqp | u32CuDqp | H.265 diff_cu_qp_delta_depth |

## 11. IVS {#11-ivs}

Les paramètres de surveillance vidéo intelligente peuvent être consultés via la commande suivante:

```text
cat /proc/vcodec/ivs/ivs_info
```


### `ivs channel attr` {#ivs-channel-attr}

| Paramètre | Descriptif |
| --- | --- |
| ID | ID du canal de surveillance vidéo intelligent |
| largeur | Largeur du chenal |
| hauteur | Hauteur du chenal |
| smear_en | interrupteur d'activation de frottis |
| weightp_en | interrupteur enbale poidsp |
| max_width | Largeur maximale du canal |
| max_height | Hauteur maximale du canal |
| md_en | Détection de mouvement active interrupteur |
| od_en | La détection d'occlusion permet l'interrupteur |

### `ivs common cfg` {#ivs-common-cfg}

| Paramètre | Descriptif |
| --- | --- |
| ID | ID du canal de surveillance vidéo intelligent |
| FMt | Type de format d'image |
| frm_acc_intval | Intervalle d'accumulation de la trame |
| frm_acc_gop | Cumul des cadres |

### `ivs md cfg` {#ivs-md-cfg}

| Paramètre | Descriptif |
| --- | --- |
| ID | ID du canal de surveillance vidéo intelligent |
| switch_sad | Mode de détection de mouvement : 0 - DAU avant la compensation moyenne; 1 - DAU moyenne compensée; 2 - minimum des deux; 3 - maximum des deux |
| thres_sad | 4x4 mouvement de niveau bloc SAD seuil |
| thres_move | Seuil du juge de la motion de bloc 8x8 |
| night_mode | Mode nuit activer l'interrupteur |
| filter_sw | Filtre à chateau volant activer interrupteur |
| thres_dust_mv | Le seuil de nombre de blocs volants de chatons autour du bloc actuel de 8x8 des huit blocs environnants de 8x8 |
| thres_dust_blk | Le seuil de nombre de blocs de chatons volants dans le bloc actuel de 8x8 composé de quatre blocs 4x4 |
| thres_dust_chng | Seuil pour la différence moyenne de luminance entre le bloc courant 8x8 et le bloc correspondant à la position du cadre précédent |

### `ivs od cfg` {#ivs-od-cfg}

| Paramètre | Descriptif |
| --- | --- |
| ID | ID du canal de surveillance vidéo intelligent |
| thres_complex | Seuil complexe de détection de l'occlusion |
| thres_complex_cnt | Nombre de seuils complexes dans la détection de l'occlusion |
| thres_sad | Seuil de DAU |

## 12. Le Conseil de sécurité VRGN {#12-vrgn}

Le gestionnaire RGN du cadre médiatique. Utilisez la commande suivante pour voir les informations RGN actuelles :

```text
cat /dev/mpi/vrgn
```



| Article | Descriptif | Remarques |
| --- | --- | --- |
| modules | Informations sur les modules | Nom du module |
| version | Informations sur la version | Nom du dépôt: commit: numéro de version |
| construire | Construisez l'information | Compilateur - date de compilation |
| Liste des rgn | Séparateur de liste RGN | Voici les informations relatives au RGN: |
| poignée | Poignée RGN | Utilisé pour identifier RGN |
| type | Type RGN | Utilisé pour identifier le type RGN: OverLAY, COVER, MOSAIC |
| largeur | Largeur de la surface RGN |  |
| heigth (EN: hauteur) | Hauteur de la surface RGN |  |
| format | Format de zone RGN | Les types OverLAY et COVER sont valides, «-1» indique que le type d'entrée n'est pas pris en charge. |
| buf_id | ID tampon actuellement utilisé pour RGN | Valable pour le type OverLAY, "-1" pour les autres types |
| Réfcnt | Nombre d'utilisations du tampon MPI |  |
| channel_num | Nombre de pièces jointes RGN | Nombre de canaux RGN ATTACH (modules) |
| Liste node_rgn | Délimiteur de liste node_rgn | Voici les informations relatives à NODE_RGN |
| id | ID unique pour le noeud | Utilisé pour identifier le noeud MPI |
| nom | Nom du périphérique pour créer le noeud | Plusieurs nœuds peuvent porter le même nom |
| h | Poignée RGN | Utilisé pour identifier le RGN, semblable à HANDLE |
| x | Zone RGN x coordonnées | X décalage de la position de départ de RGN |
| y | Zone RGN y coordonnées | Y décalage de la position de départ de RGN |
| h x y | Informations sur la position de zone RGN | Groupe de valeurs h, x et y qui identifient la position RGN. Il s'agit de 8 groupes au total. |

## 13. VRGA {#13-vrga}

Le manager de RGA à Rockit. Vous pouvez utiliser la commande suivante pour vérifier l'état actuel du NODE RGA :

```text
cat /dev/mpi/vrga
```



| Article | Descriptif | Remarques |
| --- | --- | --- |
| id | ID unique au niveau mondial | Utilisé pour identifier le noeud MPI, équivalent au HANDLE |
| nom | Nom du périphérique pour la création du NODE | Plusieurs NODE peuvent avoir le même nom |
| Ctx | Poignée de commande du noeud rga | Adresse virtuelle. On peut comparer avec le LOG pour confirmer quel NODE a un problème |
| Nid | ID personnalisé dans Rockit | ID personnalisé, qui facilite Rockit pour gérer le NODE |
| ref | Nombre d'utilisations | Ajouter 1 avant utilisation, soustraire 1 après utilisation. Quand il est 0, relâchez-le |
| contour | Drapeau de contournement | 1 indique que le noeud RGA n'effectue aucun traitement et passe directement à travers les données |
| csnt | Nombre de paramètres CROP | Position de la file d'attente des paramètres CROP |
| Cgnt | Nombre de paramètres d'obtention du CROP | Position de sortie de la file d'attente des paramètres CROP |
| ssnt | Nombre de paramètres SCALL | Position de la file d'attente des paramètres SCALL |
| sgnt | Nombre de paramètres d'obtention de SCALL | Position de sortie de la file d'attente des paramètres SCALL |
| type | Type de tâche RGA | 0: Généralités, 1: OSD |
| swidth | Largeur de sortie | La largeur réelle de l'image de sortie |
| c'est clair | Hauteur de sortie | La hauteur réelle de l'image de sortie |
| svwidth | Largeur de mémoire de sortie | La largeur de mémoire occupée par l'image de sortie, utilisée pour l'alignement de la mémoire. |
| svhheight | Hauteur de la mémoire de sortie | La hauteur de mémoire occupée par l'image de sortie, utilisée pour l'alignement de la mémoire. |
| Sfmt | Format de l'image de sortie | Voir en détail: rk_comm_video.h |
| cénalbé | Enregistrer le drapeau | 1 : Indique que le culturalage est effectué sur la source d'entrée |
| coordonnées | Paramètres de culture en pourcentage | 1 : Indique un pourcentage. 0: Coordonnées absolues. |
| CXP | Coordination X de la surface de culture | Lorsque la coordonnée = 1: Indique un pourcentage. Lorsque la coordonnée = 0: Coordonnées absolues. |
| Cypode | Coordonnée Y de la superficie cultivée | Lorsque la coordonnée = 1: Indique un pourcentage. Lorsque la coordonnée = 0: Coordonnées absolues. |
| la largeur | Largeur de la surface de culture | Lorsque la coordonnée = 1: Indique un pourcentage. Lorsque la coordonnée = 0: Largeur absolue. |
| - C'est pas vrai. | Hauteur de la surface de culture | Lorsque la coordonnée = 1: Indique un pourcentage. Lorsque la coordonnée = 0: Hauteur absolue. |
| travail | Emplois dans le cadre du NODE actuel | Liste les emplois non traités dans le cadre du NODE actuel sous forme d'ID |

## Différences de sources et notes de vérification {#source-discrepancies-and-verification-notes}

- Les deux sources indiquent V2.28.0 et 2025-04-27. Le chinois ajoute `memtype` et `nkid` ; les deux champs sont inclus dans chaque langue. Le nombre de pages ne permet pas à lui seul d'établir la fraîcheur.
- VSYS `table`: Chinois dit que la taille est la vitesse de l'image, n conserve n images et 0 images gouttes. L'anglais dit 0 conserve et 1 goutte. Le corps utilise la base chinoise; cette contradiction doit être vérifiée par rapport au SDK.
- `isp_max_h` est défini comme la hauteur d'entrée, mais les deux sources disent -width après le graving. Vérifiez l'implémentation SDK et le diagnostic original plutôt que de changer silencieusement la dimension.
- La liste des modules du noyau RV1126B sort `VALLC`; `cenalbe`, `SCALL` et `RK_MPI_SYS_RelasePhyMemory` conservent également les orthographes sources. Les `last_runing`, `runing` et `heigth` chinois correspondent à `last_running`, `running` et `height` anglais; les deux orthographes sont affichés dans les champs pertinents.
- Les deux tables API map `qp_dlt_row_i` à `u32RowQpDelta` et `qp_dlt_row` à `u32RowIQpDelta`. Leur signification apparente d'E/P peut être incohérente; les cartes n'ont pas été échangées.
- Le chinois possède des tables `mpp_packet pool` et `mpp_buffer pool` séparées; l'anglais appelle les deux `mpp_buffer pool`. Les légendes chinoises sont utilisées ici; les tables de paquets, tampons et frame sont toutes conservées.
- L'anglais ajoute -8 groupes au total pour VRGN `h x y`; ceci est conservé dans toutes les langues. L'anglais appelle `wcnt` un taux d'image alors que le chinois spécifie un nombre d'images; le chinois est utilisé. Pour `min_size`, le chinois spécifie un espace libre minimum pour l'attribution d'un cadre alors que l'anglais dit le plus récent; la signification chinoise est utilisée.
- La Warp anglaise est interprétée comme un emballage selon le chinois; les identifiants restent inchangés. Les détails chinois sur les macroblocs ROI, le SAD à compensation moyenne, l'opération statique à très faible débit, l'enlèvement des pistes et le bruit de brouillage/de ramassage sont également conservés.

{% endraw %}
