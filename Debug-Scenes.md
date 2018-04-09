Here are quick explanations of the debug scenes inside the “scenes/DEBUG” folder.

# Coll_Sphere.tscn
This is just a single node, a “**ImmediateGeometry**” node with “**Coll_Sphere.gd**” attached to it. This scene is meant to be instanced through code. Be sure to emit the “**Coll_Sphere_Show**” signal inside “**Player.gd**” somewhere.

Check these links to sections of this manual for more information.

* [Init_Script.gd](https://github.com/leiget/Godot_FPC_Base/wiki/Design-of-Main.tscn#init_scriptgd)
* [Coll_Sphere.gd](https://github.com/leiget/Godot_FPC_Base/wiki/Design-of-Main.tscn#coll_spheregd)
* [Player.gd Signals](https://github.com/leiget/Godot_FPC_Base/wiki/Global-Variables-In-Depth#signals)

# Pos_Visual_Axis.tscn
This is a single “**ImmediateGeometry**” node with “**Pos_Visual_Axis.gd**” attached to it. This scene is meant to be instanced inside the editor. You do this by simply instancing it to the root node and emitting the “**Render_Pos**” signal inside “**Player.gd**”. You can attach it to whatever node you want, really. But you’ll need to edit the line inside “**Pos_Visual_Axis.gd**” that connects the “**Set_Position()**” function to whatever node you need it to connect to.

Check these links for more information:

* [Pos_Visual_Axis.gd](https://github.com/leiget/Godot_FPC_Base/wiki/Design-of-Main.tscn#pos_visual_axisgd)
* [Player.gd Signals](https://github.com/leiget/Godot_FPC_Base/wiki/Global-Variables-In-Depth#signals)