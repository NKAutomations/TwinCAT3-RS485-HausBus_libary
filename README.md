# TwinCAT 3 RS485-HausBus

`RS485_Hausbus_Kernal` ist eine TwinCAT-3-SPS-Bibliothek von `NKAutomation` zur Anbindung von HausBus-Geräten über RS485. Sie enthält einen FIFO-Master, die Initialisierung der seriellen Schnittstelle sowie Bausteine für Taster, Relais, Dimmer, Temperatursensoren und CYD-Geräte.

## Download und Einbindung

Das vollständige TwinCAT-Quellprojekt der Version **1.6.2.1** liegt im Release als `RS485_Hausbus_LIB_V1_6_2_1.tnzip` vor. Es enthält die TwinCAT-Lösung und die PLC-Projektdateien. [Release 1.6.2.1](https://github.com/NKAutomations/TwinCAT3-RS485-HausBus_libary/releases/tag/V1.6.2.1) · [Archiv herunterladen](https://github.com/NKAutomations/TwinCAT3-RS485-HausBus_libary/releases/download/V1.6.2.1/RS485_Hausbus_LIB_V1_6_2_1.tnzip)

1. Das `.tnzip` in TwinCAT XAE öffnen und das enthaltene PLC-Projekt offline bauen.
2. Das PLC-Projekt als Bibliothek speichern und im Library Manager als `RS485_Hausbus_Kernal` von `NKAutomation` einbinden.
3. Für einen reproduzierbaren Integrationsbuild die Version `1.6.2.1` auswählen. Bei einer Referenz auf `newest` die tatsächlich aufgelöste Version kontrollieren.

Der Ordnerinhalt im Repository entspricht dem PLC-Quellprojekt. Die Lösung zum direkten Öffnen in TwinCAT ist Teil des Release-Archivs.

## So arbeitet der FIFO-Master

Seit 1.6.2.1 verwaltet `fb_RS485FiFoMaster` den aktiven Sendeauftrag, den Empfang und die Ping-Runde mit eigenen Zuständen. Im Automatikbetrieb prüft der Master in jedem SPS-Zyklus, ob er das nächste Telegramm senden kann.

```mermaid
flowchart TD
    A["SPS-Zyklus: Empfang verarbeiten"] --> B{"Sendung aktiv?"}
    B -->|Ja| C{"Ergebnis des Sendebausteins"}
    C -->|Noch beschäftigt| W["Im nächsten Zyklus erneut prüfen"]
    C -->|Fertig| D["Geräteslot abschließen oder Ping-Pause starten"]
    C -->|Fehler oder Timeout| E["TX-Fehler loggen und Auftrag abschließen"]
    D --> W
    E --> W
    B -->|Nein| F{"Senden freigegeben und Bus ruhig?"}
    F -->|Nein| W
    F -->|Ja| G{"Geräteauftrag wartet?"}
    G -->|Ja| H["Nächsten Slot reihum wählen und Telegramm übernehmen"]
    G -->|Nein| I{"Ping-Runde aktiv und Ping-Pause vorbei?"}
    I -->|Ja| J["Nächstes gültiges Gerät anpingen oder Runde beenden"]
    I -->|Nein| W
```

### Geräteaufträge und Busfreigabe

- **Ein Slot pro Gerät.** Der Master sucht ab dem zuletzt bedienten Slot weiter und springt am Listenende wieder zum Anfang. Beim Start kopiert er das Telegramm in den aktiven Auftrag und setzt `Q_bSendDoneFiFo[Slot]` auf `FALSE`. Bei Erfolg oder Fehler setzt er es wieder auf `TRUE`. Dieses Signal meldet den Abschluss des Sendeauftrags. Ob das Gerät den Befehl ausgeführt hat, zeigt seine Rückmeldung beziehungsweise der Statecheck.
- **Empfang hat Vorrang.** Ein laufender Empfang oder ein gefüllter TX-Puffer verzögert den nächsten Versand. Bei aktivierter RX-Kollisionsprüfung reicht bereits ein Byte im RX-Puffer. Anschließend muss der Bus für `I_tVerzCollisionDetect` frei bleiben.
- **Automatischer Weiterlauf.** Ein TX-Fehler oder Sendetimeout wird geloggt. Der Master gibt den Geräteslot ohne manuelle Quittierung frei und sendet den nächsten Auftrag, sobald der serielle Sender und der Bus wieder frei sind. Bei unklarem Sendeausgang wiederholt er das alte Telegramm nicht automatisch. Bei länger belegtem Bus bleiben die Aufträge in ihren Slots und die Wartezeit wird diagnostiziert.

### Ping und Geräteüberwachung

Bei aktivem `I_bAutoPing` startet nach `I_tAutoPingTime` eine Runde. Der Master pingt die Slots mit gültiger Geräte-ID und gesetztem `sPingIdent` einzeln an. `I_tVerzPing` legt die Pause nach jedem Ping fest. Wartende Gerätebefehle haben an der nächsten freien Sendemöglichkeit Vorrang. Die Ping-Runde merkt sich ihre Position und setzt sie später fort. Nach Rundenende beginnt das Intervall erneut. Bei viel Befehlsverkehr wächst dadurch der Abstand zwischen zwei Pings für dasselbe Gerät.

Der Gerätebaustein wertet seine passende Rückmeldung über `fb_RS485PingCheck` aus. Eine etablierte Verbindung hat ein zusätzliches Zeitfenster, bevor der Baustein einen Timeout meldet. Bei aktivem `I_bAutoReset` stellt die nächste gültige Rückmeldung den Kommunikationsstatus automatisch wieder her.

Gegenüber 1.6.0.0 gibt der Master einen fehlgeschlagenen Auftrag automatisch frei und berücksichtigt kurze laufende Rückmeldungen früher bei der Sendefreigabe. Bei einem RX-Timeout setzt er den Empfänger automatisch zurück. Findet er eine neue Startmarke in einem zusammenhängend empfangenen String, kann er das davorliegende Fragment verwerfen und den folgenden Rahmen weitergeben.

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
