NOTE: This document will cover the specifics to VRED, (above and beyond the default Publisher)
For all Publisher related content, see the [official docs](https://developer.shotgunsoftware.com/tk-multi-publish2/).

# Publishing VRED Scene

# Creating a Version

# Publishing Renders
If your VRED file is already saved into Shotgun, you will notice the VRED Render Settings (the "Filename") will point into a Shotgun managed directory. Renders will be stored in a folder based on the version number in your file name. Every time you save the file with Shotgun a new increment is made, and any existing renders will be associated with previous file versions, until you generate a new render.  

![image](https://user-images.githubusercontent.com/17154745/81011762-7a4d2900-8e26-11ea-8eea-dbba52cf360f.png)

When its time to Publish the VRED file, if there are rendered images or image sequences in this path, Shotgun will give you the option to Publish the renders as well. By clicking on the VRED Render object you can also leave a description specifically for this render. This is useful if these rendered images are going to another department or user. 

![image](https://user-images.githubusercontent.com/17154745/81014561-111be480-8e2b-11ea-8b04-c1108d934602.png)


# Publishing VRED Geometry
You can Publish VRED geometry (living at the root level) to Shotgun. If you want to re-use geometry later, select these components during the Publish process to publish to Shotgun along with your VRED scene.

![image](https://user-images.githubusercontent.com/17154745/81014913-bd5dcb00-8e2b-11ea-87e3-bc3d17b93ed9.png)
