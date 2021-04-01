### Generic thermostat control
![picture](https://user-images.githubusercontent.com/1550668/112160012-09536300-8bea-11eb-867d-53c64894c324.png)
<br>Arc can be dragged by the handle, precise set possible from the buttons. Note that the `min`, `max` and `val` values of the arc are multiplied and divided by 10 when set and read, because [LVGL only suppports integers](https://github.com/fvanroie/hasp-lvgl/issues/81) for object values. By multiplying and dividing by 10, it becomes possible to set decimal values for climate temperature.

The objects self-populate with the supported attributes of the climate in Home Assistant:
- the arc min and max get the min and max temperatures 
- the dropdown gets the available heating modes, and changes accordingly during operation
- the plus and minus buttons increase and decrease the temperature by the temperature step defined by the climate

relevant **hasp-lvgl config:** (screen size 240x320) 
```text
{"page":2,"comment":"---------- Page 2 ----------"}
{"obj":"arc","id":3,"x":20,"y":75,"w":200,"h":200,"min":180,"max":250,"border_side":0,"type":0,"rotation":0,"start_angle":135,"end_angle":45,"start_angle1":135,"end_angle1":45,"value_font":28,"value_color":"#2C3E50","adjustable":"true"}
{"obj":"dropdown","id":4,"x":75,"y":235,"w":90,"h":30,"options":""}
{"obj":"btn","id":5,"x":68,"y":162,"w":25,"h":25,"toggle":false,"text":"-","text_font":28,"align":1}
{"obj":"btn","id":6,"x":147,"y":162,"w":25,"h":25,"toggle":false,"text":"+","text_font":28,"align":1}
{"obj":"label","id":7,"x":60,"y":120,"w":120,"h":30,"text":"Status","align":1,"padh":50}
```
relevant **hasp-lvgl-custom-component config:**
```yaml
      - obj: "p2b3" # the arc with the value in the middle
        properties:
          "val": "{{ state_attr('climate.thermostat_1','temperature') * 10 | int }}"
          "value_str": "{{ state_attr('climate.thermostat_1','temperature') }}"
          "min": "{{ state_attr('climate.thermostat_1','min_temp') * 10 | int }}"
          "max": "{{ state_attr('climate.thermostat_1','max_temp') * 10 | int }}"
        event:
          "up":
            service: climate.set_temperature
            data:
              entity_id: climate.thermostat_1
              temperature: "{{ val | int / 10 }}"

      - obj: "p2b4" # the dropdown with heating modes
        properties:
          "options": >
            {%for mode in state_attr('climate.thermostat_1','hvac_modes')%}{{mode+"\n"|e}}{%-if not loop.last%}{%-endif%}{%-endfor%}
          "val": >
            {%for mode in state_attr('climate.thermostat_1','hvac_modes')%}
            {{loop.index -1 if mode == states('climate.thermostat_1') }}
            {%-endfor%}
        event:
          "changed":
            service: climate.set_hvac_mode
            data:
              entity_id: climate.thermostat_1
              hvac_mode: "{{ text }}"

      - obj: "p2b5" # the minus button
        event:
          "down":
            service: climate.set_temperature
            data:
              entity_id: climate.thermostat_1
              temperature: "{{ state_attr('climate.thermostat_1','temperature') - state_attr('climate.thermostat_1','target_temp_step') | float}}" 

      - obj: "p2b6" # the plus button
        event:
          "down":
            service: climate.set_temperature
            data:
              entity_id: climate.thermostat_1
              temperature: "{{ state_attr('climate.thermostat_1','temperature') + state_attr('climate.thermostat_1','target_temp_step') | float}}" 

      - obj: "p2b7" # label with the current heating status
        properties:
          "text": "{{ state_attr('climate.thermostat_1','hvac_action') }}"
```
