Welcome to the release notes for this Engine. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v2.0.0

**Whats New:**

**Feature/Polish:**
* Make tk-framework-locking an optional dependency
* Removed the about app and created software_credits files in each app/engine/framework repo
* Change hooks from tk-multi-breakdown, tk-multi-loader2, tk-multi-snapshot, tk-multi-workfiles2 and tk-multi-shotgunpanel to match existing Shotgun tk-default-config2 hook structure
* Made some minor improvements in the structure and readability of the code:
* Remove unnecessary code in hooks
* Add custom exception for errors
* Improve method for creating apps menu
* Move common operations from engine to tk_vred/operations.py
* Implemented dynamic Shotgun menu loading
* Improved popup notification when loading in multiple files from the Loader
* Moved SHOTGUN_ENABLE definition from vred_bootstrap to startup script
* Moved VRED_SCRIPT_PLUGINS from vred_bootstrap to startup script
* Remove compute_args from python/startup/vred_bootstrap.py
* Remove the unnecessary pyside folder from resources
* Replace tank command with the newer sgtk command
* Move icons to icons folder
* Replace product token with code_name token
* Add sg_uploaded_movie for each Version from Publisher via VRED
* Remove hard coded path for VRED to access LMV translator

**Fixed Bugs:**

Fixed some issues and made some improvements regarding publishing
VRED menu doesn't have the same comportment in an Asset or CustomEntity context [SHOT-2671]




# v1.0.1
First release of VRED engine.

