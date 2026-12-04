# Verkabelung – ESP32-C3 Sirene

## Bekannte Anschlüsse aus der ESPHome-Konfiguration

| Anschluss | Funktion |
|---|---|
| ESP32-C3 GPIO4 | Steuersignal des Sirenenschalters |
| ESP32-C3 GND | Gemeinsame Masse (bei nicht galvanisch getrennter Treiberstufe) |
| 12 V DC | Versorgung der Sirene/Blitzleuchte und des DC/DC-Wandlers |

Die Originalkonfiguration schaltet einen Ausgang namens `Sirene` über GPIO4. Sie belegt **nicht**, ob Sirene und Blitzleuchte elektrisch parallel an diesem Ausgang hängen oder über getrennte Treiber geschaltet werden. Die folgende Beschreibung ist daher ein allgemeines Anschlusskonzept und kein bestätigter Ist-Schaltplan.

## Grundprinzip: gemeinsames Schalten einer 12-V-Lastgruppe

Wenn Sirene und Blitzleuchte gemeinsam ein- und ausgeschaltet werden sollen, kann eine ausreichend dimensionierte, für 3,3-V-Gate-Ansteuerung geeignete MOSFET-Treiberstufe als Low-Side-Schalter verwendet werden.

```text
             +12 V DC
                |
          +-----+------------------+
          |                        |
       Sicherung                DC/DC 12 V -> 5 V
          |                        |
     +----+----+                 ESP32-C3
     |         |                    |
  Sirene    Blitzleuchte            |
     |         |                    |
     +----+----+                    |
          |                         |
       MOSFET Drain                 |
       MOSFET Source ---------------+---- GND
          |
         GND

ESP32-C3 GPIO4 ---- Gate (über geeignete Gate-Beschaltung)
ESP32-C3 GND  ----- gemeinsame Masse
```

**Wichtig:** Das ist nur ein Funktionsschema. Die tatsächliche Verdrahtung muss anhand der Typenschilder und Datenblätter der verwendeten Sirene, Blitzleuchte und Treiberstufe festgelegt werden.

## Sicherheits- und Dimensionierungshinweise

- GPIO4 darf die 12-V-Verbraucher niemals direkt versorgen.
- MOSFET oder Relais müssen für die Lastspannung und den tatsächlichen Betriebs- und Einschaltstrom ausgelegt sein.
- Bei MOSFET-Betrieb einen für 3,3-V-Gate-Ansteuerung geeigneten Typ verwenden; Gate-Pulldown vorsehen.
- Eine passend dimensionierte Sicherung in die 12-V-Zuleitung einsetzen.
- Bei induktiven Lasten ist eine geeignete Freilaufbeschaltung erforderlich. Bei elektronischen Blitzleuchten die Herstellerangaben beachten.
- Den DC/DC-Wandler passend zur Stromaufnahme des ESP32 dimensionieren.
- Bei gemeinsamer Masse auf korrekte Leitungsquerschnitte und Spannungsabfälle achten.
- Netzspannung und Kleinspannung nicht ungeschützt gemeinsam verdrahten.

## Noch zu verifizieren

Vor einer endgültigen, bauteilgenauen Zeichnung werden benötigt:
- Hersteller/Modell und Stromaufnahme der 12-V-Sirene
- Hersteller/Modell und Stromaufnahme der Blitzleuchte
- Typ und Anschlussbelegung der verwendeten MOSFET- oder Relaisplatine
- Tatsächlicher Aufbau der Stromversorgung
