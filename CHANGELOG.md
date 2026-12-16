# Changelog

## [1.6.2.1] – 2026-12-16

### Kommunikation und Wiederanlauf

- Der FIFO-Master verwaltet wartende Geräteslots getrennt von der aktiven Sendung. Er bedient die Slots reihum und gibt einen fehlgeschlagenen Auftrag frei. Bei unklarem Sendeausgang wird ein Aktorbefehl nicht automatisch wiederholt.
- Der Empfang wertet Treiberfehler und Zwischenzeichen-Timeouts aus und kann nach einer neuen Startmarke ein verworfenes Fragment von einem vollständigen Telegramm trennen.
- Der Pinglauf berücksichtigt die Freigabe und den letzten Geräteslot. Der Geräteanlauf verarbeitet Startanforderungen und verhindert das Überspringen der Startverzögerung.

### Gerätebausteine

- Der Taster-Selfcheck fragt intern `BTN.17–22` und extern `BTN.33–36` ab. Haltezeit-Timer laufen zyklisch und automatische Abfragen werden zeitlich versetzt.
- Der Dimmer-Statecheck verlangt eine neue gültige Rückmeldung je Kanal. Fehlende Antworten lösen keinen Ausschaltbefehl aus.
- Relais, Dimmer und Taster-LEDs verwenden für Vergleiche und Telegramme denselben erfassten Sollwert. Sensorbausteine lesen Zahlenfelder anhand ihrer Trennzeichen.

### Diagnose und Online-Change-Vorbereitung

- Separates Fehlerlog mit den letzten 50 RX-/TX-Ereignissen. Einträge enthalten die verfügbare Uhrzeit aus `sGlobClock_SMH`, den Fehlergrund und die verfügbaren Telegrammbytes. Der normale Telegrammlogger enthält ebenfalls die Uhrzeit.
- Gegenüber dem Archiv 1.6.0.0 bleiben Name, Typ, Reihenfolge und Initialwerte der bisherigen Variablen erhalten. Neue Variablen werden am Ende ergänzt.
- Beim Übergang wird ein bereits übernommener Altauftrag mit unklarem Sendeausgang nicht wiederholt. Bekannte Geräteidentitäten sowie gültige alte Taster- und Sensorzustände werden beim Einstieg berücksichtigt.
- 94 Deklarationsblöcke wurden gegen 1.6.0.0 abgeglichen. Der TwinCAT-Offline-Build für x64 mit instanziierten HausBus-Bausteinen war erfolgreich. Der Online Change am laufenden Zielsystem steht als gesonderte Prüfung aus.

[1.6.2.1]: https://github.com/NKAutomations/TwinCAT3-RS485-HausBus_libary/releases/tag/V1.6.2.1
