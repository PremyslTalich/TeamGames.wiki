MoreMarks module allows you to have more than just simple sprite mark (TeamGames default marks), but use eight different types and even combine them to create your own unique marks.

image

Mark

### Config format - *[example](https://github.com/KissLick/TeamGames/blob/master/addons/sourcemod/configs/teamgames/moremarks.cfg)*
```SourcePawn
"MoreMarks"
{
	"red" // Red mark definition
	{
		"MarkComponent_1"
		{
			"ComponentProperty_1" "value"
			"ComponentProperty_2" "value"
		}
		"MarkComponent_2"
		{
			"ComponentProperty_1" "value"
		}
	}
	
	"blue" // Blue mark definition
	{
		"MarkComponent_1"
		{
			"ComponentProperty_1" "value"
			"ComponentProperty_2" "value"
			"ComponentProperty_3" "value"
		}
	}
}
```

### Mark components

##### Model - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/model.jpg)*


<br/>

##### Tesla - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/tesla.jpg)*
Property | Default value | Description
-------- | ------------- | -----------
`material`    | `materials/sprites/physbeam.vmt` | Beams material
`color`    | `255 255 255` | Render color
`radius`    | `75` | Radius
`beamcount-min`    | `6` | Beams min count
`beamcount-max`    | `8` | Beams max count
`thickness-min`    | `2.0` | Beam min thickness
`thickness-max`    | `6.0` | Beam max thickness
`lifetime-min`    | `0.2` | Beam min life time
`lifetime-max`    | `0.4` | Beam max life time
`interval-min`    | `0.1` | Beam min spawn interval
`interval-max`    | `0.2` | Beam max spawn interval 
<br/>

##### SmokeStack - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/smokestack.jpg)*


<br/>

##### Steam - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/steam.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`position` | `0 0 0` | Steam position (relative to mark position)
`angles` | `-90 0 0` | Steam angles
`playerangle` | `0` | Use creator's view angles
`color` | `255 255 255` | Steam render color
`alpha` | `150` | Steam render opacity (`0` - `255`)
`width-start` | `4` | Steam width
`width-end` | `16` | Steam width
`length` | `48` | Steam length
<br/>

##### SpotLight - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/spotlight.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`position` | `0 0 0` | SpotLight position (relative to mark position)
`angles` | `-90 0 0` | SpotLight angles
`playerangle` | `0` | Use creator's view angles
`color` | `255 255 255` | SpotLight render color
`alpha` | `150` | SpotLight render opacity (`0` - `255`)
`width` | `8` | SpotLight widht
`length` | `32` | SpotLight length
<br/>

##### Beam - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/beam.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`material` | | Beam material
`start` | `0 0 0` | Beam start position (relative to mark position)
`end` | `0 0 48` | Beam end position (relative to mark position)
`color` | `255 255 255` | Beam render color
`alpha` | `255` | Beam render opacity (`0` - `255`)
`width-start` | `1.0` | Beam start width
`width-end` | `1.0` | Beam end width
`amplitude` | `0.0` | Beam amplitude
<br/>

##### Circle - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/circle.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`material` | | Cicrle beam material
`position` | `0 0 0` | Circle origin position (relative to mark position)
`radius` | `32.0` | Circle radius
`color` | `255 255 255` | Circle render color
`alpha` | `255` | Circle render opacity (`0` - `255`)
`amplitude` | `0.0` | Circle beam amplitude
<br/>

##### Sprite - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/sprite.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`material` |  | Sprite material
`position` | `0 0 0` | Sprite position (relative to mark position)
`color` | `255 255 255` | Sprite render color
`alpha` | `255` | Sprite render opacity (`0` - `255`)
