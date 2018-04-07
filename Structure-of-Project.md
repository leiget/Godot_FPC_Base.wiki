# Project Directory Structure
The project folder structure looks like this:

* Godot_FPC_Base
    * blends/
        * Contains the Blender files of imported meshes:
            * “base.blend” contains the level geometry.
            * “FPC_Base_Mesh” contains the player character’s basic mesh geometry.
    * coll_shapes/
        * Contains any collsion shapes.
“invisible_walls.shape”
The invisible walls around the level geometry. This is here because I don’t want any visible geometry, so I just made the walls in Blender, exported them as “.dae” files, created a collision shape in Godot from it, saved it, and deleted the mesh node.
“Shape_Capsule.shape”
The capsule collision shape for the player.
dae/
The exported dae files for level geometry and other things.
documents/
Contains documents pertaining to credits of assets used, asset licenses, and this manual.
environment/
Contains the default environment for the project.
It has been set as such in the “Project Settings” in the editor, so any new scene created in this project will have it, by default.
Can be overridden by a “WorldEnvironment” node, of course.
fonts/
Contains fonts used in this project.
Only contains the “Almanack” font.
scenes/
Contains all the scenes used in the project.
Has the base level scene, the Godette model, the player scene, and the main scene that everything is run from.
DEBUG/
Contains scenes useful for debugging if you are experiencing problems or are coding new features.
Contains the collision sphere and position visualization axis scenes.
scripts/
Contains all scripts for things like the player, elevator platforms, scene initialization, the spheres that can be pushed by the player, GUI and DEBUG elements.
DEBUG_Elements/
Scripts for the collision spheres and position visualization axis.
GUI_Elements/
Scripts for the GUI elements, which are really just the cross hair, it’s red circle, and the debug label.
textures/
dark_metal_01/
A metal texture I made.
You can use it however you want.
godette
A model from SirRichard94 of Godette, the unofficial Godot mascot.
hdr
Contains a free HDRi from HDRI Haven.
HUD
HUD textures.
Just the cross hair and its red circle.
Imperfections
An imperfection texture I made with GIMP.
You can use it however you want.
reference_textures
Contains any textures to be used as reference.
Just a image that has two lines intersecting at the center of the screen.
xcf
The GIMP project files, just in case someone wants them.
CREDITS
Just credits some people who made assests that are used in this file.
export_presets.cfg
Godot-generated presets for exporting the project.
icon.png
The custom icon I made for the project.
LICENSE
The license of this project, which is the MIT license.
project.godot
The godot project file thing.
README.md
The GitHub readme.