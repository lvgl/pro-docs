```xml title="lvgl_widgets_xml/v9.4.0/lv_dropdown.xml" source="https://github.com/lvgl/lvgl_pro/blob/20490e75dc0c5e4d946afd66e20cc5c64d1e02fa/lvgl_widgets_xml/v9.4.0/lv_dropdown.xml"
<!--
Example
<lv_dropdown options="option1\noption2" dir="left">
    <lv_dropdown-list style="red"/>
</lv_dropdown>
-->

<widget>
    <api>
        <prop name="text" type="string" help="Set text displayed instead of the selected option label"/>
        <prop name="options" type="string" help="Set options as a newline (`\n`) separated string"/>
        <prop name="selected" type="int" help="Select an option by index (0-based)"/>
        <prop name="symbol" type="string" help="Set a symbol shown next to the dropdown"/>
        <prop name="bind_value" type="subject" help="Bind the selected option index to a subject"/>

        <element name="list" access="get" type="lv_obj" help="The dropdown list object for styling or customization"/>
    </api>
</widget>
```
