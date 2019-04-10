Nathan Coit

Sullivan Stobo

Harrison Lau

Elijah Wilding

Zack Palantzas

# Overview
For our game, we decided the split the different modes of our game into different areas of code with intermediary connectors between for interaction. This essentially turned each mode of our game into its own object that could be replaced or changed without having an impact on the other modes. We used this model to ensure that each area of the game could be worked on in parallel and not cause overlapping ideas while being worked on. To follow this concept, the scripts used for our game have been split into 4 main areas; combat mode, management mode, main menu, and shared or connectors. 

## Coding Conventions
Because of the separation of concerns within our project, the different developers working on each section being consistent throughout the entire project, and the lack of overlapping code between sections, different coding conventions were used. Management mode, main menu, and the shared scripts will follow the first coding convention, while combat mode scripts will follow the second. 
### Management mode/Main Menu/Shared

_Variable Names:_

* All variables follow camel case.
* Public member variables begin with a capital letter and can be read as attributes for an object (e.g. public int Range;)
* Private member variables begin with a lower case m (e.g. private int mintRange;)
* Constant variables begin with a lower case c (e.g. const int cintAltarCost)
* Function parameter variables are prefixed with a p (e.g. void DoAThing(string pstrThing))
* Local variables begin with the shorthand of that variables datatype in lower case (e.g. int intRange;)
* Variable type short hands include:
  1. Integer - int
  1. Float - f
  1. Double - dbl
  1. String - str
  1. Boolean - bool
  1. Array - arr
  1. Dictionary - dict
  1. Enum - enum
  1. Any class/struct/object that belongs to the Unity library is prefixed by uni and postfixed by the objects name (eg. Vector3 uniMyPositionVector3;)
  1. Any class/struct/object that originates from our own scripts is prefixed by mus and postfixed by the objects name (e.g. Building musVillageBuilding;)

_Function Names:_

* Function names begin with capital letters, follow camel case,  and can be read as actions to perform (e.g. private void StartNewGame())

_Class Names:_

* Class names follow camel case and are nouns that can be read as the name of an object. (e.g. Ability)

### CombatMode

_Variable Names:_

* All variables follow camel case.
* All variables begin with a lowercase letter unless it is a Manager-type object. (e.g. int playerWorshipperCount; and BoardManager BoardMan;)

_Function Names:_

* All function names follow camel case.
* All function names start with an uppercase letter and are named to describe succinctly what the function does. (e.g. void SwitchTurn())

_Class Names:_

* Class names start with an uppercase letter (e.g. God.cs)
* Class names describe what will be stored/what will be done by the object it is attached to.

# Combat Mode
Combat mode is the mode in which gods battle each other in a turn based tile system.
## Managers
Classes that contain all the functions that perform functions important to the gameplay and player experience. Categorized by function.

**Class: BoardManager.cs**

Description: One of the three chonkiest scripts in combat mode. This script handles everything that’s on the field/board. It handles the turn handling, the units of each team, the outcome of the battle (victory, defeat, retreat/surrender), draws tiles (attackable, movable, targetting), killing units, as well as some state variables (player morale, enemy morale, amount of worshippers left on either side) that will be sent back after the battle has finished. Essentially, this script is concerned with the STATE of the game.

Associated Requirement(s): CM-01, CM-02, CM-05, CM-07, CM-11, CM-12, CM-13, CM-15, CM-16.

**Class: EnemyManager.cs**

Description: Handles all of the enemy AI (pathing, choosing whether or not to use an ability, what ability to use if it chose to use one). 

Associated Requirement(s): CM-03, CM-04, CM-05, CM-06

**Class: MapManager.cs**

Description: This script takes care of cleaning of the map after BoardManager has made a mess of it. Essentially, it clears any selections and tiles that appeared (such as attackable, movable, the ability selection tiles). 

Associated Requirement(s): CM-04, CM-05, CM-06

**Class: SetupManager.cs**

Description: The second of three chonky scripts. Handles all of the passing of information between management and combat modes (player and enemy morales, their associated worshipper counts, the outcome of the battle). Handles worshipper division/splitting into a variable number of groups at the beginning of each battle, placing each of those units onto the board and finally choosing which map to load.

Associated Requirement(s): CM-03, CM-08, CM-09, CM-10, CM-11, CM-13, CM-14, SR-5

**Class: SoundManager.cs**

Description: Handles all of the sounds in combat mode including background music and more importantly, our wonderful punny voice lines. :)

Associated Requirement(s): SR-5, UP-1

**Class: UIManager.cs**

Description: The third chonky script. Handles all of the UI. Enough said.

Associated Requirement(s): SR-3

## Abilties
Classes that deal with using god abilities. This is a complex part of our game, so a good number of classes contribute to this.

**Class: AOE.cs**

