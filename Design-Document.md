# Design Document (Rev 0)

Prepared by: The Mushroom Gods

Elijah Wilding - Student \#400013471

Sullivan Stobo - Student \#400031340

Nathan Coit - Student \#400022342

Harrison Lau - Student \#400020821

Zack Palantzas - Student \#400016191

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 09-02-2019 

## Game Modes
### 1.1 - How many different modes exist in the game?
There are three distinct modes for the Undergods game. The first is the main menu used to allow the player to manage currently saved game states. The second is the management game mode where the player must manage their resources and decide which abilities or stats they wish to spend those resources upgrading. The third mode is the combat mode where a player may challenge an NPC god character in battle.
### 1.2 - How many players can play your game?
The Undergods game is a single player game allowing only one player.
### 1.3 - How does the transition between modes occur?
There are 4 mode transitions that occur in Undergods. The transition from the Menu Mode to Management Mode, the transition from Management Mode to the Menu Mode, the transition from Management Mode to Combat Mode, and the transition from Combat Mode to Management Mode.

The transition from the Menu Mode to Management Mode occurs when the player either chooses to create a New Game state or chooses to load a saved game state. Both transitions are controlled by the player.

The transition from Management Mode to the Menu Mode occurs when the player chooses the quit option from the pause menu within Management Mode. 

The transition from Management Mode to Combat Mode occurs in two different scenarios. The first is when the player decides to challenge an enemy god. The second occurs when a certain amount of time has occurred between either the start of the game, or the last transition from Combat Mode to Management Mode. If the set amount of time has passed, an enemy god will challenge the player forcing a mode switch into Combat Mode.

The transition from Combat Mode to Management Mode occurs under three scenarios. The first is when the player defeats the enemy god they are battling, causing a victory transition to Management Mode. This gives benefits to the player in Management Mode. The second transition occurs when the player loses to the enemy god they are facing causing a loss transition to management mode. This causes a game over for the player forcing the player to load a previous save, or quit the game. The third transition occurs if the player decides to retreat from the current battle. This causing determinants for the player in Management Mode.
### 1.4 - How often will mode transitions occur?
Transitioning from Management mode to Combat mode occurs at least six times since, at a minimum, the player will need to challenge six different Gods. This number is variable because players have the option of retreating (returning them to management mode) to try again when they feel they are more prepared.
The transition between either Combat or Management mode to Menu mode occurs as often as the player needs. The game will never require players to specifically change their settings.

## Camera
### 2.1 - How does the camera function? What does the view look like?
#### Management Mode
The camera in management mode is fully controllable and its viewpoint is a “birds eye view”. This type of view gives the player the best awareness of their surrounding as well as ability to see distinction between the different territories. The camera is also able to moved by the user in two different ways. The user can both pan the camera (through use of the arrow keys or the mouse) and they can zoom the camera using a mouse scroll wheel. These functionalities allow the user to better explore the map as well as giving them the ability to view things closer if needed. 
#### Combat Mode
The camera in combat mode takes its functionality largely from management mode. The ability to pan over the combat grid becomes especially important once the grids become larger (or at least large enough to require panning). The ability to zoom in is an added bonus, though who wouldn’t want to zoom in on our beautiful models?
Soon after implementing the camera, it was changed to be at a different angle. This is to allow a better view of the combat grid and to allow an easier time clicking onto specific units or tiles. From the birds eye view perspective, it was changed to be closer to a 35 degree angle from horizontal because a birds eye view wouldn’t work well with detailed models and you may run into the issue of the floating god covering units.

