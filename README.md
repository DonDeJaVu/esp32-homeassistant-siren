# ESP32 Home Assistant Siren

Eine ESP32-C3-basierte 12-V-Alarmsirene mit integriertem Blitzlicht, eingebunden in Home Assistant und Alarmo.

This project documents an ESP32-C3 based 12 V siren with an integrated strobe light, connected to Home Assistant and Alarmo.

## Funktionen

- ESP32-C3 als Steuerung
- 12-V-Kombisirene mit integriertem Blitzlicht
- Steuerung über Home Assistant / ESPHome
- Integration mit Alarmo
- Steuersignal an GPIO4 für eine externe Last-Treiberstufe
- Der Sirenenausgang startet nach einem Neustart ausgeschaltet
- Alarm wird beim Übergang von Alarmo nach `triggered` ausgelöst
- Sirene wird nach spätestens 60 Sekunden ausgeschaltet
- Wird Alarmo vorher auf `disarmed` gesetzt, wird die Sirene sofort ausgeschaltet

## Hardware

| Bauteil | Verwendung |
|---|---|
| ESP32-C3 | Steuerung |
| 12-V-Kombisirene mit integriertem Blitzlicht | Akustischer und optischer Alarmgeber |
| Geeignete MOSFET- oder Relais-Treiberstufe | Schalten des 12-V-Alarmgebers |
| DC/DC-Abwärtswandler | Versorgung des ESP32 aus 12 V (falls gemeinsames Netzteil verwendet wird) |

**Wichtig:** Der 12-V-Alarmgeber darf nicht direkt an einen GPIO-Pin angeschlossen werden. Verwende eine geeignete, ausreichend dimensionierte Treiberstufe. Vor dem Nachbau müssen Anschlussbelegung, Stromaufnahme und Belastbarkeit anhand der konkreten Bauteile geprüft werden.

## Software

- ESPHome
- Home Assistant
- Alarmo

Dokumentierte Entitäten:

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
2. Die YAML-Konfiguration aus `esphome/sirene-one.yaml` als Grundlage verwenden.
3. Die Werte aus `esphome/secrets.yaml.example` lokal in eine eigene `secrets.yaml` übernehmen und Zugangsdaten eintragen.
4. **Die echte `secrets.yaml` niemals committen oder veröffentlichen.**
5. Firmware auf den ESP32-C3 flashen.
6. Die ESPHome-Integration in Home Assistant prüfen.
7. Die Automation aus `automations/alarmo-sirene-60-sekunden.yaml` übernehmen und Entity-IDs prüfen.
8. Die Funktion zunächst ohne angeschlossenen Alarmgeber testen.

## Verkabelung

Die Datei [documentation/wiring.md](documentation/wiring.md) enthält ein allgemeines Funktionsschema für eine 12-V-Kombisirene mit integriertem Blitzlicht. Es ist noch kein bauteilgenauer, verifizierter Ist-Schaltplan. Dafür müssen Typenschild, Stromaufnahme, Anschlussart und Treiberplatine bekannt sein.

## Datenschutz

- WLAN-Name und WLAN-Passwort
- API- und OTA-Schlüssel
- Verschlüsselungsschlüssel
- private IP-Adressen und individuelle Hostnamen

Keine echten Zugangsdaten in dieses Repository hochladen. Die Datei `secrets.yaml` wird durch `.gitignore` ausgeschlossen.

## Projektstatus

- [x] Bereinigte ESPHome-Beispielkonfiguration
- [x] Secrets-Vorlage und Git-Ignore
- [x] Alarmo-Automation mit maximal 60 Sekunden Laufzeit
- [x] Funktionsschema für die 12-V-Kombisirene und Sicherheitshinweise
- [ ] Bauteilgenauer Schaltplan anhand der tatsächlich verbauten Komponenten
- [ ] Fotos des Aufbaus
- [ ] Stückliste mit konkreten Bauteiltypen

## English

This repository documents an ESP32-C3 siren controller integrated with Home Assistant, ESPHome and Alarmo. GPIO4 controls an external driver stage for a 12 V siren with an integrated strobe. The included automation switches the siren on when Alarmo enters `triggered` and switches it off after at most 60 seconds, or earlier when Alarmo is disarmed. The wiring document is a generic functional concept and must be checked against the actual hardware before construction.

## Lizenz

Noch nicht festgelegt.
