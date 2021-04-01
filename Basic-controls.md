## Basic controls

### Toggle a light (or any switchable entity with on/off states)

`{"page":1,"id":2,"obj":"switch","x":10,"y":40,"w":100,"h":50,"toggle":true,"bg_color2":"Silver"}`

```yaml
      - obj: "p1b2" # switch, checkbox or btn with toggle true
        properties:
          "val": "{{ 1 if states('light.my_lamp') == 'on' else 0 }}"
        event:
          "on":
            service: light.turn_on
            target:
              entity_id: "light.my_lamp"
          "off":
            service: light.turn_off
            target:
              entity_id: "light.my_lamp"
```

### Dropdown (self-populating from an input_select)

`{"page":7,"id":2,"obj":"dropdown","x":5,"y":40,"w":230,"h":30,"options":""}`

```yaml
      - obj: "p7b2" # dropdown
        properties:
          "options": >
            {%for item in state_attr('input_select.my_dropdown_selections','options')%}{{item+"\n"|e}}{%-if not loop.last%}{%-endif%}{%-endfor%}
          "val": >
            {%for item in state_attr('input_select.my_dropdown_selections','options')%}
            {{loop.index -1 if item == states('input_select.my_dropdown_selections') }}
            {%-endfor%}
        event:
          "changed":
            service: input_select.select_option
            data:
              entity_id: input_select.my_dropdown_selections
              option: "{{ text }}"
```

See the other examples for pairing different kinds of objects to different kinds of Home Assistant entities.