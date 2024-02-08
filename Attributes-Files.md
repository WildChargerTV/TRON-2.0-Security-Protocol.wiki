# Attributes
The Attributes files are plaintext files that the game reads from to manage multiple critical elements, including weapons, menus, and AI behaviors. This serves as the primary method to tweak or modify these game elements. These files appear to take the structure of .ini files, but must remain .txt files in order for the game to properly detect them.  
This page will list all of the available files and what their purpose is in TRON 2.0 specifically. Definitions for the fields used in the files will also be provided. Larger files, such as Layout, will have pages of their own.

## ActivateTypes
ActivateTypes are options for a property in DEdit that correspond to either linear or binary actions in TRON 2.0. The property is associated with objects that the player can directly interact with in the game, such as doors, switches, or binary bits.  
Because some classes in DEdit have static, unchangeable references to an ActivateType, it is not recommended to modify or remove any of the existing entries, and instead add your own to the end of the list. All ActivateTypes must contain the three properties defined below, and will malfunction otherwise.

* **Name** (String)
    * The user-friendly name of the ActivateType. This is what will show up in DEdit.
* **StateON** (Integer)
    * The string ID from CRES.DLL of the text to display when the object is in its ON state.  Use -1 for no text.
* **StateOFF** (Integer)
    * The string ID from CRES.DLL of the text to display when the object is in its OFF state.  Use -1 for no text.

## AIButes
See the AIButes page for information about this file.

## AIGoals
AIGoals are responsible for determining goal sets for AI routines. This is the file that tells the AI what to do, but not how to do it.  
When adding a new NPC to a world in DEdit, its GoalSet property will refer directly to this file.  
This file has three sections: Goal Sets, Goals, and Smart Objects.

### Goal Sets
Goal Sets determine what Goals an AI can have access to. It is not yet known how the game handles priority distribution of specific Goals in a set.

* **Name** (String)
    * The user-friendly name of the GoalSet. This is what will show up in DEdit.