Description: The script that is attached to the AoE shape created when the player (or enemy) tries to cast their godly AoE ability. The script gets all of the units within the AoE and returns it to the Targetable script which is where the ability is actually used.

Associated Requirement(s): CM-03, CM-06

**Class: StatusEffect.cs**

Description: The script associated with the Godly abilities that apply status effects (both positive and negative). Essentially a wrapper for Abilities to make it work nicer for Unit. Includes duration for the status effects and the appropriate effect (buff or debuff).

Associated Requirement(s): CM-06

**Class: Targetable.cs**

Description: The script attached to the ability selection tile (the tiles that appear upon choosing a Godly ability). Upon making the selection, the damage is calculated here.

Associated Requirement(s): CM-03, CM-06

## Units & Actions
Classes that deal with units and their actions. Also includes their interactions with various tile types, much as moving and attacking.

**Class: Attackable.cs**

Description: This script is attached to the red tiles created when either the player or enemy chooses the Attack command. When the red tile is clicked upon, this script handles the damage done.

Associated Requirement(s): CM-02, CM-05

**Class: God.cs**

Description: A class dedicated to the God unit (inheriting from the Unit class). Stores information such as the faith amount, the abilities it has access to, and whether it has joined the battle (forcefully or voluntarily).

Associated Requirement(s): CM-03, CM-06

**Class: Movable.cs**

Description: The script attached to the tiles that appear when the Move action has been chosen on a selected unit. Upon clicking the tile, the selected unit will move to that tile.

Associated Requirement(s): CM-04

**Class: Tile.cs**

Description: The generic Tile object that holds what type of tile it is and then instantiates an object of the appropriate tile type. Has the functions used to calculate distances (attackable, movable, targetable).

Associated Requirement(s): CM-02, CM-04, CM-05, CM-06,  AR-1, SR-5

**Class: Unit.cs**

Description: Has all the state variables and functions associated with Units. For example, their movement range, their attack strength, their morale, whether they are a player unit and their active status effects.

Associated Requirement(s): CM-01, CM-02, CM-04, CM-09, CM-10, CM-11, CM-12

**Class: UnitObjectScript.cs**

Description: Links the unit object to the unit game object. Is used to reference the unit game object from the unit object and perform functions that can only be done from a mono-behavior.

Associated Requirement(s): CM-01, CM-02, CM-04, CM-09, CM-10, CM-11, CM-12

## Miscellaneous & UI
Classes that don’t fit in any other category or deal with UI.

**Class: CombatCam.cs**

Description: A simple camera script used to navigate around the field/board. Players are able to pan across the board and zoom in/out if they so please but only to a certain boundary. Additionally, the camera will move and focus on whatever unit has been selected.

Associated Requirement(s):

**Class: GroundOffset.cs**

Description: Used to fix positioning of models imported from Maya.

Associated Requirement(s): AR-1

**Class: OverlayUIButton.cs**

Description: Script attached to the bottom UI bar. Disables the buttons during the enemy turn so you can’t prematurely end their turn.

Associated Requirement(s): CM-01

**Class: sceneryFade.cs**

Description: Script attached to the tree in the Mushroom god’s map. Upon panning too close to a tree, the tree is supposed to fade elegantly. However, it just blinks in and out of existence.

Associated Requirement(s): AR-1

**Class: WorshiperText.cs**

Description: Adjusts the label below the unit’s models to automatically update their health/worshipper count.

Associated Requirement(s): CM-12, CM-14

# Management Mode
Management mode is the building and management mode where the player takes care of building buildings, managing resources, unlocking abilities and upgrades, and exploring the map.

## Abilities
The scripts in this section define the different abilities that can be unlocked. A base ability class is used to define the common attributes and function used by all abilities and provide a base object to store all abilities in. The rest of the classes are child classes used to define different ability types and their different properties.

### Class: Ability.cs
Description:  Super class for defining abilities. All other abilities inherit from this class. Each ability type will have different properties for use in combat mode. Base script was written for defining attributes shared between all abilities and allow adding new types of abilities easily.

Associated Requirement(s): 

### Class: BuffAbility.cs
Description: The buff ability child class. Defines attributes on all buff abilities for gods that enhance their worshippers or selves.

Associated Requirement(s):

### Class: DebuffAbility.cs
Description: Child class for defining attributes on Debuff abilities for diminishing enemies stats or applying status effects.

Associated Requirement(s):

### Class: MultiTargetAbility.cs
Description: Multi target ability class containing properties for multi target abilities. Multi target abilities may target multiple units. Inherits from Ability superclass.

Associated Requirement(s):

### Class: SingTargetAbility.cs
Description: Single target ability class containing properties for single target abilities. Single target abilities may only damage one target a time. Inherits from Ability superclass.

Associated Requirement(s):

## Buildings
The building classes define the building objects that are placed on the map by the player.

