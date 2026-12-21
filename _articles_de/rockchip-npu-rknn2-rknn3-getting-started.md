---
title: 'NPU-Entwicklung mit ArmSoM: RKNN2 und RKNN3 für RK3588, RK3576 und RK3572'
description: 'RKNN2/RKNN3 für ArmSoM Sige7, CM5 und Zero5: YOLO bereitstellen, Android-JNI und Zero-Copy integrieren und lokale LLMs auf RK3572 vorbereiten.'
evidence_label: Plattformreferenz
excerpt: 'RKNN2/RKNN3 für ArmSoM Sige7, CM5 und Zero5: YOLO bereitstellen, Android-JNI und Zero-Copy integrieren und lokale LLMs auf RK3572 vorbereiten.'
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: de
date: '2026-11-17'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- RKNN2
- RKNN3
- RK3588
- RK3576
- RK3572
- NPU
- Android
- ArmSoM
- Zero5
content_type: platform-reference
image: /assets/npu-rknn2-rknn3/route-en.webp
social_image: /assets/npu-rknn2-rknn3/route-en.webp
social_image_alt: RKNN2 für RK3588 und RK3576; RKNN3 für RK3572
last_modified_at: '2026-11-26'
---



**Entscheidend ist der Chip, der die Inferenz tatsächlich ausführt: RK3588/RK3588S und RK3576 verwenden RKNN-Toolkit2, RK3572 verwendet RKNN3-Toolkit.** Ist ein RK1820/RK1828-Coprozessor an einen RK3588-Host angeschlossen, bedient RKNN3 den externen Beschleuniger. Die integrierte NPU des Hosts bleibt bei RKNN2.

Für kompakte Edge-AI-Geräte entwickelt ArmSoM **Zero5** auf Basis des RK3572 mit einem Produktkonzept im Raspberry-Pi-Zero-Formfaktor. Der folgende RKNN3-Ablauf dient zugleich als Einstieg in die Modell- und Anwendungsplanung für Zero5.

Dieser Leitfaden führt von der Auswahl des Softwarestacks über die Prüfung des Boards und getrennte Python-Umgebungen bis zum Referenzmodell und zur Anwendungsintegration. Versionsbasis sind RKNN-Toolkit2 2.5.0 und RKNN3-Toolkit 1.2.0. Die Host-Befehle setzen Ubuntu x86_64 und Python 3.10 voraus.

> Geltungsbereich: Plattformhinweise für Entwickler von Sige7, AIM7 und LM7 mit RK3588 sowie CM5 und Sige5 mit RK3576. Der RK3572-Teil ist eine Referenz auf Basis des offiziellen SDK. Board-Image, Kernel-Treiber und Runtime müssen gesondert zusammenpassen. Dokumentation und Beispielquellcode wurden geprüft; ein Inferenztest auf ArmSoM-Hardware wurde nicht durchgeführt. Messungen eines anderen Autors werden nicht als ArmSoM-Ergebnisse dargestellt.

