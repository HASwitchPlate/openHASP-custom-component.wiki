## Return to page 1 after some idle time

Apart from the idle times controlling backlight levels, one may want to return to home page after a while. 

```yaml
- alias: lanbon-back-to-page-1
  trigger:
    - platform: template
      value_template: "{{ state_attr('hasp_lvgl.plate_my_room','idle') }}"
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