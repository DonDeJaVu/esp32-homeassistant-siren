# Verkabelung – ESP32-C3 mit 12-V-Kombisirene

## Bekannte Projektdaten

- Controller: ESP32-C3
- ESPHome-Schaltausgang: GPIO4
- Alarmgeber: 12-V-Sirene mit integriertem Blitzlicht
- Home Assistant / Alarmo steuert den ESPHome-Schalter
- Netzteil: 12 V DC, je nach verwendetem Netzteil 1 A oder 1,5 A
- Ein Step-Down-Wandler versorgt den ESP32 aus derselben 12-V-Versorgung

Sirene und Blitzlicht sind in einem Gerät integriert. Daher wird ein gemeinsamer 12-V-Alarmgeber mit einem Schaltausgang dokumentiert.

## Stromversorgung

Das 12-V-Netzteil versorgt zwei parallele Zweige:

1. Die 12-V-Kombisirene über eine geeignete Last-Treiberstufe.
2. Den Step-Down-Wandler, der die Versorgungsspannung für den ESP32 bereitstellt.

Ein 12-V-/1-A-Netzteil kann rechnerisch maximal 12 W liefern; ein 12-V-/1,5-A-Netzteil maximal 18 W. Diese Werte sind die gesamte mögliche Ausgangsleistung des Netzteils. Die Stromaufnahme der Sirene und des ESP32-Zweigs müssen zusammen innerhalb der zulässigen Netzteilleistung bleiben. Auch Einschalt- bzw. Anlaufströme und eine ausreichende Reserve sind zu berücksichtigen. Ob das vorhandene Netzteil ausreicht, ist ohne Messung oder Datenblatt der Sirene nicht sicher feststellbar.

## Funktionsschema

Das folgende Schema zeigt das bekannte Versorgungskonzept. Die konkrete Schaltstufe und deren Anschlussart müssen anhand der tatsächlich verbauten Platine geprüft werden.

```text
                       12-V-Netzteil
                       +12 V / GND
                            |
                 +----------+-----------+
                 |                      |
                 |                      |
          12-V-Kombisirene        Step-Down-Wandler
          (+)          (-)         IN+       IN-
           |            |           |         |
          +12 V      Last-Ausgang  +12 V     GND
                        |            |
                 MOSFET/Relais       |  OUT+ / OUT-
                        |            |      |
                       GND        ESP32-C3 5 V/GND
                                    |
                                  GPIO4
                                    |
                           Steuereingang der
                             Last-Treiberstufe
```

Bei einer nicht galvanisch getrennten MOSFET-Treiberstufe müssen ESP32-GND, Step-Down-GND und 12-V-Netzteil-Minus entsprechend dem Schaltungsaufbau gemeinsam verbunden sein. Bei galvanisch getrennten Modulen gelten deren Anschlussvorgaben.

**Wichtig:** Das ist ein Funktionsschema, kein bauteilgenauer Anschlussplan. Es darf nicht ungeprüft als Verdrahtungsanweisung verwendet werden. Insbesondere muss geklärt werden, ob die vorhandene Treiberplatine die Plus- oder die Minusleitung schaltet und ob sie für den Laststrom der Sirene geeignet ist.

## Sicherheit und Dimensionierung

- GPIO4 niemals direkt mit 12 V oder dem Laststrom der Sirene verbinden.
- Treiberstufe passend zur Spannung sowie zum Betriebs- und Einschaltstrom des Alarmgebers auswählen.
- Bei MOSFET-Betrieb einen bei 3,3 V Gate-Spannung spezifizierten Logic-Level-MOSFET und eine geeignete Gate-Beschaltung verwenden.
- 12-V-Zuleitung passend absichern.
- Polarität und Anschlussbelegung der Kombisirene anhand des Herstellerdatenblatts prüfen.
- Bei elektronischen Sirenen/Blitzleuchten keine Schutzbeschaltung pauschal ergänzen; Herstellerangaben und Schaltungstopologie beachten.
- Step-Down-Eingang muss 12 V vertragen; Ausgangsspannung muss zur Versorgung des ESP32-Boards passen. Vor dem Anschließen des ESP32 die Ausgangsspannung messen.
- Netzteil nicht dauerhaft an seiner Belastungsgrenze betreiben.
- Leitungsquerschnitte passend zu Strom und Leitungslänge wählen.

## Für den endgültigen Schaltplan fehlt noch

1. Hersteller/Modell oder Foto vom Typenschild der 12-V-Kombisirene
2. Stromaufnahme der Sirene in Ampere (A) oder Leistung in Watt (W)
3. Foto/Typ der verwendeten MOSFET- oder Relaisplatine und ihrer Anschlüsse
4. Typ des Step-Down-Moduls und eingestellte Ausgangsspannung

Erst mit diesen Angaben lässt sich ein belastbarer, bauteilgenauer Anschlussplan erstellen.
