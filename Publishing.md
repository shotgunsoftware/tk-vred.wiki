NOTE: This document will cover the specifics to VRED, (above and beyond the default Publisher)
For all Publisher related content, see the [official docs](https://developer.shotgunsoftware.com/tk-multi-publish2/).

# Publishing VRED Scene
Create a Published File in Shotgun that links the local VRED file.  

<img width="800" alt="Publish to Shotgun" src="https://user-images.githubusercontent.com/17154745/97917919-3da1b200-1d23-11eb-93a7-a9b935f0ee98.png">

# Creating a Version
Create a 2D Version, a visual representation or image of your VRED scene, linked to the Published File.  

<img width="800" alt="Create 2D Version Shotgun" src="https://user-images.githubusercontent.com/17154745/97917859-25319780-1d23-11eb-9dba-a5757af62412.png">

# Publishing Renders
If your VRED file is already saved into Shotgun, you will notice the VRED Render Settings (the "Filename") will point into a Shotgun managed directory. Renders will be stored in a folder based on the version number in your file name. Every time you save the file with Shotgun a new increment is made, and any existing renders will be associated with previous file versions, until you generate a new render.  

<img width="800" alt="Create VRED Renders" src="https://user-images.githubusercontent.com/17154745/81011762-7a4d2900-8e26-11ea-8eea-dbba52cf360f.png">  

When its time to Publish the VRED file, if there are rendered images or image sequences in this path, Shotgun will give you the option to Publish the renders as well. By clicking on the VRED Render object you can also leave a description specifically for this render. This is useful if these rendered images are going to another department or user. 

<img width="800" alt="Publish Renders" src="https://user-images.githubusercontent.com/17154745/81014561-111be480-8e2b-11ea-8b04-c1108d934602.png">  
