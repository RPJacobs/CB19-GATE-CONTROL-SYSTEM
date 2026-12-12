# CB19-hekbediening met ESP32 en Tasmota

[English · Full reference](README.md) · **Nederlands · Snelstart**

Met [gate.be](gate.be) bedien je een TMT CB19 lokaal via Home Assistant (HTTP) of Homebridge (MQTT). De ESP32 leest de positie via de seriële verbinding. Het dashboard toont alle 19 instellingen en ondersteunt Nederlands, Engels en Duits. De TMT CHOW-cloud is optioneel.

## Installatie op de ESP32

Gebruik dezelfde release voor de ESP-app en de Home Assistant-integratie (v1.1.0 of hoger). De driver is getest met Tasmota32 14.4.1 en een CB19 die bij **READ DEVINFO** de identificatie `P190,PS17062E,V0.3` geeft.

1. Controleer of Tasmota32 Berry, bestandssysteem, webserver en MQTT ondersteunt. Controleer de seriële aansluiting en spanningsniveaus van je eigen bord. De driver gebruikt GPIO17 voor RX en GPIO16 voor TX, op 9600 baud, 8N1.
2. [Download CB19-Gate.tapp](https://github.com/deWethouder/CB19-GATE-CONTROL-SYSTEM/releases/latest/download/CB19-Gate.tapp). Upload het bestand zonder uitpakken via **Tools → Manage File system** naar de hoofdmap. Gebruik één actieve CB19-app. Lees bij een bestaande installatie eerst [upgraden en terugzetten](README.md#upgrade-or-roll-back).
3. Herstart de ESP terwijl het hek stilstaat en je er zicht op hebt. Open **Hekoverzicht** of `/hek`. Controleer de positie en **READ DEVINFO**. Je browser onthoudt de taalkeuze.

**Let op bij inleren.** De cyclus beweegt de hekvleugels. Blijf bij het hek en controleer vooraf of de volledige bewegingsruimte vrij is.

![Hekoverzicht met beide vleugels gesloten](https://github.com/user-attachments/assets/a86f3b26-dbe5-4024-803b-12b7cf3dac7e)

## Home Assistant via HACS

1. Voeg `https://github.com/deWethouder/CB19-GATE-CONTROL-SYSTEM` in HACS toe als aangepaste repository van het type **Integratie**. Download **CB19 Gate** en herstart Home Assistant. Handmatig installeren kan door `custom_components/cb19_gate` naar dezelfde map in je HA-configuratie te kopiëren.
2. Open **Instellingen → Apparaten en diensten**. Bevestig elk gevonden hek en geef het een naam. Vul zo nodig de Tasmota-inloggegevens in. Werkt automatische ontdekking niet, bijvoorbeeld tussen VLAN’s, kies dan **Integratie toevoegen → CB19 Gate** en voer het IP-adres of de hostnaam in.
3. Je krijgt per apparaat twee bedieningen en een keuzelijst voor de acht F9-vertragingen of uit. **Sluiten stuurt bij beide bedieningen het commando om het hele hek te sluiten.**
4. Voeg `/cb19-gate-card/cb19-gate-card.js` één keer als JavaScript-module toe aan de dashboardbronnen. Vervang bij een overstap de oude bron-URL. Gebruik per hek een handmatige kaart met de entiteits-ID van beide vleugels.

```yaml
type: custom:cb19-gate-card
entity: cover.driveway_both_gates
```

## Homebridge en Apple Woning

Stel de MQTT-broker in Tasmota in. Laat **retain uit** voor bewegingsopdrachten om herhaling na opnieuw verbinden te voorkomen. Maak vóór wijzigingen een back-up van de Homebridge-configuratie. Volg de [Homebridge-handleiding met configuratievoorbeelden](README.md#mqtt-and-homebridge).

## Engelstalige naslag

- [Webbediening en controllerinstellingen](README.md#esp-web-controls)
- [Losse driver installeren](README.md#standalone-driver-installation)
- [Hardwarehandleidingen](README.md#hardware-manuals)
- [Foto’s en seriële communicatie](README.md#hardware-and-protocol-notes)
