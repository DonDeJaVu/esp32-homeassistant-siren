# Verkabelung – ESP32-C3 mit 12-V-Kombisirene

## Bekannte Projektdaten

- Controller: ESP32-C3
- ESPHome-Schaltausgang: GPIO4
- Alarmgeber: 12-V-Sirene mit integriertem Blitzlicht
- Home Assistant / Alarmo steuert den ESPHome-Schalter
- Vorhandenes Netzteil laut Projektangabe: 12 V DC, 1 A oder 1,5 A

Da Sirene und Blitzlicht in einem Gerät integriert sind, wird zunächst ein gemeinsamer 12-V-Alarmgeber betrachtet. Ein separater Blitzlicht-Ausgang ist nicht dokumentiert.

## Netzteil – wichtige Einordnung

Ein 12-V-Netzteil mit 1 A kann rechnerisch maximal 12 W liefern; ein 12-V-Netzteil mit 1,5 A maximal 18 W. Das ist die mögliche Ausgangsleistung des Netzteils, nicht die bestätigte Leistungsaufnahme der Sirene.

Ob das Netzteil ausreicht, lässt sich erst anhand der Stromaufnahme der Kombisirene feststellen. Falls dasselbe Netzteil zusätzlich den ESP32 über einen DC/DC-Wandler versorgt, muss dessen Leistungsbedarf ebenfalls berücksichtigt werden. Netzteil nicht dauerhaft an seiner Belastungsgrenze betreiben; die Herstellerangaben und Reserven beachten.

## Funktionsprinzip

GPIO4 steuert ausschließlich den Eingang einer geeigneten Treiberstufe. Der ESP32-GPIO darf den 12-V-Alarmgeber nicht direkt versorgen.

```text
                    +12 V DC
                       |
                    Sicherung
                       |
              +--------+---------+
              |                  |
       12-V-Kombisirene       DC/DC-Wandler
       (Sirene + Blitz)       12 V -> 5 V
              |                  |
              |               ESP32-C3
              |                  |
       Last-Schaltstufe          GPIO4
       (MOSFET/Relais) -------- Steuer-Eingang
              |
             GND

12-V-Netzteil Minus -------- GND der Treiberstufe
ESP32-GND ------------------ GND der Treiberstufe*
```

* Bei einer nicht galvanisch getrennten Treiberstufe ist eine gemeinsame Masse erforderlich. Bei galvanisch getrennten Modulen die Herstellerverdrahtung beachten.

Das Schema ist ein Funktionsprinzip, kein bauteilgenauer Anschlussplan. Ob eine Low-Side-MOSFET-Schaltung oder ein Relais geeignet ist, hängt von der internen Elektronik und der Anschlussart der konkreten Kombisirene ab.

## Sicherheit und Dimensionierung

- GPIO4 niemals direkt mit der 12-V-Versorgung oder dem Laststrom der Sirene verbinden.
- Treiberstufe passend zur Versorgungsspannung sowie zum Betriebs- und Einschaltstrom des Alarmgebers auswählen.
- Bei MOSFET-Betrieb einen bei 3,3 V Gate-Spannung spezifizierten Logic-Level-MOSFET verwenden und eine geeignete Gate-Beschaltung vorsehen.
- 12-V-Zuleitung passend absichern.
- Polarität und Anschlussbelegung der Kombisirene anhand des Herstellerdatenblatts prüfen.
- Bei elektronischen Sirenen/Blitzleuchten keine Schutzbeschaltung pauschal ergänzen; Herstellerangaben und Schaltungstopologie beachten.
- DC/DC-Wandler für den ESP32 ausreichend dimensionieren.
- Leitungsquerschnitte passend zum Strom und zur Leitungslänge wählen.

## Für den endgültigen Schaltplan fehlt noch

1. Hersteller/Modell oder Foto vom Typenschild der 12-V-Kombisirene
2. Stromaufnahme in Ampere (A) oder Leistung in Watt (W)
3. Anschlussart der Kombisirene (z. B. zwei Versorgungsleitungen oder zusätzliche Steuerleitungen)
4. Verwendete MOSFET-/Relaisplatine bzw. deren genaue Bezeichnung
5. Ob das 12-V-Netzteil nur die Sirene oder auch den ESP32 über einen DC/DC-Wandler versorgt

Erst mit diesen Angaben lässt sich ein belastbarer, bauteilgenauer Schaltplan erstellen.
