# Export your blender

## Location of all scripts:
All scripts and libraries needed are located in the folder scripts in the URobInt project.

## Import the library
If not already done, import the Yaml python package in blender(path: blender/version(3.2 or 2.4)/python/lib) and copy it here (there should be 3 folder 'yaml' , 'PyYAML-6.0.dist-info' , '_yaml')
>Tips: To find the path of blender :   
> 1) open the console                                              
> <img src="images/consoleBlender.png" width='60%'>
> 2) with the console open                            
> <img src="images/blender_path.png" width='80%'>
 

## Export your environnement
After the setup of the library yaml in Blender :

1) go to 'scripting'(top bar) 
<img>
2) 'Text' (top bar of the text editor) select 'Open' and open the script 'export_from_blender.py'

2 Changes needed to adapt to your project: 

1) line 6 : 'mesh_root_path'  the place where you project while be exported
2) line 7 : root = bpy.data.scenes["_YourSceneName_"].collection

> Tips : 
> 1) You can see scene name in the top right corner
> 2) You can hide categories before the export if you dont want to export them by excluding them from the viewlayer (case next to the categories name)
 or hiding them in viewport (eyes next to the categories name). You can't hide mesh from the export only categories   

**If you use camera in blender put them in categories and hide the categories before launching the script.**

After that, use the 'run script' button (play button in the top bar) and all your meshes will be export in the fbx (and obj and stl) format

## Issues resolution : 
### _error saying that the yaml librairy is not found._

Solution :  

> Try to open the blender where you put in library in and then open the project you want to export instead of opening directly your project.

<!-- 
If there is an error saying that the yaml librairy is not found. Try to open the blender where you put in library in and then open the project you want to export instead of opening directly your project. -->