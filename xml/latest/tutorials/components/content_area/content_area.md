```xml title="tutorials/components/content_area/content_area.xml" source="https://github.com/lvgl/lvgl_pro/blob/c9a8bd15a78e4a0b5e470fd0850ed0e01267b845/tutorials/components/content_area/content_area.xml"
<component>
	<view
		extends="lv_obj"
		flex_grow="1"
		scrollbar_mode="active"
		height="100%"
		width="100%"
		style_bg_color="{color_bg}"
		style_radius="0"
		style_border_width="0"
		style_pad_all="{page_pad}"
	>
		<!-- Every page with its index. Only the one that matches subject_page is visible -->
		<page_welcome index="0" />
		<page_hello index="1" />
		<page_binding index="2" />
		<page_styles index="3" />
		<page_layouts index="4" />
		<page_animations index="5" />
		<page_language index="6" />
		<page_c index="7" />
	</view>
</component>
```
