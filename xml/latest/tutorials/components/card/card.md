```xml title="tutorials/components/card/card.xml" source="https://github.com/lvgl/lvgl_pro/blob/e0a7c1465f3858f24dd61de0b578748175b2ad60/tutorials/components/card/card.xml"
<component>
	<api>
		<prop
			name="title"
			type="string"
			help="Small caption at the top of the card"
		/>
	</api>

	<!-- A white card: the caption first, then the children the caller adds -->
	<view extends="lv_obj" width="100%" height="content" flex_flow="column">
		<style name="style_card" />
		<lv_label text="{title}">
			<style name="style_muted" />
		</lv_label>
	</view>

	<!-- How the Editor shows the card on its own -->
	<previews>
		<preview
			name="default"
			width="320"
			height="200"
			style_bg_color="0xF4F5F9"
			style_pad_all="16"
		/>
	</previews>
</component>
```
