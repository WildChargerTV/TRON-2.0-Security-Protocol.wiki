# WorldModels: Overview
In a shocking turn of events, Monolith actually has very well put-together documentation in regard to WorldModels, with the only exceptions being Breakable and WorldModelDebris. So for the most part, I'll let them take this away. Minor edits have been made to remove references to NOLF and improve presentability.

### General
The naming convention should be mentioned first. There are three basic types: WorldModels, Doors, and Switches. Each of these three basic types have different movement types as prefixes describing how they behave. 
* “Rotating” means the objects will rotate around a point a specified number of degrees around each axis. 
* “Sliding” objects will move a specified number of units in a specified direction, think of the behavior of a desk drawer. 
* “Spinning” objects will spin around a point in a specified number of seconds on each axis (much like the RotatingWorldModel), think of a ceiling fans behavior. 

Each movement type has identical properties and behaves exactly the same, so when you are learning how to use a RotatingWorldModel, you are also learning the RotatingSwitch and RotatingDoor. However, even though a RotatingWorldModel can be used exactly as a RotatingDoor, you should NOT put a RotatingWorldModel where a Door should go, and vice versa. Use a Door only for Doors, use Switches only for Switches, and WorldModels for everything else. Game objects, specifically AI and Players, need to know if they are interacting with a Door, Switch, or something else.

Most basic functionality is shared for every new WorldModel object. All of the new objects have common features and properties that you can edit. They are all created the same way, they all move and rotate based on their local coordinate system, and they can all receive certain messages. “Active” WorldModels - that is, any Rotating, Sliding or Spinning objects - can also send commands to other objects, and play sounds depending on what state they are in.

### Creation
To create an instance of a WorldModel, just bind a WorldModel object to a brush (or a set of brushes). There are several property values you can edit to achieve the object you want. BlendModes is a property drop down list containing several blend operations for your WorldModel object. WorldModels can have Additive blending, they can be Chromakeyed, or they can be Translucent. None is the default BlendMode for newly created WorldModel objects. You can also edit several other properties such as visibility and solidity. If you have a fairly complex brush that the player will be walking on or moving around you may want to set the BoxPhysics flag to FALSE. You can override the surface flags set by the texture mapped to the brush(s) by simply selecting the desired surface in the SurfaceOverride property dropdown list.

Once a WorldModel is positioned and behaves as you would like you can rotate it by selecting both the object and all brushes it is bound to then select Rotate Object in the right click menu in DEdit. You can rotate the WorldModel on all axes, and in any direction. The WorldModel will now move or rotate with the same behavior around its own local coordinate system.

### Damage
All WorldModels can handle damage. Each one has a subset property labeled DamageProperties. There are several different values and flags that can all be edited to define how the WorldModel behaves when damaged. Here is a list of the properties that are included in the DamageProperties subset and what each one means:
* **HitPoints**: Number of hit points the WorldModel has when created.
* **MaxHitPoints**: Max number of hit points the WorldModel can ever have.
* **Armor**: Amount of armor that the WorldModel has when it is created.
* **MaxArmor**: Max amount of armor the WorldModel can ever have.
* **DamageTriggerCounter**: How many times the object must be damaged before the damage message will be sent.
* **DamageTriggerTarget**: Name of the object that will receive the DamageTriggerMessage.
* **DamageTriggerMessage**: Command string that is sent when the WorldModel receives damage from any source.
* **DamageTriggerNumSends**: Specifies how many times the damage message will be sent. 
* **DamageMessage**: Command string that is sent to the object that caused the damage.
* **DeathTriggerTarget**: Name of the object that will receive the DeathTriggerMessage.
* **DeathTriggerMessage**: Command string that is sent when the WorldModel has been destroyed.
* **PlayerDeathTriggerTarget**: Name of the object that receives the PlayerDeathTriggerMessage.
* **PlayerDeathTriggerMessage**: Command string that is sent when the player destroys the WorldModel.
* **KillerMessage**: Command string is sent to the object that destroys this WorldModel.
* **CanHeal**: Toggles whether the WorldModel can be healed.
* **CanRepair**: Toggles whether the WorldModel can be repaired.
* **CanDamage**: Toggles whether the WorldModel can be damaged.
* **Mass**: Sets the mass of the WorldModel within the game.
* **NeverDestroy**: Toggles whether the WorldModel can be destroyed.

