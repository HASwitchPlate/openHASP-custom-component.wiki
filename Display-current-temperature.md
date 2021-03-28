## Display current temperature
![kép](https://user-images.githubusercontent.com/1550668/112750703-72f8b600-8fca-11eb-86af-a9abf16b6cea.png)

The easiest example is to display the state of a temperature sensor from Home Assistant.

In hasp-lvgl create a label object to display the temperature value, and a separate label object to display the unit:
```
{"page":0,"comment":"---------- All pages ----------"}
{"obj":"label","id":4,"x":175,"y":5,"h":30,"w":45,"text":"00.0","align":2,"bg_color":"#2C3E50","text_color":"#FFFFFF"}
{"obj":"label","id":5,"x":220,"y":5,"h":30,"w":45,"text":"°C","align":0,"bg_color":"#2C3E50","text_color":"#FFFFFF"}
```
In component configuration all you need is:
```yaml
    objects:
      - obj: "p0b4"
        properties:
          "text": "{{ states('sensor.my_room_temperature') }}"
```

### Note:
You can of course omit the second label object with the unit and use the same for both value and unit:
```
{"page":0,"comment":"---------- All pages ----------"}
{"obj":"label","id":4,"x":175,"y":5,"h":30,"w":62,"text":"00.0°C","align":2,"bg_color":"#2C3E50","text_color":"#FFFFFF"}
```
In component configuration all you will add the unit to the value using the template:
```yaml
    objects:
      - obj: "p0b4"
        properties:
          "text": "{{ states('sensor.my_room_temperature') }}°C"
```

