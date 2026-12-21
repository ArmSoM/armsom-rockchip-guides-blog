---
title: 'GStreamer nach einem Seek: Wie wird aus PTS 12 Sekunden eine Laufzeit von 3 Sekunden?'
description: Zeitstempel mit dem zugehörigen GstSegment umrechnen, bevor man eine verspätete Ausgabe diagnostiziert.
excerpt: Zeitstempel mit dem zugehörigen GstSegment umrechnen, bevor man eine verspätete Ausgabe diagnostiziert.
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: de
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- GStreamer
- PTS
- GstSegment
image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image_alt: Auf beiden Zeitachsen liegt derselbe Frame 240 ms hinter dem Segmentanfang.
---

## Den Bezugspunkt festhalten

Am selben Decoder-Ausgang oder Sink-Pad das SEGMENT-Ereignis und die PTS der folgenden Puffer mitschreiben. Die PTS ist ein Präsentationszeitstempel. Pipeline-Uhr minus base_time ergibt die Laufzeit auf der Uhrenseite. Die angezeigte Wiedergabeposition hat einen anderen Ursprung.

## Ein Vorwärtssegment durchrechnen

Angenommen, das Format ist TIME, rate=1, offset=0, start=12,000 s und base=3,000 s. Eine PTS von 12,240 s liegt 0,240 s hinter dem Segmentanfang. Der Puffer gehört zur Laufzeit 3,240 s. Nach einem Seek dürfen die Zeitstempel weiterhin Positionen auf der Medienzeitachse enthalten.

![Auf beiden Zeitachsen liegt derselbe Frame 240 ms hinter dem Segmentanfang.](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*Auf beiden Zeitachsen liegt derselbe Frame 240 ms hinter dem Segmentanfang.*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## Das richtige Segment verwenden

Im Programm gst_segment_to_running_time mit dem aktuellen Segment aufrufen und das Ergebnis prüfen. Fehlende Zeitstempel, Positionen außerhalb des Segments und durch einen weiteren Seek getrennte Daten kennzeichnen. Bei Rucklern die umgerechneten Zeiten unter Berücksichtigung der Sink-Latenz mit der Pipeline-Uhr vergleichen.

Die drei Sekunden stammen aus base dieses Segments. Ein anderer Seek, insbesondere mit Flush, kann die Laufzeit zurücksetzen. Deshalb den neuen Segmentwert bei jedem Wechsel lesen.

**Sind zwei PTS von je zehn Sekunden vor und nach einem Sprung vergleichbar?**

Beide SEGMENT-Ereignisse nummerieren und jeden Puffer dem bei seinem Eintreffen gültigen Segment zuordnen. Erst dann beide Zeitstempel in die jeweilige Laufzeit umrechnen. Aus den beiden PTS allein lässt sich die Dauer eines Wiedergabestillstands nicht bestimmen.

## Quellen und weiterführende Lektüre

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Wo wird NV12 in einer Rockchip-GStreamer-Pipeline zu RGB?](/de/articles/gstreamer-rockchip-negotiated-caps/)