### Attachments
All WorldModels can have attachments. You can attach models, props, and other WorldModel objects. When attached to a WorldModel, objects will move and rotate with the WorldModel. To have an object attach to a WorldModel when the game loads, add the object you want to attach and position it in DEdit. Enter the name of the Object you want to attach in the Attachments property field, you can have as many objects attached to a WorldModel as you want. List all the objects you want attached separated by a semicolon (ex. Prop1; Prop2; SlidingWorldModel0). During runtime of the game, you can attach and detach objects through messages.

### States
All “Active” WorldModel objects (Rotating, Sliding, and Spinning) have different states they go through. These states are: PowerOn, On, PowerOff, Off. Doors have similar states with different names: Opening, Open, Closing, Closed. By default, all objects start in the ‘Off’ (or ‘Closed’) state (this can be changed in the Options property subset). When positioning and rotating the object in DEdit, you are setting its ‘Off’ position. By entering in values for the Movement or Rotation properties, you are setting how and where the object will move to when fully ‘On’ or ‘Open’. Sliding WorldModel objects will be moving in the direction you specified while in the ‘PowerOn’ state, and when they have moved to the distance you specified they are considered ‘On’. While moving back to their original position and rotation, they are in the ‘PowerOff’ state, and when they have reached their original position and are at rest, they are considered ‘Off’. Rotating and Sliding objects will stay still in their ‘On’ positions and rotations, but SpinningWorldModels will continue to spin at the specified rotations per second while ‘On’. 

### Messages
All WorldModels can receive `ATTACH` and `DETACH` messages sent from other objects. To send an `ATTACH`, just send a message to a WorldModel like you would other objects, and enter the name of the object you want to `ATTACH` (Ex. `msg WorldModelName (ATTACH Prop0)`). Only one object can be attached at a time using this method. When another `ATTACH` message is sent to the same WorldModel, the first attachment is detached, and the new object is attached. To detach the object, you attached with an `ATTACH` message, send the object a `DETACH` message. `DETACH` takes no additional parameters (Ex. `msg WorldModelName DETACH`).

All “Active” WorldModel objects (Rotating, Sliding, and Spinning) can also receive messages to turn ‘On’ and ‘Off’.  Messages that “Active” WorldModels can receive are:
* `ON`:  If not already in the On or PowerOn states, puts the WorldModel in the PowerOn state.
* `TRIGGERON`: same as ON
* `OFF`:  If not already in the Off or PowerOff states, puts the WorldModel in the PowerOff state.
* `TRIGGEROFF`:  same as OFF
* `TRIGGER`: Toggles the state.  Basically the same as when a player presses use against this object.  If the WorldModel is in the ‘On’ or ‘PowerOn’ state it will immediately switch to ‘PowerOff’.  If it’s in the ‘Off’ or ‘PowerOff’ state, then it will switch to ‘PowerOn’.
* `LOCK`: Locks the object.  Once locked the object cannot be activated.
* `UNLOCK`:  Unlocks the object so it can now be activated by the player and messages.

These messages take no other parameters. For example, to toggle a SpinningWorldModel's current state, you would use: `msg SpinningWorldModelName TRIGGER`.

### Options
All “Active” WorldModel objects (Rotating, Sliding, and Spinning) have several options that can be changed in the Options property subset group. These control how interactive the objects are and set some behavior. Both PlayerActivate and AIActivate let the object know who, if anybody, can turn them ‘On’ or Close them. If these are FALSE, then only other objects can interact with it by sending it messages. If PlayerActivate is TRUE, then a player can trigger the object by pressing “use”. StartOn, when TRUE, puts the object in the PowerOn or Opening state as soon as the game loads. TriggerOff toggles weather or not the object can be turned off. RemainOn, if TRUE, will keep the object in its’ ‘On’ state until told to turn off, either by the player or another object. Locked, when TRUE, will start the object off as being locked. While Locked the object cannot turn on or off until it is unlocked through a message. Waveform is a dropdown list of movement types that the object will use to rotate or move.  

