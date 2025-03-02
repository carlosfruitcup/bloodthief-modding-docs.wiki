This page goes over all the Gameplay Components in the game.
Most are used by the Player, some are used by Enemies or both.
(Still a WIP)

## Hurt and Collide
Hurt and Collide is a component that handles Hurt, Health and Death.
Every Enemy, including the Player uses Hurt And Collide.

#### Classes

```GDScript
extends Area3D

class_name HurtAndCollideComponent

class HitResult:
    var was_blocked: bool #Default:  false
    var was_ignored_due_to_immunity: bool #Default:  false
    var was_parried: bool #Default:  false
    var killed_target: bool #Default:  false

```

### Signals

```GDScript
signal entity_dead(attack_that_killed: Attack)
signal knocked_back(attack_that_knocked_back: Attack)
signal knocked_up(attack: Attack)
signal blocked_attack(attack: Attack)
signal health_changed(new_health: int)
signal taking_damage(attack: Attack, new_health: int)
```

### Variables

```GDScript
##Floats
var max_health : float #Default: 3

#Essentially I-Frames
var hit_cooldown_time : float #Default: 0.5

#'current_health' does not get set to max health on _ready(), maybe the entity handles that?
var current_health : float #Default: 1

##Bools
var is_player : bool #Default: false
var blocks_air_dash: bool #Default: false


##Misc.
#Attacks the Entity is immune to 
var _immunities: Array[Attack.DamageType] #Default: []
var shield_component : ShieldComponent #Default: Gets ShieldComponent or null with 'get_node_or_null("../ShieldComponent")'
```


### Methods

#### Intialization

```GDScript
func _ready() -> void: #Creates and sets cooldown_timer to a new Timer, setting 'wait_time' to hit_cooldown_time, 'one_shot' to true and 'autostart' to false
```

#### Health

```GDScript
##Void
func set_health(health: float) -> void: #Sets 'current_health' to health or 'max_health' if health is greater than 'max_health'
func reset_health_to_max() -> void: #Resets health to max with 'set_health'

##Bools
func has_full_health() -> bool: #Returns if 'current_health' is equal to 'max_health'
func is_dead() -> bool: #Returns if current_health is less or equal to 0
```

#### Immunities

```GDScript
func is_immune(attack: Attack) -> void: #Returns if 'attack' is in '_immunities'
func set_immunities(immunities: Array[Attack.DamageType]) -> void: #Sets '_immunities' to immunities
func clear_immunities() -> void: #Sets '_immunities' to []
```

#### Knockback

```GDScript
func knock_back(attack: Attack) -> void: #Emits 'knocked_back' signal.
func knock_up(attack: Attack) -> void:  #Emits 'knocked_up' signal.
```

#### Static

```GDScript
static func _blocked() -> HitResult: #Creates and Returns a new HitResult with 'was_blocked' to true
static func _immune() -> HitResult: #Creates and Returns a new HitResult with 'was_ignored_due_to_immunity' to true
static func _default(killed_me : bool) -> HitResult: #Creates and Returns a new HitResult with 'killed_target' to true
static func _parried() -> HitResult: #Creates and Returns a new HitResult with 'was_parried' to true
```


#### Important

```GDScript
#_should_shield_attack:
#==Returns==
#false if attack from Godly Player,
#true if 'attack' is an air dash or blocks air dash 
#If shield_component is not null and is shielded
func _should_shield_attack(attack: Attack) -> bool:

#get_hit:
#==Returns==
#'_immune()" if Entity is immune with 'is_immune()'
#'_blocked()" and emits 'blocked_attack' signal with '_should_shield_attack()'
#'_parried()' if attack.is_parryable and player.parry_area.is_parrying
#'_default(is_dead())'

#==If Entity is NOT Player==
#Reduces 'current_health' by 'attack.damage'
#Starts 'cooldown_timer'
#Emits 'Signals.player_hit_enemy' signal
#Emits 'health_changed' and 'taking_damage' signal
#Emits 'entity_dead' signal if current_health is less or equal to 0

#==If Entity IS Player== 
#If 'player.god_blood_amount' greater than 0, sets 'player.god_blood_amount' to 0
#Otherwise, reduces 'player.blood_amount' by 'attack.damage'
#Emits 'taking_damage' signals
#Emits 'entity_dead' signal if current_health is less or equal to 0
#Starts 'cooldown_timer'
func get_hit(attack: Attack) -> HitResult:
```


