## Basic controls

### Toggle switch/button for a lamp

`{"page":1,"id":2,"obj":"btn","x":10,"y":40,"w":105,"h":90,"toggle":true,"text":"Lamp"}`

```yaml
      - obj: "p1b2" # switch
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

### Input select (self-populating from Home Assistant)

`{"page":7,"id":2,"obj":"dropdown","x":5,"y":40,"w":230,"h":30,"options":""}`

```yaml
      - obj: "p7b2" # input_select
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