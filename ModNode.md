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
var your_setting = Setting.new(self, "Setting name", Setting.SETTING_BOOL, false)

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

### Types of settings:

#### SETTING_FLOAT
```gdscript
Setting.SETTING_FLOAT
# Creates a slider with 0.01 precision for a decimal number 
# parameters: name, type, default value, vector2 with range for the slider
Setting.new(self, "Blood Amount", Setting.SETTING_FLOAT, 6, number_range = Vector2(0, 6))
```

#### SETTING_INT
```gdscript
Setting.SETTING_INT
# Creates a slider with 1 precision for an integer
# parameters: name, type, default value, vector2 with range for the slider
Setting.new(self, "Blood Amount", Setting.SETTING_INT, 3, number_range = Vector2(0, 6))
```

#### SETTING_BOOL
```gdscript
Setting.SETTING_BOOL
# Creates a checkbox that you can toggle
# parameters: name, type, default value
Setting.new(self, "Toggle mod", Setting.SETTING_BOOL, true)
```

#### SETTING_TEXT_INPUT
```gdscript
Setting.SETTING_TEXT_INPUT
# Creates a text input box to write a string
# parameters: name, type, default value
Setting.new(self, "File path", Setting.SETTING_TEXT_INPUT, "user://mods/blood/settings.json")
```

#### SETTING_BUTTON
```gdscript
Setting.SETTING_BUTTON
# Creates a button that when clicked, calls a function
# parameters: name, type, function to call
Setting.new(self, "Open file explorer", Setting.SETTING_BUTTON, open_file_explorer)
```