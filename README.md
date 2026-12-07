# HYBRICKS – Hybride Bausteine für immersive Lehrlabore

**Hybrids** ist die zentrale Projektübersicht für HYBRICKS an der Hochschule Pforzheim. Im Projekt entstehen digitale Zwillinge medizintechnischer Lehrlabore, zwei interaktive Versuche und Anleitungen, mit denen andere Hochschulen eigene Lehrlabore digitalisieren können.

## Herausforderung und Ziel

Geräte, Räume und betreute Termine begrenzen die Zeit, in der Studierende im Präsenzlabor üben können. HYBRICKS macht ausgewählte Versuchsabläufe vor und nach dem Termin auf dem eigenen Rechner zugänglich. Studierende können den Raum und die Geräte kennenlernen, typische Handgriffe wiederholen und beobachten, wie sich ihre Entscheidungen auf die gemessenen Signale auswirken. Lehrende können die virtuellen Aufgaben zur Vorbereitung, als Ergänzung am Labortermin oder zur Nachbereitung einsetzen.

| | |
| --- | --- |
| Hochschule | Hochschule Pforzheim |
| Projektleitung | Prof. Dr. Benno Dömer und Prof. Dr. Stefan Kray |
| Förderung | Stiftung Innovation in der Hochschullehre, Förderlinie Freiraum 2025 |
| Laufzeit | 1. April 2025 bis 31. März 2027 |
| Zielgruppen | Studierende, Lehrende und Laborteams in der Medizintechnik und verwandten Fächern |

