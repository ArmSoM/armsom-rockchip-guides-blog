---
title: "Rockchip Driver Assistant ist installiert. Warum erkennt RKDevTool das Board nicht?"
description: "Mit Geräte-Manager und SetupAPI-Protokoll herausfinden, ob die USB-Erkennung, die Treiberzuordnung oder der Startmodus die Verbindung verhindert."
excerpt: "Mit Geräte-Manager und SetupAPI-Protokoll herausfinden, ob die USB-Erkennung, die Treiberzuordnung oder der Startmodus die Verbindung verhindert."
translation_key: "rockusb-windows-setupapi-log"
slug: "rockusb-windows-setupapi-log"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["Rockusb", "Windows", "RKDevTool", "SetupAPI"]
image: "/assets/guides-20261208/rockusb-en.webp"
social_image: "/assets/guides-20261208/rockusb-en.webp"
social_image_alt: "Treiberinstallation und Erkennung des Boards"
---

Bleibt das Gerätefenster von RKDevTool leer, lassen sich drei Dinge prüfen, bevor Sie einen Schreibvorgang starten. Hat Windows ein neues USB-Gerät erkannt? Welchen Treiber hat es zugeordnet? Befindet sich das Board im erwarteten Downloadmodus? Schließen Sie nur ein Board an und notieren Sie die Uhrzeit.

![Treiberinstallation und Erkennung des Boards](/assets/guides-20261208/rockusb-en.webp)

## Einen Anschlussvorgang im Geräte-Manager verfolgen

Wählen Sie **Ansicht → Geräte nach Verbindung**. Verbinden Sie den im Handbuch genannten Downloadanschluss mit einem erprobten Datenkabel direkt mit dem PC. Öffnen Sie die Eigenschaften des neuen Geräts, notieren Sie den Gerätestatus und kopieren Sie unter „Details“ die Hardware-ID. Der Anzeigename hängt von Treiberpaket und Systemsprache ab.

| Beobachtung beim Anschließen | Nächster Schritt |
| --- | --- |
| Der Gerätebaum bleibt unverändert | Stromversorgung und Buchse prüfen. Das Kabel an einem funktionierenden Gerät testen. |
| Unbekanntes Gerät oder Warnsymbol | Statuscode notieren und den zeitlich passenden Eintrag im Installationsprotokoll suchen. |
| Android-ADB-Schnittstelle erscheint | Android stellt seine USB-Konfiguration bereit. Das Board nach Anleitung in den Loader-Modus versetzen und die Erkennung erneut beobachten. |
| RKDevTool meldet Loader oder Maskrom | Das Board wurde erkannt. Bei einem späteren Fehler Image und Zielspeicher untersuchen. |

## Den gewählten Treiber im Protokoll finden

Öffnen Sie das Protokoll mit diesem PowerShell-Befehl. Suchen Sie nach der Hardware-ID und lesen Sie den Abschnitt zum notierten Zeitpunkt.

```powershell
notepad "$env:windir\inf\setupapi.dev.log"
```

Sichern Sie Geräteinstanz, ausgewählte INF-Datei und Abschlussstatus. Windows kann einen vorhandenen Treiber erneut verwenden, ohne einen neuen Installationsabschnitt zu schreiben. Anbieter und Version stehen dann auf der Registerkarte „Treiber“. Fehlt ein passender Treiber, prüfen Sie Architektur und Signatur des Pakets. Stimmt die Zuordnung, testen Sie einen direkten USB-Anschluss, bevor Sie neu installieren. [Microsoft-Dokumentation zu SetupAPI](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries)

Für eine Supportanfrage genügen oft Boardrevision, verwendete Buchse, Weg in den Loader-Modus sowie die gleichzeitig angezeigten Zustände in Windows und RKDevTool. So lässt sich die Erkennung wiederholen, ohne den Speicher des Boards zu beschreiben. [ArmSoM-Treiberpakete](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant) · [Driver Assistant installieren](/de/articles/rockchip-tool-driver-assistant/)
