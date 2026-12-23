After connection Sako sunon iverter to server by USB
run to configure connection
~~~
echo 'SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0665", ATTRS{idProduct}=="5161", SYMLINK+="hidraw-inverter", MODE="0666"' | sudo tee /etc/udev/rules.d/99-sako-inverter.rules

sudo udevadm control --reload-rules
sudo udevadm trigger

ls -l /dev/hidraw-inverter
~~~

result should be simmilar to 
~~~
lrwxrwxrwx 1 root root 7 Dec 18 16:26 /dev/hidraw-inverter -> hidraw0
~~~

next to test that it communicate with inverter run (may need to run twice for pulling image reason)
~~~
microk8s kubectl run mppsolar-test --rm -it --restart=Never \
  --image=jblance/mppsolar:latest \
  --overrides='{
    "spec": {
      "containers": [{
        "name": "mppsolar-test",
        "image": "jblance/mppsolar:latest",
        "command": ["mpp-solar", "-p", "/dev/hidraw-inverter", "-P", "PI30", "-c", "QPIGS"],
        "securityContext": {"privileged": true},
        "volumeMounts": [{"name": "dev", "mountPath": "/dev/hidraw-inverter"}]
      }],
      "volumes": [{"name": "dev", "hostPath": {"path": "/dev/hidraw-inverter"}}]
    }
  }'
~~~
result should be something like 

`That Unable to use a TTY message is completely harmless; it just happened because we passed the -it (interactive terminal) flag to kubectl run without specifying "tty": true inside the JSON override. In your permanent background Deployment, TTY isn't used anyway.`
~~~
error: Unable to use a TTY - container mppsolar-test did not allocate one
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
Command: QPIGS - General Status Parameters inquiry
--------------------------------------------------------------------------------
Parameter                                   Value          Unit
ac_input_voltage                            0.0            V     {'icon': 'mdi:lightning'}
ac_input_frequency                          0.0            Hz
ac_output_voltage                           229.9          V
ac_output_frequency                         50.0           Hz
ac_output_apparent_power                    437            VA
ac_output_active_power                      372            W
ac_output_load                              10             %
bus_voltage                                 365            V
battery_voltage                             26.2           V
battery_charging_current                    0              A
battery_capacity                            95             %
inverter_heat_sink_temperature              1              °C
pv_input_current_for_battery                0.0            A
pv_input_voltage                            0.0            V
battery_voltage_from_scc                    0.0            V
battery_discharge_current                   17             A
is_sbu_priority_version_added               0              bool
is_configuration_changed                    0              bool
is_scc_firmware_updated                     0              bool
is_load_on                                  1              bool
is_battery_voltage_to_steady_while_charging 0              bool
is_charging_on                              0              bool
is_scc_charging_on                          0              bool
is_ac_charging_on                           0              bool
rsv1                                        0              A
rsv2                                        0              A
pv_input_power                              0              W
is_charging_to_float                        0              bool
is_switched_on                              1              bool
is_reserved                                 1              bool
unknown_value_in_response_22                b'0'
unknown_value_in_response_23                b'01'
unknown_value_in_response_24                b'0000'
--------------------------------------------------------------------------------


pod "mppsolar-test" deleted from default namespace

~~~

make sure mosquito is depployed
~~~
kubectl apply -f kube\home-assistant\mosquitto
~~~

next deploy sako-inverter folder
~~~
kubectl apply -f kube\home-assistant\sako-inverter
~~~

Add commands into Home asistant configuration

~~~

mqtt:
  select:
    - name: "Sako Charger Source Priority"
      unique_id: sako_charger_source_priority_select
      command_topic: "sako-inverter/Sako_Inverter_Settings/cmd"
      state_topic: "homeassistant/sensor/mpp_sako_settings_charger_source_priority/state"
      options:
        - "Solar first"
        - "Solar + Utility"
        - "Only solar charging permitted"
      command_template: >
        {% if value == 'Solar first' %}
          PCP01
        {% elif value == 'Solar + Utility' %}
          PCP02
        {% elif value == 'Only solar charging permitted' %}
          PCP03
        {% endif %}
      device:
        identifiers:
          - "Sako_Inverter_Settings"
        name: "Sako_Inverter_Settings"
        model: "Sako_Inverter_Settings"
        manufacturer: "MPP-Solar"

    - name: "Sako Output Source Priority"
      unique_id: sako_output_source_priority_select
      command_topic: "sako-inverter/Sako_Inverter_Settings/cmd"
      state_topic: "homeassistant/sensor/mpp_sako_settings_output_source_priority/state"
      options:
        - "Solar Utility Battery"
        - "Solar Battery Utility"
      command_template: >
        {% if value == 'Solar Utility Battery' %}
          POP01
        {% elif value == 'Solar Battery Utility' %}
          POP02
        {% endif %}
      device:
        identifiers:
          - "Sako_Inverter_Settings"
        name: "Sako_Inverter_Settings"
        model: "Sako_Inverter_Settings"
        manufacturer: "MPP-Solar"

~~~