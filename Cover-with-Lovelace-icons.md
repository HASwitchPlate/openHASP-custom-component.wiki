Home Assistant Lovelace-like appearance and functionality:<br>
![kép](https://user-images.githubusercontent.com/1550668/112620845-53765780-8e29-11eb-8da8-3f1ceb934ca9.png)<br>
![kép](https://user-images.githubusercontent.com/1550668/112620966-786aca80-8e29-11eb-8e9c-228f794586bb.png)<br>
![kép](https://user-images.githubusercontent.com/1550668/112621038-920c1200-8e29-11eb-97c0-0a9d162a4dcd.png)

Currently you need to [compile your own](https://github.com/fvanroie/hasp-lvgl#cloning) hasp-lvgl firmware with [embedded MDI icons](https://github.com/nagyrobi/files/tree/main/MaterialDesignIcons-4-hasp-lvgl) to have this running.

relevant **hasp-lvgl config:** (screen size 240x320) 
```
{"page":5,"comment":"---------- Page 5 ----------"}
{"obj":"label","id":2,"x":10,"y":10,"w":30,"h":30,"text":"\u113d","align":1,"text_font":26}
{"obj":"label","id":3,"x":50,"y":13,"w":60,"h":30,"text":"My Cover","align":1,"text_font":16}
{"obj":"btn","id":4,"x":125,"y":7,"w":30,"h":30,"toggle":false,"text":"\u007d","text_font":26,"bg_opa":0,"border_opa":0,"text_color":"black"}
{"obj":"btn","id":5,"x":165,"y":7,"w":30,"h":30,"toggle":false,"text":"\u04fb","text_font":26,"bg_opa":0,"border_opa":0,"text_color":"black"}
{"obj":"btn","id":6,"x":205,"y":7,"w":30,"h":30,"toggle":false,"text":"\u0065","text_font":26,"bg_opa":0,"border_opa":0,"text_color":"black"}
```

relevant **hasp-lvgl-custom-component config:**
```yaml
      - obj: "p5b2"
        properties:
          "text": >
            {% if is_state('cover.my_cover', 'closing') %}
            {{ "\u06e0" | e }}
            {%-elif is_state('cover.my_cover', 'opening') %}
            {{ "\u06e3" | e }}
            {%-elif is_state('cover.my_cover', 'closed') %}
            {{ "\u113c" | e }}
            {%-elif is_state('cover.my_cover', 'open') %}
            {{ "\u113e" | e }}
            {% endif %}
      - obj: "p5b4"
        event:
          "down":
            service: cover.open_cover
            target:
              entity_id: "cover.my_cover"
      - obj: "p5b5"
        event:
          "down":
            service: cover.stop_cover
            target:
              entity_id: "cover.my_cover"
      - obj: "p5b6"
        event:
          "down":
            service: cover.close_cover
            target:
              entity_id: "cover.my_cover"
```
vid: https://discord.com/channels/538814618106331137/692393568266092617/824959958625812520