## Return to home page after some idle time

Apart from the idle times controlling backlight levels, one may want to return to page 1 after a while. 

```yaml
- alias: plate-back-to-page-1
  trigger:
    - platform: template
      value_template: "{{ state_attr('hasp_lvgl.plate_my_room','idle') != 'off' }}"
      for: "00:05:00"
  condition:
    - condition: template
      value_template: "{{ state_attr('hasp_lvgl.plate_my_room','status') == 'available' and states('hasp_lvgl.plate_my_room') != '1' }}"
  action:
    - service: hasp_lvgl.change_page
      target:
        entity_id: hasp_lvgl.plate_my_room
      data:
        page: 1

```