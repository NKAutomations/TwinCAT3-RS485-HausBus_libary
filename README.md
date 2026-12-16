# TwinCAT 3 RS485-HausBus

`RS485_Hausbus_Kernal` ist eine TwinCAT-3-SPS-Bibliothek von `NKAutomation` zur Anbindung von HausBus-Geräten über RS485. Sie enthält einen FIFO-Master, die Initialisierung der seriellen Schnittstelle sowie Bausteine für Taster, Relais, Dimmer, Temperatursensoren und CYD-Geräte.

## Download und Einbindung

Das vollständige TwinCAT-Quellprojekt der Version **1.6.2.1** liegt im Release als `RS485_Hausbus_LIB_V1_6_2_1.tnzip` vor. Es enthält die TwinCAT-Lösung und die PLC-Projektdateien. [Release 1.6.2.1](https://github.com/NKAutomations/TwinCAT3-RS485-HausBus_libary/releases/tag/V1.6.2.1) · [Archiv herunterladen](https://github.com/NKAutomations/TwinCAT3-RS485-HausBus_libary/releases/download/V1.6.2.1/RS485_Hausbus_LIB_V1_6_2_1.tnzip)

1. Das `.tnzip` in TwinCAT XAE öffnen und das enthaltene PLC-Projekt offline bauen.
2. Das PLC-Projekt als Bibliothek speichern und im Library Manager als `RS485_Hausbus_Kernal` von `NKAutomation` einbinden.
3. Für einen reproduzierbaren Integrationsbuild die Version `1.6.2.1` auswählen. Bei einer Referenz auf `newest` die tatsächlich aufgelöste Version kontrollieren.

Der Ordnerinhalt im Repository entspricht dem PLC-Quellprojekt. Die Lösung zum direkten Öffnen in TwinCAT ist Teil des Release-Archivs.

## Telegramm- und Fehlerdiagnose

Der normale Logger stellt die letzten 50 Einträge mit Uhrzeit aus `sGlobClock_SMH` bereit. Der separate Fehlerlogger speichert gemeldete TX- und RX-Fehler, Timeouts sowie erkannte verworfene Empfangsfragmente. Der neueste Eintrag steht jeweils an Index `[1]`.

```text
fbRS485SendCmdFiFo.fbRS485Logger.Q_asLogBuffer
fbRS485SendCmdFiFo.fbRS485ErrorLogger.Q_asLogBuffer
```

Jeder Fehlereintrag enthält die Richtung, die verfügbare Uhrzeit, den Fehlergrund und die verfügbaren Rohdaten. Ein Verlust ohne erkennbaren Fehler auf der Leitung erscheint nicht im Fehlerlogger.

## Wechsel von 1.6.0.0

Die Deklarationen der bestehenden Variablen aus dem Archiv 1.6.0.0 sind als unveränderter Anfang der Deklarationsblöcke erhalten. Neue Zustandsdaten stehen am Ende. Die Bibliotheksversion hat weiterhin ihren eigenen Versionswert. Der Stand wurde in TwinCAT XAE für x64 offline mit instanziierten HausBus-Bausteinen gebaut. Die Freigabe eines Online Changes hängt vom aktuell auf der Ziel-SPS geladenen Applikationsstand ab.

Weitere Details stehen im [Changelog](CHANGELOG.md). Ein Anwendungsbeispiel ist das [HomeAutomation-Projekt](https://github.com/NKAutomations/HomeAutomation).
