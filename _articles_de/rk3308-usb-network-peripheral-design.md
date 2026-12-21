---
title: "RK3308-Peripherie: USB, RMII, Display und Debug"
description: "RK3308-Peripherie: USB, RMII, Display und Debug. Schaltungsvorgaben, Quellenparameter und Prüfung der konkreten Boardrevision."
excerpt: "Schaltungsvorgaben, Quellenparameter und Prüfung der konkreten Boardrevision."
translation_key: "rk3308-usb-network-peripheral-design"
slug: "rk3308-usb-network-peripheral-design"
lang: "de"
date: "2026-11-10"
author: "ArmSoM Editorial"
category: "production"
products: ["P2pro"]
tags: ["RK3308", "hardware design", "ArmSoM"]
image: "/assets/localized/figures/en/3d9001ca97cd457f6636.webp"
---

# RK3308-Peripherie: USB, RMII, Display und Debug

Nach RK3308 Hardware Design Guide V1.0 (2018-09-14), mit Variantenabgrenzung aus dem Kompatibilitätsdokument V1.1 von 2023. P2 Pro nutzt RK3308B-S; die historische Referenz ersetzt nicht dessen Schaltung. Dieser Themenartikel ist keine vollständige seitenweise Übersetzung. Quellenwerte sind keine ArmSoM-Messungen. Anschlüsse, SDK/BSP, Kernel und Firmware der Boardrevision prüfen.

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.4; compatibility V1.1 §7

## Vor USB das Suffix prüfen

Beim ursprünglichen RK3308 dient USB0 als OTG/Flashport, USB1 als Host. Die Referenz nutzt 2.2Ω in DP/DM und 100Ω in ID. USB_RBIAS mit 133Ω 1% aus 2018 gilt für älteres Silizium: die Unterlage von 2023 führt C15 bei SMIC S als NC, sodass die externe GF-Beschaltung anzupassen ist. P2 Pro nutzt B-S; tatsächlichen Schaltplan und Bestückung prüfen, statt einen Widerstand aus der alten Zeichnung nachzurüsten.

## Netzwerk als Gesamtsystem prüfen

100Mbps-RMII benötigt einen externen PHY. Sein Takt kommt je nach Referenz vom Quarz oder MAC_CLK; Richtung eindeutig festlegen. Bei RC-Reset verlangt der Leitfaden schaltbare PHY-Versorgung. MDIO benötigt weiterhin Pull-up. SDIO-3.0-WLAN/BT muss zu SDIO/UART-Pegeln, CTS/RTS-Richtung und PCM-Pfad passen. Tabelle 2-20 bezeichnet RMII-Daten als MAC_TXD[2:0]/RXD[2:0]. Das ist anhand PinOut/TRM zu klären und kein Anlass, eine dritte Datenleitung zu erfinden.

## Display und Servicezugang abstimmen

LCDC führt 18 Datensignale; RGB/MCU anhand der Quellgrafik zuordnen. RD, WR, CS und CMD eines MCU-Panels benötigen die festgelegten Funktionen statt beliebiger GPIOs. Bei SDMMC-Konflikt mit UART2_M1 UART2_M0 vorsehen. Externe Stecker benötigen Serienschutz, ESD-Rückstrom und Prüfung im stromlosen Zustand. Netzwerkdauerlast, USB-Hotplug, Display und Audio gemeinsam testen, denn ein einzelner erfolgreicher Interface-Test bestätigt keine Systemstabilität.

## Quellenbilder und Prüfseiten

Für diese Auswahl liegen nur chinesische Originale vor. Alle vier Sprachen verwenden dieselben Quellenbilder mit Abbildungskontext; Bildbeschriftungen wurden nicht übersetzt. Der Text ist editierbar. Seitenzahlen bezeichnen physische PDF-Seiten.

[![RK3308-Peripherie: USB, RMII, Display und Debug · PDF 43](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)

PDF 43

[![RK3308-Peripherie: USB, RMII, Display und Debug · PDF 45](/assets/localized/figures/en/37f94e9feee9320af30c.webp)](/assets/localized/figures/en/37f94e9feee9320af30c.webp)

PDF 45

[![RK3308-Peripherie: USB, RMII, Display und Debug · PDF 47](/assets/localized/figures/en/3b50987428b350a07072.webp)](/assets/localized/figures/en/3b50987428b350a07072.webp)

PDF 47

[![RK3308-Peripherie: USB, RMII, Display und Debug · PDF 48](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)

PDF 48

## ArmSoM-Produkte und Dokumentation

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro) · [P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## Weiterlesen

- [Serienübersicht](/de/articles/rk3308-hardware-design-series/)
- [RK3308-Boot und Speicher: Takt, FLASH_SEL und Wiederherstellung](/de/articles/rk3308-clock-boot-storage-design/)
- [RK3308: Versorgung, DDR, Standby und S-Varianten](/de/articles/rk3308-power-ddr-hardware-design/)
- [RK3308-Mikrofonarrays: Analog, I2S, PDM und Rückführung](/de/articles/rk3308-audio-array-hardware-design/)
- [RK3308: Thermik, ESD und Fertigungsprüfung](/de/articles/rk3308-thermal-esd-production-design/)