### 2.2 - What limitations (or adversely abilities) will the player have when it comes to controlling the camera?
#### Management Mode
Within management mode, the camera is bounded to the edge of the current tier of the player. There are three tiers total so if the player is in tier 1 then the camera will prohibit them from exploring any further then the boundaries of that tier. The camera is also locked in its specific view as the rotation of the camera would confuse the user as to the layout of their territory in regards to the rest of the map. Also, the camera’s zoom is limited with a minimum and maximum zoom distance. The amount for these min and max zoom values was determined such that zooming in more or out less would render the view useless as objects cannot be distinguished properly. 
#### Combat Mode
Similarly, the camera is also bounded to the edge of the combat grid so players don’t get lost in space when trying to pan over. The ability to zoom in or out is also limited for the same reasons as management mode. The camera diverges from management mode in its ability to rotate around the map, using the center of the grid as its rotating axis, to help players further avoid situations where units are hidden behind another unit or God. 

## Menu Systems
### 3.1 - How many different menus are there? 
#### Main Menu Mode
There are four distinct menus available in the main menu. The first is the main screen the player will see when the first load the game. This menu is used to navigate between all of the sub menus in the main menu. The second menu is the load new game menu which will have options for viewing, deleting, and loading saved game state data. The third is the new game menu which has options for creating a new game state. The last menu is the settings menu which is shared with management mode. This menu has options for changing game settings explained in the settings section.
#### Management Mode
There are five menus within management mode. The pause menu, the settings menu which is shared across the entire game, the HUD menu, the tier rewards menu, and the upgrade menu. The pause menu is used to stop gameplay and give the player options for saving, going to the settings menu, quitting the game, or viewing tutorial information. The HUD menu has information about currently selected buildings, current actions the player can take, and options for opening the tier rewards or upgrade menu. The tier rewards menu contains options for unlocking or viewing the current god rewards the player has unlocked, can unlock, and can not unlock yet. The upgrade menu shares the same functionality as the tier rewards menu, but is used for viewing/unlocking upgrades for the players worshipper units.
#### Combat Mode
Combat Mode has two distinctly different menus: God’s action menu and the units’ action menu. A God can choose to use a Godly Ability, Enter Battle directly or to prematurely end their turn. Units, on the other hand, can choose to move, to attack (if anything is in range) or to end their turn early. 
There is a HUD at the bottom of the screen that displays information on the selected unit including their health/worshipper count, their attack strength and faith. Other miscellaneous buttons such as End All populate the HUD.
Combat mode’s pause menu, as stated earlier, is the same as management mode’s pause menu, thus containing the same settings page.

### 3.2 - Will the theme be consistent across all menus
Yes. To enhance the overall cohesion and consistency throughout the game each menu or submenu has a consistent theme. Obviously some menus like the main menu will be more visually complex in comparison to a pause menu for example but even aside from visual design, each menu should have the same feel and similar layouts that make each understandable and usable by the player. The menus also have audio that supports each of their individual roles throughout the game and help to build on the theme that the menus and game are portraying.
To further elaborate, overall each menus functionality and look will be consistent to help enhance the player’s experience of the game.
## Aesthetic Design and Assets
### 4.1 - How will the game stand out when it comes to its aesthetics?
Our game will utilize a retro inspired 3D medieval design, with unique models for every God and their units. This allows gods and their worshippers to be visually different and interesting and makes it clear to the player which units are theirs and which unit belong to the opposing God. For example, enjoy this image of the Goddess of Water.

