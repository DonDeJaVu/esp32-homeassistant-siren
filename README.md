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
- Geplantes Alarmverhalten: 1 Minute EIN, 5 Minuten AUS; Wiederholung, solange Alarmo ausgelöst ist

## Hardware

| Bauteil | Verwendung |
|---|---|
| ESP32-C3 | Steuerung |
| 12-V-Sirene | Akustischer Alarm |
| 12-V-Blitzleuchte | Optischer Alarm |
| MOSFET-Schaltstufe | Schalten der 12-V-Last |
| DC/DC-Abwärtswandler | Versorgung des ESP32 aus 12 V |

**Wichtig:** Die 12-V-Lasten dürfen nicht direkt an GPIO-Pins des ESP32 angeschlossen werden. Verwende eine geeignete MOSFET- oder Relais-Schaltstufe. Vor dem Nachbau müssen die tatsächliche Verdrahtung, Stromaufnahme und Belastbarkeit der Bauteile geprüft werden.

## Software

- ESPHome
- Home Assistant
- Alarmo

Verwendete Home-Assistant-Entitäten in der ursprünglichen Installation:

- Alarmo: `alarm_control_panel.alarmo`
- Sirenenschalter: `switch.flur_sirene_one_sirene`

Diese Entity-IDs sind installationsabhängig und müssen gegebenenfalls angepasst werden.

## Pinbelegung

| ESP32-C3 | Funktion |
|---|---|
| GPIO4 | Steuersignal für die MOSFET-Schaltstufe |

Die vollständige Anschlussbelegung der 12-V-Sirene, Blitzleuchte und Schaltstufe wird ergänzt, sobald der finale Schaltplan bzw. ein Foto der Verdrahtung dokumentiert ist.

## Installation

1. ESPHome in Home Assistant öffnen.
2. Die YAML-Konfiguration für das ESP32-C3-Gerät hinzufügen.
3. WLAN-Zugangsdaten und gerätespezifische Werte lokal eintragen.
4. Firmware auf den ESP32-C3 flashen.
5. Die ESPHome-Integration in Home Assistant prüfen.
6. Die Sirenensteuerung mit Alarmo verbinden und testen.

## Konfiguration und Datenschutz

Vor dem Veröffentlichen einer Konfiguration müssen persönliche Daten entfernt oder durch Platzhalter ersetzt werden, insbesondere:

- WLAN-Name und WLAN-Passwort
- API- und OTA-Schlüssel
- Verschlüsselungsschlüssel
- private IP-Adressen und individuelle Hostnamen

**Keine echten Zugangsdaten in dieses Repository hochladen.**

Eine bereinigte Beispielkonfiguration wird unter `esphome/` ergänzt.

## Projektstatus

Die Sirenensteuerung mit ESP32-C3 und Home Assistant wurde bereits in Betrieb genommen. Die öffentliche Dokumentation wird schrittweise vervollständigt.

Noch zu ergänzen:

- [ ] Bereinigte ESPHome-YAML-Konfiguration
- [ ] Vollständiger Schaltplan
- [ ] Fotos des Aufbaus
- [ ] Home-Assistant-/Alarmo-Automation
- [ ] Stückliste mit konkreten Bauteilen

## English

This repository documents a working ESP32-C3 siren setup integrated with Home Assistant, ESPHome and Alarmo. The 12 V siren and strobe are switched through an external MOSFET stage. The exact wiring diagram and sanitized configuration will be added after verification.

## Lizenz

Noch nicht festgelegt.