[Projektübersicht der Hochschule Pforzheim](https://www.hs-pforzheim.de/forschung/institute/institut_fuer_angewandte_forschung_iaf/forschungsprojekte) · [IAF-Jahresbericht 2025](https://www.hs-pforzheim.de/fileadmin/user_upload/uploads_redakteur/Forschung/IAF/Dokumente/Jahresberichte/HSPF_Jahresbericht_2025_oeffentlich.pdf#page=33)

## Die beiden Lehrversuche

### Hybrides EKG-Labor

Studierende platzieren Elektroden an einem virtuellen Patientendummy. Sie vergleichen korrekte und fehlerhafte Positionen, erhalten Rückmeldung und exportieren EKG-Signale für die anschließende Filterung und Auswertung. Im Lehrpilot bereitete eine Gruppe den Präsenzversuch mit dem virtuellen Ablauf vor und erzeugte dabei einen eigenen EKG-Datensatz. Im Präsenzlabor erfassten und analysierten die Studierenden reale EKG-Signale. Der Projektentwurf sieht Pulsoximetrie und Szenarien zur Beatmungsmaske als weitere Ausbaustufen vor.

### Kamerabasierte Pulsmessung (rPPG)

Der zweite Versuch überträgt ein bestehendes Praktikum zur Remote-Photoplethysmographie ins virtuelle Labor. Eine Kamera erfasst dabei schwache, pulsbedingte Änderungen im vom Gewebe reflektierten Licht. Studierende untersuchen Bildsequenzen und ihre Farbkanäle und verfolgen, wie daraus ein Pulssignal gewonnen werden kann. So bleibt der Weg von der optischen Aufnahme bis zur Signalauswertung im Versuch nachvollziehbar.

## Vom Lehrlabor zum digitalen Zwilling

Photorealistische Räume entstehen aus Foto- oder Videoaufnahmen mit **3D Gaussian Splatting**. Der Scan bildet die sichtbare Laborumgebung ab. Bedienbare Geräte, Aufgaben, Rückmeldungen und Kollisionen werden in der Lehranwendung eingerichtet. Damit lässt sich derselbe Raum für unterschiedliche Versuche verwenden.

Für den **360°-Workflow** wurde im Projekt eine DJI Osmo 360 mit Spirula Studio eingesetzt. Die zwei Objektive erfassen bei einem Rundgang viele Blickrichtungen. Spirula Studio verarbeitet das Bildmaterial zu einer 3D-Szene. Die Kamera liegt bei einem Projektrichtwert von **rund 300 € für die Hardware**. Spirula Studio ist kostenfrei und quelloffen. Die Aufbereitung läuft auf einem Arbeitsrechner. Für die Lehre zählt, ob sich die fertige Szene flüssig auf einem typischen Studierenden-Laptop bedienen lässt. Der zweite Weg zur Raumerfassung nutzt Smartphone-Aufnahmen und SplatFlow.

## Demonstratoren und Repositories

| Material | Inhalt |
| --- | --- |
| [HYBRICKS-Projektwebsite](https://hybricks-lehrlabore.comanderv.chatgpt.site/#demonstrator) | Projektvorstellung und Einstieg in die Browser-Demonstratoren für EKG und rPPG. |
| [EKG- und PPG-Demonstratoren für Windows](https://github.com/Vaessenlu/hybricks-lab-downloads/releases/tag/windows-2026-10-15) | Lehrprototypen als Windows-x64-Pakete. Die bisherigen Demonstratoren verwenden Unity. |
| [Hybricks-Splatflow](https://github.com/MaherRayes/Hybricks-Splatflow) | Rekonstruktionspipeline für Foto- und Videomaterial mit Sharp Frames, COLMAP und LichtFeld Studio. |
| [SplatFlow mit deutscher und englischer Dokumentation](https://github.com/Vaessenlu/Hybricks-Splatflow) | Einrichtung, Eingabedaten und Ablauf zum Nachbauen. |
| Hybricks-Spirula-Studio-360 | Anleitung zur Kamerawahl, Aufnahme, Rekonstruktion und zum Export. Der Link wird hier ergänzt. |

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

- **Raumerfassung.** Eine veröffentlichte Pilotstudie verglich drei Wege der 3D-Rekonstruktion mit fünf Personen, die die Werkzeuge zum ersten Mal nutzten. Untersucht wurden Bedienbarkeit, Arbeitsaufwand und wahrgenommene Rekonstruktionsqualität. [Rayes, Vaessen, Dömer und Kray (2026), *Accessible Digital Twins for Medical Laboratories with 3D Gaussian Splatting*](https://doi.org/10.1515/cdbme-2026-0209)
- **Einsatz in der Lehre.** In einer explorativen EKG-Erprobung mit 13 Studierenden erhielt die Visualisierung der Messung positive Rückmeldungen. Deutlichere Markierungen und präzisere Arbeitsaufträge wurden als Verbesserungen identifiziert. Die kleine Erhebung beschreibt die wahrgenommene Vorbereitung und das Erleben der Studierenden.

## Nachnutzung an anderen Hochschulen

1. **Einen Versuch auswählen.** Lernziel und Aufgaben festlegen. Bestimmen, welche Schritte am Rechner vorbereitet und welche im Präsenzlabor durchgeführt werden.
2. **Mit einem Raum und einer kurzen Aufnahme beginnen.** Auflösung, Bildrate, Kamerapfad und Maßstab festhalten. Die Rekonstruktion im Viewer prüfen und anschließend die für den Versuch nötigen Interaktionen ergänzen.
3. **Den Stand reproduzierbar dokumentieren.** Softwareversionen, benötigte Modelle, Einstellungen und Exportformate festhalten. Ein Beispiel mit freigegebenen Daten und eine kurze Anleitung erleichtern die Wiederholung.
4. **Auf einem üblichen Studierenden-Rechner testen.** Ladezeit, Bedienbarkeit und Verständlichkeit der Aufgaben mit der Zielgruppe prüfen. Die Pakete für die vorhandenen Demonstratoren richten sich an Desktop-Rechner und Laptops mit Maus und Tastatur.

Die Nachnutzung setzt auf quelloffene Werkzeuge und dokumentierte Schnittstellen. Für Software, Modelle, Aufnahmen und Lehrmaterialien gelten die jeweiligen Lizenz- und Freigabehinweise der verlinkten Veröffentlichungen.
