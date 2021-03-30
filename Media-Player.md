## Media Player control

![image](https://user-images.githubusercontent.com/1550668/112985482-89387a80-9160-11eb-9aea-04236543951d.png)<br>
The dropdown lists containing the available sources and sound modes of the player get populated automatically by the values existing on the player, also the actually selected value is in sync with the values selected in Home Assistant.<br>
Player availability is shown by the opacity of the buttons. Player state (play/pause) is shown by the middle button.<br>
UI theme set to `Hasp Light` in plate's web interface.

relevant **hasp-lvgl config:** (screen size 240x320) 
```
{"page":6,"id":1,"obj":"btn","x":0,"y":0,"w":240,"h":30,"text":"MEDIA PLAYER","value_font":22,"bg_color":"#2C3E50","text_color":"#FFFFFF","radius":0,"border_side":0,"enabled":0}
{"page":6,"id":2,"obj":"btn","x":5,"y":35,"w":230,"h":30,"text":"-","mode":"scroll","align":1,"text_color":"#FFFFFF","border_side":0,"enabled":0}
{"page":6,"id":3,"obj":"btn","x":5,"y":70,"w":230,"h":30,"text":"-","mode":"scroll","align":1,"text_color":"#FFFFFF","border_side":0,"enabled":0}
{"page":6,"id":4,"obj":"bar","x":5,"y":107,"w":230,"h":10,"min":0,"max":100}
{"page":6,"id":5,"obj":"dropdown","x":5,"y":125,"w":130,"h":30,"options":"Source1\nSource2\nSource3"}
{"page":6,"id":6,"obj":"dropdown","x":140,"y":125,"w":95,"h":30,"options":"Jazz\nPop\nRock"}
{"page":6,"id":7,"obj":"btn","x":5,"y":170,"w":73,"h":60,"toggle":false,"text":"\uF048","text_font":28}
{"page":6,"id":8,"obj":"btn","x":83,"y":170,"w":73,"h":60,"toggle":false,"text":"\uF04B","text_font":28}
{"page":6,"id":9,"obj":"btn","x":161,"y":170,"w":73,"h":60,"toggle":false,"text":"\uF051","text_font":28}
{"page":6,"id":10,"obj":"slider","x":8,"y":248,"w":224,"h":20,"adjustable":"true","min":0,"max":100}
```

relevant **hasp-lvgl-custom-component config:**
```yaml
      - obj: "p6b2" # artist
        properties:
          "text": "{{ state_attr('media_player.sound_my_room','media_artist') if state_attr('media_player.sound_my_room','media_artist') else '-' }}"

      - obj: "p6b3" # title
        properties:
          "text": "{{ state_attr('media_player.sound_my_room','media_title') if state_attr('media_player.sound_my_room','media_title') else '-' }}"

      - obj: "p6b5" # sources list
        properties:
          "options": >
            {{"(no source)\n"|e}}{%for source in state_attr('media_player.sound_my_room','source_list')%}{{source+"\n"|e}}{%-if not loop.last%}{%-endif%}{%-endfor%}
          "val": >
            {%for source in state_attr('media_player.sound_my_room','source_list')%}
            {{loop.index if source == state_attr('media_player.sound_my_room','source') }}
            {%-endfor%}
          "enabled": "{{ 'false' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else 'true' }}"
        event:
          "changed":
            service: media_player.select_source
            data:
              entity_id: media_player.sound_my_room
              source: "{{ text }}"

      - obj: "p6b6" # sound modes list
        properties:
          "options": >
            {%for soundmode in state_attr('media_player.sound_my_room','sound_mode_list')%}{{soundmode+"\n"|e}}{%-if not loop.last%}{%-endif%}{%-endfor%}
          "val": >
            {%for source in state_attr('media_player.sound_my_room','sound_mode_list')%}
            {{loop.index -1 if source == state_attr('media_player.sound_my_room','sound_mode') }}
            {%-endfor%}
          "enabled": "{{ 'false' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else 'true' }}"
        event:
          "changed":
            service: media_player.select_sound_mode
            data:
              entity_id: media_player.sound_my_room
              sound_mode: "{{ text }}"

      - obj: "p6b4" # progressbar
        properties:
          "max": "{{ state_attr('media_player.sound_my_room','media_duration') if state_attr('media_player.sound_my_room','media_duration') else 0 }}"
          "val": "{{ state_attr('media_player.sound_my_room','media_position') if state_attr('media_player.sound_my_room','media_position') else 0 }}"

      - obj: "p6b7" # prev
        properties:
          "text_opa": "{{ '80' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else '255' }}"
        event:
          "down":
            service: media_player.media_previous_track
            target:
              entity_id: media_player.sound_my_room

      - obj: "p6b9" # next
        properties:
          "text_opa": "{{ '80' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else '255' }}"
        event:
          "down":
            service: media_player.media_next_track
            target:
              entity_id: media_player.sound_my_room

      - obj: "p6b8" # play/pause
        properties:
          "text": >
            {% if is_state('media_player.sound_my_room', 'playing') %}
            {{ "\uF04C" | e }}
            {%-elif is_state('media_player.sound_my_room', 'idle') %}
            {{ "\uF04B" | e }}
            {%-elif is_state('media_player.sound_my_room', 'paused') %}
            {{ "\uF04B" | e }}
            {% endif %}
          "text_opa": "{{ '80' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else '255' }}"
      - obj: "p6b8"
        event:
          "down":
            service: media_player.media_play_pause
            target:
              entity_id: media_player.sound_my_room

      - obj: "p6b10" # volume slider
        properties:
          "val": "{{ state_attr('media_player.sound_my_room','volume_level') * 100 | int }}"
          "enabled": "{{ 'false' if (is_state('media_player.sound_my_room','unavailable') or is_state('media_player.sound_my_room','unknown')) else 'true' }}"
        event:
          "changed":
            service: media_player.volume_set
            data:
              entity_id: media_player.sound_my_room
              volume_level: "{{ val | int / 100 }}"
          "up":
            service: media_player.volume_set
            data:
              entity_id: media_player.sound_my_room
              volume_level: "{{ val | int / 100 }}"
```
Note that the `val` value of the slider is multiplied and divided by 100 when set and read, because [LVGL only suppports integers](https://github.com/fvanroie/hasp-lvgl/issues/81) for object values. By multiplying and dividing by 100, it becomes possible to set volume between 0 and 1 as required by Home Assistant.