### Commands
All “Active” WorldModel objects (Rotating, Sliding, and Spinning) can send commands based on what state they are in. There are 5 commands listed in the Commands property subset group: `OnCommand`, `OffCommand`, `PowerOnCommand`, `PowerOffComand`, `LockedComand`. Doors have similar commands with different names: `OpenCommand`, `ClosedCommand`, `OpeningCommand`, `ClosingCommand`. Each command line can have multiple commands entered, separated by semicolons, and each one will be executed every time the WorldModel object first enters the corresponding state. To have a command executed as soon as on object is activated - either by the player pressing “use”, or by receiving an ‘On’ message - simply enter the command in the PowerOnCommand or OpeningCommand line. If you would like a command executed at the end of an objects movement or rotation, enter it in the OnCommand line. The LockedCommand will be executed if the object is locked and a player or message tries to activate it.

### Sounds
All “Active” WorldModel objects (Rotating, Sliding, and Spinning) can play sounds based on what state they are in. There are 5 sounds listed in the Sounds property subset group: PowerOnSound, OnSound, PowerOffSound, OffSound, LockedSound. Doors have similar sounds with different names: OpeningSound, OpenSound, ClosingSound and ClosedSound. Other properties that can be edited in this subset group are: the relative sound position, the radius the sound fades off to, and weather or not the sounds will loop. The LockedSound will _never_ loop. Each sound is a single .wav file that is easily picked through a browser. The sounds will start playing every time the WorldModel object first enters the corresponding state. To have a sound start playing every time the object starts to turn off or close enter it in the PowerOffSound or ClosingSound. The LockedSound will play if the object is locked and the player or a message tries to activate it.

### Animated Lightmaps
All “Active” WorldModel objects (Rotating, Sliding, and Spinning) can have animated lightmaps associated with their movement or rotation. To create animated lightmaps, you must first add a KeyframerLight object. Set the properties of the KeyframerLight as desired, and then position it close to the WorldModel object you would like to lightmap (if it’s a directional light, then make sure the light is pointed in the right direction). Setting ShadowMap to FALSE typically looks much better. Once the KeyframerLight is set, just type the name of the KeyframerLight object in the ShadowLights property. You can enter up to 8 lights in the ShadowLights property separated by semicolons. Now just enter the number of frames you would like to have in the animation, up to 128. Sometimes less frames actually look better but experiment and use what works best. **Remember that more animations and more frames in the animations is a real memory hog. Too many animated lightmaps is also a real frame rate killer!**

## WorldModel

### Features
This is the basic “non-active” WorldModel object. It does not move or rotate, does not play any sounds, and cannot execute any commands. Like all of the new objects, this can handle Attachments, can have BlendModes, has Damage properties, and a surface type can be selected.

### Use
Any place where you need a stationary WorldModel, this is the object you should use. An example would be a desk that you want to damage, or to be able to handle attachments. This object is also very well suited for keyframing. If you want a keyframed WorldModel object, you should use this object.

### Creation
This object is created normally. Simply bind this object to a brush (or groups of brushes), and then edit the properties as fit.

### Damage
This object can handle damage. Edit the DamageProperties subset to define behavior.

### Attachments
This object can handle attachments. Enter all the objects you want attached to the WorldModel, separated by a semicolon, in the Attachments property.

### States
None – this object does not move or rotate, so there is no need for states.

### Messages
WorldModels can receive these messages.
* `ATTACH`: Attaches the object specified in the message.
* `DETACH`: Detach the object attached with the `ATTACH` message.

### Options
None – the player and AI cannot activate this object. It has no movement or rotation properties.

### Commands
None – this object cannot execute any commands.

### Sounds
None – this object cannot play any sounds.

## Breakable

## RotatingDoor