![alt text](https://github.com/NathanCoit/4GP6Capstone/blob/master/Notes/CombatModeWaterGod.PNG "God of Water")


### 4.2 - What assets are being used for the characters or buildings? Why?
We are making our own assets for both characters and buildings to make our game unique and visually consistent. The main reason for creating our own characters is due to the fact it would be extremely difficult to find online assets for majority of our gods and worshippers. For example we would have a tough time locating a God of Forks model or a worshipper to the God of Ducks. We have also created our own distinct weapons and texturized them to correspond to specific Gods.

### 4.3 How will the aesthetics affect gameplay?
Each God has their own special power which will be displayed by animating each model to suit their abilities. This will add personality and character to the Gods making certain players wanting to play as a specific God. Furthermore, it can also create a disliking towards a God in which players would want to defeat such God.    

## Win/Loss Conditions
### 5.1 - What is the player’s end goal? How do they get there?
The players end goal is to control the entire territory of the game map, and thus control the in game world. To take control of territory the player does not currently own, they must defeat the owning god in battle. Defeating an enemy god will give you control over all of that god’s territory, building, and worshippers. Through this conquering mechanic, the player make take control of the game world by defeating all existing enemy gods through the Combat Mode. 

### 5.2 - What are the consequences of failure/loss? Do players lose progress if they die?
When players challenge an enemy god or are challenged by an enemy god, they transition from Management Mode to Combat Mode. If the player loses in Combat Mode and allows their playable God unit to die, the game is considered over as the player’s avatar has died. The game will then give the player the option to load a save file, or quit. Since saving cannot be performed in combat mode, but can be performed at any point in management mode, the player will lose at minimum the progress they had made through the current battle and at most the progress since the last time they remembered to save the game.
If the player knows they will lose the current battle, we have given them the option to retreat from the battle. This will not be considered a game over and will allow the player to return to management mode and try again. Retreating from battle will incur penalties for the player though in the form of lost resources. 
The in game enemy challenge timer was created to combat the scenario where a player creates a save state directly before challenging an enemy god so that even if they lose, they will not lose progress.This in game timer will not be reset when the player loads the game, and will be set to the value it had when the game state was saved. This means that the player will still be under the same time time restraint before they saved the game. Retreating from a battle will reset the in game challenge timer though, allowing the player extra time to accrue resources before attempting battle again.

### 5.3 - How does the game ensure the player has a challenge while still being able to successfully complete the game?
#### Management Mode
To ensure the player has a challenge, enemy gods will also increase their resources proportional to the player. This ensures that the player will always have the feeling that they must continue to increase their resources or fall behind the enemies. To add more challenge, gods of higher tiers will also have increased starting resources based on their tier. This gives the player a feeling of growth as they expand their territory, but ensures that enemy gods are able to be on the same magnitude as the player. When a player conquers another god’s territory, their effective resources will double. Each god tier in game will contain 3 enemy gods the player must defeat to move on to the next tier. To ensure that the later two gods are still able to compete with the player after the player has conquered one of the gods in the current tier, the two remaining gods will battle each other. With the resources from the defeated god going to the last remaining god of the current tier, that god will now be equal to the player in terms of territory and resources. 
To allow the game to be successfully completed, enemy gods generate resources at half the rate of the player. This allows the player to eventually catch up to enemy gods even if  large starting gap exists. 
#### Combat Mode
In Combat mode, if the player feels that they are outmatched, they have the option to retreat. Retreating imposes a penalty on morale, so the player can’t immediately go back into battle and they are vulnerable to attack from other gods. This is a challenging setback, but ensures that if the player recognizes that they are going to fail, they have an option other than outright defeat. This allows the player to progress in a more continuous nature rather than failing a battle and reloading a save. 
Other gods also progress in a similar manner to the player, so their units remain comparable in strength, preventing the player from completely devastating other gods in battle. Later tier gods also have more powerful abilities, making combat more difficult in later tiers.

## Settings
### 6.1 - What settings are able to be adjusted?
The player has the ability to adjust audio settings, visual graphics settings, and hotkey settings. These are the main aspects that player will be able to change and manipulate as each player may have their own personal preference as well as limitations when it comes to power of their computer. 
### 6.2 - How will players be able to change these settings?
The player will have access to change these settings through both the main menu and the pause menu as both will contain a selection to access settings. This settings menus has sliders and dropdowns that allow the player to easily and quickly make a change. 

### 6.3 - Are settings saved through play sessions? Are they saved for each individual play through or the game as a whole?
Settings are saved based on the computer the player is playing on. Since the game is single player with no networking features, it is assumed that players will be playing on the same machine. These settings are applied to all current game states when loading each state. 

## Player Confusion
### 7.1 - How will players know what controls to use?
The game will include an introductory tutorial that will go over introduce all controls in the context of gameplay. This will allow the user to easily understand and associate control with their correct function.

### 7.2 - How will players understand the purpose or end goal of the game?
The tutorial will include the victory condition in both terms of gameplay and theme. The player will be informed that their goal is to defeat all the other gods to become the most worshipped god and what that means in terms of gameplay.

### 7.3 - What other features are present that will ensure ease of understanding when it comes to how the game functions?
There are two main features included with the game to ensure players understand how the game functions. On creation of a new game state, informational pop ups will appear as the player reaches certain milestones to give the player direction. This will ensure the player understands what actions they can take to begin playing the game. 
The second feature to help player understanding will be a Tutorial Glossary. This glossary will contain any information included in the informational pop ups from the beginning of the game, and more detailed information on mechanics throughout the game. This glossary will be viewable at any point.

### 7.4 - What happens if players are forgetful?
Tooltips are planned to be spread all throughout the game to give players helpful hints or simply to explain concepts again in case the player has forgotten what the tutorial has taught them. Aspects of the game like Godly abilities require tooltips because there are just so many of them that expecting the player to remember their different names and effects would be grossly inconsiderate. 

## Customization 
### 8.1 - What options will the player have to make each play through “their own”?
#### Management Mode
The player can decide what buildings are placed where and how many of each building they construct. This allows the player to alter their play style by quite a bit depending on what they decide to build. The player can also choose to place buildings in a way that is aesthetically pleasing.

#### Combat Mode
Before battle, the player can choose how many units they want to divide their worshippers into and what proportion go into each. This allows the player to decide how they want to approach battle, giving the player more agency.

### 8.2 - How will each enemy stand out? 
All gods will have a unique appearance, so all other gods will looks very different from the god the player has chosen.

### 8.3 - What features are present to enhance the immersiveness of the game?

## Saving and Loading
### 9.1 - Are players able to save their game? How does this feature work if so?
Players are able to save their game. This feature works by creating a saved game state of the current management scene including the location and type of each god faction, the location and type of each building, the current stats of each god, the current list of unlocked abilities and upgrades for each god, the current resources for each faction, and any information pertaining to the current game state. This game state is then converted into a JSON object and stored as a text file on the players computer. 
### 9.2 - When can a player save their game?
The player can create a save state of their game at any point within Management Mode. They will be able choose to either overwrite a previous save or to create a new save slot. 
### 9.3 - How can players return to their previously saved games? 
The player may return to a previously saved game by choosing the save state they wish to load through the Main Menu game state. Each save state is distinguishable by a few elements of identifying information such as the god’s name, the timestamp of the save, the current tier of the game state, the name of the player’s god avatar, and the type of god.
## Movement
### 10.1 - Within each game mode, how can players move or interact with their character(s)? What limitations are there to these movements?
#### Management Mode
In management mode, the player will be able to move their god around to explore new territory around the map. Much like the camera, the player will be limited to moving their character within their current tier. Other than that, all movement within management will occur through the player’s control of the camera.
#### Combat Mode
In Combat Mode, all character interaction is done by clicking on unts. This brings up a menu with various choices, including move and attack. When either is selected, tiles are highlight where that action is possible. The player can then click on those tiles to execute that action.

![alt text](https://github.com/NathanCoit/4GP6Capstone/blob/master/Notes/combatmodeMovement.PNG "Combat Mode Movement")

### 10.2 - What will be the purpose of these movements (in each mode)?
#### Management Mode
The purpose of this character movement in management mode is to allow the player to explore unexplored territory and learn more about the opposing gods and their current power. It is yet undetermined how the camera and this player movement will coincide but likely the camera will follow the god character whenever they are moved but also will be able to move separately of the god to enable the player to see the greater majority of the map (that they have explored).
#### Combat Mode 
The purpose of moving units in Combat Mode is to position units in such way that they might attack the opposing god’s units so that the player can win combat. If these movements were not possible, it would be impossible for the game to progress.
