---
title: 'Rockchip RT-Thread Ymodem: Protocole, transfert de fichiers et compatibilité'
description: 'Rockchip RT-Thread Ymodem: Protocole, Transfert de fichiers et compatibilité — V1.0.0'
excerpt: 'Rockchip RT-Thread Ymodem: Protocole, transfert de fichiers et compatibilité'
translation_key: 139-rockchip-rtthread-ymodem
slug: 139-rockchip-rtthread-ymodem
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Filetage RT
- Ymodem
- UART
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread Ymodem: Protocole, transfert de fichiers et compatibilité

Texte technique complet de la version chinoise RK-KF-YF-076 V1.0.0, pages 6–9. La source marque le produit/la version comme étant générale et ne valide pas une carte ArmSoM, SoC ou BSP spécifique. Il s'agit d'une référence de plate-forme RT-Thread, pas d'un guide du noyau Linux. Vérifier la source RT-Thread, UART, niveaux de tension, DFS et configuration du firmware. Aucun PDF en anglais n'a été fourni; les quatre langues utilisent les quatre chiffres originaux en chinois-PDF, même lorsque leurs étiquettes sont en anglais. Les performances et la compatibilité sont des rapports sources historiques, et non des tests matériels ArmSoM.

> Qualification éditoriale : la source prétend que File_size radix, les réticulations après des erreurs CRC et la piste inoffensive 0x1A sont conservées, non généralisées à toutes les implémentations Ymodem. Pour le firmware binaire, surtout, vérifiez l'implémentation et comparez la longueur du fichier/checksum avant et après le transfert ; rembourrage n'est pas automatiquement inoffensif. La compatibilité et le statut en amont ne concernent que la période de référence.

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. Principes de fonctionnement {#1-operating-principles}

Ymodem transfère des fichiers sur un port série et a évolué à partir de Xmodem. Ses blocs de données habituels contiennent 128 ou 1024 octets, produisant des paquets de 133 ou 1029 octets. La source décrit CRC16 vérification et terminaison lors d'une vérification ratée. Chuck Forsberg a considéré les tailles optionnelles de paquets, les méthodes de checkum et la retransmission d'erreurs lors de la conception d'Ymodem; la source attribue les nombreuses variantes à ces options non-strictes. Les implémentations logicielles peuvent donc être incompatibles. RT-Thread cible principalement la compatibilité avec SecureCRT. L'échange expéditeur/récepteur comporte trois phases : poignée de main, transfert et terminaison.

![Échange expéditeur/récepteur Ymodem](/docs/rockchip-rtthread-ymodem/assets/cn-p006-figure-01.webp)

Échange expéditeur/récepteur Ymodem

### 1.1 Serre-mains {#11-handshake}

Le récepteur envoie régulièrement C (0x43), ici tous les 1s. L'expéditeur répond avec `SOH|0x00|0xFF|File_name 00 File_size NULL|CRC16|`. SOH (0x01) identifie un bloc de 128 octets; utilise STX (0x02) pour un bloc de 1024 octets. 0x00 est le numéro de séquence du paquet et 0xFF son complément. File_name devient le nom de fichier reçu; File_size détermine la zone de stockage attribuée par le récepteur. La source indique que File_size est normalement le nombre d'octets dans ASCII hexadécimal, mais SecureCRT utilise une valeur décimale ASCII. Les deux derniers octets contiennent CRC16. Le récepteur retourne ACK (0x06), suivi de C (043), pour commencer le transfert de fichier. Si aucun paquet expéditeur n'arrive après des requêtes C répétées, le récepteur peut sortir; cet exemple permet 10 tentatives.

### 1.2 Transfert {#12-transfer}

L'expéditeur envoie `SOH|0x01|0xFE| Data[0~127] |CRC16|`; le récepteur reconnaît avec ACK (0x06), puis l'expéditeur passe au paquet suivant. La source indique que SecureCRT ne demande pas de retransmission avec NAK (0x15) après un paquet de données erroné, mais abandonne plutôt. Son test initial, en utilisant la procédure de demande ci-dessous, aurait transféré un fichier de plus de 5M à 115200 baud sans erreur. Le paquet final est `SOH|0x??|0x??| Data[0~??] 0x1A |CRC16|`. Un bloc court est rembourré à 128 octets avec 0x1A, représentant Ctrl+Z/fin de fichier. La source appelle les octets 0x1A de suite normaux et dit qu'ils n'affectent pas le fichier ou son utilisation; voir la qualification ci-dessus. Pendant le transfert, l'expéditeur peut envoyer CAN (0x18), ou l'utilisateur du terminal peut appuyer sur Ctrl+C, pour annuler.

### 1.3 Fin de la procédure {#13-termination}

L'expéditeur envoie EOT (0x04). Le récepteur demande confirmation avec NAK (0x15); l'expéditeur répète EOT (0x04) et le récepteur retourne ACK (0x06), mettant fin à ce fichier. Le récepteur envoie C (0x43) pour demander un autre fichier. Si aucun n'est maintenu, l'expéditeur envoie `SOH|0x00|0xFF| NULL |CRC16|`; le récepteur répond ACK (0x06). La session Ymodem est alors terminée.

## 2. Guide de demande {#2-application-guide}

### 2.1 Configuration Ymodem {#21-ymodem-configuration}

Les exemples de protocole et d'application sont sous `/components/utilities/ymodem`: ymodem.c et ymodem.h implémentent le protocole; ry_sy.c implémente la réception/transmission de fichiers. Exécutez `scons --menuconfig` et activez Ymodem sous Utilitaires. D'autres fournisseurs utilisent souvent Ymodem pour les mises à niveau RT-Thread OTA, qui ne doivent pas dépendre de DFS. Rockchip l'utilise principalement pour les fichiers, donc ry_sy.c doit lire/écrire DFS. Le transfert de fichiers permet d'activer les commandes ry_sy. Le tableau CRC utilise en option un tableau de recherche au lieu de calculer directement. En théorie, c'est plus rapide, mais la source ne rapporte aucun gain significatif pour les blocs de 128 octets à 115200 baud; le désactivation permet d'économiser le stockage. Compilez et téléchargez le firmware configuré, puis utilisez Ymodem sur le port série.

```text
RT-Thread Components --->
            Utilities --->
                [*] Enable Ymodem
                    [ ] Enable CRC Table in Ymodem
                    [*] Enable file transfer feature
```

### 2.2 Réception des fichiers {#22-receiving-files}

La réception utilise la console par défaut; un argument de commande sélectionne un autre UART. Entrez `ry`: la console imprime C en attendant l'hôte. Dans SecureCRT choisissez Transfert → Envoyer Ymodem et sélectionnez le fichier. Progress est affiché pendant la réception. Pour un autre périphérique, par exemple, saisissez `ry uart2`. Pendant le transfert de fichier, toute impression série est temporairement désactivée.

![Exemple de fichier de réception original](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-01.webp)

Exemple de fichier de réception original

```text
msh />ry
CCCC
Starting ymodem transfer.  Press Ctrl+C to cancel.
Transferring test.mp3...
  100%    2476 KB       3 KB/sec    00:10:51       0 Errors
```

Les fichiers reçus sont enregistrés dans le répertoire racine par défaut. Changez fpath dans `_rym_recv_begin` dans ry_sy.c pour sélectionner une autre destination.

### 2.3 Envoi des fichiers {#23-sending-files}

Envoyant également des valeurs par défaut à la console; un argument sélectionne un autre UART. Entrez `sy file_path` et attendez l'hôte. Dans SecureCRT choisissez Transfert → Recevez Ymodem. Les progrès sont affichés pendant la transmission. Utilisez `sy file_path uart2` pour uart2. Pendant le transfert de fichier, toute l'impression série est temporairement désactivée.

![Exemple de fichier d'envoi original](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-02.webp)

Exemple de fichier d'envoi original

```text
msh />sy /test.mp3

Starting ymodem transfer.  Press Ctrl+C to cancel.
Transferring test.mp3...
  100%    2476 KB       3 KB/sec    00:10:52       0 Errors
```

Utilisez un chemin de fichier absolu; les chemins relatifs ne sont pas pris en charge par cette version source. Le récepteur crée un nom de fichier contenant le chemin entier. Modifier `_rym_send_begin` dans ry_sy.c pour analyser et enlever la partie du répertoire si nécessaire.

## 3. Problèmes connus et améliorations prévues {#3-known-issues-and-planned-improvements}

Au moment de la source, le protocole et le code d'application avaient été en amont et fusionnés en RT-Thread master, comme indiqué. La source énumère ces objectifs de développement supplémentaires :

1. Prise en charge de l'envoi de paquets avec des blocs de données 1024 octets.

2. À 115200 baud, le débit était stable autour de 4kB/s. La hausse du taux de baud à 1,5M ou plus a causé des erreurs de transfert.

3. À 115200 baud, la limite théorique était de 11kB/s et la limite pratique de 8kB/s; les frais généraux du protocole étaient importants.

4. Prise en charge d'autres applications de terminal.

![Capture d'écran originale RT-Thread fusion-enregistrement](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-03.webp)

Capture d'écran originale RT-Thread fusion-enregistrement

## 4. Compatibilité logicielle signalée par la source {#4-software-compatibility-reported-by-the-source}

| Système d'exploitation | Terminal | Recevez | Envoyer |
| --- | --- | --- | --- |
| Fenêtres | Sécurité | Pris en charge | Pris en charge |
| MacOS | Sécurité | Non pris en charge | Pris en charge |
| MacOS | Minicom | Non pris en charge | Non pris en charge |
| Linux | Minicom | Pris en charge | Non pris en charge |

{% endraw %}
