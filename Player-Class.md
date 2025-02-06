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


var mouse_sense: float #Default 0.001, this Variable seemingly is unused. To change the Sensitivity, change 'look_sensitivity'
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

var speed: float #Default 10.0
var air_dash_speed: float #Default 70.0
var dash_through_airborne_enemy_speed: float #Default 30.0
var swim_speed: float #Default 5.0
var jump_velocity: float #Default 4.5
var sideways_lean_speed: float #Default 20
var sideways_lean_amount: float #Default 3
var forward_lean_amount: float #Default 1
var forward_lean_speed: float #Default 20
var look_sensitivity: float #Default 0.01
var slide_multiplier: float #Default 2.0
var bouncy_dash_enabled: bool #Default false
var set_arm_fov: bool #Default false
var enable_parry: bool #Default false

#Seemingly Unused Variables? Begin
var slide_state: StateMachineState
var crouch_state: StateMachineState
var in_air_state: StateMachineState
var on_ground_state: StateMachineState
var air_dash_state: StateMachineState
var dead_state: StateMachineState
var in_water_state: StateMachineState
var dog_paddling_state: StateMachineState
var wall_run_state: StateMachineState
var free_cam_state: StateMachineState
#Seemingly Unused Variables? End

##Object References
var mesh: MeshInstance3D
var air_dash_component: AirDashComponent
var item_raycaster: RayCast3D
var water_raycaster: RayCast3D
var water_ceiling_collision_shape: CollisionShape3D
var water_below_head_raycaster: RayCast3D
var water_ledge_above_head_raycaster: RayCast3D
var water_ledge_raycaster: RayCast3D
var pivot: Node3D
var original_pivot_position: Vector3
var player_model: PlayerModel
var player_model_target: Node3D
var wall_jump_timer: Timer
var jump_cooldown_timer: Timer
var main_collider: CollisionShape3D
var dash_collider: CollisionShape3D
var crouch_collider: CollisionShape3D
var hurt_and_collide_component: HurtAndCollideComponent
var hurt_collider: CollisionShape3D
var hurt_crouch_collider: CollisionShape3D
var blue_filter: ColorRect
var powerup_filter: ColorRect
var damage_filter: RectFlasher
var pick_up_filter: RectFlasher
var white_filter: RectFlasher
var restart_filter: RectFlasher
var player_health_ui: PlayerHealthUI
var air_dash_cross_hair: AirDashCrossHair
var heart_beat_player: HeartBeatPlayer
var trauma_camera_shaker: CameraShaker
var slide_camera_shaker: CameraShaker
var mega_camera_shaker: CameraShaker
var arrow_target: Node3D
var state_machine: StateMachine
var sword_collider: CollisionShape3D
var left_wall_shape_cast: ShapeCast3D
var left_wall_ray: RayCast3D
var right_wall_shape_cast: ShapeCast3D
var right_wall_ray: RayCast3D
var close_to_ground_ray_cast: RayCast3D
var stick_to_ground_moveable_ray_cast: RayCast3D
var camera: Camera3D
var sword_camera: Camera3D
var ceiling_shape_cast: ShapeCast3D
var ledge_climb_ceiling_shape_cast: ShapeCast3D
var on_ground_ray: RayCast3D
var parry_box: CollisionShape3D
var parry_area: PlayerParryArea
var arrow_parry_reflect_ray: RayCast3D
var parry_cooldown_timer: Timer
var ledge_climb_component: LedgeClimbComponent
var un_crouch_shape_cast: ShapeCast3D
var pause_screen_control: PauseScreen
var ground_pound_lines: GroundPoundLines
var ground_pound_impact_rings: GroundPoundImpactRings
var ground_pound_component: GroundPoundComponent
var powerup_component: PowerupComponent
var speed_lines: ColorRect
var hand_crossbow: HandCrossbow
var explosive_air_dash_component: ExplosiveAirDashComponent
var toast_controller: ToastController
var crossbow: Node3D
var dither_effect: ColorRect
var artifact_hud: ArtifactHud
var launch_timer: Timer


var _aim_allowed: bool #Default false

#Emits a Signal when value is changed
var arrow_count: int #Default 0

