Create some sensors in the home assistant configuration:

```
mqtt:
  sensor:
    - name: mg5_soc 
      unique_id: uniqueid__mg5_soc
      state_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/drivetrain/soc"
      value_template: "{{ value }}"
      unit_of_measurement: "%"
      
    - name: mg5_mileage 
      unique_id: uniqueid__mg5_mileage
      state_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/drivetrain/mileage"
      value_template: "{{ value }}"
      unit_of_measurement: "km"

  switch:      
    - unique_id: uniqueid__mg5_doors_locked
      name: "MG5 Doors Locked"
      state_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/doors/locked"
      command_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/doors/locked/set"
      payload_on: "True"
      payload_off: "False"
      optimistic: false
      qos: 0

  binary_sensor:
    - name: mg5_running
      unique_id: uniqueid__mg5_running
      state_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/drivetrain/running"
      payload_on: "true"
      payload_off: "false"

    - name: mg5_charging
      unique_id: uniqueid__mg5_charging
      state_topic: "saic/xxxxxx@gmail.com/vehicles/LSJExxxxxxxxxxx/drivetrain/charging"
      payload_on: "true"
      payload_off: "false"
```

Found more Topics on this page: [MQTT Topic Hierarchy](https://github.com/orgs/SAIC-iSmart-API/discussions/6)