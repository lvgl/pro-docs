```xml title="tutorials/components/card/card.xml" source="https://github.com/lvgl/lvgl_pro/blob/f3c100c3c7a1a896f199231483ee5095a4b2b68c/tutorials/components/card/card.xml"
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
