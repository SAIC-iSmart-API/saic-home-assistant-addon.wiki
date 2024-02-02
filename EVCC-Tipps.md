Auf den Folgenden Seiten findet ihr Tipps zum Umgang mit EVCC. Dabei handelt es sich natürlich nur um den Weg den ich nutze um mein Fahrzeug automatisiert zu laden. Es handelt sich dabei keineswegs um den Königsweg :)

Die folgenden Hinweise beziehen sich auf das Python-Gateway da ich dieses ausschließlich nutze. Für die Java-Variante kann es bis auf wenige Änderungen übernommen werden! Dafür gebe ich aber selbst keinen Support mehr.

***

# Fahrzeug-Konfiguration:
Dank @Atoro gibt es ein fertiges Layout mit dem Namen [MG2MQTT](https://docs.evcc.io/docs/devices/vehicles/#mg2mqtt) das sehr gut funktioniert. Dabei werden folgende Einstellungen benötigt:
```
vehicles:
  - name: my_car
    type: template
    template: mg2mqtt
    title: # Wird in der Benutzeroberfläche angezeigt (optional)
    user: # Benutzerkonto (bspw. E-Mail Adresse, User Id, etc.)
    vin: W... # Erforderlich, wenn mehrere Fahrzeuge des Herstellers vorhanden sind
    capacity: 50 # Akkukapazität in kWh (optional)
    timeout: 1h # optional 
```
Der `user` ist daher entweder die komplette E-Mail Adresse oder die Handynummer ohne 0 und ohne 49 davor. Den Timeout habe ich persönlich weggelassen. Dieser sorgt dafür das die Werte des Gateways nach ablaufen dieser Zeitspanne ignoriert werden. Die `VIN` sollte immer angegeben werden, auch wenn diese optional ist.

***

# Loadpoints:
Unter Loadpoints sollte folgendes hinzugefügt werden:
```
  soc:
    poll: 
      mode: connected
      interval: 1m
    estimate: true
```
Durch diese Einstellung wird das Gateway jede Minute abgefragt. Das wird von EVCC standardmäßig nur beim Laden durchgeführt.
Dadurch kann auch die Vorklimatisierung erkannt werden. EVCC aktiviert dann die Wallbox um die Klimatisierung mit Netzstrom durchzuführen.

Das Template beinhaltet einen wakeup Befehl der bei Python nicht funktioniert, daher werden nur die Daten abgerufen und das Fahrzeug nicht geweckt. Es kann daher irgendwann zu Fehlermeldungen kommen (outdated), aber damit kann und sollte man leben (siehe unten).

Wenn man Fahrzeuge verschiedener Hersteller laden muss kann dies natürlich hinderlich sein wenn alle 60s Daten abgerufen werden. In dem Fall muss man sich vielleicht was anderes überlegen. 

***
# Fahrzeug wecken
Das Gateway muss natürlich irgendwann das Radio im Auto aufwecken damit aktuelle Daten abgerufen werden können (SoC etc.). Ein Ladebeginn mit der Wallbox reicht dazu nicht aus! Es kann ohne aufwecken zwar geladen werden, aber es wird kein Ladestand abgerufen (die automatische Erkennung funktioniert nur beim Motorstart). Dazu wurde die Funktion [Charging Stations](https://github.com/SAIC-iSmart-API/saic-home-assistant-addon/blob/main/saic-python-mqtt-gateway/DOCS.md#charging-station-configuration) entwickelt. Mit dieser soll es ermöglicht werden das Gateway von einer Wallbox wecken zu lassen. Anfangs war die Funktion nur für OpenWB gedacht, kann aber jetzt auch mit anderen Boxen umgesetzt werden:
```
| JSON key              | Description                                                                                       |
|-----------------------|---------------------------------------------------------------------------------------------------|
| chargeStateTopic      | topic indicating the charge state - **required**                                                  |
| chargingValue         | payload that indicates the charging - **required**                                                |
| socTopic              | topic where the gateway publishes the SoC for the charging station - optional                     |
| chargerConnectedTopic | topic indicating that the vehicle is connected to the charging station - optional                 |
| chargerConnectedValue | payload that indicates that the charger is connected - optional                                   |
| vin                   | vehicle identification number to map the charging station information to a vehicle - **required** |
```

Obwohl ich eine Easee Wallbox einsetze nutze ich einfach die MQTT-Einstellungen von OpenWB, allerdings kann man sich auch eigene Topics ausdenken:
```
[
    {
        "chargeStateTopic": "openWB/lp/1/boolChargeStat", 
        "chargingValue": "true",
        "chargerConnectedTopic": "openWB/lp/1/boolPlugStat", 
        "chargerConnectedValue": "true",
        "vin": "XXX"
    }
]
```
Was nun getan werden muss ist einmal das setzen des chargerConnectedTopic auf true wenn das Fahrzeug eingesteckt wurde sowie der Status der Wallbox in die Topic chargeStateTopic geschrieben werden. Da beides von evcc bereitgestellt wird nutze ich NodeRed um den Status zu übertragen:

![Screenshot 2024-02-02 22 36 31](https://github.com/SAIC-iSmart-API/saic-home-assistant-addon/assets/59800400/91a6337a-2310-474c-9a22-79e48dd77c7b)

Man könnte zwar auch einfach in der oben gezeigten Konfigurationsdatei die MQTT-Topics von EVCC eintragen, allerdings werden diese alle 10s neu geschrieben. Dadurch wird auch alle 10s das Gateway angesprochen. Mit dem Baustein State_Changed erfolgt das nur wenn der Eingangswert nicht dem Ausgangswert entspricht. 
Dazu muss man dann aber auch noch die beiden Topics von EVCC in Home Assistant einbinden:

```
    - name: evcc_loadpoint_connected
      unique_id: uniqueid__evcc_loadpoint_connected
      icon: mdi:ev-station
      state_topic: "evcc/loadpoints/1/connected"
      payload_on: "true"
      payload_off: "false"
      #device_class: problem
      availability_topic: "evcc/status"

    - name: evcc_loadpoint_charging
      unique_id: uniqueid__evcc_loadpoint_charging
      icon: mdi:ev-station
      state_topic: "evcc/loadpoints/1/charging"
      payload_on: "true"
      payload_off: "false"
      #device_class: problem
      availability_topic: "evcc/status"
```

Besonders der letzte Teil ist zugegebenermaßen etwas Umständlich... Aber wie gesagt funktioniert er bisher tadellos. Sicherlich kann man das Ganze noch etwas optimieren, aber getreu dem Motto _never change a running system_ bleibt das bei mir erstmal so.

