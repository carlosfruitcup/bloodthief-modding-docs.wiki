This page goes over GameManager, an Autoload Node that is frequently called to by multiple Classes and handles a lot of the game's
core systems, making it the single most important class in the game.

Although GameManager is NOT a class, it can still be referenced by calling GameManager.

Still a WIP

## Classes

```GDScript
extends Node
```

## Variables

### Constants

```GDScript
const WINDOW_MODE_OPTIONS = [
	
	Window.MODE_WINDOWED,
	Window.MODE_FULLSCREEN,
	Window.MODE_EXCLUSIVE_FULLSCREEN
]

const SCENE_PATHS: Dictionary = {
    "SplashScreen": "res://scenes/ui/splash_screens/splash_screen1.tscn", 
    "MainScreen": "res://scenes/ui/main_screen.tscn", 
    "EndDemoScene": "res://scenes/ui/end_demo_scene.tscn", 
    "SimpleCredits": "res://scenes/ui/simple_credits_scene.tscn", 
    "DataCollection": "res://scenes/ui/data_collection_screen.tscn", 
    "EpilepsyWarning": "res://scenes/ui/epilepsy_warning.tscn", 
}

const OPTIMIZEABLE_PARAMS = {
    "ItemCloseToPlayerPollDuration": 0.1
}

const _TARGET_PREFIX = "target_"

```

### Player Variables

```GDScript
var player: Player #Default null
var player_model: PlayerModel  #Default null
var player_camera: Node3D #Default null
var player_hand: Node3D #Default null
var player_animation_tree: AnimationTree #Default null
var player_model_sub_viewport: SubViewport #Default null
```

### Misc.

```GDScript
var gravity: float #Grabs the default gravity using ProjectSettings.get_setting()

##Integers
var y_axis_inversion: int #Default 1
var tick_count: int #Default 0
var navigating_enemies_count: int #Default 0 (Cannot go below 0.)
var current_checkpoint: int #Default 0
var num_restarts: int = 0

##Bools
var entered_free_cam_during_session: bool #Default false
var should_increment_timer: bool #Default true
var _hud_enabled: bool #Default true
var no_toasts: bool #Default false
var disable_pause: bool #Default false

#Decides whether the game is restarting the entire level
var restarting_level: bool #Default false

#Decides whether the game restarts at a checkpoint
var restarting_at_checkpoint: bool #Default false

##Strings
var build_version: String #Default ""
var current_checkpoint_region: String #Default ""

##Misc.
var tree_root: Node #Default null
var save_data: SaveData #Default SaveData.new()
var progress_data: ProgressData #Default ProgressData.new()

var shader_compilation_data: ShaderCompilationData #Default ShaderCompilationData.new()
var random_number_generator: RandomNumberGenerator #Default RandomNumberGenerator.new()
var world_env: WorldEnvironment #Default null

var game_data: GameData
var blood_textures: Array[Texture2D] #Default []


var resolutions: Dictionary = #Default {
#                             "3840x2160": Vector2i(3840, 2160), 
#                             "2560x1440": Vector2i(2560, 1440), 
#                             "1920x1080": Vector2i(1920, 1080), 
#                             "1366x768": Vector2i(1366, 768), 
#                             "1600x900": Vector2i(1600, 900), 
#                             "1536x864": Vector2i(1536, 864), 
#                             "1440x900": Vector2i(1440, 900), 
#                             "1280x720": Vector2i(1280, 720), 
#                             "640x360": Vector2i(640, 360), 
#                             "320x240": Vector2i(320, 240), 
#                             "256x144": Vector2i(256, 144)
#							}								
```

## Signals

``` GDScript
signal main_ready 
```

## Methods

### Initialization

```GDScript
func _init_resolution_map() -> void: #Adds extra Resolutions to 'resolutions' if screen size is not in resolutions
func _init_audio_busses() -> void: #Sets the Audio Bus Volume to the value listed in the save file using 'save_data.volume_db_by_bus'
func _ready() -> void: #Called once the Game is fully loaded, loads necessary data and sets up functions
```

### Scene Handler Functions

