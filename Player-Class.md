This page goes over the Methods, Properties and Sub Classes within Player.gd/Player

```GDScript
extends CharacterBody3D
class_name Player
enum WallSide{LEFT,RIGHT}

class WallCheckResult:
    var wall_normal : Vector3

class StepCheckResult:
    var diff_position : Vector3 #Default: Vector3.ZERO
    var normal: Vector3 #Default: Vector3.ZERO
    var is_step_up: bool #Default: false
    var is_forward_movement_collision: bool #Default: false
    var forward_collision_normal: Vector3 #Default: Vector3.ZERO

const MAX_FOV = 150.0
const MIN_FOV = 68.0

#These two Constants dictate how far down and up the Player Camera can look.
const _MIN_X_ROTATION_DEGREES: float = -89.0
const _MAX_X_ROTATION_DEGREES: float = 89.0

const _STEP_HEIGHT: float = 0.6
const _STEP_MAX_SLOPE_DEGREE: float = 70
const _WALL_MARGIN: float = 0.001
const _JOYSTICK_MOVEMENT_THRESHOLD: float = 0.2 #Joystick Deadzone, Overrides Godot's Deadzone Implementation

signal player_dead #Once the player dies, all nodes connected to this signal will be notified.

#Decreasing these will slow down how fast Blood is reduced
var blood_reduction_rate: float #Default: 0.2
var god_blood_reduction_rate: float #Default: 0.5

var mouse_sense: float #Default 0.001
var friction: float #Default 4.0
var accel: float #Default 12.0

var accel_air: float #Default 40.0
var top_speed_ground: float #Default 15.0. Returns 30.0 if 'is_super_speed_power_active' is true
var player_slide_max_speed : float #Default 30.0, Returns 45.0 if 'is_super_speed_power_active' is true

var top_speed_air:float #Default 2.5

var lin_friction_speed: float #Default 10.0

#Increasing this will let you jump higher.
var jump_force: float #Default 14.0
var projected_speed: float #Default 0.0

#Indicates if the Player was on the floor the previous frame/tick.
var grounded_perv: bool #Default true

#Indicates if the Player is currently on the floor.
var on_floor: bool #Default true
var wish_dir: Vector3 #Default Vector3.ZERO

#Stores the Player's last position from the last tick to interpolate movement smoothly.
var last_tick_global_position: Vector3 #Default Vector3.ZERO
var _recently_launched_by_launchpad: bool #Default false

var _fov_zoom_tween: Tween #Default null
var _reverse_fov_zoom_tween: Tween #Default null

var _aim_allowed: bool #Default false

#Emits a Signal when value is changed
var arrow_count: int #Default 0

const MAX_BLOOD: float = 6.0
const MAX_GOD_BLOOD: float = 6.0

func process_input_interact() -> void: #Checks if the Interact key is pressed and interacts with the Object infront of the player (e.g., Pulling a Lever)

func process_input_shoot() -> void: #Checks if the Shoot key is pressed and fires the Crossbow.
func process_attack() -> void: #Checks if the Player has an item and handles Attack Input. Calls interact_release() on release, interact() on pressed.
func process_parry() -> void: #Checks if Parrying is Enabled and Available, then performs the Parry if true.
func is_sliding_with_wall(horizontal_movement: Vector2) -> bool: #Returns if the Player is on the wall.
func update_mouse_sensitivity(new_value: float) -> void:
func init_player_in_world() -> void: #Resets and Initializes the Player, resetting any necessary variables (e.g, Powerups Enabled).
func _ready(): #Called once Scene is fully loaded, sets up the Player
func _process(delta: float) -> void: #Runs every frame, contains Blood Reduction Code
func _physics_process(delta: float) -> void: #Runs every physics tick, handles Time Sensitive Inputs (e.g, Wall Jump, Jump, Attack, Air Dash, Parry)
func get_input_vector() -> Vector2(): #Returns which key(s)/Joystick axis direction is held.
func _input(event: InputEvent) -> void: #Handles Mouse/Joystick Movement
func _on_player_model_sword_area_entered(area_or_body: Node, sword: Node) -> void: #Handles FX and SFX if Entity with HurtAndCollideComponent collides.
func _on_hurt_and_collide_component_entity_dead(_attack_that_killed: Attack) -> void: #Sets Player State to Dead and records the Killing Attack
func change_states(state: StringName, requester: Node, additional_context = null) -> void: #Sets Player Current State
func _on_wall_jump_timer_timeout() -> void: #Sets 'just_vaulted' variable to false once the Wall Jump timer finishes.
func _on_player_model_change_item_off_screen() -> void: #Unequips the current item and equips the queued Item.
func apply_friction(delta: float, moving_backward: bool) -> void: #Handles Friction and Speed Loss






```

TODO: Add the other Functions and add the 100+ other Variables 😭 