* **RequiredBrain#** (String)
    *  The name of a Brain that the AI must have in order to use this GoalSet.
    * See [[AIButes|Attributes Files#AIButes]] for a list of Brains.
* **IncludeGoalSet#** (String)
    * The name of an additional GoalSet to use alongside the current one.
    * This field will only work if the GoalSet being included has already been created earlier in the file. As such, it is highly recommended that any GoalSet with this field be created at the bottom of the list.
* **Hidden** (Boolean)
    * Determines whether the GoalSet will appear as a selectable option in DEdit. Default is `FALSE`.
        * `TRUE`: The GoalSet will be selectable in DEdit.
        * `FALSE`: The GoalSet will not be selectable in DEdit.
* **Permanent** (Boolean)
    * Determines whether any of the Goals inside the GoalSet can be removed from an AI at any point. Default is `FALSE`.
        * `TRUE`: None of the Goals in the GoalSet can be removed.
        * `FALSE`: Any of the Goals in the GoalSet can be removed.
### Goals
Goals define all of the specific actions an AI routine can perform. These can be assigned individually at any time, but will not become a persistent AI behavior unless assigned alongside a GoalSet.

* **Name** (String)
    * The name of the Goal. This is later referenced underneath the "Goal" C++ class in the game's source code.
* **GoalID** (Integer)
    * The function of this field is unknown, and is always set to 0.
* **Importance** (Float)
    * Effectively the "priority" of a goal, when it is activated.
    * This functions as a traditional priority system. An AI's Goals each have an assigned Importance value, and when a GoalSet is assigned, all of the Goals inside it are activated at the same time. From there, the Goal with the highest Importance value will be the AI's determined behavior until that Goal is either deactivated, or superseded by a Goal with a higher Importance.
* **DecayTime** (Float)
    * The amount of time, in seconds, that it will take for the AI to lose interest in persuing this goal, provided it has not encountered any other events in this time and the goal was not completed.
* **FreezeDecay** (Boolean)
    * Determines whether other Goals can decay while this Goal is active. Default is `FALSE`.
        * `TRUE`: Other Goals' DecayTime will remain active while this Goal is being performed.
        * `FALSE`: Other Goals' DecayTime will be frozen while this Goal is being performed.
* **UpdateRate** (Float)
    * The amount of time, in seconds, that must pass before the Goal's value is updated.
* **DeleteWhenDone** (Boolean)
    * Determines whether the Goal is deleted after it has been completed. Default is `FALSE`.
        * `TRUE`: This Goal will be removed from the AI's list when completed.
        * `FALSE`: This Goal will remain on the AI's list, even after completion.
* **LockedAnimIsInterruptable** (Boolean)
    * Determines whether other Goals can activate to interrupt this Goal while a locked animation is playing. Default is `TRUE`.
        * `TRUE`: Other Goals can interrupt this Goal during locked animations.
        * `FALSE`: Other Goals cannot interrupt this Goal during locked animations.
* **ForceAnimInterrupt** (Boolean)
    * Determines whether this Goal can activate to interrupt other Goals while a locked animation is playing. Default is `FALSE`.
        * `TRUE`: This Goal can interrupt other Goals during locked animations.
        * `FALSE`: This Goal cannot interrupt other Goals during locked animations.
* **MakeNeutralEnemy** (Boolean)
    * Currently unknown function.
* **DamagePriority** (Integer)
    * The priority level of the Goal when handling damage.
    * When an NPC takes damage in any way, the normal Goal priority system is paused for a split second, and the AI will instead activate the highest priority Goal on this "damage taken" priority system before returning to normal.


### Smart Objects

## Animations
See the Animations page for information about the Animations files.

## Attachments
Attachments are basically anything that needs to be placed, either on or around, a character model, that acts as its own object whilst moving with the model itself. Hats, glasses, armor, etc. all fall under this definition. Attachables can be selected for a character in DEdit.

* **Name** (String)
    * The user-friendly name of the attachable. This is what will show up in DEdit.
* **Type** (Boolean Integer)
    * Determines if the attachable either has logic (an "object") or doesn't have logic (a "prop").
        * `0`: Prop - A static item with no logic (ex. a hat or a moustache)
        * `1`: Object - An item with logic (ex. a searchlight)
* **Properties** (String)
    * A string containing the object properties that the game should override for the attachable.
    * As of now this is not well-researched and should be left alone
* **Class** (String)
    * The name of the attachable's class. Only applicable if Type is set to `1`.
* **Model** (Path String)
    * The model to use for the attachable. Only one model can be set per attachable. Must be in .LTB format.
* **Skin#** (Path String)
    * The skin(s) to use for the attachable. Must be in .DTX format.
    * Multiple skins can be assigned, but it's not yet known how the game decides which to use or prioritize.
* **RenderStyle#** (Path String)
    * The render style(s) to use for the attachable. Must be in .LTB format.
    * Multiple render styles can be assigned, but it's not yet known how the game decides which to use or prioritize.
* **DeleteOnDeath** (Boolean Integer)
    * Determines whether the attachable should be deleted when a character dies.
    * In TRON 2.0, the "death" animation is the derez animation by default, with other animations specified for unique entities such as a Seeker. The game seems to have its own way of handling entity deletion when a character is derezzed, although this is not confirmed.
        * `0`: The attachment will be deleted upon death.
        * `1`: The attachment will carry over to the dead body.
* **HiddenInDEditToAIWeaponList** (Boolean)
    * Determines whether the attachable will appear on the list of AI weapons in DEdit.
        * `TRUE`: The attachment will not appear on the list.
        * `FALSE`: The attachment will appear on the list.
* **Translucent** (Boolean Integer)
    * Determines whether the attachable will appear translucent when rendered.
        * `0`: The attachment will not be translucent.
        * `1`: The attachment will be translucent.
* **DetachWhenShot** (Boolean Integer)
    * Determines whether the attachable will fall off of a character if it is hit by a weapon.
        * `0`: The attachment will remain on the character when damaged.
        * `1`: The attachment will come off of the character when damaged.

## Bosses
Given Monolith's original description of this file, it seems that it was, at one point, responsible for storing information for all of the ingame bosses in TRON 2.0 during development. Most of this data was later transferred to [[AIButes|Attributes Files#AIButes]], meaning whatever was left in this file - which is just data for a Thorne bossfight - is either unused, or could not be moved in time before release.  
It is not yet known whether the Thorne data here corresponds to the Thorne bossfight in the Progress Bar.

## Circuits

## ClientButes

## ClientSND

## Commands

## DamageFX

## DamageTypes

## Debris

## FX

## GadgetTargets
This file is unused, remaining as one of the many fragments of NOLF 2 development that never got removed before TRON 2.0 was released. Monolith has specifically designated this file as unused, and thus it is highly unlikely that its functionality can be restored.

## IntelItems
This file is unused, remaining as one of the many fragments of NOLF 2 development that never got removed before TRON 2.0 was released. It is not known at this time whether this functionality can be restored for other potential uses.

## Inventory

## KeyItems
This file is unused, remaining as one of the many fragments of NOLF 2 development that never got removed before TRON 2.0 was released. It is not known at this time whether this functionality can be restored for other potential uses.

## Layout

## LightCycles

## Missions

## ModelButes

## MP_Weapons

## MPDM_Subroutines

## MPDM_Weapons

## Music

## NoMissions

## Pings

## PopUpItems

## PropTypes

## Ratings

## RelationData

## SearchItems

## ServerButes

## ServerOptions

## ServerSND

## Skills

## SoundButes

## SoundFilters

## Subroutines

## Surface

## TriggerTypes
TriggerTypes are responsible for associating specific map triggers - ones that the player should be made aware of - with textures that will appear onscreen to inform the player that they are nearby one of these triggers.  
This file allows for the selection of TriggerTypes in DEdit, but only appears in the basic Trigger class. The game will then use this file to associate the TriggerType with the icon texture that it's supposed to display, and show it when appropriate.  
There are only two TriggerTypes defined here, and TRON 2.0 does not use either of them directly. TransAM is unused, and Exit Trigger is not used in the context of default Trigger classes; rather, TRON 2.0 opts to use a dedicated ExitTrigger class instead, which might still use it, but doesn't allow it to be changed.

* **Name** (String)
    * The user-friendly name of the TriggerType. This is what will show up in DEdit.
* **Icon** (Path String)
    * The texture that will appear in the HUD when the Trigger's conditions are met.

## Weapons