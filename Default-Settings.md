# Intro
Every game needs default settings. Values provided in this file are loaded at launch and can't be overwritten without modifying the config file.

These settings are used when no custom setting file is available or when restoring to default from the options menu.

This file is located in:
`/assets/config/default_settings.cfg`

# Template
```
[general]

language="en"
font=1
font_size=30
crosshair_scale=1.0
display_interaction_keybinds=true
display_item_interactions=false
controller_prompts="generic"
max_notification_number=5
notification_display_time=3.0
display_frame_counter=false
streaming_distance=100

[display]

screen_mode=3
resolution_scaling_mode=0
resolution_scale=1.0
limit_frames=false
field_of_view=75
anti-aliasing=3
enable_ssao=true
enable_sdfgi=true

[audio]

master_volume=0.0
music_volume=-10.0
effects_volume=-20.0

[controls]

camera_sensitivity=1.0
camera_vertical_direction=1
stance_sensitivity=1.0
lean_sensitivity=1.0
controller_vibrations=true
input_type=1
```

# Explanation
### General
- **language** - language code of a translation included in the localisation file. [Mandatory, String]
- **font** - index of the default font used for any UI elements without a custom font override. [Mandatory, Integer]
- **font_size** - default font size used for any UI elements without a custom font override. [Mandatory, Integer]
- **crosshair_scale** - size multiplier for the crosshair, as the name suggests. [Mandatory, Float]
- **display_interaction_keybinds** - toggles visibility of key binds for in-game interactions when aiming at interactable objects. [Mandatory, Boolean]
- **display_item_interactions** - toggles visibility of interactions (use, open, equip etc) when aiming at interactable objects. [Mandatory, Boolean]
- **controller_prompts** - style of prompts displayed when playing with a controller. **Currently not used.** [Mandatory, String]  
- **max_notification_number** - number of maximum notifications required before the previous ones are removed. [Mandatory, Integer]
- **notification_display_time** - time delay after which notification disappears. [Mandatory, Float]
- **display_frame_counter** - toggle responsible for displaying the in-game frame counter. [Mandatory, Boolean]
- **streaming_distance** - distance at which world elements are (un)loaded. This includes both sub-levels (building interiors, prop sets) and NPCs. [Mandatory, Integer]

### Display
- **screen_mode** - index of the internal Godot window mode used to display the game. [Mandatory, Integer]
- **resolution_scaling_mode** - index of the resolution scaling mode used to display the game. [Mandatory, Integer]
- **resolution_scale** - resolution scale used to display the game. [Mandatory, Float]
- **limit_frames** - toggle responsible for limiting maximum frame rate of the game. [Mandatory, Boolean]
- **field_of_view** - vertical field of view in degrees. [Mandatory, Integer]
- **anti-aliasing** - type of anti-aliasing used on game visuals. [Mandatory, Integer]
- **enable_ssao** - toggle responsible for the state of Screen Space Ambient Occlusion. [Mandatory, Boolean]
- **enable_sdfgi** - toggle responsible for the state of Signed Distance Field Global Illumination (semi-real-time GI). [Mandatory, Boolean]

### Audio
- **master_volume** - volume multiplier for all of the sounds in the game. [Mandatory, Float]
- **music_volume** - volume multiplier for non-diegetic in-game music. [Mandatory, Float]
- **effects_volume** - volume multiplier for diegetic sound effects. [Mandatory, Float]

### Controls
- **camera_sensitivity** - camera movement sensitivity, used regardless of controller type (mouse, joypad). [Mandatory, Float]
- **camera_vertical_direction** - controls whether camera's vertical controls are inverted or not. [Mandatory, Integer]
- **stance_sensitivity** - sensitivity multiplier for smooth stance control. [Mandatory, Float]
- **lean_sensitivity** - sensitivity multiplier for smooth lean control. [Mandatory, Float]
- **controller_vibrations** - toggle for controller vibrations. [Mandatory, Boolean]
- **input_type** - index of the last active input type, used for deciding what set of key bind prompts to display when appropriate. [Mandatory, Integer]

# Special Parameters
Some parameters refer to engine or project specific keys/indexes/modes and as a result are limited to pre-defined value options. Any values outside of these limited options can cause unexpected issues so make sure to double check when setting them up.

## Language
```
language="en"
````

| Value | Result |
|-|-|
| en | English |
| de | German |
| ja | Japanese |
| pl | Polish |

Keep in mind that all languages except English offer only partial localisation at the moment. Missing terms will be replaced with their English counterparts.

## Font
```
font=1
````

| Value | Font | 
|-|-|
| 0 | OpenDyslexic Regular |
| 1 | Silver |

Index of each font is based on their position in the internal font list. This list is loaded at launch rather than pre-made so index values can change depending on the number and names of fonts available in the game files.

## Controller prompts
```
controller_prompts="generic"
````

Options:
- generic
- nintendo
- playstation
- steam deck
- xbox

## Screen Mode
```
screen_mode=3
````

| Value | Mode |
|-|-|
| 0 | Windowed |
| 1 | Minimised |
| 2 | Maximised |
| 3 | Borderless windowed |
| 4 | Exclusive fullscreen |

These are all the screen modes available in Godot, out of these only 0 and 3 are accessible via in-game settings menu.

## Resolution Scaling Mode
```
resolution_scaling_mode=0
````

| Value | Mode |
|-|-|
| 0 | Bilinear |
| 1 | FSR 1.0 |
| 2 | FSR 2.0 |

## Anti-Aliasing
```
anti-aliasing=3
````

| Value | Type |
|-|-|
| 0 | None |
| 1 | MSAA x2 |
| 2 | MSAA x4 |
| 3 | MSAA x8 |
| 4 | TAA |
| 5 | FXAA |

## Input Type
```
input_type=1
````

| Value | Mode |
|-|-|
| 0 | Joypad |
| 1 | Keyboard |
| 2 | Mouse |