## RotatingSwitch

## RotatingWorldModel

### Features
This WorldModel can rotate around a point a specified number of degrees around each axis. The player can interact with this object, or it can be controlled only through other objects. Sounds can be played & commands can be executed when certain states are reached. Like all of the new objects, this can handle Attachments, can have BlendModes, has Damage properties, and a surface type can be selected. This WorldModel can also have an animated light map associated with it.

### Use
Any place you want a WorldModel that should swing like it is hinged to a wall. Kitchen cabinets or window shutters are a good example of what these can be used for, but of course there are many uses.

### Creation
This object is created normally. Simply bind this object to a brush or group of brushes. To set its rotation properties, just edit the vector labeled RotationAngles, and either position the bound object where you would like it to rotate around, or link it to a Point object positioned where you want the object to rotate around. Enter the number of degrees, positive or negative, around each axis you would like this object to rotate. Using the kitchen cabinet as an example, you would create your brush in the closed position, bind a RotatingWorldModel to the brush, move the bound object to either the left or right edge of the brush, and then edit the vector (0.0 140.0 0.0). This cabinet door will now open out 140 degrees.

### Damage
This object can handle damage. Edit the DamageProperties subset to define behavior.

### Attachments
This object can handle attachments. Enter all the objects you want attached to the RotatingWorldModel, separated by a semicolon, in the Attachments property.

### States
* **On**:  When the RotatingWorldModel as fully rotated to the degree amounts specified in the RotationAngles property, it is considered ‘On’.
* **PowerOn**:  While rotating towards the ‘On’ position it is considered to be in the ‘PowerOn’ state.
* **Off**:  By default RotatingWorldModels start in the ‘Off’ position, and are considered ‘Off’ while in this position.
* **PowerOff**:  While rotating from the ‘On’ position towards the ‘Off’ position theRotatingWorldModel is in the ‘PowerOff’ state.

### Messages
A RotatingWorldModel can receive these messages.
* `ATTACH`: Attaches the object specified in the message
* `DETACH`: Detach the object attached with the ATTACH message.
* `ON`: If not already in the On or PowerOn states, puts the WorldModel in the PowerOn state.
* `OFF`: If not already in the Off or PowerOff states, puts the WorldModel inthe PowerOff state.
* `TRIGGER`: Toggles the state. Basically the same as when a player presses use against this object. If the WorldModel is in the ‘On’ or ‘PowerOn’ state, it will immediately switch to ‘PowerOff’. If it’s in the ‘Off’ or ‘PowerOff’ state, then it will switch to ‘PowerOn’.
* `LOCK`: Locks the object. Once locked, the object cannot be activated.
* `UNLOCK`: Unlocks the object, so that it can now be activated by the player and other messages.

### Options
A RotatingWorldModel can have these options edited.
* **PlayerActivate**: Toggles if the Player can interact with the RotatingWorldModel or not.
* *StartOn**: When TRUE, the RotatingWorldModel is in the ‘On’ position at load time.
* **TriggerOff**: Toggles weather or not the player can directly turn a RotatingWorldModel ‘Off’.
* **RemainOn**: If this is TRUE, the RotatingWorldModel will stay in the ‘On’ position until directly told to turn off, either by a player or a message.
* **ForceMove**: When TRUE, the RotatingWorldModel will rotate through the player and other objects.
* **Locked**: Toggles weather this object starts locked or not.
* **RotateAway**: If TRUE, the RotatingWorldModel will swing away from the player.
* **Waveform**: Defines how the object Rotates.

### Commands
A RotatingWorldModel can send these commands when in the corresponding state.
* `OnCommand`
* `OffCommand`
* `PowerOnCommand`
* `PowerOffCommand`
* `LockedCommand`

### Sounds
A RotatingWorldModel can play these sounds when in the corresponding state.
* PowerOnSound
* OnSound
* PowerOffSound
* OffSound
* LockedSound

### Animated Lightmaps
This object supports animated light maps.

## SlidingDoor

## SlidingSwitch

## SlidingWorldModel

## WorldModelDebris
