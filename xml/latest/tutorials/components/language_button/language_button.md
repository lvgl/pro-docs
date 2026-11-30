```xml title="tutorials/components/language_button/language_button.xml" source="https://github.com/lvgl/lvgl_pro/blob/626e1bb091dcc4136e51022f0a44128f0561e170/tutorials/components/language_button/language_button.xml"
<component>
    <api>
        <prop name="index" type="int" help="Value of subject_language for this language"/>
        <prop name="code" type="string" help="Language code from translations.xml, e.g. de"/>
        <prop name="text" type="string" help="Name of the language"/>
    </api>

    <!-- Outlined, filled when selected. A click stores the index, then calls C with the language code -->
    <view extends="lv_button" flex_grow="1" checked="{subject_language == index}">
        <style name="style_button"/>
        <style name="style_outline"/>
        <style name="style_outline_checked" selector="checked"/>
        <set_subject_event subject="subject_language" value="{index}"/>
        <event_cb callback="on_language_clicked" user_data="{code}"/>
        <lv_label text="{text}" align="center"/>
    </view>
</component>
```
