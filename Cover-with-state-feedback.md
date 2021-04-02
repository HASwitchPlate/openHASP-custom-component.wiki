### Cover control with state feedback
![picture](https://user-images.githubusercontent.com/1550668/112142921-77daf580-8bd7-11eb-9626-ebfb3423629d.png)
<br>UI theme set to `Hasp Light` in plate's web interface. Two cover entities, each controlled by an up, stop and down button. The icon on the up and down buttons change color when covers move and set opacity when reached to limit. The stop button also shows the current percentage of the position.

relevant **hasp-lvgl config:** (screen size 240x320) 
```text
{"page":1,"id":4,"obj":"btn","x":5,"y":140,"w":73,"h":60,"toggle":false,"text":"\uF077","text_font":28}
{"page":1,"id":5,"obj":"btn","x":83,"y":140,"w":73,"h":60,"toggle":false,"value_str":"\uF04D","text_font":12,"text_color":"Teal","value_font":28,"value_color":"#FFFFFF"}
{"page":1,"id":6,"obj":"btn","x":161,"y":140,"w":73,"h":60,"toggle":false,"text":"\uF078","text_font":28}
{"page":1,"id":7,"obj":"btn","x":5,"y":210,"w":73,"h":60,"toggle":false,"text":"\uF077","text_font":28}
{"page":1,"id":8,"obj":"btn","x":83,"y":210,"w":73,"h":60,"toggle":false,"value_str":"\uF04D","text_font":12,"text_color":"teal","value_font":28,"value_color":"#FFFFFF"}
{"page":1,"id":9,"obj":"btn","x":161,"y":210,"w":73,"h":60,"toggle":false,"text":"\uF078","text_font":28}
```
relevant **hasp-lvgl-custom-component config:**
```yaml
      - obj: "p1b4"
        properties:
          "text_color": "{{ '#FFFF00' if states('cover.cover_1') == 'opening' else '#FFFFFF' }}"
          "text_opa": "{{ '80' if state_attr('cover.cover_1','current_position') == 100 else '255' }}"
        event:
          "down":
            service: cover.open_cover
            target:
              entity_id: "cover.cover_1"
      - obj: "p1b5"
        properties:
          "text": "{{ state_attr('cover.cover_1','current_position') }}" 
        event:
          "down":
            service: cover.stop_cover
            target:
              entity_id: "cover.cover_1"
      - obj: "p1b6"
        properties:
          "text_color": "{{ '#FFFF00' if states('cover.cover_1') == 'closing' else '#FFFFFF' }}"
          "text_opa": "{{ '80' if state_attr('cover.cover_1','current_position') == 0 else '255' }}"
        event:
          "down":
            service: cover.close_cover
            target:
              entity_id: "cover.cover_1"

      - obj: "p1b7"
        properties:
          "text_color": "{{ '#FFFF00' if states('cover.cover_2') == 'opening' else '#FFFFFF' }}"
          "text_opa": "{{ '80' if state_attr('cover.cover_2','current_position') == 100 else '255' }}"
        event:
          "down":
            service: cover.open_cover
            target:
              entity_id: "cover.cover_2"
      - obj: "p1b8"
        properties:
          "text": "{{ state_attr('cover.cover_2','current_position') }}" 
        event:
          "down":
            service: cover.stop_cover
            target:
              entity_id: "cover.cover_2"
      - obj: "p1b9"
        properties:
          "text_color": "{{ '#FFFF00' if states('cover.cover_2') == 'closing' else '#FFFFFF' }}"
          "text_opa": "{{ '80' if state_attr('cover.cover_2','current_position') == 0 else '255' }}"
        event:
          "down":
            service: cover.close_cover
            target:
              entity_id: "cover.cover_2"
```