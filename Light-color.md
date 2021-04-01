## Set the color of the light using RGB
![image](https://user-images.githubusercontent.com/1550668/113122313-cad62d80-9213-11eb-8443-97be139a5a0b.png)<br>
Have an RGB light in Home Assistant controlled by hasp-lvgl. In our example we use Lanbon L8's moodlight.

relevant **hasp-lvgl config:**

`{"page":7,"id":3,"obj":"cpicker","x":20,"y":70,"w":200,"h":200}`

relevant **hasp-lvgl-custom-component config:**
```yaml
      - obj: "p7b3" # color picker
        properties:
          "color": >
            {% set r = state_attr('light.hasp_lvgl_plate_my_room_moodlight','rgb_color')[0] %}
            {% set g = state_attr('light.hasp_lvgl_plate_my_room_moodlight','rgb_color')[1] %}
            {% set b = state_attr('light.hasp_lvgl_plate_my_room_moodlight','rgb_color')[2] %}
            {{ "#%0x" | format( r | int ) }}{{ "%0x" | format( g | int ) }}{{ "%0x" | format( b | int ) }}
        event:
          "changed":
            service: light.turn_on
            data:
              entity_id: light.hasp_lvgl_plate_my_room_moodlight
              rgb_color: "[{{ r }},{{ g }},{{ b }}]"
```
The `color` property gets updated from the `rgb_color` attriburte of `light.hasp_lvgl_plate_my_room_moodlight`. The R, G and B decimal color values are converted to hexadecimal html color code using a template whenever the color of the light changes in Home Assistant.

Whenever somebody changes the color of the `cpicker` object on the plate, the light in Home Assustant gets updated with `rgb_color` values received in the MQTT message.