```xml title="lvgl_widgets_xml/v9.6.0/lv_spinner.xml" source="https://github.com/lvgl/lvgl_pro/blob/f3c100c3c7a1a896f199231483ee5095a4b2b68c/lvgl_widgets_xml/v9.6.0/lv_spinner.xml"
<!--
Example
<lv_spinner anim_duration="1500" arc_sweep="90"/>
 -->

<widget>
    <api>
        <prop name="anim_duration" type="int" help="Set the animation time of the spinner."/>
        <prop name="arc_sweep" type="int" help="Set the animation arc length of the spinner. The animation is suited to values between 180 and 360."/>

        <parts>
            <part name="main" help="The background arc (extends lv_arc): `arc_color`, `arc_width`, `arc_opa`, `arc_rounded`."/>
            <part name="indicator" help="The spinning arc that animates around: the arc_* properties."/>
        </parts>
    </api>
</widget>
```
