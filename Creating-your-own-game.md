# Creating your own game

## Setting up your workspace (There are probably better ways)
To setup this engine in eclipse please follow the following steps
1. Download the engine
2. Create a new project in Eclipse
3. Copy the contents of the src folder from the game engine into your projects src folder
4. Goto project settings and add the jars in the jar folder of the game engine.
5. Add the natives for your target release platform from the native folder

## Removing the example game
To remove the example game simply delete the package me.soxey6.game and add a new package called me.{YOUR_USERNAME_HERE}.game with two sub-packages called objects & scene.

After doing that simply navigate to me.soxey6.engine.Game.java and then remove the contents of initGame()

## Core concepts
The game engine is based around core concepts and features.
These are:
* Scenes
* Game Objects
* Events (To be added)
* Various managers
### Scenes
Scenes are the basis of segmenting the code. Each scene is a separate object that contains logic specific to that scene. Think of scenes as levels or menus, each being unique to themselves and executing large amounts of the code only when it is in use. Scenes act in a similar way.

Scene events will only be triggered if the Scene is focused OR if the boolean NEED_FOCUS is set to false. All code inside the scene is segmented and should be treated separate to others.

Scenes should be constructed and deconstructed when they need to be reset. Initialisation code should be put in the constructor. 

Scenes contain the following **important** variables:
* Gui gui
* ArrayList<GameObject> gameObjects
These variables are used to create any basic Scene

Gui is used to create GUI Elements like Text, buttons, and other objects available for use that is rendered after everything else making sure it is on top.

gameObjects is used to access EVERY GameObject in the scene including GUI elements. As such you can manipulate them in sort them. I would suggest NOT using this to access certain objects and instead having them sorted into smaller arrays.

To have code called at certain times you'll need to read up on ALL the pre-existing Event Hooks and register a listener on the appropriate event hook to receive the proper parameters and timing. To setup a hook please write the following code in the constructor
`this.getEventManager().registerListener(new Listener(){this.{YOUR_FUNCTION_CALLBACK_NAME});`
replacing YOUR_FUNCITON_CALLBACK_NAME with an appropriate function to accept the event.