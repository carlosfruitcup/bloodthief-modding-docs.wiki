# ModNode

The `ModNode` class, provided by the [mod loader](https://github.com/olvior/bloodthief-mod-loader) has some useful features that your `mod_main.gd` script can take advantage of.

## Variables

```gdscript
var path_to_dir: String # path to the mod's directory, very useful.

var name_space: String # as defined by manifest
var name_without_namespace: String # as defined by manifest
var name_pretty: String # as defined by manifest
var dependencies = {} # dict that holds the nodes
var settings = {} # will get to this
```

## Input events

This is a utility function that will create an input event easily for your use.

```gdscript

func _ready():
    # self.add_input_event(action_name, keys, mouse_buttons = [], physical: bool = true, deadzone=0.5) -> Error
    # example, binding reload to the keys P and O
    self.add_input_event("reload", [KEY_P, KEY_O])

func _physics_process():
    if Input.is_action_just_pressed("reload"):
        # we can now use it
```


## Settings

You can have your mods settings appear in the game's menus using these.

There are two steps to defining a setting:
```gdscript
# Create the local variable
                               # text that shows up, type, default value
var your_setting = Setting.new("Setting name", Setting.SETTING_BOOL, false)

# then in init()
func init():
        # add it to the dictionary
	settings = {
		"settings_page_name" = "Setting page name",
		"settings_list" = [
			your_setting
		]
	}
```

# todo, add all types and explain them