![RKNN2 oder RKNN3 anhand des tatsächlich rechnenden Chips auswählen](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. Erst den Softwarestack, dann die Pakete wählen

| Bestandteil | RKNN2-Pfad | RKNN3-Pfad |
| --- | --- | --- |
| Schwerpunkte dieses Artikels | RK3588/RK3588S und RK3576; die offizielle Liste nennt auch RK3566/3568, RK3562, ausgewählte RV-Familien und RK2118 | RK3572; RK1820/RK1828 arbeiten als Coprozessoren |
| Konvertierung auf dem PC | RKNN-Toolkit2 | RKNN3-Toolkit |
| Runtime-Bibliotheken | `librknnrt.so` | `librknn3_api.so`; zum nativen RK3572-Pfad gehört auch `librknn3_api_native.so` |
| Debugging mit verbundenem Board | `rknn_server` | `rknn3-server` für RK3572; `rknn3_transfer_proxy` für die RK182X-Kommunikation |
| Python auf dem Board | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| Modelldateien der Beispiele | `.rknn` | `.rknn` und die zugehörige `.weight` |
| Große Sprachmodelle | Separates RKNN-LLM SDK | RKNN3-LLM-Abläufe und `rkllm3-server`; Modell- und Plattformunterstützung weiter prüfen |

Beispiele beider Toolkits können `from rknn.api import RKNN` importieren. **Gleiche Imports oder Dateiendungen belegen keine Kompatibilität der Modelle und Runtime.** Beim Wechsel der Toolkit-Familie oder des Zielchips wird das Ausgangsmodell neu konvertiert. Eine `.rknn`-Datei umzubenennen ist keine Migration. Maßgeblich sind die jeweiligen Veröffentlichungen: [RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) und [RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191).

| ArmSoM-Produkte als Einstieg | Integrierte NPU | Weitere Projektprüfung |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7), [LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | Board oder Trägerplatine, Versorgung, Kühlung, System-Image und Treiber |
| [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | Modul-/Trägerrevision, Kameraeingang, SDK und Bereitstellungsschnittstelle |
| [ArmSoM-Zero5-Produktplanung](/de/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | Vorentwicklung kompakter Edge-AI-Geräte; Boardkonfigurationen und OS-Unterstützung folgen in der offiziellen Produktdokumentation |

Produktdaten stehen in der [Sige7-Dokumentation](https://docs.armsom.org/armsom-sige7) und [CM5-Dokumentation](https://docs.armsom.org/armsom-cm5). Enthält ein RK3588-Image `librknn3_api.so`, prüfen Sie, ob die Bibliothek für einen externen RK182X vorgesehen ist. Ihre Existenz ändert nicht den Stack der integrierten NPU.

## 2. Konvertierung, verbundene Prüfung und lokale Ausführung trennen

![Drei Phasen: Konvertierung, Prüfung mit verbundenem Board und Bereitstellung](/assets/npu-rknn2-rknn3/workflow-en.svg)

| Phase | Ausführungsort | Benötigtes Ergebnis |
| --- | --- | --- |
| Konvertierung | PC-Umgebung des passenden Toolkits | Zielplattform, Eingabeformat, Vorverarbeitung, Kalibrierung und exportiertes Modell |
| Prüfung mit Board | PC und Entwicklungsboard | Korrekte Ausgabe auf dem tatsächlichen Ziel; passende Kommunikationskomponenten |
| Eigenständige Bereitstellung | Runtime/C++ oder Lite Python auf dem Board | Die Anwendung verwaltet Modell, Ein-/Ausgaben und Ressourcen selbst |

`rknn_server` ist der RKNN2-Proxy für das Debugging vom PC, nicht die spätere Anwendung. Ein eigenständiges C/C++-Programm nutzt die Runtime direkt. Ein fehlender dauerhaft laufender PC-Debugdienst beweist deshalb keinen Bereitstellungsfehler. Auch bei RKNN3 sind verbundener und lokaler Betrieb zu unterscheiden.

Beginnen Sie mit einem festen Eingabebild. Kamera, Decoder, Netzwerkanfragen und mehrere Threads folgen erst nach der Modellprüfung. So lassen sich Modellfehler von Problemen bei Aufnahme, Farbreihenfolge, Skalierung oder Speicherkopien unterscheiden.

## 3. Zuerst das Android-Board prüfen

Die folgenden Befehle lesen lediglich Informationen aus und laufen auf dem Entwicklungsrechner. Bei einem Linux-Board prüfen Sie die passenden Verzeichnisse `/usr/lib` und `/usr/bin` per SSH; Android-Pfade unter `/vendor` sind nicht universell.

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

Der letzte Befehl kann an einem nicht eingehängten debugfs, Berechtigungen oder einem anderen BSP-Pfad scheitern. Der Geräteknoten muss weder `/dev/rknpu` noch eine bestimmte `renderD`-Nummer verwenden. Bewerten Sie Treiberprotokolle, Firmware-Dokumentation und tatsächliche Knoten gemeinsam. Ein fehlender vermuteter Pfad belegt nicht das Fehlen der NPU.

Erfassen Sie Board-/Trägerrevision, Image-Quelle, Kernel, NPU-Treiber, Runtime und Toolkit. Bevorzugen Sie zusammen ausgelieferte SDK-Komponenten. Bei Versionsmischungen gilt die Kompatibilitätsdokumentation; identische Versionsnummern sind keine allgemeingültige Regel für sämtliche Veröffentlichungen.

## 4. RK3588 / RK3576: RKNN2 als Referenzablauf

### 4.1 Repositories und getrennte Python-Umgebung vorbereiten

Legen Sie die offiziellen Repositories [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) und [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71), oder die vollständigen entsprechenden SDK-Verzeichnisse, unter `~/Projects/rknn-toolkit2` und `~/Projects/rknn_model_zoo` ab. Bereits vorhandene SDKs müssen nach Prüfung der Versionsbasis nicht erneut geladen werden. Python 3.10 einschließlich venv-Unterstützung muss installiert sein.

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

Installieren Sie zuerst die Abhängigkeiten dieser Version und danach das passende Wheel. `cp310` ist kein Paket für Python 3.8; ein x86_64-Host-Wheel ist kein aarch64-Paket für das Board. Hier wird venv verwendet, getrennte Conda-Umgebungen sind ebenfalls möglich.

### 4.2 rknn_server nur für den benötigten Debugmodus starten

Prüfen Sie einen vorhandenen Firmware-Dienst, bevor Sie eine zweite Instanz starten. Fehlt er und erlaubt das Entwicklungs-Image NPU-Programme aus der Shell, kopieren Sie die Android-arm64-Binärdatei des SDK in ein temporäres Verzeichnis. Starten Sie sie in einem eigenen Terminal im Vordergrund, damit Fehlermeldungen sichtbar bleiben:

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

Lassen Sie dieses Terminal geöffnet und führen Sie die PC-Inferenz in einem zweiten aus. Das temporäre Verzeichnis behebt keine fehlenden Bibliotheken, Geräteberechtigungen oder SELinux-Regeln. Untersuchen Sie die betroffene Ebene. Serien-Images sollten Komponenten und Startkonfiguration über den BSP-Build integrieren. Schreibzugriffe auf ein schreibgeschütztes `/vendor` oder deaktivierte Schutzregeln sind keine allgemeinen Installationsschritte.

### 4.3 Das erste Ziel mit YOLOv5 prüfen

Das Beispiel verwendet `yolov5s_relu.onnx` aus dem offiziellen Model Zoo. Prüfen Sie vor der Konvertierung, ob `datasets/COCO/coco_subset_20.txt` und alle darin referenzierten Bilder vorhanden sind. Der kleine Beispieldatensatz dient dem Einstieg; für produktive Modelle werden repräsentative Daten benötigt. [Beispiel und Argumente](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` aktiviert die Quantisierung. `--img_save` eignet sich für einen Host ohne grafische Sitzung, während `--img_show` eine Anzeige benötigt. Für RK3576 auf CM5/Sige5 müssen **Konvertierungsziel und Inferenzziel** geändert werden. Eine eigene Ausgabedatei verhindert Verwechslungen:

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

Zur Prüfung gehören ein fehlerfreies Prozessende, zum Eingang passende Objektklassen, ein überprüfbares Ergebnisbild sowie das erwartete Ziel und die passenden Versionen in den Logs. Dieser Artikel enthält keine ArmSoM-Messwerte zu FPS oder Latenz. Weiterführend: [C/C++-Bereitstellung](/de/articles/rknn-v250-sdk-guide-c-deployment/) und [Lite2 auf dem Board](/de/articles/rknn-v250-sdk-guide-lite-deployment/).

### 4.4 Ein eigenständiges C++-Programm auf dem Board ausführen

Nach der erfolgreichen Prüfung vom PC aus führen Sie dasselbe Modell mit der Android-arm64-Demo aus. So prüfen Sie den direkten Runtime-Zugriff einer Anwendung. Installieren Sie die vom SDK unterstützten Versionen von Android NDK und CMake und setzen Sie `ANDROID_NDK_PATH`. Die folgenden Befehle laufen auf dem Entwicklungsrechner; auf dem Board müssen Treiber, Bibliotheken und Zugriffsrechte passen:

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

Vergleichen Sie die abgerufene `out.png` mit dem vorherigen Ergebnis: Klassen, Rahmenpositionen und Vorverarbeitung. Für RK3576 auf CM5/Sige5 müssen Build-Ziel, Installationsverzeichnis und Modell gemeinsam angepasst werden. Ein anderer Chipparameter mit unverändertem RK3588-Modell reicht nicht. Anschließend können Modellinitialisierung, Inferenz und Nachverarbeitung in einen Arbeitsthread der Anwendung übernommen werden.

## 5. RK3572: eigene RKNN3-Umgebung und eigenes Modell

### 5.1 Die zweite Python-Umgebung anlegen

Legen Sie [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) und [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) unter `~/Projects/rknn3-toolkit` und `~/Projects/rknn3-model-zoo` ab. Ist derzeit keine venv aktiv, überspringen Sie die erste Zeile `deactivate`.

```bash
deactivate
python3.10 -m venv ~/venvs/armsom-rknn3
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-toolkit/rknn3-toolkit
python -m pip install -r packages/requirements_cp310-1.2.0.txt
python -m pip install packages/x86_64/rknn3_toolkit-1.2.0-cp310-cp310-manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn3-toolkit'))"
```

Die geprüften Python-3.10-Abhängigkeiten verlangen `numpy<=1.26.4` für RKNN2 2.5.0 und `numpy>=2.0` für RKNN3 1.2.0. Beide gehören daher nicht in dieselbe Umgebung. Prüfen Sie nach dem Import Paketname und Version, damit nicht unbemerkt ein anderes `rknn`-Modul geladen wird.

Diese Befehle prüfen die Komponenten des verbundenen Modus auf RK3572 Android; passen Sie die Pfade an das BSP an. Das folgende C++-Demoprogramm läuft lokal und verwendet den PC-Verbindungsdienst nicht als Anwendung:

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

Die Prozessliste zeigt nur, ob ein Dienst läuft; sie belegt keine Versionskompatibilität. Prüfen Sie SDK-Bestand, Startprotokolle und zugehörige Binärdateien. `rknn3-server -v` ist nicht für jede Version als reine Versionsabfrage vorauszusetzen. Fehlt der Dienst für die Auswertung vom PC aus, lässt sich die offizielle Android-arm64-Datei auf einem dafür freigegebenen Entwicklungsimage vorübergehend starten:

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

Lassen Sie das Terminal zur Kontrolle der Startmeldungen offen. Starten Sie keine zweite Instanz eines bereits vorhandenen Dienstes. Fehlende Bibliotheken und Geräteberechtigungen müssen weiterhin passend zum BSP eingerichtet werden. Das eigenständige C++-Programm dieses Abschnitts nutzt die Runtime direkt.

### 5.2 Das RK3572-Modell für YOLOv6 ausdrücklich auswählen

Der offizielle Quickstart 1.2.0 verwendet **`yolov6n.onnx`** für RK3572. Im geprüften Downloadskript ist jedoch die RK182X-optimierte Datei `yolov6n_rknn3.onnx` aktiviert; die Zeile für das Standardmodell ist auskommentiert. Das unveränderte Skript liefert somit nicht automatisch das benötigte RK3572-Beispiel. Der folgende Befehl nutzt die dort angegebene Standardmodell-Adresse:

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

Prüfen Sie, ob `.rknn` und `.weight` aus derselben Konvertierung entstanden sind. Eine ältere Hilfszeile in `convert.py` nennt nur `rk1820`; der Quickstart 1.2.0 dokumentiert jedoch ausdrücklich `rk3572`, und das Skript übergibt das Argument an `target_platform`. [Offizielle Dokumentation](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc) · [Geprüftes Konvertierungsskript](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 Android-arm64-Beispiel bauen und ausführen

Installieren Sie CMake und eine vom SDK unterstützte Android-NDK-Version. Setzen Sie `ANDROID_NDK_PATH` auf das tatsächliche NDK-Verzeichnis. Auf dem Board werden passende Runtime-Bibliotheken, Treiber und Ausführungsrechte benötigt. Das Buildskript erstellt sein eigenes Demo-Installationsverzeichnis neu.

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

Starten Sie das Programm in der Board-Shell und holen Sie anschließend das Ergebnisbild auf den Host:

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

Das letzte Argument `1` ist die Kernmaske dieses Beispiels und passt zur Konvertierung mit `core_num=1`. Übernehmen Sie keine Mehrkernmaske einer anderen Plattform. Prüfen Sie `out.png`, Klassen, Konfidenz und Koordinaten und bewahren Sie die Logs auf. Offizielle Beispielausgaben oder fremde Laufzeiten sind keine Messungen Ihres Boards.

Unter Linux werden das entsprechende `build-linux.sh`, eine aarch64-Cross-Toolchain und die Linux-Runtime benötigt. Android-ELF-Dateien und -Bibliotheken lassen sich nicht einfach übernehmen. Details zu API und Ressourcenfreigabe stehen im [RKNN3-Runtime-Leitfaden](/de/articles/rknn3-v120-runtime-c-lifecycle/).

### 5.4 Lokale LLM-Inferenz auf RK3572: ein vorbereitetes Modell über HTTP nutzen

Nach dem YOLO-Einstieg können Sie einen eigenen Ablauf für Sprachmodelle prüfen. `rkllm3-server` bedient LLM/VLM-Modelle; ein Detektionsmodell wird durch diesen Server nicht zum Chatmodell. Erstellen Sie zunächst mit passenden RKNN3-Werkzeugen ein Modell für RK3572. Übliche Dateien sind `.rknn`, `.weight` und ein Tokenizer im Format `.gguf`; bei getrennten Embedding-Gewichten wird zusätzlich `.embed.bin` benötigt. Alle Dateien müssen aus derselben Exportkonfiguration stammen.

Der folgende Startbefehl orientiert sich am Qwen2.5-3B-Beispiel des RKLLM3 Server V1.2.0 und setzt ein geeignetes Modellpaket voraus. Ersetzen Sie die Dateinamen durch Ihre tatsächlichen Dateien und prüfen Sie Modellunterstützung, Speicherbedarf und Kontextlänge auf dem Zielsystem. Führen Sie den Befehl **auf dem Board aus, auf dem der Dienst laufen soll**:

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` und `--n-predict 512` sind Beispielwerte, keine allgemeine Modellempfehlung. Die Startoption verwendet einen Bindestrich: `--n-predict`. Startoptionen und JSON-Felder einer Anfrage sind unterschiedliche Schnittstellen. Lassen Sie den Dienst laufen und prüfen Sie ihn in einem zweiten Terminal auf dem Board:

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

Warten Sie auf das Laden des Modells und prüfen Sie dann Status, Modellliste und eine kurze Antwort. Streaming, Zeitlimits und parallele Anfragen folgen danach. Die Bindung an `127.0.0.1` beschränkt den Zugriff auf dasselbe Gerät. Für die Fehlersuche vom PC über ADB richten Sie eine Portweiterleitung ein:

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

Damit erreicht die Loopback-Adresse des PCs das Board über ADB. Ohne Weiterleitung sind es unterschiedliche Rechner. Weitere Modelle und Verhaltensweisen behandeln [RKLLM3 als Dienst](/de/articles/rknn3-v120-rkllm-server/) und die [offizielle Serverdokumentation](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf).

### 5.5 ArmSoM Zero5: Edge AI für kompakte Geräte

ArmSoM Zero5 ist unser geplantes RK3572-Produkt im Zero-Formfaktor für Entwickler kleiner Geräte mit lokaler KI-Inferenz. Die Softwarevorbereitung kann vor der endgültigen Gehäusekonstruktion beginnen: Modell auswählen, RKNN3-Operatorunterstützung prüfen und anschließend Datenerfassung, Ergebnisse und Anwendungsinteraktion planen.

Für Zero5 bieten sich folgende Entwicklungsrichtungen an:

- **Kompakte Bildverarbeitungsknoten:** Detektion, Klassifikation und ereignisgesteuerte Aktionen. Zuerst mit einem festen Bild prüfen, danach Kameraerfassung und Dauerbetrieb bewerten.
- **Wahrnehmungseinheiten für Roboter:** erkannte Objekte und Zustände an übergeordnete Aufgaben liefern. Bewegungssteuerung und Sicherheitslogik werden nach ihren eigenen Echtzeitanforderungen ausgelegt.
- **Offline-Interaktionsterminals:** Smart-Home-Geräte, Tischassistenten und tragbare Terminals mit lokaler Erkennung oder Sprachmodellen untersuchen. Speicher, Antwortzeit und Kühlung am tatsächlichen Modell bewerten.

Zero5 wird hier als Produkt in Planung vorgestellt. Endgültige Schnittstellen, Speicheroptionen, OS-Images und Verfügbarkeit folgen mit der offiziellen Ankündigung. Interessierte Teams können bereits RKNN3-Konvertierung und Anwendungsschnittstellen vorbereiten und später anhand der Boarddokumentation integrieren.

[ArmSoM Zero5: RK3572 und Zero-Formfaktor](/de/articles/rockchip-rk3572-armsom-zero-preview/) · [RK3572-Hardwaredesign-Serie](/de/articles/rk3572-hardware-design-series/) · [ArmSoM zu Projekt und Produktstand kontaktieren](https://www.armsom.org/)

## 6. NPU-Inferenz in eine Android-Anwendung integrieren

Bestimmen Sie zuerst den Aufrufer: ein APK mit Kameraansicht, einen gemeinsam genutzten Systemprozess oder einen Client für ein lokales Sprachmodell. Davon hängen Modellbesitz, Gerätezugriff, Ergebnisübergabe und Wiederherstellung nach Fehlern ab.

![Drei Android-Zugänge zur NPU: JNI, Systemdienst und lokales HTTP](/assets/npu-rknn2-rknn3/android-en.svg)

| Zugang | Typischer Einsatz | Aufgabenverteilung |
| --- | --- | --- |
| APK + JNI/NDK | Kameradetektoren und interaktive Bildverarbeitung | Java/Kotlin verwaltet Oberfläche und Eingaben; C/C++ verwaltet Modelle, Tensoren und Runtime |
| Nativer Vendor-Prozess + IPC | Gemeinsame Inferenz für mehrere Apps | Das BSP regelt Start und Zugriff; der Dienst verwaltet Modelle, Warteschlangen und Wiederherstellung |
| Lokales HTTP + RKLLM3 | Chat oder Sprachmodellteil eines Assistenten | Der Client sendet Anfragen; der Dienst verwaltet LLM/VLM-Inferenz und Sitzungen |

### 6.1 RKNN2: Aufbau des offiziellen APK-Beispiels

Das offizielle [YOLOv5-Beispiel für Android-APKs](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo) nennt RK3588, RK3566/RK3568 und RK3562. Die Kette Kamera → RGA-Vorverarbeitung → NPU → Anzeige zeigt die Java/JNI-Grenze. Für RK3576 auf CM5/Sige5 müssen Image und Portierung gesondert geprüft werden; die Plattformliste des Beispiels erweitert sich nicht automatisch.

| Projektteil | Pfad oder Einstellung | Prüfung |
| --- | --- | --- |
| Runtime und Vorverarbeitung | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so`, bei RGA zusätzlich eine passende `librga.so` |
| NPU-Header | `app/src/main/cpp/rknn_api.h` | Muss zur eingebundenen Runtime passen |
| JNI-Bibliothek | `rknn4j` in `app/CMakeLists.txt` | Runtime, erforderliche RGA-Bibliothek und Android `log` einbinden |
| ABI | `abiFilters "arm64-v8a"` | Gleiche Architektur für APK, nativen Code und alle Abhängigkeiten |
| Java-Wrapper | `InferenceWrapper` | Initialisierung, Inferenz und Freigabe folgen einem Modelllebenszyklus |
| Kamera und Dateien | Manifest und Laufzeitberechtigungen | Kamera- und Speicherregeln der jeweiligen Android-Version beachten |

Dieser Projektstand setzt `minSdkVersion 25`; das ist eine Beispieleinstellung, keine allgemeine RKNN-Vorgabe. Die README verlangt einen RGA-Treiber neuer als 1.2.4 und `librga.so` neuer als 1.4. Prüfen Sie dies zusammen mit dem konkreten BSP. Alte Speicherberechtigungen und Gradle-Einstellungen sollten entsprechend angepasst werden.

Laden Sie das Modell bei der Initialisierung und führen Sie die laufende Videoauswertung in einem Arbeitsthread aus. Kopieren oder konvertieren Sie Ergebnisse vor der UI-Übergabe in von Java verwaltete Daten. Modellladen, Bildkonvertierung und Warten auf die NPU gehören nicht in den UI-Thread. Ist die Kamera schneller als die Inferenz, begrenzen Sie die Warteschlange, damit die Anzeige nicht immer ältere Bilder verarbeitet.

### 6.2 Zuerst die normale C API, danach Kopien optimieren

Die folgende RKNN2-Abfolge zeigt die Reihenfolge der Aufrufe, kein vollständig kompilierbares Programm. Prüfen Sie jeden Rückgabewert und geben Sie bereits erworbene Ressourcen auch in Fehlerpfaden frei.

```text
rknn_init
  -> rknn_query (input/output count, shape, type, layout)
  -> preprocess input
  -> rknn_inputs_set
  -> rknn_run
  -> rknn_outputs_get
  -> postprocess / copy results
  -> rknn_outputs_release
  -> rknn_destroy (after the last inference)
```

Fragen Sie alle Ein- und Ausgänge ab; ein Modell kann mehrere Ausgangstensoren besitzen. Nach Verarbeitung oder Kopieren der mit `rknn_outputs_get` erhaltenen Daten folgt `rknn_outputs_release`. Verwenden Sie freigegebene Zeiger nicht weiter. Auch JNI darf Java keinen nativen Puffer übergeben, dessen Lebensdauer bereits beendet ist.

### 6.3 Zero-Copy: Byteanzahl, Zeilenabstand und Tensorformat

In Videopipelines können `rknn_create_mem`, `rknn_set_io_mem` und der Import externer Puffer Kopien reduzieren. **`n_elems` zählt Elemente und ist keine allgemeine Puffergröße in Bytes.** FP16, FP32, aufgefüllte Zeilen und native Ausgabeformate können andere Größen benötigen.

Klären Sie, ob die Attribute logische oder native Tensoren beschreiben. Prüfen Sie anschließend Typ, Layout, Zeilenabstand, Speicherbedarf und die Übereinstimmung zwischen RGA-Ausgabe und NPU-Eingabe. Verwenden Sie `size`, `size_with_stride` und weitere Felder passend zum API-Modus. Bei einer Änderung von Typ oder Layout muss neu gerechnet werden, statt grundsätzlich `n_elems` als Speichergröße zu verwenden.

Zero-Copy löst Cache-Kohärenz, quantisierte Nachverarbeitung und Speicherbesitz nicht automatisch. Stellen Sie zuerst mit der normalen API korrekte Ergebnisse her. Ersetzen Sie danach einzelne Schritte bei identischer Eingabe und messen Sie den Effekt. Weiterführend: [RKNN2 mit Zero-Copy](/de/articles/rknn-v250-sdk-guide-zero-copy/) und [offizieller Runtime-Header](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h).

### 6.4 Native Systemprozesse: Build-Abhängigkeiten und Laufzeitrechte

Falls das BSP bereits ein Modul `librknnrt` definiert, deklariert das folgende Fragment ein Vendor-Programm. Die Inferenzlogik muss in `main.cpp` implementiert werden; das Fragment beschreibt die Build-Einbindung, keinen fertigen Binder-Dienst.

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

Nehmen Sie die zu installierenden Module in die Produktkonfiguration auf:

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

Modulnamen und Vendor-Verfügbarkeit richten sich nach der tatsächlichen `Android.bp` des SDK. Ein dauerhaft laufender Dienst benötigt zusätzlich init-Konfiguration, Prozessidentität, SELinux-Domäne, Gerätezugriff und Wiederherstellung. Für APK-Aufrufer kommt eine IPC-Schnittstelle hinzu. Ein erfolgreicher Build oder Start aus adb shell belegt noch keinen entsprechenden Zugriff eines gewöhnlichen APK. [Android-Bibliotheksisolation](https://source.android.com/docs/core/architecture/vndk/linker-namespace) · [SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` ist ein Proxy für die verbundene Fehlersuche. Eine Anwendung mit direktem Runtime-Zugriff benötigt ihn nicht als dauerhaften Hintergrunddienst. Gerätenamen und Rechte sind BSP-spezifisch; machen Sie Geräte nicht pauschal für alle beschreibbar und deaktivieren Sie SELinux nicht als Installationsschritt.

### 6.5 RK3572: JNI mit RKNN3-Bibliotheken und eigenem Lebenszyklus

Die Android-arm64-Bibliotheken liegen unter `rknn3-runtime/rknn3-api/Android/arm64-v8a/`. Lokale RK3572-Inferenz verwendet zusammenpassende `librknn3_api.so`, `librknn3_api_native.so` und `rknn3_api.h`. Die Architektur Java/Kotlin → JNI → C API bleibt möglich; Modellladen, Aufrufe und Tensorverwaltung müssen jedoch RKNN3 folgen.

```text
rknn3_init
  -> rknn3_load_model_from_path (.rknn + .weight)
  -> rknn3_model_init
  -> rknn3_query
  -> allocate/configure input and output tensors
  -> rknn3_mem_sync (TO_DEVICE, when required)
  -> rknn3_run
  -> rknn3_mem_sync (FROM_DEVICE, when required)
  -> postprocess / copy results
  -> rknn3_destroy_mem (application-owned tensor memory)
  -> rknn3_destroy
```

Ob eine explizite Cache-Synchronisation erforderlich ist, ergibt sich aus Speicherflags und Runtime-Dokumentation. Nach CPU-Schreibzugriffen auf Eingaben und vor CPU-Lesezugriffen auf Ausgaben gelten unterschiedliche Richtungen. Beenden Sie die Inferenz und geben Sie anwendungsverwalteten Tensorspeicher frei, bevor Sie den Kontext zerstören. Details: [RKNN3-Runtime-Lebenszyklen](/de/articles/rknn3-v120-runtime-c-lifecycle/), [offizieller Header](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h).

### 6.6 Den lokalen LLM-Dienst aus Android aufrufen

Ein Sprachmodellclient kann mit OkHttp oder Retrofit `http://127.0.0.1:8080/v1/chat/completions` ansprechen, ohne NPU-JNI im APK zu kapseln. Der Modelldienst muss auf demselben Android-Gerät laufen. Zeitlimits, Abbruch, Streaming und Dienstneustarts müssen im Client behandelt werden.

Deklarieren Sie den Netzwerkzugriff im Manifest:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Prüfen Sie außerdem die HTTP-Klartextrichtlinie der Zielversion von Android. Ist eine Ausnahme für Loopback nötig, begrenzen Sie deren Umfang, statt Klartext für alle Domains freizugeben. [Android-Netzwerksicherheitskonfiguration](https://developer.android.com/privacy-and-security/security-config)

Die Schnittstelle ist für LLM/VLM gedacht. Eine HTTP-Anbindung für YOLO benötigt ein eigenes Protokoll für Bilddaten, Vorverarbeitung und Detektionsergebnisse. Beliebige Modelldateien sind keine Chat-Anfragen.

## 7. RKNN2 und RKNN3: ähnliche Begriffe, unterschiedliche APIs

| Schritt | RKNN2 | RKNN3 |
| --- | --- | --- |
| Kontext und Modell | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| Attribute abfragen | `rknn_query` | `rknn3_query` |
| Normale Inferenz | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | Ein-/Ausgabe-Arrays aus `rknn3_tensor` vorbereiten, dann `rknn3_run` |
| Speicher | `rknn_create_mem`, `rknn_set_io_mem`, `rknn_destroy_mem` | `rknn3_create_mem`, `rknn3_mem_sync`, `rknn3_destroy_mem` |
| Freigabe | `rknn_outputs_release` für normale Ausgaben, zuletzt `rknn_destroy` | Tensoren nach Besitzregeln freigeben, zuletzt `rknn3_destroy` |

Häufig werden auch **Kernanzahl und Kernmaske** verwechselt. Die RKNN2-Maske wählt die drei RK3588-Kerne bitweise aus. Dezimal `3`, also `0x3`, aktiviert Kern 0 und 1, nicht alle drei Kerne.

```text
RKNN2 / RK3588
core 0       = 0x1
core 1       = 0x2
core 2       = 0x4
core 0+1     = 0x3
core 0+1+2   = 0x7

RKNN3 / RK3572 example
conversion: core_num = 1
runtime:    run_core_mask = 0x1
```

Das RKNN3-Beispiel oben gilt für RK3572; Mehrkernkonfigurationen des RK182X dürfen nicht übernommen werden. RKNN2 bietet außerdem AUTO/ALL-Enumerationen, deren Einsatz von Plattform, Modell und Runtime abhängt. Mehr zugewiesene Kerne bedeuten keine proportional höhere Geschwindigkeit der gesamten Verarbeitung.

## 8. Fehler nach Ebenen eingrenzen

| Symptom | Zuerst prüfen |
| --- | --- |
| `No module named 'torch'` | Richtige venv, vollständige Versionsabhängigkeiten und versehentliches `--no-deps` |
| `libcublas.so` oder ähnliche Abhängigkeit fehlt | PyTorch-Paket und Abhängigkeiten; ohne CUDA-Bedarf eine kompatible offizielle CPU-Version prüfen |
| Import funktioniert, Board nicht erreichbar | ADB-Freigabe, Datenkabel/Port, Dienst, Runtime, Geräteberechtigungen und Logs |
| `.rknn` lässt sich nicht laden | Toolkit-Familie, Zielchip, Exportversion und passende RKNN3-`.weight` |
| Falsche Erkennungen | RGB/BGR, Skalierung/Padding, Normalisierung, Tensorlayout, Kalibrierung und Nachverarbeitung |
| Einzelbild funktioniert, Video stockt | Aufnahme, Vorverarbeitung, Inferenz, Nachverarbeitung, Kopien und Anzeige getrennt messen |
| `/vendor` nicht beschreibbar | Partitionsregeln und BSP-Integration; Shell-Tests belegen keine Rechte des Serien-APK |
| APK meldet `2 files found` | Prüfen, ob jniLibs und CMake-IMPORTED-Ziele dieselbe `.so` verpacken; passend zur Gradle-Konfiguration nur eine Quelle behalten |
| Fehler bei core number / core mask | Kernanzahl bei der Konvertierung von der Laufzeitmaske unterscheiden; RK3572-Einkernkonfiguration mit dem Modell abgleichen |
| APK lädt eine Bibliothek nicht oder meldet `avc: denied` | ABI/Abhängigkeiten, Linker-Namespace, Geräterecht und SELinux getrennt prüfen; tatsächliche Prozessidentität beachten |

Beispielsweise lässt sich nur in der RKNN2-Umgebung mit Python 3.10, nach Prüfung des fehlenden CUDA-Bedarfs und der Projektkompatibilität, eine offizielle CPU-Version wie folgt auswählen. Dies ist keine pauschale Neuinstallationsanweisung:

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

Siehe [offizielle PyTorch-Versionsanleitungen](https://pytorch.org/get-started/previous-versions/). Für Offline-Arbeit werden sämtliche Abhängigkeiten für dieselbe Architektur/Python-Version, Modelle, Kalibrierungsbilder und Repository-Dateien benötigt. Ein einzelnes kopiertes Wheel bildet keine vollständige Umgebung nach.

[Native Bibliotheken in Android verpacken](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. Einen reproduzierbaren Projektstart sichern

Bewahren Sie Board-/Trägerdaten, OS-Image, Toolkit-/Runtime-/Dienst-/Treiberversionen, Repository-Commits, Prüfsummen von Modell und Eingang, Vorverarbeitung, Befehle und Ergebnisse auf. Trennen Sie erstes Laden, aufgewärmte Inferenz und die gesamte Verarbeitungskette. Ohne diese Bedingungen sind zwei FPS-Werte meist nicht unmittelbar vergleichbar.

Mögliche Projekteinstiege: [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5), [Sige7](https://www.armsom.org/sige7). Weiterführend: [RKNN2 YOLOv5 und Genauigkeitsbewertung](/de/articles/rknn-v250-sdk-quickstart-yolov5/), [RKNN3-Plattformen und Softwarestack](/de/articles/rknn3-v120-platform-guide/).
