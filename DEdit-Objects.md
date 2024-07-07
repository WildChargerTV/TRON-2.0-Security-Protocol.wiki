# Objects in DEdit
DEdit Objects, as the name implies, are objects used by DEdit to determine a whole load of game attributes. A couple are even needed for a world to function properly once compiled. Object templates are referred to as Classes, of which Objects themselves are considered instances of - terminology that is generally reflective of object-oriented programming, but represented in an alternative manner. However, for the sake of simplicity, this page will refer to them as Objects, unless the context demands that the differentiation be made.

This page will house both the official descriptions of DEdit Objects as well as my own explanations that may make things easier.

## BaseClass
No official description.

A BaseClass is the root from which all other Objects are derived. The following four attributes of BaseClasses are shared across all Objects, and should be assumed to be part of them even though they are only defined here.
* **Name** (Text)
    * **Official Description**: Name of the object. The name is NOT case sensitive. Multiple objects can share the same name.
    * The official description also mentions how having multiple Objects with the same name will cause problems in NOLF, but it's not been tested whether or not any issues stemming from duplicate names persist in TRON 2.0. Given what is currently known, it is safe to allow duplicate names at this time.
* **Pos** (Vector)
    * **Official Description**: Position of the object in world coordinates.
    * The Object's XYZ position in the World.
    * **Auto Apply**: Unknown
    * **Increment**: Unknown (defaults to 0.1)
* **Rotation** (Angle Vector)
    * **Official Description**: Rotation of the object in the world (i.e., Pitch, Yaw, Roll of the object).
    * The Object's Yaw-Pitch-Roll rotation in the World.
    * **Auto Apply**: Unknown
