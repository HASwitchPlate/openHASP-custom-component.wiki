## Page navigation at the bottom of the screen

![image](https://user-images.githubusercontent.com/1550668/113116042-59937c00-920d-11eb-81ec-04da43775abf.png)<br>
Have previous, home and next buttons at the bottom of the screen. Note how these are on page 0, meaning they will show on all pages.

**hasp-lvgl config:** (screen size 240x320) 
```
{"page":0,"id":1,"obj":"btn","page":0,"x":0,"y":285,"w":79,"h":35,"bg_color":"#2C3E50","text":"\uf060","text_color":"#FFFFFF","radius":0,"border_side":0,"text_font":28}
{"page":0,"id":2,"obj":"btn","page":0,"x":80,"y":285,"w":80,"h":35,"bg_color":"#2C3E50","text":"\uf015","text_color":"#FFFFFF","radius":0,"border_side":0,"text_font":28}
{"page":0,"id":3,"obj":"btn","page":0,"x":161,"y":285,"w":79,"h":35,"bg_color":"#2C3E50","text":"\uf061","text_color":"#FFFFFF","radius":0,"border_side":0,"text_font":28}
```
relevant **hasp-lvgl-custom-component config:**
```yaml
    pages:
      prev_obj: "p0b1"
      home_obj: "p0b2"
      next_obj: "p0b3"
```