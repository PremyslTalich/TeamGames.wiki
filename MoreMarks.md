MoreMarks module allows you to have more than just simple sprite mark (TeamGames default marks), but use eight different types and even combine them to create your unique marks.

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

#### Model - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/model.jpg)*




#### Tesla - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/tesla.jpg)*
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

#### SmokeStack - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/smokestack.jpg)*



#### Steam - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/steam.jpg)*



#### SpotLight - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/spotlight.jpg)*



#### Beam - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/beam.jpg)*



#### Circle - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/circle.jpg)*



#### Sprite - *[picture](https://raw.githubusercontent.com/KissLick/TeamGames/master/extras/wiki/MoreMarks/sprite.jpg)*

Property | Default value | Description
-------- | ------------- | -----------
`material` |  | Sprite material
`position` | `0 0 0` | Sprite position (relative to mark position)
`color` | `255 255 255` | Sprite render color
`alpha` | `255` | Sprite render opacity (`0` - `255`)
