## For maintenance

### Notifies you when the battery level is low

The following automation will notify you when the battery level of leafee mag is below 30%.
You can know when to replace the battery of it.

```yaml
- id: sensor_battery_check
  alias: "Check Battery Level of Sensors"
  trigger:
  - at: '10:00:00'
    platform: time
  condition:
    condition: or
    conditions:
    # leafee mag - Door of Dining
    - condition: template
      value_template: "{{ (state_attr('binary_sensor.dining_door', 'battery_level') | int) < 30 }}"
    # leafee mag - Window of Dining
    - condition: template
      value_template: "{{ (state_attr('binary_sensor.dining_window', 'battery_level') | int) < 30 }}"
  action:
  - alias: 'Show a notification'
    service: persistent_notification.create
    data_template:
      title: "Sensor battery is LOW"
      message: >-
        {% if (state_attr('binary_sensor.dining_door', 'battery_level') | int) < 30 %}
        leafee mag - Door of Dining {% endif %}
        {% if (state_attr('binary_sensor.dining_window', 'battery_level') | int) < 30 %}
        leafee mag - Window of Dining {% endif %}
```