const MAX_BLOOD: float = 6.0
const MAX_GOD_BLOOD: float = 6.0

#Stores the last time the Player gained Blood as Unix time
var _last_blood_gain_time : float #Default 0.0

#When the value is changed, sets '_last_blood_gain_time' to the current time and emits a signal when changed
var blood_amount: float #Default: 0.0

var god_blood_amount: float #Default 0.0

var _player_model_target_transform_prev: Transform3D
var _player_model_target_transform_current: Transform3D
var _should_update_player_model_transform: bool #Default false
var _player_model_target_position_y: float #Default 0.0


var is_face_underwater: bool #Default false
var is_body_underwater: bool #Default false

var is_ready: bool #Default false
var is_dead: bool #Default false
var equipped_item: Item #Default null

var queued_item: Item #Default null
var item_bag: Array #Default []
var equipped_item_bag_index: int #Default -1
var player_base_fov: float #Default 0.0

var gravity: float #Grabs the default gravity using ProjectSettings.get_setting()
var velocity_y: float #Default 0.0
var just_vaulted: bool #Default false

var is_crouching: bool #Default false

var attack_button_just_pressed: bool #Default false
var parry_button_just_pressed: bool #Default false
var jump_button_just_pressed: bool #Default false
var jump_button_is_pressed: bool #Default false
var jump_button_just_released: bool #Default false
var wall_jump_button_just_pressed: bool #Default false
var wall_jump_button_is_pressed: bool #Default false
var wall_jump_button_just_released: bool #Default false
var air_dash_button_just_pressed: bool #Default false

var current_state_name: String #Default ""

var is_slide_powerup_active: bool #Default false
var is_unlimited_blood_powerup_active: bool #Default false
var is_super_speed_powerup_active: bool #Default false
var is_exploding_air_dash_powerup_active: bool #Default false

var is_sliding_input_pressed: bool #Default false
var is_sliding: bool #Default false

var on_ground_this_frame: bool #Default false
var on_ground_last_frame: bool #Default false
var snapped_last_frame: bool #Default false
var snapped_this_frame: bool #Default false
var is_airdashing: bool #Default false

var end_powerup_timer: Timer #Default null

var can_parry: bool #Default true

