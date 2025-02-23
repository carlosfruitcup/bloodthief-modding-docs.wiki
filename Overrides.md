This page goes over how to create overrides, which are the way you can hook into or modify the game's functions.

## Overriding a script

First, you'll want to create an override script, for this example it will be called `settings_menu_override.gd`.

```GDScript
# The first line should extend the script you are overriding
# Like this, all of the original functions and variables in the script are kept
extends "res://scripts/ui/settings_menu.gd"

# Then we can create a function to override, for example the _ready function
func _ready(): # this replaces the original function
   print("We have overwritten the original function")
```

In many situations, you will want to keep the original code, then modify some behaviour at the end, you can do that like this:
```GDScript
extends "res://scripts/ui/settings_menu.gd"

func _ready(): # this replaces the original function
   print("We have ran our own code")

   super._ready() # this runs the original function
```

If the function you are replacing has a return value you want to keep, it still gets returned from the `super.function()` call
```GDscript
func calculate_a_number(a, b):
    var original = super.calculate_a_number(a, b)
    return original * 2
```

## Getting the code to actually run

The example will not run anything yet, as you still need to tell Godot to override that script.

```GDscript
# Run this code somewhere else, such as mod_main.gd
var menu_script_override = load(path_to_dir + "/overrides/menu.gd") # load the script
# Override the original script
menu_script_override.take_over_path("res://scripts/ui/settings_menu.gd")
```

Like this, whenever Godot loads the original script, it will now load yours, and contain your code.
