# ESP32 Home Assistant Siren

Eine ESP32-C3-basierte 12-V-Alarmsirene mit Blitzleuchte, eingebunden in Home Assistant und Alarmo.

This project documents an ESP32-C3 based 12 V alarm siren with a strobe light, integrated with Home Assistant and Alarmo.

## Funktionen

- ESP32-C3 als Steuerung
- 12-V-Sirene und Blitzleuchte
- Steuerung über Home Assistant / ESPHome
- Integration mit Alarmo
- Sirenenausgang an GPIO4
- Der Sirenenausgang startet nach einem Neustart ausgeschaltet
- Alarm wird beim Übergang von Alarmo nach `triggered` ausgelöst
- Sirene wird nach spätestens 60 Sekunden ausgeschaltet
- Wird Alarmo vorher auf `disarmed` gesetzt, wird die Sirene sofort ausgeschaltet
- Keine wiederholte Auslösung, solange derselbe Alarmzustand bestehen bleibt

## Hardware

| Bauteil | Verwendung |
|---|---|
| ESP32-C3 | Steuerung |
| 12-V-Sirene | Akustischer Alarm |
| 12-V-Blitzleuchte | Optischer Alarm |
| Geeignete MOSFET- oder Relais-Treiberstufe | Schalten der 12-V-Last |
| DC/DC-Abwärtswandler | Versorgung des ESP32 aus 12 V |

**Wichtig:** Die 12-V-Lasten dürfen nicht direkt an GPIO-Pins des ESP32 angeschlossen werden. Verwende eine geeignete, ausreichend dimensionierte MOSFET- oder Relais-Treiberstufe. Vor dem Nachbau müssen die tatsächliche Verdrahtung, Stromaufnahme und Belastbarkeit der Bauteile geprüft werden.

## Software

- ESPHome
- Home Assistant
- Alarmo

Verwendete Home-Assistant-Entitäten in der dokumentierten Installation:

- Alarmo: `alarm_control_panel.alarmo`
- Sirenenschalter: `switch.flur_sirene_one_sirene`

Diese Entity-IDs sind installationsabhängig und müssen gegebenenfalls angepasst werden.

## Pinbelegung

| ESP32-C3 | Funktion |
|---|---|
| GPIO4 | Steuersignal für die externe Treiberstufe |

## Dateien

- [ESPHome-Konfiguration](esphome/sirene-one.yaml)
- [Secrets-Vorlage](esphome/secrets.yaml.example)
- [Alarmo-Automation (60 Sekunden)](automations/alarmo-sirene-60-sekunden.yaml)
- [Verkabelung und Sicherheitshinweise](documentation/wiring.md)

## Installation

1. ESPHome in Home Assistant öffnen.
2. Die YAML-Konfiguration aus `esphome/sirene-one.yaml` als Grundlage für das ESP32-C3-Gerät verwenden.
3. Die Werte aus `esphome/secrets.yaml.example` lokal in eine eigene `secrets.yaml` übernehmen und Zugangsdaten eintragen.
4. **Die echte `secrets.yaml` niemals committen oder veröffentlichen.**
5. Firmware auf den ESP32-C3 flashen.
6. Die ESPHome-Integration in Home Assistant prüfen.
7. Die Automation aus `automations/alarmo-sirene-60-sekunden.yaml` in Home Assistant übernehmen und Entity-IDs prüfen.
8. Die Funktion zunächst ohne angeschlossene Sirene/Blitzleuchte testen.

## Verkabelung

Die Datei [documentation/wiring.md](documentation/wiring.md) enthält ein allgemeines Funktionsschema und Sicherheitshinweise. Es ist noch kein bauteilgenauer, verifizierter Ist-Schaltplan: Die genaue Verdrahtung muss anhand der tatsächlich verwendeten Sirene, Blitzleuchte und Treiberplatine ergänzt werden.

## Konfiguration und Datenschutz

Vor dem Veröffentlichen einer Konfiguration müssen persönliche Daten entfernt oder durch Platzhalter ersetzt werden, insbesondere:

- WLAN-Name und WLAN-Passwort
- API- und OTA-Schlüssel
- Verschlüsselungsschlüssel
- private IP-Adressen und individuelle Hostnamen

**Keine echten Zugangsdaten in dieses Repository hochladen.** Die Datei `secrets.yaml` wird durch `.gitignore` ausgeschlossen.

## Projektstatus

- [x] Bereinigte ESPHome-Beispielkonfiguration
- [x] Secrets-Vorlage und Git-Ignore
- [x] Alarmo-Automation mit maximal 60 Sekunden Laufzeit
- [x] Allgemeines Verkabelungskonzept und Sicherheitshinweise
- [ ] Bauteilgenauer Schaltplan anhand der tatsächlich verbauten Komponenten
- [ ] Fotos des Aufbaus
- [ ] Stückliste mit konkreten Bauteiltypen

## English

This repository documents an ESP32-C3 siren controller integrated with Home Assistant, ESPHome and Alarmo. The ESPHome output on GPIO4 controls an external driver stage. The included Home Assistant automation switches the siren on when Alarmo enters the `triggered` state and switches it off after at most 60 seconds, or earlier when Alarmo is disarmed. The wiring document is a generic functional concept and must be verified against the actual hardware before construction.

## Lizenz

Noch nicht festgelegt.