### Class: Building.cs
Description: The parent class inherited by all building objects. This class deals with all interactions between the player and a building object on the map. Contains functionality for loading, interacting, upgrading, and deleting building objects. Because the functionality of the altar, village, house, and blacksmith buildings is the same, and the only difference is the model and how the building is interpreted by UI, these buildings are all contained in the base building class.

Associated Requirement(s): MM-12, MM-14, MM-16

### Class: MineBuilding.cs
Description: A child class of building. Contains separate functionality and attributes needed for mines.

Associated Requirement(s): MM-12, MM-15

## Tier Rewards
The tier rewards classes contain definitions for each of the different types of tier rewards that can be unlocked and methods for describing each of these different rewards. Tier rewards are created to be nodes within a tree to create dependencies that parent nodes must be unlocked before child nodes are allowed to be unlocked. This allows custom reward trees for each god and for varying height and width to each gods tree. Also allows for easily adding new tier reward categories in the future.

### Class: AbilityTierReward.cs
Description: Contains properties for an ability to be unlocked. Inherits from TierAbility

Associated Requirement(s):

### Class: ResourceMultiplierTierReward.cs
Description: Contains properties for a resource multiplier to be unlocked. Inherits from TierAbility

Associated Requirement(s):

### Class: ResourceTierReward.cs
Description: Contains properties for a resource amount to be unlocked. Inherits from TierAbility

Associated Requirement(s):

### Class: TierReward.cs
Description: Base class holding information about a tier reward for the player. Tier rewards can be unlocked to give the player different rewards. Tier rewards will be linked to the reward tree for each god. 

Associated Requirement(s):

## Worshipper Upgrades
The worshipper upgrade classes deal with the different type of upgrades that can be bought at a blacksmith and applied to a players worshippers in battle. Inheriting from a base class allows for different worshipper upgrade types to be added in the future or removed easily.

### Class: AttackWorshipperUpgrade.cs
Description: Inherits from Worshipper upgrade. Defines attack stat increase and upgrade flavour text

Associated Requirement(s): MM-13

### Class: DefenseWorshipperUpgrade.cs
Description: Inherits from Worshipper upgrade. Defines attack defenseincrease and upgrade flavour text

Associated Requirement(s): MM-13

### Class: MovementWorshipperUpgrade.cs
Description: Inherits from Worshipper upgrade. Defines attack movement increase and upgrade flavour text

Associated Requirement(s): MM-13

### Class: WorshipperUpgrade.cs
Description: Base class to define common attributes and methods shared among all worshipper upgrades. All worshipper rewards will inherit from this.

Associated Requirement(s): MM-13

## UI Scripts
The UI scripts deal with user interaction within the game. These cover the appearance of UI elements on screen based on game state, the generation of UI based on the players god, and the input from the player into the game. Each UI scripts was written to modify whether a UI element is shown and what data is shows. UI scripts, with the exception of the tier rewards, do not control the placement or scaling of UI elements. This is to allow any UI design to be done in the Unity scene and to avoid any awkward or unintended UI placement. This gives a designed feeling to all the in game UI.

### Class: InputManager.cs
Description: Class for tracking keyboard inputs from the user in Management mode. Controls what actions are to be taken depending on key strokes and call other scripts to perform actions.

Associated Requirement(s): MM-5, MM-9, MS-1, MS-2

### Class: MenuPanelControls.cs
Description: Class for controlling the UI elements contained in the information menu panel at the bottom of the screen. Controls button elements for menu state changes, and information on currently selected objects.

Associated Requirement(s):

### Class: OnClickFunctions.cs
Description: Class containing methods used by on click UI buttons. Contains checks to prevent clicking while paused. Heavily connected with game manager.

Associated Requirement(s): MM-5, MS-1, MS-2

### Class: PopulateTierIcons.cs
Description: Script to generate and place tier reward buttons. Because tier reward trees can vary in depth, width and size, UI must be scaled and added as needed at runtime.

Associated Requirement(s):

### Class: ResourceUIScript.cs
Description: Script to control UI elements that display current resource counts for the player

Associated Requirement(s): MM-10

### Class: WorshipperUpgradeController.cs
Description: Script to control the UI elements within the Black smith UI. Controls unlocking of worshipper upgrades and displays information to the player

Associated Requirement(s): MM-13

## MapScripts
The map scripts contain classes for creating the game map that management mode is overlaid on, and the base class that objects placed on the map inherit from. These classes contain any calculations and functionality for adding or removing objects to the current map. This ensures if different map objects are adding in the future, little code change is required to accomodate them.

### Class: MapObject.cs
Description: The base object inherited by all objects placed on the game map. Used to simplify the calculations of where new buildings can be by aggregating all map objects into one type

Associated Requirement(s):

