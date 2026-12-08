# HYBRICKS – Hybride Bausteine für immersive Lehrlabore

HYBRICKS entwickelt an der Hochschule Pforzheim digitale Zwillinge medizintechnischer Lehrlabore. Wir haben einen hybriden EKG-Versuch und einen virtuellen Versuch zur kamerabasierten Pulsmessung (rPPG) umgesetzt. Dieses Repository bündelt die Projektergebnisse und die Anleitungen, mit denen andere Hochschulen die Vorgehensweisen nachbauen können.

## Projektträger und Beteiligte

Die **Hochschule Pforzheim** führt HYBRICKS durch. Die **Stiftung Innovation in der Hochschullehre** fördert das Projekt in der Förderlinie **Freiraum 2025**. Das Projekt läuft vom **1. April 2025 bis zum 31. März 2027**.

| Person | Rolle im Projekt |
| --- | --- |
| Prof. Dr.-Ing. Benno Dömer | Projektleitung · Medizintechnik |
| Prof. Dr.-Ing. Stefan Kray | Projektleitung · Smart Systems & Services |
| Maher Rayes | Projektmitarbeit |
| Lukas Vaessen | Projektmitarbeit |

[Projektübersicht der Hochschule Pforzheim](https://www.hs-pforzheim.de/forschung/institute/institut_fuer_angewandte_forschung_iaf/forschungsprojekte) · [IAF-Jahresbericht 2025](https://www.hs-pforzheim.de/fileadmin/user_upload/uploads_redakteur/Forschung/IAF/Dokumente/Jahresberichte/HSPF_Jahresbericht_2025_oeffentlich.pdf#page=33) · [Projektprofil im Transferkiosk](https://transferkiosk.net/p/101057)

## Herausforderung und Ziel

Geräte, Räume und betreute Termine begrenzen die Zeit, in der Studierende im Präsenzlabor üben können. HYBRICKS macht ausgewählte Versuchsabläufe vor und nach dem Termin auf dem eigenen Rechner zugänglich. Studierende können den Raum und die Geräte kennenlernen, typische Handgriffe wiederholen und beobachten, wie sich ihre Entscheidungen auf die gemessenen Signale auswirken. Lehrende können die virtuellen Aufgaben zur Vorbereitung, als Ergänzung am Labortermin oder zur Nachbereitung einsetzen.

## Die beiden Lehrversuche

### Hybrides EKG-Labor

Studierende platzieren Elektroden an einem virtuellen Patientendummy. Sie vergleichen korrekte und fehlerhafte Positionen, erhalten Rückmeldung und exportieren EKG-Signale für die anschließende Filterung und Auswertung. Im Lehrpilot bereitete eine Gruppe den Präsenzversuch mit dem virtuellen Ablauf vor und erzeugte dabei einen eigenen EKG-Datensatz. Im Präsenzlabor erfassten und analysierten die Studierenden reale EKG-Signale. Der Projektentwurf sieht Pulsoximetrie und Szenarien zur Beatmungsmaske als weitere Ausbaustufen vor.

### Kamerabasierte Pulsmessung (rPPG)

Der zweite Versuch überträgt ein bestehendes Praktikum zur Remote-Photoplethysmographie ins virtuelle Labor. Eine Kamera erfasst dabei schwache, pulsbedingte Änderungen im vom Gewebe reflektierten Licht. Studierende untersuchen Bildsequenzen und ihre Farbkanäle und verfolgen, wie daraus ein Pulssignal gewonnen werden kann. So bleibt der Weg von der optischen Aufnahme bis zur Signalauswertung im Versuch nachvollziehbar.

## Vom Lehrlabor zum digitalen Zwilling

Photorealistische Räume entstehen aus Foto- oder Videoaufnahmen mit **3D Gaussian Splatting**. Der Scan bildet die sichtbare Laborumgebung ab. Bedienbare Geräte, Aufgaben, Rückmeldungen und Kollisionen werden in der Lehranwendung eingerichtet. Damit lässt sich derselbe Raum für unterschiedliche Versuche verwenden.

Für den **360°-Workflow** haben wir den Laborraum mit einer DJI Osmo 360 aufgenommen und die Originaldatei mit Spirula Studio `v2026.10.30` verarbeitet. Die zwei Objektive erfassen bei einem Rundgang viele Blickrichtungen. Spirula Studio verarbeitet das Bildmaterial zu einer 3D-Szene. Die Kamera liegt bei einem Projektrichtwert von **rund 300 € für die Hardware**. Spirula Studio ist kostenfrei und quelloffen. Die Aufbereitung läuft auf einem Arbeitsrechner. Für die Lehre zählt, ob sich die fertige Szene flüssig auf einem typischen Studierenden-Laptop bedienen lässt. Der zweite Weg zur Raumerfassung nutzt Smartphone-Aufnahmen und SplatFlow.

## Demonstratoren ausprobieren

- **Browser.** Die Projektwebsite bietet einen Einstieg in die Demonstratoren für EKG und rPPG. [Zum Demonstrator-Bereich](https://hybricks-lehrlabore.comanderv.chatgpt.site/#demonstrator)
- **Windows.** Beide mit Unity umgesetzten Lehrprototypen stehen als Windows-x64-Pakete bereit. [EKG- und PPG-Demonstratoren herunterladen](https://github.com/Vaessenlu/hybricks-lab-downloads/releases/tag/windows-2026-10-15)

## Arbeitspakete

| AP | Inhalt |
| --- | --- |
| 01 | Projektkoordination, Reflexion und Vernetzung |
| 02 | Werkzeuge für 3D-Rekonstruktion, interaktive Anwendungen und Bereitstellung untersuchen und erproben |
| 03 | Einen bestehenden rPPG-Versuch als digitalen Zwilling umsetzen |
| 04 | Einen hybriden Medizintechnikversuch entwickeln, mit EKG als erprobtem Einstieg |
| 05 | Virtuelle Übungen in Präsenzvorbereitung, Begleitung, Nachbereitung und geeignete eigenständige Lehrangebote einbinden |
| 06 | Technik und Einsatz in der Lehre evaluieren |
| 07 | Werkzeuge, Erfahrungen und Materialien für andere Hochschulen dokumentieren und veröffentlichen |

## Bisherige Ergebnisse

- **Raumerfassung.** Eine veröffentlichte Pilotstudie verglich SplatFlow, Postshot und XGRIDS PortalCam mit fünf Personen, die die Werkzeuge zum ersten Mal nutzten. Untersucht wurden Bedienbarkeit, Arbeitsaufwand und wahrgenommene Rekonstruktionsqualität. [Rayes, Vaessen, Dömer und Kray (2026), *Accessible Digital Twins for Medical Laboratories with 3D Gaussian Splatting*](https://doi.org/10.1515/cdbme-2026-0209)
- **Einsatz in der Lehre.** Im Rahmen der Bachelorarbeit von Biagio Macchia nahmen 13 Studierende an der EKG-Erprobung teil, sieben mit virtueller Vorbereitung und sechs in der Vergleichsgruppe. In der explorativen Erhebung erhielt die Visualisierung der Messung positive Rückmeldungen. Deutlichere Markierungen und präzisere Arbeitsaufträge wurden als Verbesserungen identifiziert. Die kleine Erhebung beschreibt die wahrgenommene Vorbereitung und das Erleben der Studierenden.

## Nachnutzung an anderen Hochschulen

1. **Einen Versuch auswählen.** Lernziel und Aufgaben festlegen. Bestimmen, welche Schritte am Rechner vorbereitet und welche im Präsenzlabor durchgeführt werden.
2. **Mit einem Raum und einer kurzen Aufnahme beginnen.** Auflösung, Bildrate, Kamerapfad und Maßstab festhalten. Die Rekonstruktion im Viewer prüfen und anschließend die für den Versuch nötigen Interaktionen ergänzen.
3. **Den Stand reproduzierbar dokumentieren.** Softwareversionen, benötigte Modelle, Einstellungen und Exportformate festhalten. Ein Beispiel mit freigegebenen Daten und eine kurze Anleitung erleichtern die Wiederholung.
4. **Auf einem üblichen Studierenden-Rechner testen.** Ladezeit, Bedienbarkeit und Verständlichkeit der Aufgaben mit der Zielgruppe prüfen. Die Pakete für die vorhandenen Demonstratoren richten sich an Desktop-Rechner und Laptops mit Maus und Tastatur.

Die Nachnutzung setzt auf quelloffene Werkzeuge und dokumentierte Schnittstellen. Für Software, Modelle, Aufnahmen und Lehrmaterialien gelten die jeweiligen Lizenz- und Freigabehinweise der verlinkten Veröffentlichungen.

## Anleitungen und Repositories

| Repository | Was du dort findest |
| --- | --- |
| [360°-Laborscan mit Spirula Studio](https://github.com/Vaessenlu/Hybricks-Spirula-Studio-360) · Lukas Vaessen | Dokumentierter Hybricks-Scan mit der DJI Osmo 360 und Spirula Studio. Von der originalen `.OSV` über Bildauswahl, Masken und Rekonstruktion bis zum Splat-Export. [Bebilderte Klickanleitung](https://github.com/Vaessenlu/Hybricks-Spirula-Studio-360/blob/main/docs/klickanleitung.md) |
| [Kameraeinstellungen](https://github.com/hochschule-pforzheim/hybricks-kameraeinstellungen) · Maher Rayes | Smartphone und 360°-Kamera für Gaussian Splatting einstellen. |
| [Aufnahmen mit 360°-Kamera](https://github.com/hochschule-pforzheim/hybricks-360-kamera-aufnahme) · Maher Rayes | Räume und Objekte mit einer 360°-Kamera aufnehmen. |
| [Aufnahmen mit PortalCam](https://github.com/hochschule-pforzheim/hybricks-portalcam-aufnahme) · Maher Rayes | Räume und Objekte mit der XGRIDS PortalCam scannen. |
| [Aufnahmen mit Smartphone](https://github.com/hochschule-pforzheim/hybricks-smartphone-aufnahme) · Maher Rayes | Räume und Objekte mit Smartphone-Video erfassen. |
| [PortalCam und LCC Studio](https://github.com/hochschule-pforzheim/hybricks-portalcam-lcc-studio) · Maher Rayes | Scans in LCC Studio verarbeiten und für Unity exportieren. |
| [Rekonstruktion mit Postshot](https://github.com/hochschule-pforzheim/hybricks-postshot-anleitung) · Maher Rayes | Aus Videos Gaussian Splats erstellen und exportieren. |
| [Rekonstruktion mit Spirula Studio](https://github.com/hochschule-pforzheim/hybricks-spirula-studio-anleitung) · Maher Rayes | Datensätze vorbereiten, trainieren und als Splat exportieren. |
| [Rekonstruktion mit SplatFlow](https://github.com/hochschule-pforzheim/hybricks-splatflow-anleitung) · Maher Rayes | Gaussian Splats mit dem quelloffenen SplatFlow-Workflow erstellen. |
| [Gaussian Splats in Unity](https://github.com/hochschule-pforzheim/hybricks-unity-gaussian-splatting) · Maher Rayes | PLY-Dateien mit LeanSplat importieren und einen WebGPU-Build erstellen. |
| [Hybricks-Splatflow](https://github.com/MaherRayes/Hybricks-Splatflow) | Quelloffener Workflow für Foto- und Videomaterial mit Sharp Frames, COLMAP und LichtFeld Studio. [Deutsche und englische Dokumentation](https://github.com/Vaessenlu/Hybricks-Splatflow) |
| [LeanSplat](https://github.com/MaherRayes/LeanSplat) | Unity-Plugin für Gaussian Splatting, das Mahers Anleitung zum Unity-Import und WebGPU-Build verwendet. |
| [Hybricks Lab Downloads](https://github.com/Vaessenlu/hybricks-lab-downloads) | Veröffentlichte Windows-Pakete der beiden Lehrdemonstratoren. |

[Originalsammlung der neun Anleitungen von Maher Rayes](https://github.com/MaherRayes/hybricks-guides)