var latest_step_check_result: StepCheckResult #Default null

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
func _on_player_model_sword_area_entered(area_or_body: Node, sword: Node) -> void: #Handles FX and SFX if Entity with HurtAndCollideComponent collides and their current state.
func _on_hurt_and_collide_component_entity_dead(_attack_that_killed: Attack) -> void: #Sets Player State to Dead and records the Killing Attack using 
func change_states(state: StringName, requester: Node, additional_context = null) -> void: #Sets Player Current State
func _on_wall_jump_timer_timeout() -> void: #Sets 'just_vaulted' variable to false once the Wall Jump timer finishes.
func _on_player_model_change_item_off_screen() -> void: #Unequips the current item and equips the queued Item.
func apply_friction(delta: float, moving_backward: bool) -> void: #Handles Friction and Speed Loss
func apply_acceleration(acceleration: float, top_speed: float, delta: float, sliding: bool) -> void: #Accelerates the Player
func ground_move(delta: float, moving_backward: bool, top_speed: float, sliding: bool) -> void: #Handles Player Speed
func jump_ready() -> bool: #Returns if the Jump Cooldown is finished and if a launchpad hasn't been used recently
func air_move(delta: float) -> void: #Handles Air movement
func clip_velocity(normal: Vector3, overbounce: float, _delta: float) -> void: #Caps the Player's Velocity
func play_sword_sound() -> void: #Plays the Sword Swing SFX using FMODService.play_non_positional_event()
func toggle_main_colliders(enabled: bool) -> void: #Toggles Hurtbox and Hitbox's Disabled state
func is_looking_into_water() -> bool: #Returns if the water_raycaster.get_collider() returns an object.
func is_body_fully_in_water() -> bool: #Return's if the water_below_head_raycaster.get_collider() returns an object.
func _on_hurt_and_collide_component_taking_damage(attack: attack, new_health: int) -> void: #Flashes the screen upon taking damage using damage_filter.flash()
func increase_health(amount: int) -> void: #Increases Health using hurt_and_collide_component.set_health()
func pickup_flash() -> void: #Checks if Screen Flash is enabled, if true Flashes the screen with pick_up_filter.flash()
func white_flash(flash_time: float, ease_type: Tween.EaseType, trans_type: Tween.TransitionType) -> void: #Checks if Screen Flash is enabled, if true Flashes the screen with white_filter.flash()
func restart_flash() -> void: #Checks if Screen Flash is enabled, if true Flashes the screen with restart_filter.flash()
func damage_flash() -> void: #Checks if Screen Flash is enabled, if true Flashes the screen with damage_filter.flash()
func has_full_health() -> bool: #Returns if Player has full health using hurt_and_collide_component.has_full_health()
func init_weapons() -> void: #Initializes the Weapons in the Player's hand
func set_equipped_sword_artifact() -> void: #Equips the currently equipped artifact
func make_iem_equippable(item_type: Item.ItemType) -> void: #Makes the item within item_bag with the specified ItemType equippable
func start_slide_powerup(powerup_time: float) -> void: #Activates the Slide Powerup with powerup_component.add_powerup()
func start_bouncy_dash_powerup(powerup_time: float) -> void: #Activates the Bouncy Dash Powerup with powerup_component.add_powerup()
func start_powerup(powerup_type: PowerupComponent.PowerupType) -> void: #Activates a powerup with powerup_component.add_powerup()
func update_fov(fov: float) -> void: #Sets the Camera and Viewport FOV to the specified FOV
func start_fov_zom() -> void: #If FOV Zoom is Enabled, the FOV is tweened with '_fov_zoom_tween'
func reverse_fov_zoom() -> void: #If FOV Zoom is enabled, the FOV is set back to normal with '_reverse_fov_zoom_tween'
func _tween_update_fov(new_fov: float) -> void: #Sets 'camera.fov' to new fov
func _on_parry_cooldown_timer_timeout() -> void: #Sets 'can_parry' to true
func move_and_slide_handling_stairs(delta: float) -> void: #Handles Stairs Movement
func apply_gravity(delta: float) -> void: #Applies Gravity to the Player
func _update_player_model_target_transform() -> void: #Sets '_player_model_target_prev' to the last position stored and '_player_model_target_current' to the current position
func _apply_camera_and_model_smoothing(delta: float) -> void: #Interpolates the player model position
func is_above_moving_mover() -> bool: #Returns if the Player is close to the ground using 'close_to_the_ground_ray_cast.get_collider()'
func _step_check(delta: float, step_check_result: StepCheckResult) -> bool: #Returns if the Player has collided with a step
func _test_motion(t: Transform3D, motion: Vector3, result: PhysicsTestMotionResult3D) -> bool: #Debug Function
func wall_check(side: WallSide, result: WallCheckResult = null) -> bool: #Returns if the player is on 'WallSide.RIGHT' or 'WallSide.LEFT'
func _set_up_aiming() -> void: #Sets '_aim_allowed' to false and true after 0.1 seconds.
func can_enter_free_look_cam_mode() -> bool: #Returns if the Game is in Debug Mode or has "cmd_console"
func handle_quick_restart() -> void: #Calls init_player_in_world() or pushes an error is running in Godot Editor
func get_empirical_velocity(delta: float, slope_only: bool = true) -> Vector3: #Returns the Velcoity between the current position and 'last_tick_global_position' divided by delta

#Note: These Functions do not have a defined Return Type, I am going off by the code
func get_up_down_look_amount() -> float: #Returns up and down look amount
func is_godly() -> bool: #Returns if 'god_blood_amount' is greater than 0
func play_parry_effects() -> void: #Plays Parry SFX with FMODService.play_non_positional_event() and flashes the screen
func set_up_streamer_mode_settings() -> void: #Sets the Streamer Mode settings with GameManager.set_up_streamer_mode_settings()
func launch() -> void: #Sets '_recently_launched_by_launchpad' to true, start a timer and emits 'player_launched_on_launchpad'
func _on_launch_timer_timeout() -> void: #Sets '_recently_launched_by_launchpad' to false and prints "Not recently launched"
func just_launched() -> bool: #Returns _recently_launched_by_launchpad
```