### Class: Treasure.cs
Description: Class containing information for a treasure object on the map. Used to promote exploration by the player throughout the map by rewarding the player with god stats.

Associated Requirement(s): MM-21

### Class: TerrainMap.cs
Description: The terrain map object holding methods for interacting with the map object. Controls calculations for object placement and faction division.

Associated Requirement(s):

### Management Mode
The rest of the scripts contained in management are one off scripts that do not follow a broader category.

### Class: Cam.cs
Description: Script for controlling interactions between the player/game and the camera. Allows for centralization of all camera related functionality

Associated Requirement(s): MM-1

### Class: ExecuteSound.cs
Description: Generic sound manager class to allow abstraction of audio clip execution.

Associated Requirement(s):

### Class: Faction.cs
Description: The faction class holds information about a faction. Factions are representations of a player or enemy character including their territories, owned buildings and stats.

Associated Requirement(s):

### Class: FofOfWarScript.cs
Description: Script used to control the fog of war over the map. Used to add an exploration experience to management mode while resources are being generated over time. Referenced from https://www.youtube.com/watch?v=iGAdaZ1ICaI

Associated Requirement(s): MM-7, MM-19

### Class: GameManager.cs
Description: The big one. Game manager works as the intermediary between any other scripts and the current state of the game. Contains many checks and calculations that ensure other scripts will not break the current game state with actions. Controls the transitions between save states and other scenes and the code required to generate a new game state.

Associated Requirement(s): MM-2, MM-3, MM-4, MM-6, MM-8, MM-9, MM-11, MM-17, MM-18, MS-1, MS-2, MS-4, MS-5

### Class: PlayerGodController.cs
Description: Script to control interactions between the player and their god avatar. The player may explore the map using their god avatar.

Associated Requirement(s): MM-20

### Class: TreasureManager.cs
Description: Script that handles the creation and interactions with treasure objects on the map. Used to reward the player for exploring the map.

Associated Requirement(s): MM-21

# Main Menu Scripts:
Our main menu is fairly simple, so only one script was needed for the main menu. The main menu script followed the UI template we used for the rest of our scripts where it only controls what is visible and what information is displayed, while the location and visuals of each UI component are designed in the unity scene.

### Class: MainMenu.cs
Description: Contains UI functionality specific to the main menu. Controls information, UI visibility, and UI navigation

Associated Requirement(s): MS-6

# Shared Scripts:
The shared scripts are scripts that found use in 2 or more modes of our game. These are either connector scripts used to bridge data between modes in a modular format so that neither mode must rely on the other, or contain UI elements that were abstracted enough to be used in multiple modes.

### Class: ConfirmationBoxController.cs
Description: The confirmation box controller controls a hidden confirmation box when player interaction is required in the form of a yes or no question.

Associated Requirement(s):

### Class: GameInfo.cs
Description: Game info object to be used for reading/writing and cross scene info Used to abstract the differences between modes by having all necessary data located in one place. Connects Main menu to management mode, management mode to combat mode, combat mode to management mode, and management mode to a save state. Contains some helper methods for serializing data from different modes.

Associated Requirement(s):

### Class: HotKeyManager.cs
Description: A class for managing hotkeys saved. Allows for custom hot key profiles for a user to be changed and read during runtime and between game sessions.

Associated Requirement(s):

### Class: HotKeyScrollView.cs
Description: Script attached to the hotkey scroll view. Populates and gets values from objects within the scroll view. Used by the options menu common across different modes for viewing/updating current hotkeys

Associated Requirement(s):

### Class: InformationBoxDisplay.cs
Description: Class for displaying infomation boxes to the player. Used to display tutorial information for the player with optional functionality on user response.

Associated Requirement(s):

### Class: SaveAndSettingsHelper.cs
Description: Helper class for serializing and deserializing data for game states. Abstracts the interactions between the game and the file system of the user

Associated Requirement(s): MS-4, MS-6

### Class: SaveData.cs
Description: SaveData object to be used as a serializable object for converting to JSON and saving to a file. A clone of the variables on GameInfo as to load a serialized object, it cannot be of type MonoBehaviour like GameInfo. Used to load save file states. Unfortunate duplicate object as monobehaviour objects cannot be created from serialized objects. Refactor to avoid this code duplication is possible by making gameinfo hold a copy of save data instead of the variables on gameinfo, but pushed out of scope.

Associated Requirement(s): MS-6

### Class: TooltipDisplayController.cs
Description: Script for displaying text as a tooltip for the player. Controls attaching hover events to UI elements and showing text to the player on hover. Allows information to be displayed to the user without cluttering the UI.

Associated Requirement(s):

### Class: TooltipText.cs
Description: The unity script that gets attached to objects with tooltips on them. Allows for multiple objects to have tooltips attached at the same time without conflicting with each other. An event handler script add to each object

Associated Requirement(s):
