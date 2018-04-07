The main player scene file is “**Player.tscn**”. It is simply linked inside any scene you want to use it in. The “**Player.gd**” script is linked to it inside the player scene file, but you could link another script to it inside the referencing scene, if you wanted to.

## Player Scene Overview
Here’s the overview of the player’s scene file:

* **Player (KinematicBody)**
		* The main part (obviously) of the scene. Is linked against the “**Player.gd**” script.
	* **FPC_Base_Mesh (MeshInstance)**
		* The mesh.
		* Uses “**FPC_Base_Mesh.dae**”.
	* **Shape_Capsule (CollisionShape)**
		* The collision shape of the player.
		* It is a capsule primitive shape.
			* I’ve tried making a convex collision shape based on a cylinder, but it didn’t work very well. The character would keep going through walls.
			* Here’s a quote from the main programmer of Godot about this when someone asked for Cone/Pyramid/Cylinder primitive types for collision/physics bounds:
				* **“Pyramid is not a problem, but the others are not common at all on physics engines, given the SAT algorithm can't be used. They only exist in Bullet, which uses a different collision algorithm called GJK+EPA. I don't like this algorithm much because for games it's a little imprecise and requires users to set-up margins manually to all convex shapes. As such, this can't be done. Even PhysX does not support cylinders.”** - Juan Linietsky, January 2016.
			* So, basically, the algorithm used in the physics engine (I’m guessing Bullet, too, as this was written in January of 2016 and things may have changed since) best supports kinematic bodies with primitive shapes, as they fit better with the way the physics engine works. It’s usually best to use whatever the engine gives you, in general.
	* **Camera_Main (Camera)**
		* The 3D camera that is the eyes of the player.
	* **Camera2D (Camera2D)**
		* The 2D camera used for the HUD and debug information.
	* **Crosshair (TextureRect)**
		* The cross hair texture node.
	* **Crosshair_Useable (TextureRect)**
		* The red circle that shows up when the player is looking at something he can use.
	* **DEBUG (Control)**
		* The parent node for all debug information.
		* Gets shown/hidden when the user presses F3.
		* **Debug_Label (Label)**
			* The text that can be used for debug information, like showing the player’s velocity or direction.
			* Can be edited in the player script using “**Debug_Label_String = str(Whatever)**”.
			* Can be set in the player script using “**Debug_Label.set_text(Whatever)**”.
				* This already exist at the end of the file, so you really don’t need to set it twice.
		* **Instruction_Label**
			* Shows the player all the actions and what they do.

## Design of Player.tscn
The design is simple.

The “**Player**” kinematic body serves as the base node. This will do all the movement and physics. The visible 3D part of the player scene is just “**FPC_Base_Mesh**”. Note that in this node’s settings, this mesh is only visible on layer 20. In the “**Camera_Main**” node, the cull mask allows every layer but layer 20 to be shown, therefore culling out the player mesh. This is done so the player mesh doesn’t get in the way of the camera and look weird.

The “**Shape_Capsule**” node is a capsule primitive shape. This is because if a player had a box collision shape and where to turn while in a confined space, the collision shape would get stuck inside the bodies that make up the confined space.

![](https://github.com/leiget/Godot_FPC_Base/blob/master/documents/wiki_pictures/rotation_collision.png)
