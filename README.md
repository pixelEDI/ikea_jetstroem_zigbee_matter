# IKEA JETSTRÖM mit Zigbee2MQTT und BILRESA steuern

Kurzanleitung zur Einbindung der **IKEA JETSTRÖM LED-Deckenleuchte** in Home Assistant und zur Steuerung mit dem **IKEA BILRESA Scrollrad über Matter**.

## 1. Hardware & Links

- [IKEA JETSTRÖM 100 × 40 cm](https://www.ikea.com/at/de/p/jetstroem-led-deckenlichtpaneel-smart-dimmbar-weissspektrum-30536062/) (L2208)
- [IKEA BILRESA mit Scrollrad](https://www.ikea.com/at/de/p/bilresa-fernbedienung-weiss-smart-scrollrad-70604172/) (E2490)
- [Zigbee2MQTT Gerätebeschreibung JETSTRÖM](https://www.zigbee2mqtt.io/devices/L2208.html)
- [IKEA BILRESA Integration](https://github.com/Vituhlos/ha-ikea-bilresa)

## 2. JETSTRÖM in Zigbee2MQTT einbinden

1. Zigbee2MQTT öffnen.
2. **Kopplung erlauben** aktivieren.
3. Abdeckung der JETSTRÖM entfernen.
4. Am LED-Treiber die kleine **Reset-Taste** drücken.
5. Die Leuchte wird in Zigbee2MQTT erkannt.
6. Gerätenamen vergeben, z. B. `Jetstroem-1`.

Anschließend lassen sich Helligkeit, Farbtemperatur und Ein/Aus direkt über Home Assistant steuern.

## 3. IKEA BILRESA einrichten

Die BILRESA mit Scrollrad ist bei mir bereits über **Matter over Thread** in Home Assistant eingebunden.

Problem: Die normale Matter-Integration liefert Drehbewegungen teilweise verzögert und als zusammengefasste Ereignisse. Dadurch funktioniert das Dimmen nicht besonders flüssig.

**Lösung:** Die Community-Integration `ha-ikea-bilresa`.

### Installation über HACS

1. HACS öffnen.
2. Über das Menü **Benutzerdefinierte Repositorys** auswählen.
3. Folgendes Repository als Integration hinzufügen:

```text
https://github.com/Vituhlos/ha-ikea-bilresa
```

4. **IKEA BILRESA** installieren.
5. Home Assistant neu starten.
6. Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** IKEA BILRESA auswählen.

Voraussetzung: Home Assistant 2026.8 oder neuer sowie eine funktionierende Matter-Einbindung der BILRESA.

## 4. BILRESA zum Dimmen konfigurieren

Die Integration ermöglicht die direkte Zuordnung von Lampen über ihre eigene Konfigurationsoberfläche.

1. IKEA BILRESA Integration öffnen.
2. **Steuerungszuordnung (Control Binding)** hinzufügen.
3. BILRESA Scrollrad und gewünschten Kanal auswählen.
4. Als Ziel die **JETSTRÖM Leuchte** auswählen.
5. Helligkeitsänderung pro Rastschritt festlegen.
6. Übergangszeit (Transition) für weiches Dimmen konfigurieren.
7. Optional Tastendruck für Ein/Aus hinterlegen.

**Fertig!** Das Scrollrad steuert jetzt die JETSTRÖM direkt über Home Assistant, ohne eigene YAML-Automation oder Node-RED.

Die BILRESA unterstützt drei Kanäle, über die sich unterschiedliche Geräte steuern lassen.

## 5. Optional: JETSTRÖM direkt über MQTT steuern

MQTT-Topic:

```text
zigbee2mqtt/Jetstroem-1/set
```

Beispiel zum Einschalten mit Helligkeit und Übergang:

```json
{
  "state": "ON",
  "brightness": 150,
  "transition": 2
}
```

- `brightness`: 0 bis 254
- `transition`: Übergangszeit in Sekunden
- `state`: ON oder OFF

Hinweis: `transition` wird als Steuerbefehl gesendet und erscheint nicht unbedingt in den zurückgemeldeten Statusdaten.

## Ergebnis

- JETSTRÖM kommuniziert über **Zigbee2MQTT**.
- BILRESA kommuniziert über **Matter over Thread**.
- Die HACS-Integration verbindet beide über Home Assistant.
- Dimmen funktioniert direkt über das Scrollrad mit konfigurierbaren Helligkeitsschritten.

Weitere Projekte findest du auf [pixeledi.eu](https://pixeledi.eu).

