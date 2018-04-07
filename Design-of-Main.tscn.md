This chapter explains the main scene (“**Main.tscn**”) and its scripts. Each item has the name first and its node type in parentheses.

* **Main (Spatial)**
* “**Init_Script.gd**” is attached to this node.
* **Env_and_Lights** (Spatial)
* **WorldEnvironment (WorldEnvironment)**
* Uses the “**Main_Env.tres**” file in the “**environment**” folder.
* **Sun (DirectionalLight)**
* Just the main light.
* **Base (Spatial)**
* A instance of “**Base.tscn**”.
* **Platform_Low (KinematicBody)**
* “**elevator.gd**” is attached to this node.
* Has a “**AnimationPlayer**” node which has a “Lift” animation.
* **Platform_High (KinematicBody)**
* “**elevator.gd**” is attached to this node.
* Has a “**AnimationPlayer**” node which has a “Lift” animation.
* **Big_Sphere (RigidBody)**
* “Sphere.gd” is attached to this node.
* Blue_Sphere (RigidBody)
* “Sphere.gd” is attached to this node.
* ZipBox (KinematicBody)
* “elevator.gd” is attached to this node.
* Has a “AnimationPlayer” node which has a “Lift” animation.
* FloorPlatform (KinematicBody)
* “elevator.gd” is attached to this node.
* Has a “AnimationPlayer” node which has a “Lift” animation.
* SmallStep_01 (StaticBody)
* Smallstep_02 (StaticBody)
* Smallstep_03 (StaticBody)
* BigStairs (StaticBody)
* BigStairsPlatform (StaticBody)
* GIProbe (GIProbe)
* Player (KinematicBody)
* And instance of “Player.tscn”.