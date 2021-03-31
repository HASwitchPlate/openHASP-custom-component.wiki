## Reload design pages from Home Assistant configuration directory

It's possible to store the `pages.jsonl` plate design configuration files in a central location, namely your Home Assistant server. Practically you can do this by creating a directory where your `configuration.yaml` resides, say `hasp-lvgl` and you can drop your `pages.jsonl` files there for all your plates.

You need to allow Home Assistant components to access this directory, this can be done in `configuration.yaml` with this directive (in case of hassio looks like this) :
```yaml
homeassistant:
  allowlist_external_dirs: 
    - /config/hasp-lvgl/
```

With the [services](https://github.com/dgomes/hasp-lvgl-custom-component#component-specific-services) `hasp_lvgl.clear_page` and `hasp_lvgl.load_pages` you can clear one or all the pages of your plate, and reload their configuration from the server, respectively.

For the example automation below i've created an [input_boolean](https://www.home-assistant.io/integrations/input_boolean/) named `load_pages_plate_my_room` in order to have a switch in Lovelace UI to trigger this manually.

```yaml
- alias: lanbon-teszt-reload-pages
  trigger:
    - platform: state
      entity_id: input_boolean.load_pages_plate_my_room
      from: 'off'
      to: 'on'
  action:
    - service: hasp_lvgl.clear_page
      data:
        page: 1
      target:
        entity_id: hasp_lvgl.plate_my_room
    - service: hasp_lvgl.load_pages
      data:
        path: /config/hasp-lvgl/pages_my_room_v1.jsonl
      target:
        entity_id: hasp_lvgl.plate_my_room
    - service: input_boolean.turn_off
      data:
        entity_id: input_boolean.load_pages_plate_my_room
```

If you omit the `hasp_lvgl.clear_page` service completely, the objects will be updated. It's important to know that they have to remain the same type (e.g. you can't update from a `label` type object to a `button` type object. If you need a change, you need to clear first.)

If you omit lines `data:` and `page: 1`, all pages will be cleared.

To trigger this automation when Home Assistant starts, you can use this in your automation:
```yaml
  trigger:
    - platform: homeassistant
      event: start
```
_Note:_ You can also use the `path` directive in the component config to load the design configuration at Home Assistant start, but that won't clear the existing pages (it assumes the pages are empty). 