```GDScript
func change_scene(scene_file: String, use_loader: bool, unload_audio: bool, on_load_callable: Callable) -> void: #Changes the scene using get_tree().change_scene_to_file() or if 'use_loader' true LoadingScreen.load_level()
func change_to_non_level_scene(scene_name: String, use_loader: bool, on_load_callback: Callable) -> void: #Changes the scene to any Scene defined in 'SCENE_PATHS'
func change_level_scene(scene_file: String) -> void: #Changes the scene and sets up the level using get_config_for_level_path() and change_scene()
func restart_scene(also_reload_scene: bool) -> void: #Reloads the scene and sets all Player values to null, also emits 'Signals.about_to_reload_current_scene'
func quick_restart() -> void: #Resets Player and reloads scene. Sets 'restarting_at_checkpoint' to false.
func restart_level(restart_scene_sound: bool = true) -> void: #Calls quick_restart and resets the current level. Sets 'restart_level' to false 
func restart_at_checkpoint_or_level() -> void: #Calls quick_restart() or restart_level() if 'current_checkpoint' > 0
```

### Getter Functions

```GDScript
func get_tree_root() -> Node: #Returns the current scene
func get_player() -> Player: #Returns the Player
func get_world_env() -> WorldEnvironment: #Returns the current WorldEnvironment
func get_player_model_sub_viewport() -> SubViewport: #Returns the Player Model Sub Viewport
func get_player_model() -> PlayerModel: #Returns the Player's Model
func get_player_camera() -> PlayerCamera: #Returns the Player's Camera
func get_player_hand() -> Node3D: #Returns the Player's Hand
func get_player_animation_tree() -> AnimationTree: #Returns the Player Animation Tree
func get_forward(transform: Transform3D) -> Vector3: #Returns the Direction being faced
func get_player_chosen_resolution() -> Vector2i: #Returns the current Resolution chosen, returns Vector2i.ZERO if the current Resolution is not in 'resolutions'
func get_next_level(level_config: LevelConfig) -> LevelConfig: #Returns the Next Level's LevelConfig
func get_latest_unlocked_level() -> LevelConfig: #Returns the latest unlocked level's LevelConfig
func get_all_level_data() -> Array[LevelConfigAndCompletionData]: #Returns all level's LevelConfigAndCompletionData
func get_unlocked_levels() -> Array[LevelConfigAndCompletionData]: #Returns all unlocked Levels
func get_level_config_and_completion_data_for_level(level_name: String) -> LevelConfigAndCompletionData: #Returns specified level's LevelConfigAndCompletionData
func get_config_for_level_path(level_path: String) -> LevelConfig: #Returns the specified level's LevelConfig
func get_collected_artifact_parts() -> Array[ArtifactPartModel]: #Returns all Artifact Parts the Player collected
func get_artifact_part(artifact_part_name: ArtifactPartModel.ArtifactPartName) -> ArtifactPartModel: #Returns the specified ArtifactPart if found or null if not
func get_equipped_artifact() -> ArtifactModel: #Returns the currently equipped Artifact
func get_newly_completed_artifacts(part_name: ArtifactPartModel.ArtifactPartName) -> Array[ArtifactModel]: #Returns the latest completed artifact
func get_rendering_driver() -> OS.RenderingDriver: #Returns your GPU's Rendering Driver
*func get_build_version_int() -> int: #Returns build version as an int
func get_hud_enabled(): #Returns _hud_enabled
func get_game_brightness(): #Returns the current brightness using get_world_env().environment.adjustment_brightness
func get_artifacts_list() -> Array[ArtifactModel]: #Returns Artifacts in the Game
func get_active_bonus() -> ArtifactBonusModel.ArtifactBonusType: #Returns Artifact Bonus
func get_game_completion_data() -> GameCompletionData: #Returns CompletionData
func get_current_level_completion_data() -> LevelCompletionData: #Returns the current Level's LevelCompletionData
```

### GameLoop/Timer Functions

```GDScript
func _physic_process(delta: float) -> void: #Updates 
func invoke_periodically(parent: Node, function: Callable, period: float) -> Timer: #Creates a timer that calls a function every x seconds set by period.
func invoke_later(parent: Node, function: Callable, seconds_from_now: float) -> Timer: #Creates a timer that calls a function after the amount of x seconds set by period
func invoke_later_with_random_jitter(parent: Node, function: Callable, range_min: float, range_max: float) -> Timer: #Returns invoke_later with a timer range
func increment_time(delta: float) -> void: #Adds to 'time' with delta
func reset_game_time() -> void: #Resets game time
```
