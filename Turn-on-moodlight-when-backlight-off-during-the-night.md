## Turn on moodlight when backlight off (and vice-versa)

This is useful in dark situations, when you don't want to have the screen on all the time, but have the mood light on at this times.
The night mode activates when sun goes down, and the day mode activates when the sun comes up. During the day mood light doesn't light, screen is on all the time but dimmed.

Tested on Lanbon L8 and firmware 0.4.0.

Put your `light.plate_my_room_moodlight` to a Lovelace card entity row and select a nice color for moodlight. Add your automations:

```yaml
- alias: lanbon-moodlight-on
  trigger:
    - platform: state
      entity_id: light.hasp_lvgl_plate_my_room_backlight
      from: 'on'
      to: 'off'
  action:
    - service: light.turn_on
      target:
        entity_id: light.hasp_lvgl_plate_my_room_moodlight

- alias: lanbon-moodlight-off
  trigger:
    - platform: state
      entity_id: light.hasp_lvgl_plate_my_room_backlight
      from: 'off'
      to: 'on'
  action:
    - service: light.turn_off
      target:
        entity_id: light.hasp_lvgl_plate_my_room_moodlight

- alias: "lanbon-night"
  trigger:
    platform: numeric_state
    entity_id: sun.sun
    value_template: "{{ state_attr('sun.sun', 'elevation') }}"
    below: -1
  action:
    - service: mqtt.publish
      data:
        topic: hasp/plate35/config/gui
        payload: "{'idle2':120}"

- alias: "lanbon-day"
  trigger:
    platform: numeric_state
    entity_id: sun.sun
    value_template: "{{ state_attr('sun.sun', 'elevation') }}"
    above: 1
  action:
    - service: mqtt.publish
      data:
        topic: hasp/plate35/config/gui
        payload: "{'idle2':0}"

```