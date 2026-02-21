# Welcome to the FasterPlayables wiki!

## Installation
- click the tags and download the zip file
- extract the .zip file into your godot project

## Usage
<img width="1109" height="557" alt="image" src="https://github.com/user-attachments/assets/35865a75-3461-4562-b85f-2e0dc00991d6" />
FasterPlayables plugin implements the Playables node which is a node derived from the CharacterBody3D node
It uses CharacterBody3D for its built in collision resolution and its other variables used for collision state detection. 

Playables generally used to be a character controller for the player. It handles things like movement well and has a couple of features like: 
- walking 
- falling 
- wallriding
- sliding

With all the same implementation as Breakthough. 

# Initial Scene setup

<img width="391" height="148" alt="image" src="https://github.com/user-attachments/assets/1e4f99e0-6a61-4c77-a686-e13f045db924" />

<img width="1200" height="133" alt="image" src="https://github.com/user-attachments/assets/8046656e-9a20-4b7c-8e4a-4c7b91d5c653" />

- Create a scene with the Playables node as the root
- Create a CollisionShape3D and a Camera3D node
- Set CollisionShape3D as a Capsule (plugin assumes this)
- Add both Camera3D and CollisionShape3D as their respective paths in the Playables Node

# Basic Script

```gdscript
extends Playables

func _ready() -> void:
	init()
	Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _process(delta: float) -> void:
	SetInputDirection(Input.get_vector("LeftSide", "RightSide", "Forwards", "Backwards"))
	SetCrouchFlag(Input.is_action_pressed("Crouch"))
	SetJumpFlag(Input.is_action_pressed("Jump"))
	SetSprintFlag(Input.is_action_pressed("Sprint"))
	PhysTick(delta, 0)
```

Create a script for your Playables Node, you may just copy and paste this inside your script, keep in mind the input mapping is assuming the names you see so adjust as you see fit. 

the SetCrouchFlag(), SetJumpFlag(), and SetSprintFlag()
are functions to update specific variables inside of the plugin you may disable this as you see fit

PhysTick(delta, 0) includes all of the movement processes inside the plugin
0 is used as the current iteration count its just boilerplate bro dw bout it. 

more functionality in the works friends. 

