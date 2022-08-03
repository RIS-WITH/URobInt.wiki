### Import your blender in Unreal

If you use the project from the git most of the parameters are already setted

Verify in the 'import_asset.py' script that in the main the path in 'importAssets()' is the one of your FBX folder creater by 'export_from_blender.py'

Put the name of your project in the 'import_asset.py' line 4 as the paramet of the scene_name 

In the bottom bar there should be a place where you can write and next to it a arrow oriented down with written 'Python' or 'Cmd' to its left. Modify the category to be python then write in the place next to it the path to your "import_asset.py" location (mine is D:\adream_models\scripts\import_asset.py)

### Recreate your blender in Unreal

Be sure to have imported the assets you want to use on the map before following this instruction, to do so look at the part "Import your blender in Unreal"

In the top left corner go to Edit->project settings then search for 'additional path' click on the '+' in the additional paths line and put the path to your 3 Yaml file
(I recommend you to use the script folder with the yaml file in the URobInt project as the path)

In the same place where you write "import_asset.py" path, write "import.py" path same for the scene_name they have to match. 

> Everytime a window asks you to name a map you can just press enter, it is highly recommended to select for the first map the folder of your maps: 'experience/'yourprojectname'/maps' to have a better organised project, for the other map the path will be keep in memory . Your whole scene should be create in different sub_level all being level of the map name after your project in the folder 'experience/'yourprojectname'/maps' in your content browser

To have the outline in VR, select the PosProcessVolume actor (you can search it in the top right corner in 'Outliner'), write array in the search bar for component. Add 3 differents array by clicking on the '+', set the all to Asset reference by clicking on choose then click on the none, a list of materials should open up, type outline in the search bar, you should have 3 different material showing up, put one to each array.

If you want to update the scene, just go to the 'empty' map in the maps folder. Delete all your level and sublevel of the scene and use the "import.py" script