* **RenderGroup** (Number)
    * _Not to be mistaken for the [[RenderGroup|DEdit Objects#RenderGroup]] Object._
    * **Official Description**: The object render group that this object will be placed in. These groups can be turned on or off in order to control high level visibility of objects. Valid values are 0-255 with 0 commonly meaning no group.
    * Buy-n-large, this attribute appears to not be used in TRON 2.0, although this has not been fully researched.

## AIInfoVolume
**Official Description**: Volumes placed to send information to the AI when a player is within the boundaries.  

AIInfoVolume serves as the parent of two other Objects. The first, AIInformationVolume, acts as a clone to its parent, and as such, it is recommended for use over AIInfoVolume where possible for specificity. The second, AIVolumePlayerInfo, is defined on the [[AIVolumes|DEdit Objects: AIVolumes]] page.

### AIInformationVolume
No official description.

A functional clone to AIInfoVolume.
* **Dims** (Dimensions)
    * The Object's XYZ (Length-Height-Width) size in the World.
* **Region** (Object)
    * The [[AIRegion|DEdit Objects#AIRegion]] that the Object will send its data to.
* **SenseMask** (Custom Attribute)
    * The name of the SenseMask to assign to the Object. SenseMasks are defined in [[AIButes|Attributes Files#AIButes]].
* **On** (Boolean)
    * Determines whether the SenseMask will be active when loaded into the World.
        * `True`: The Object will trigger the SenseMask when the Player enters the boundary.
        * `False`: The Object will still exist at runtime, but is functionally inert.

### AIVolumePlayerInfo
See the [[AIVolumes|DEdit Objects: AIVolumes#AIVolumePlayerInfo]] page for more information about the AIVolumePlayerInfo.

## AINode
See the [[AINodes|DEdit Objects: AINodes]] page for more information about AINodes.

## AIRegion
**Official Description**: Objects used to group the AI volumes into regions of a level. This divides the level into unique areas for the AI’s search behavior.  

An AIRegion is pretty much entirely consistent of the volumes assigned to it; the only Attribute available to customise for a Region to directly control is PermissionSets, which has no observable use to an AI. Permissions dropped by an AI upon derez are assigned as CoreDumpItems, and not something provided to the AI itself.
* **PermissionSet** (Permissions)
    * Assumed to provide default permissions to any AI that spawns within one of the Region's Volumes. Probably functional, but not recommended for use at this time.

## AIVolume
See the [[AIVolumes|DEdit Objects: AIVolumes]] page for more information about AIVolumes.

## AmbientOverride
**Official Description**: You can assign an ambient value to brushes that are placed under this object in the objects properties. Note that individual brush ambient values are ignored when under this object.  

Any Brushes that are parented to this Object will ignore default or environmental ambient lighting settings and instead abide by the AmbientLight property of this Object. This does not appear to have any uses in TRON 2.0 due to the nature of its existing lighting system, but remains an option to those who need it.
* **AmbientLight** (Color)
    * The color of the ambient lighting to apply to all child Brushes.

## AmmoBox
**Official Description**: AmmoBoxes are placed in the world as a powerup. Each Ammobox can contain up to ten different kinds of ammunition. This item was not used in TRON 2.0.  

TRON 2.0 does not use an ammo system. All weapon ammunition is funded by the Player's current Energy level. No documentation will be provided for this Object, and its use is heavily discouraged unless you know what you're doing.

## ArchiveBin
**Official Description**: Archive Bins are placed in the world as a means for the player to acquire subroutines or e-mails. Each item can have a separate energy and permission set requirement.

The official description is likely out of date. In TRON 2.0's Retail release, Archive Bins provide the Player access to Subroutines, E-mails, and Permissions. However, they are also capable of holding most other key items, including help files, procedurals, and primitives. Energy costs can be customized per-item, but the permissions required to access each item cannot vary. 
* **ModelTemplate** (Custom Attribute)
    * A pre-defined list of ModelTemplates available to use for an Archive Bin.
    * It is not currently known if this list can be manipulated. Further testing reequired. It is recommended at this time to stick with the default value `ArchiveBin_1`.
* **MoveToFloor** (Boolean)
    * Determines whether or not the Archive Bin will attach itself to the closest Brush surface beneath it at runtime. Note that this does not apply any physics to the Object.
        * `True`: The Archive Bin will align itself with the first Brush it makes contact with beneath it.
        * `False`: The Archive Bin will remain where it was positioned in DEdit.
* **Radius** (Number)
    * The maximum distance that the Player can be from an Archive Bin to permit downloads. Exiting this radius will abort any active downloads and terminate the connection to the Archive Bin.
* **StartCompressed** (Boolean)
    * Unknown functionality.
* **OnUseCmd** (Command Input)
    * A Command to execute when the Player connects to the Archive Bin.
* **InvalidPSetCommand** (Command Input)
    * A Command to execute when the Player attempts to connect to the Archive Bin without the required permissions.
* **Item#** (Custom Input)
    * Specifications for an Item to input into the Archive Bin. One Archive Bin can hold up to 6 items at a time.
* **PermissionSets** (Permissions)
    * Defines the set of Permissions the Player must have in order to access the Archive Bin.

### Item# Custom Input Options
* **Type1** (Custom Attribute)
    * The type of item that will be added to the Archive Bin. 

## Arena

## ArenaStartPoint

## BinaryBit

## Brush

## BuildNote

## CAI

### CAIHuman

## Camera

## CameraPoint

## ClientLightFX

## CommandObject

## Controller

## CThorne

## DeathmatchPowerup

## Decal

## DecisionObject

## DemoSkyWorldModel

## Dialogue

## DirLight

## DisplayMeter

## DisplayTimer

## DynamicOccluderVolume

## EdgeGenerator

## EventCounter

## Explosion

### AttachedExplosion

### Mine

### OptimizerExplosion

## FastApproxArea

## Fire

## GameStartPoint

## GearItem

## Group

## InfoString

## InsideDef

## IONode

## JumpVolume

## Key

## KeyFramer

## Light

## LightCycle

### AILightCycle
No official description.  

This Object acts as a single Light Cycle NPC. Their behavior is relatively similar to the [[CAIHuman|DEdit Objects#CAIHuman]] Object. Although they can be placed to spawn immediately at runtime, this is highly discouraged in favor of using them as templates for [[Spawner|DEdit Objects#Spawner]] Objects. This ensures a better Control Flow, especially for Light Cycle Maps designed for multiple waves.
* **Template** (Boolean)
    * **Official Description**: Indicates that this object will not exist at runtime, and may be used as an object template for Spawner objects.
* **CycleColor** (Custom Attribute)
    * The color (or texture) of the Light Cycle to apply to the AI. CycleColors are defined in [[LightCycles|Attributes Files#LightCycles]].
* **RezInFXDoneCommand** (Command Input)
    * A Command to execute once the Rez-In FX is complete (in other words, the AI has fully spawned in and has just started moving).
* **Scripted** (Boolean)
    * Unknown functionality.
* **StartPaused** (Boolean)
    * Unknown functionality.
* **CrashCmd** (Command Input)
    * A Command to execute at the moment an AI has crashed their Light Cycle.
* **RemoveCmd** (Command Input)
    * A Command to execute once the AI has been derezzed and its Object is being removed from the World.
* **Behavior** (Custom Attribute)
    * The preset behavior of the AI. This field has three options which cannot be modified:
        * `aggressive`: The AI will actively seek out and attempt to derez all opponents.
        * `wander`: The AI will mind its own business, but can decide to engage an opponent that happens to be nearby.
        * `avoid`: The AI will actively attempt to avoid confrontation. Any engagement with opponents usually comes about as a defensive measure.
* **NameId** (Number)
    * Unknown functionality.
* **GoForward** (Boolean)
    * Unknown functionality.

## LightCyclePowerup

## LightCycleVolume

## LightCycleVolumeCascader

## LightGroup

## Lightning

## ModItem

## NodeLine

## ObjectiveSprite

## ObjectLight

## ObjectRemover

## Optimizer

## OutsideDef

## ParticleSystem

## PatchRoutine

## PlayerLure

## Point

## PolyGrid

## PolyGridModifier

## Prop
Includes sub-Classes: GadgetTarget, PropType (Finder Objects are within PropType)
See the [[Props|DEdit Objects: Props]] page for more information about Props.

## RenderGroup

## ScaleSprite

## ScreenShake

## SecRezzerPoint

## SkyPointer

## SoundButeFX

## SoundFX

## Spawner

### SecRezzer

## Speaker

## SpecialFX

## SpectatorObject

## Sprinkles

## StartupCommand

## StaticSunLight

## Steam

## TeleportPoint

## TextureFX

## TransitionArea

## Trigger

### ExitTrigger

### LaserTrigger

### NoPlayerTrigger

### PlayerTrigger

## TronTurret

## VolumeBrush
See the [[VolumeBrushes|DEdit Objects: VolumeBrushes]] page for more information about VolumeBrushes.

## VolumeEffect

### ScatterVolume

### SnowVolume

## WeaponItem

## WorldModel
See the [[WorldModels|DEdit Objects: WorldModels]] page for more information about WorldModels.

## WorldProperties

## WorldSection