UnderGods Requirements Document (Rev 0)

Prepared by: The Mushroom Gods

Elijah Wilding - Student \#400013471

Sullivan Stobo - Student \#400031340

Nathan Coit - Student \#400022342

Harrison Lau - Student \#400020821

Zack Palantzas - Student \#400016191

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 13-10-2018

## The Purpose of the Project

### Background

The Game, "UnderGods", is being created as a capstone project for the 4GP6 capstone course at McMaster University. UnderGods will be created by The Mushroom Gods, a team consisting of the authors of this document, listed above. Completion of a capstone course is a requirement for graduation however the goal is also to learn and enjoy the process of creating a video game from start to finish.

### Goals

This capstone project is an opportunity for the team to use the skills that have been gained throughout their university education to create a impressive demonstration of what has been learned, highlighting their creative and technical skills. The hope is to gain an even better understanding of the game design process as well to participate in creating something that is loved by all members of the group. 

This project is also a fantastic opportunity for the audience to experience the creativity that this group possesses. The end goal should showcase this groups talents to anyone who views or plays the game.

 
## Stakeholders

- Dr. Jacques Carette  
Dr. Carette is the professor for the capstone course this project is being created for and will be grading the final product.

- Sasha Soraine  
Sasha is the teaching assistant for the capstone course mentioned above and will be giving feedback and assistance through the academic year.

- McMaster University  
McMaster has creative rights to anything created as a student.

- The Mushroom Gods  
The Mushroom Gods is the team responsible for the design and development of the proposed project. The project will be graded as a capstone project for the team members.

- Students taking SFWR ENG 4GP6B  
The other students taking the capstone course will need to submit bug reports for the project at some later point in the semester.

- Players  
The people playing the game hold a stake on the project. The development must always take into account what the players want and their enjoyment. In terms of target audience, UnderGods is developed for players looking for a fantastical difficult challenge where they need to balance resources and upgrades. Players need to develop their own strategy and playstyle when it comes to defeating opposing gods and progressing through the game.

- Judges  
There will be judges who will be taking a close look at the project at the end of the year. They will have control over a non-trivial portion of the final grade. Not only academically, they are potential employers and thus the project should be as impressive and unique as possible.

## Mandated Constraints

### Solution Constraints

Any constraints set by Dr. Carette regarding the project. Currently those are that the project must be created using the Unity Game engine and that the game must have at least 15 minutes of play time.

### Implementation Environment of the Current System

* The project must be made to run on a computer running the Windows 10 or Mac OS.
* Input devices required must be commonly available, such as mouse and keyboard or a USB controller. Unusual control devices (such as VR headsets) are not to be used.

### Partner or Collaborative Applications

#### Unity

* The computers being used to develop this project must meet the minimum requirements for the Unity 3D and must adhere to any addition constraints that this software imposes.

### Off-the-Shelf Software

 
#### Unity

* Unity must be used to create the project. No other game engine or library may be used.

### Schedule Constraints

- A fully featured 'Version 0' of the project must be ready by a yet unspecified date in December, 2018.
- The project must be completed by a yet unspecified date in April, 2019.

### Budget Constraints

- A rough asset budget of $50 has been assigned to this project for assets, for example. If the entire development team agrees, this budget may be extended. There is no hard monetary constraint as it may not be necessary to spend this budget. However it is up to group discretion if they would like to purchase assets or other creative elements to enhance the project.

## Naming Conventions and Terminology
- 4X: a genre of strategy-based video game. It abbreviates eXplore, eXpand, eXploit, and eXterminate.
- Attack Timer: The timer that keeps track of how long the player has been in management mode. If a set time has elapsed, an enemy god will challenge the player.
- Combat Mode (CM): Refers to the gameplay mode associated with fighting an enemy god.
- Faith: The resource required to perform Godly abilities.
- Health Points (HP): A numerical representation of a units life. When HP reaches 0, the unit is dead.
- Gameplay Mode: A certain perspective that the player is viewing the game from. A gameplay mode provides gameplay options relevant to what the player is currently trying to do in the game.
- God: A deity of a specific object or concept. These gods exist in their distinct tiers, ranging from least to most powerful. The player will take the role of one of the least powerful gods.
- Management Mode (MM): Refers to the gameplay mode associated with managing villages and villages.
- Materials: The currency required to construct and upgrade buildings.
- Morale: A numerical representation of how happy a god’s worshippers are with their god which affects the units effectiveness in battle.
- Pause menu: A menu that contains options such as Settings, Continue, Save, End Game.
- Unit: A certain number of worshippers or a god specific unit. Units can engage in combat with other units.
- Unique Unit: A unit that can only be constructed by one specific god. These units have a unique appearance and a niche use.
- Village: A place where worshippers live. A village is associated with a specific god. All worshippers in that village worship that god.
- Worshipper: A person who worships a specific god. If that god is the player, the worshipper is under the player’s control and can be used in combat or to construct buildings.

## Relevant Facts and Assumptions

### Relevant Facts
- This game will only be playable with a mouse and keyboard. Controllers will not be supported.
- The project should function on both Windows 10 and Mac OS, but the Windows 10 version is being prioritized. Mac OS support is merely a coincidence, as the Unity engine allows projects to be built for either Windows or Mac Operating Systems.

### Assumptions
- It is assumed that the player of this game has experience using a computer and at least some experience playing 4X and strategy video games.

## The Scope of the Work

### Existing Inspirations

This game is inspired by the likes of Civilization, various 4X games and combat-strategy games (such as Hearthstone and Fire Emblem).

The out of combat gameplay mode (or simply, management mode) focuses more on managing the worshippers and the villages that they live in, much like Civilization. The player can decide how they want to manage each village under their control.

The in-combat gameplay mode (or simply, combat mode) pits two gods and their worshippers against each other. The style of combat is somewhat chess-like, similar to Fire Emblem. Additionally, the god fights alongside their worshippers in a hierarchical sense, similar to Hearthstone.

### Context of the Work
- This project will be graded for the 4GP6 capstone course.
- Development after the final grade has been assigned is not necessary.

## The Scope of the Product

### Product Boundary
- The project will include two gameplay modes; management mode and combat mode.

#### Management Mode
- In management mode, the player will able to view the world and interact with the villages that are in their control. The player will also be able to build additional buildings in their villages, choose to construct unique units or combine worshippers into stronger units.
- To initiate combat against an enemy god, they must select the opposing village and declare war upon them.

#### Combat Mode
- In combat mode the player will be presented with a view of the small area where combat will take place. The players and the enemy’s units will be arranged on a grid, where the player's god and the enemy's god displayed floating above. The player and the enemy will take turn moving each of their units. The player will be able to select one of their units to move and attack the enemy’s units. Units will receive HP (or more accurately, worshipper count associated with that unit) damage based on the opposing unit’s damage stat. If this results in a unit HP reaching 0, the unit is dead and removed from the battlefield.
- The battle ends when all of either the player's or the enemy’s units are dead, or when the player chooses to retreat. Retreating results in the retrieval of surviving units and a morale loss proportional to the units lost plus a penalty for surrendering.
- The player or the enemy can also choose to have their god enter the battlefield at any time. Gods are very effective in combat, but will not return if killed. If the player’s god dies, the game is reset to the last tier checkpoint. If the player defeats the enemy god, the player takes control of all that god’s villages and worshippers.


### Product Use Case (PUC) Table (Management Mode)
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
|1|Move the Camera|Player|Key Input(IN), 3D Position vector(OUT)|
|2|Create Building|Player|Key Input(IN), success Boolean(OUT)|
|3|Upgrade|Player|Key Input(IN), success Boolean(OUT)|
|4|Generate Materials|Player|Key Input(IN)|
|5|Declare War|Player|Mouse Position(IN), Battle Confirmation Menu(OUT)|
|6|Enemy God Declares War|System| Time(IN)|
|7|Start New Game|Player|Key Input(IN)|
|8|Load a Saved Game|Player|Key Input(IN)|
|9|Save Game|Player|Key Input(IN)|
|10|Pause Game|Player|Key Input(IN)|
|11|Unpause Game|Player|Key Input(IN)|
|12|Change Options|Player|Key Input(IN)|
|13|End Game|Player|Key Input(IN)|


### Product Use Case (PUC) Table (Combat Mode)
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
|14|Perform Action|Player|Mouse Position(IN), Mouse Button(IN), success Boolean(OUT)|
|15|Perform Godly Action|Player|Key Input(IN), 3D Position Vector(IN), Godly Action(OUT)|
|16|End Turn|Player|Key Input(IN)|
|17|Retreat|Player|Key Input(IN)|
|18|Win Battle|Player|Victory Screen(OUT)|
|19|Lose Battle|Player|Loss Screen(OUT)|

### Individual Product Use Cases

| PUC No. 1 | Event: Move Camera |
|:---:| --------------------- |
|**Trigger**| The player indicates which direction they would like to move. |
|**Preconditions**| The game is in management mode. The player is in control of their god in the game world.|
|**Procedure**| 1. Get the direction of movement. <br> 2. Continue to move camera until no further player input. |
|**Outcome**| The camera has been moved to the new position selected by the player. | 

| PUC No. 2 | Event: Create Building |
|:--------------:| ------------------------------ |
|**Trigger**| The player has opened build menu and selected building type. |
|**Preconditions**| The game is in management mode. The player is in control of their god in the game world.|
|**Procedure**| 1. Determine if player has the materials to build the building. <br> 2. Determine where player is choosing to build building and if it is valid. |
|**Outcome**| The chosen building is built in the chosen location. |

| PUC No. 3 | Event: Upgrade |
|:--------------:| ------------------------------ |
|**Trigger**| The player has selected a building, unit or ability to upgrade. |
|**Preconditions**| The game is in management mode. The player is in control of their god in the game world and has units, buildings or abilities which can be upgraded. They also must have the required amount of the appropriate resource to upgrade. |
|**Procedure**| 1. Apply the upgrade. |
|**Outcome**| The chosen building, unit or ability is upgraded accordingly. |

| PUC No. 4 | Generate Materials |
|:--------------:| ------------------------------ |
|**Trigger**| The village contains a mine which its sole purpose is to generate materials. |
|**Preconditions**| The player is in control of their god in the game world. The game is in management mode. |
|**Procedure**| 1. Level 1 mine is generated in village. <br> 2. Calculates a rate of materials per unit time. |
|**Outcome**| The player accumulates materials needed to make more buildings. |

| PUC No. 5 | Declare War |
|:--------------:| ------------------------------ |
|**Trigger**| The player is viewing an enemy village and confirms war on that God |
|**Preconditions**| The player is in control of their god in the game world. The enemy village has been discovered on the map. The game is in management mode|
|**Procedure**| 1. Load battlefield, units, and Gods partaking in the war. <br> 2. The game transitions into combat mode. |
|**Outcome**| The correct Gods and units are loaded correctly in the battlefield and the game is in combat mode. |

| PUC No. 6 | Enemy God Declares War |
|:--------------:| ------------------------------ |
|**Trigger**| The player has spent too much time in management mode without declaring war. |
|**Preconditions**| The player is in control of their god in the game world. The game is in management mode. |
|**Procedure**| 1. Load battlefield, units, and Gods partaking in the war. <br> 2. The game transitions into combat mode. |
|**Outcome**| The correct Gods and units are loaded correctly in the battlefield and the game is in combat mode. |

| PUC No. 7 | Event: Start New Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player clicks the Start New Game button from title screen. |
|**Preconditions**| The player has opened the game and is in the title screen.|
|**Procedure**| 1. Get player god selection. <br> 2. Load all assets required to play. |
|**Outcome**| The player gains control of their god in the game world and game starts. |

| PUC No. 8 | Event: Save Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player pauses the game and chooses to save |
|**Preconditions**| The player has opened the game and is in the title screen. |
|**Procedure**| 1. The player presses the pause button <br> 2. The player selects to save the game|
|**Outcome**| The player creates a checkpoint in the game which makes a text file containing their progress that can be re-loaded at a different time. |


| PUC No. 9 | Event: Load a Saved Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player reopens game and chooses save to load. |
|**Preconditions**| The player has previously saved a game when playing and has now reopened the game is in title screen.|
|**Procedure**| 1. Load all asset from their chosen save file. |
|**Outcome**| The player regains control of their god in the game world and game continues from where they left off. |

| PUC No. 10 | Event: Pause Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player presses the pause key or the pause button. |
|**Preconditions**| The player is in control of their god in the game world. |
|**Procedure**| 1. The game is paused. |
|**Outcome**| The game is paused. |

| PUC No. 11 | Event: Unpause Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player clicks the Return to Game button |
|**Preconditions**| The pause menu is open. |
|**Procedure**| 1. The game continues. |
|**Outcome**| The game is continued. |

| PUC No. 12 | Event: Change Options |
|:--------------:| ------------------------------ |
|**Trigger**| The player changes options in the Options menu. |
|**Preconditions**| The Options menu is open. |
|**Procedure**| 1. Adjust options. |
|**Outcome**| Options (like volume or camera scroll speed) have been changed. |

| PUC No. 13 | Event: End Game |
|:--------------:| ------------------------------ |
|**Trigger**| The player clicks the End Game button. |
|**Preconditions**| The pause menu is open. |
|**Procedure**| 1. Close the game. |
|**Outcome**| The game is closed. |

| PUC No. 14 | Event: Perform Action |
|:--------------:| ------------------------------ |
|**Trigger**| The game is in combat mode and the player selects a unit and then an action they desire. |
|**Preconditions**| The game is in combat mode and it is their turn.|
|**Procedure**| 1. Get player unit action selection. <br> 2. Get player action selection. <br> 3. Calculate effects of the actions. |
|**Outcome**| The chosen action is performed along with all its related effects. |

| PUC No. 15 | Event: Perform Godly Action |
|:--------------:| ------------------------------ |
|**Trigger**| The game is in combat mode and the player selects a Godly ability to use  |
|**Preconditions**| The game is in combat mode. It is the player’s turn. The player has enough faith. |
|**Procedure**| 1. Get godly action selection <br> 2. Select target. <br> 3. Calculate the effect of the godly action. |
|**Outcome**| The player unleashes a powerful attack on the enemy. |

| PUC No. 16 | Event: End Turn |
|:--------------:| ------------------------------ |
|**Trigger**| The game is in combat mode and the player selects the end turn button or all units have taken their actions.  |
|**Preconditions**| The game is in combat mode. It is the player’s turn. |
|**Procedure**| 1. Get player button selection or evaluate when all units have taken their turn. |
|**Outcome**| It becomes the enemy’s turn. |

| PUC No. 17 | Event: Retreat |
|:--------------:| ------------------------------ |
|**Trigger**| The game is in combat mode and the player presses the retreat button. |
|**Preconditions**| The game is in combat mode. It is the players turn. The player still has hp. |
|**Procedure**| 1. Calculate morale and unit loss.|
|**Outcome**| The game returns to management mode |

| PUC No. 18 | Event: Victory in Battle |
|:--------------:| ------------------------------ |
|**Trigger**| The enemy God’s hp goes down to 0. |
|**Preconditions**| The game is in combat mode and all of the enemy’s units have been defeated.|
|**Procedure**| 1. Calculate worshipper and morale gain. <br> 2. Transfer possession of village to player. <br> 3.  |
|**Outcome**| The game returns to management mode |

| PUC No. 19 | Event: Defeated in Battle |
|:--------------:| ------------------------------ |
|**Trigger**| The player’s God hp goes down to 0. |
|**Preconditions**| The game is in combat mode and all the player’s units have been defeated.|
|**Procedure**| 1. Determine last completed tier checkpoint. <br> 2. Load assets from checkpoint save. <br> 3. Load last save made. |
|**Outcome**| Returns player to last save. |

| PUC No. 20 | Event: Player Explores |
|:--------------:| ------------------------------ |
|**Trigger**| Player moves god into unknown territory. |
|**Preconditions**| The game is in management mode and the player desires to explore. |
|**Procedure**| 1. Determine what player can and cannot see. <br> 2. Move players god into new territory. <br> 3. Make new territory able to be seen by player. |
|**Outcome**| Player can see more of the map/territories. |

| PUC No. 21 | Event: Player Finds Hidden Treasure |
|:--------------:| ------------------------------ |
|**Trigger**| Player finds treasure hidden on the map. |
|**Preconditions**| The game is in management mode and the player has not yet found that treasure. |
|**Procedure**| 1. Determine type of treasure found. <br> 2. Calculate resource/stats to add. |
|**Outcome**| Player gains resources or god stats. |

## Functional Requirements
### Core Mechanics

#### Management Mode

| ID : MM-1 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 1 | **Originator:** Zack |
| **Description:** | The player must have the ability to move the camera around the world |
| **Rationale** | Without the ability to move the camera the player will not be able to find other villages, change viewpoints, and progress in the game.  |
| **Fit Criterion** | The camera viewpoint changes in relation to the direction input by the player. |
| **Priority** | Very high |

| ID : MM-2 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3 | **Originator:** Elijah |
| **Description:** | The player must be able to interact with their village(s).  |
| **Rationale** | Without the ability to interact with their villages the player will not be able to build/upgrade buildings leading to a lack of progression when it comes to the size/power of their army, godly abilities and conquer the world.  |
| **Fit Criterion** | When the player interacts with the village there is an response matching their desired output. |
| **Priority** | Very high |

| ID : MM-3 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 1 | **Originator:** Zack |
| **Description:** | The system must be able to calculate and display the location of villages on the world. |
| **Rationale** | The player needs to see the other villages that are available in order to declare war, take over enemy villages and progress in the game.  |
| **Fit Criterion** | Villages appear on the correct locations of the game. |
| **Priority** | High |

| ID : MM-4 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 4 | **Originator:** Harri |
| **Description:** | The player must have the ability to generate materials and worshippers. |
| **Rationale** | The player will be able to upgrade buildings with materials. The player’s god gains access to abilities depending on the number of worshippers they have. |
| **Fit Criterion** | The player’s total materials and/or worshipper count increases. |
| **Priority** | Very high |

| ID : MM-5 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 5 | **Originator:** Harri |
| **Description:** | The player must have the ability to declare war upon another god/village. |
| **Rationale** | In order to progress in the game, the player must defeat all of the other gods and thus must be able to declare war upon them and their villages. |
| **Fit Criterion** | The game mode changes to combat mode. |
| **Priority** | Very high |

| ID : MM-6 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 6 | **Originator:** Harri |
| **Description:** | The other gods will declare war upon the player if a set time has elapsed.|
| **Rationale** | The player cannot stall for too long to acquire excessive resources, increasing the game’s difficulty. |
| **Fit Criterion** | The game mode changes to combat mode. |
| **Priority** | Medium |

| ID : MM-7 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 1 | **Originator:** Elijah |
| **Description:** | The game must “fog out” higher tier areas and villages that have not been reached yet. |
| **Rationale** | The player cannot reach higher tiers without first defeating the previous tier(s) so this will show that the higher tiers are inaccessible until further game completion.  |
| **Fit Criterion** | Tiers that are not yet reached will be covered with fog. When a tier is unlocked the fog will be removed from that tier. |
| **Priority** | Low |

| ID : MM-8 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:**  | **Originator:** Sully/Elijah |
| **Description:** | The enemy gods must gain strength at a rate proportional to the player. |
| **Rationale** | The player would become too powerful if they stalled too long hence allowing the enemy gods to gain strength will enhance the challenge of the gameplay. |
| **Fit Criterion** | When a battle occurs its balanced. |
| **Priority** | Medium |

| ID : MM-9 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4  | **Originator:** Zack |
| **Description:** | The player must be able to construct/place buildings in their village(s). |
| **Rationale** | Buildings allow the player to generate resources, advanced weaponry, increase army size, develop higher godly abilities, and are essential for conquering the world. The correct building must be placed in the desired tile located in the village. |
| **Fit Criterion** | A player is able to become more powerful and progress in the game. |
| **Priority** | High |

| ID : MM-10 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4, 5  | **Originator:** Zack |
| **Description:** | The player must be able to view their amount of materials, worshippers, and morale. |
| **Rationale** | If the game cannot calculate and display the players current resources, the player will not know if they can build structures, whether it's smart to declare a war, and how powerful they currently are. |
| **Fit Criterion** | The player’s dynamic resources are calculated and displayed. |
| **Priority** | High |

| ID : MM-11 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 7  | **Originator:** Harri |
| **Description:** | The player must be able to start a new game. |
| **Rationale** | To play the game. |
| **Fit Criterion** | The game starts in management mode. |
| **Priority** | Very high |

| ID : MM-12 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4 | **Originator:** Nathan |
| **Description:** | The player must be able to choose from one of four core building types.  |
| **Rationale** | There are four core buildings that are required for progression throughout the game. The four core building types are resource generation, worshipper generation, worshipper upgrading, and worshipper housing. |
| **Fit Criterion** | All four core buildings are buildable within the game. |
| **Priority** | High |

| ID : MM-13 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4 | **Originator:** Harri, Sully |
| **Description:** | The building type Blacksmith improves worshippers’ performance in battle. |
| **Rationale** | Depending on the player’s playstyle, they have the ability to improve worshipper performance at the cost of resource they could put towards other improvements. |
| **Fit Criterion** | A Blacksmith building is buildable. |
| **Priority** | High |

| ID : MM-14 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4  | **Originator:** Zack |
| **Description:** | The building type Altar generates worshippers over a period of unit time for your God. These can be upgraded to boost the rate of worshippers that follow your God. |
| **Rationale** | Worshippers are the units in your army and are proportional to the size of your army. The amount of worshippers also unlocks godly abilities, thus the more worshippers the player has the more powerful abilities the player can utilize on the battlefield.  |
| **Fit Criterion** | An Altar is built |
| **Priority** | High |

| ID : MM-15 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4  | **Originator:** Zack |
| **Description:** | The building type Mine generates materials over a period of unit time proportional to number of invested worshippers where these worshippers become miners and are deducted from the worshipper total. |
| **Rationale** | Materials are used to build/upgrade buildings. Without a Mine, the player cannot build or upgrade buildings. |
| **Fit Criterion** | A Mine is built and can be assigned worshippers. |
| **Priority** | High |

| ID : MM-16 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 3, 4 | **Originator:** Harri |
| **Description:** | The building type Housing holds a certain number of worshipers. Upon upgrading a Housing building, its capacity increases. If a village has more worshipers than it has space in terms of housing, morale starts to decrease. |
| **Rationale** | Morale affects worshipper performance in battle. The higher their morale, the better their performance. |
| **Fit Criterion** | A Housing building is buildable. |
| **Priority** | High |

| ID : MM-17 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:**  | **Originator:** Elijah/Nathan |
| **Description:** | Upon coming back from a victory; resources, territory, buildings and abilities are calculated and taken from the enemy god as well as max morale being raised to its 100% max. |
| **Rationale** | The player should be rewarded for winning and incentivized to keep fighting higher tier gods.|
| **Fit Criterion** | Player gains resources, territory, buildings and an ability of the other god upon victory. |
| **Priority** | High |

| ID : MM-18 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:**  | **Originator:** Elijah/Nathan |
| **Description:** | Upon retreating from battle; the player should loses the units they lost in battle and their maximum morale should go down. |
| **Rationale** | The player should be have consequences for retreating.|
| **Fit Criterion** | Worshipper and morale are updated accordingly with the lost units and morale cap. |
| **Priority** | High |

| ID : MM-19 | Type : Functional |
| :----: | ---------------- |
| **Related PUC: 20**  | **Originator:** Elijah/Nathan |
| **Description:** | Territories not owned by a player should not be visible to them unless explored by that player's god. |
| **Rationale** | The player should have a motivation to explore and see what else exists on the map. |
| **Fit Criterion** | The fog uncovers when the player's god moves into it. |
| **Priority** | Medium |

| ID : MM-20 | Type : Functional |
| :----: | ---------------- |
| **Related PUC: 20**  | **Originator:** Elijah/Nathan |
| **Description:** | The player will have a controllable god model that they can move around to explore |
| **Rationale** | The player needs a visual representation of their ability to explore. |
| **Fit Criterion** | The god model moves when the user uses proper key binds. |
| **Priority** | Medium |

| ID : MM-21 | Type : Functional |
| :----: | ---------------- |
| **Related PUC: 21**  | **Originator:** Elijah/Nathan |
| **Description:** | Treasures that increase resources or stats will be hidden throughout the map. |
| **Rationale** | Incentivize exploration and time spent in management while incurring resources. |
| **Fit Criterion** | The player finds a treasure and boosts resources/stats. |
| **Priority** | Medium |

#### Combat Mode

| ID : CM-01 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14, 16  | **Originator:** Nathan |
| **Description:** | The player and enemy will each takes turns making actions. Since the player will typically be initiating battle against the enemy God, the player has the first turn to control their God and units. Afterwards, the game alternates between enemy and player phases. |
| **Rationale** | Using turns controls the flow of the game to allow for thoughtful or strategic gameplay to avoid the stress of a timer, for example. |
| **Fit Criterion** | A player and enemy will each be able to take a turn. |
| **Priority** | Very high |

| ID : CM-02 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14  | **Originator:** Nathan |
| **Description:** | The player will be able to select from their units once per turn to perform an action from their set of actions. The selected unit will be able to perform movement and/or combat actions. |
| **Rationale** | Being able to select a particular unit is the first step to having control over the battlefield as well as control over the execution of the player’s strategy. |
| **Fit Criterion** | Each unit is selectable in battle. |
| **Priority** | Very high |

| ID : CM-03 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14, 16  | **Originator:** Nathan |
| **Description:** | A God unit’s combat action list consists of attacking other units, providing a beneficial effect to friendly units and applying a negative effect to enemy units. Regular worshipper units may only attack enemy units. |
| **Rationale** | Actions are necessary to progress in combat mode (i.e. you can’t just stand around doing nothing). |
| **Fit Criterion** | The unit will be able to perform one combat action each turn. |
| **Priority** | Very high |

| ID : CM-04 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14  | **Originator:** Nathan |
| **Description:** | A unit is able to move at most two tiles during their turn. |
| **Rationale** | On each unit’s turn, the unit is allowed to move around the battlefield. Being able to reposition to attack, for example, is absolutely necessary in any combat-oriented strategy game. |
| **Fit Criterion** | A unit is able to move from one place to another in battle. |
| **Priority** | Very high |

| ID : CM-05 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14  | **Originator:** Nathan |
| **Description:** | A unit will be able to target an enemy unit. |
| **Rationale** | A unit needs the capability to target an enemy unit or ally unit when performing an action. |
| **Fit Criterion** | A unit is able to select another unit after selecting an action. |
| **Priority** | Very high |

| ID : CM-06 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 15 | **Originator:** Nathan |
| **Description:** | A God unit will be able to select from a list of abilities or actions on their turn. |
| **Rationale** | Along with the standard unit actions, gods will have special abilities that they can choose from during their turn. This allows the God units to stand out, not only visually (which is covered below) but functionally too. |
| **Fit Criterion** | The player will be able to use an ability or action in combat. |
| **Priority** | Very high |

| ID : CM-07 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 15  | **Originator:** Nathan |
| **Description:** | A player’s God unit will generate faith for each turn in combat. |
| **Rationale** | Godly abilities require a varying amount of faith to use. |
| **Fit Criterion** | A player will be able to generate faith in turn and spend the faith resource to use an ability in combat. |
| **Priority** | Very high |

| ID : CM-08 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14  | **Originator:** Nathan |
| **Description:** | A player will be able to group their worshippers into 1-5 units at the start of each battle. |
| **Rationale** | Each player can group their worshippers into 1-5 units. A unit’s attack strength depends on its number of worshippers. |
| **Fit Criterion** | The player is able to create units of groups of worshippers at the start of the battle with the sum total being equal to a certain percentage of the player’s total worshipper count. |
| **Priority** | Very high |

| ID : CM-09 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 2, 14  | **Originator:** Zack |
| **Description:** | The effectiveness of the worshippers in battle will be proportional to the player’s morale.  |
| **Rationale** | This creates a reward for being a good God to their worshippers by having appropriate housing for the amount of worshippers you have. |
| **Fit Criterion** | Morale affects the player’s army's strength. |
| **Priority** | Medium |

| ID : CM-10 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14, 18, 19  | **Originator:** Nathan |
| **Description:** | Each unit will have an individual attack strength which is boosted by the upgrades defined in management mode. |
| **Rationale** | Each unit will have an attack stat to determine the damage performed by an attacking action. |
| **Fit Criterion** | A unit has an attack strength stat. |
| **Priority** | Very high |

| ID : CM-11 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 14, 18 | **Originator:** Nathan |
| **Description:** | The player will be able to attempt to kill enemy units. If the enemy god unit is killed, the battle is considered a victory for the player. |
| **Rationale** | The win condition for a battle will be when the enemy god has no remaining health points. |
| **Fit Criterion** | The player will be able to kill an enemy unit through actions or abilities. |
| **Priority** | Very high |

| ID : CM-12 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 19  | **Originator:** Nathan |
| **Description:** | A unit will be able to die in battle. |
| **Rationale** | When a unit’s hit points drop to 0, they will be considered dead. If the a god unit has no more hit points, the opposing side wins. |
| **Fit Criterion** | If a unit runs out of health poins, it will die. If a god unit runs out of health points, the opposing side wins. |
| **Priority** | Very high |

| ID : CM-13 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 17  | **Originator:** Nathan |
| **Description:** | The player will have the option to surrender on their turn. |
| **Rationale** | If the player wishes not to die, they may retreat in battle but will have their worshipper morale lowered as a penalty.  |
| **Fit Criterion** | The player will always have the option to surrender during their turn. |
| **Priority** | Very high |

| ID : CM-14 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 19  | **Originator:** Nathan |
| **Description:** | If a worshipper unit dies, the worshippers assigned to that unit will be deducted from the total worshipper count of the player. |
| **Rationale** | Whether the player wins in combat or retreats, the total worshipper count of the player will be reduced based on the total number of worshippers killed in combat. This provides a consequence to retreating and performing poorly in battle. |
| **Fit Criterion** | The worshipper count outside of combat mode will be changed as units die in combat mode |
| **Priority** | Very high |


| ID : CM-15 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 16  | **Originator:** Sully/Harri |
| **Description:** | The player can end all of their units’ turns with one button. |
| **Rationale** | If the player wants to wait for the enemy units to come to them, for example, it is convenient to have a button to end all of their units’ turn. |
| **Fit Criterion** | There is a button that ends all units turns when pressed. |
| **Priority** | Medium |

| ID : CM-16 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 16  | **Originator:** Sully/Harri |
| **Description:** | If a unit cannot perform an action after moving, their turn will automatically end. |
| **Rationale** | Automatically ending a unit’s turn that cannot act will improve the pace of the game.. |
| **Fit Criterion** | When a unit has moved and cannot act, their turn ends. |
| **Priority** | Medium |


### Menus and other Systems

| ID : MS-1 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 10 | **Originator:** Harri |
| **Description:** | The player must have the ability to pause the game. |
| **Rationale** | The pause menu gives access to Continue, Save Game, End Game and Options. Also the pause menu pauses the attack timer. |
| **Fit Criterion** | Pause menu opens. |
| **Priority** | Low |

| ID : MS-2 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 11 | **Originator:** Harri |
| **Description:** | The player must have the ability to unpause the game. |
| **Rationale** | So the game can continue. |
| **Fit Criterion** | The game returns to management mode. |
| **Priority** | Low |

| ID : MS-3 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 13 | **Originator:** Harri |
| **Description:** | The player must have the ability to end the game. |
| **Rationale** | The player is not stuck playing the game for an eternity. |
| **Fit Criterion** | The game is closed. |
| **Priority** | Medium |

| ID : MS-4 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 8  | **Originator:** Elijah |
| **Description:** | The player must be able to save their game at any point during management mode. |
| **Rationale** | This is to allow the user to leave the game whenever they need and come back to where they left off. |
| **Fit Criterion** | A save file is successfully and correctly generated. |
| **Priority** | Medium |

| ID : MS-5 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 8  | **Originator:** Elijah |
| **Description:** | If the player dies then they will be given the option to load from an old save. |
| **Rationale** | This is to let the user continue to play. |
| **Fit Criterion** | The save file restores to state of last save before the player's death. |
| **Priority** | Low |

| ID : MS-6 | Type : Functional |
| :----: | ---------------- |
| **Related PUC:** 8  | **Originator:** Harri |
| **Description:** | The player must be able to continue their game from a previous save file. |
| **Rationale** | The player is able to stop playing and continue at another time. |
| **Fit Criterion** | The game loads to the same state as the save file. |
| **Priority** | Medium |

## Look and Feel Requirements

### Appearance Requirements

| ID : AR-1 | Type : Non-Functional (Appearance) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Harri |
| **Description:** | The game will use 3D models on a 3D terrain. |
| **Rationale** | The aesthetic is pleasing. |
| **Fit Criterion** | The game has 3D models on a 3D terrain. |
| **Priority** | Medium |

### Style Requirements

| ID : SR-1 | Type : Non-Functional (Style) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Harri |
| **Description:** | The game will have a medieval and godly style to it. |
| **Rationale** | The ideas of Gods and War fit best with a medieval theme. |
| **Fit Criterion** | The art style is consistent and medieval/godly. |
| **Priority** | Medium |

| ID : SR-2 | Type : Non-Functional (Style) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Harri |
| **Description:** | Each village has their own unique aesthetic. |
| **Rationale** | Each village will have the same type of structures, but will feel very different depending on where you are in the world. For instance, based off their village’s style, audio, units, and structures, the God of Fire’s village which will feel much more ferocious and intimidating compared to the God of Duck’s village. |
| **Fit Criterion** | Each village has their own unique aesthetic and visual aspects. |
| **Priority** | Medium |

| ID : SR-3 | Type : Non-Functional (Style) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Harri |
| **Description:** | The UI of the game will be clean and uncluttered. |
| **Rationale** | The player should not get lost in the UI. |
| **Fit Criterion** | 80% of players will find the UI design to be simple and intuitive. |
| **Priority** | Medium |

| ID : SR-4 | Type : Non-Functional (Style) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Harri |
| **Description:** | Each god has their own unique personality as well as weapon of choice. |
| **Rationale** | Each god should be differentiable and charming in their own ways. |
| **Fit Criterion** | Each god is unique. |
| **Priority** | High |

| ID : SR-5 | Type : Non-Functional (Style) |
| :----: | ---------------- |
| **Related PUC:** N/A  | **Originator:** Slu/Hri |
| **Description:** | In both management and combat mode, each god will have a unique layout and style to match the god’s theme. |
| **Rationale** | Fighting each god should feel different. Different maps facilitate this. |
| **Fit Criterion** | Each god has a unique set of maps that the player fights them on. |
| **Priority** | Medium |

### Requisite Assets

#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 17 | We have 10 different villages in each game that will contain their own unique look, feel and therefore audio. However, as a whole each god/village (there are 12 total that have been designed) will have their own unique background music. An exploration type audio for when the player is in between cities. A battlefield audio and a menu/pause screen. An audio clip for when the player is victorious in battle and one for being defeated in battle, therefore we will have 17 different audio clips.  |

#### Visual 
| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| 3D Models | Unknown | The plan is to use 3D models on a 3D map. It is unsure how many models will be needed at this point. Each god should be immediately identifiable from each other purely based off their visuals. Even the worshippers are unique and have their own models. |

## Usability and Humanity Requirements

### Ease of Use Requirements

| ID : EU-1 | Type : Non-Functional (Ease of Use) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Harri |
| **Description:** | The player should understand how to control the game after a short amount of game time. |
| **Rationale** | The player shouldn’t be frustrated trying to learn how to control the game. |
| **Fit Criterion** | 80% of players are able to quickly pick up how to play the game. |
| **Priority** | Medium |

### Personalization Requirements

| ID : PR-1 | Type : Non-Functional (Personalization) |
| :----: | ---------------- |
| **Related PUC:** 12 | **Originator:** Harri |
| **Description:** | The player must have the ability to change certain game options. Options they can change include audio settings, video settings and key binds. |
| **Rationale** | The player may have different needs and thus may need to change certain options to meet those needs. |
| **Fit Criterion** | Options may be changed. |
| **Priority** | Low |

### Learning Requirements

| ID : LR-1 | Type : Non-Functional (Learning) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Harri |
| **Description:** | Players above the age of 13 should be able to quickly pick up the game. |
| **Rationale** | The player shouldn’t be frustrated trying to learn how to play the game. |
| **Fit Criterion** | 80% of players are able to quickly pick up how to play the game. |
| **Priority** | Medium |

### Understandability and Politeness Requirements

| ID : UP-1 | Type : Non-Functional (Understandability and Politeness) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Harri |
| **Description:** | Players will be met with quirky puns. |
| **Rationale** | We want you to cringe. |
| **Fit Criterion** | The player cringed. |
| **Priority** | **Very** High |

| ID : UP-2 | Type : Non-Functional (Understandability and Politeness) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Slu/Hri |
| **Description:** | Players will be warned at the beginning of the game that violence will occur. |
| **Rationale** | Players should not be surprised that a key component to progression is violence.|
| **Fit Criterion** | A warning of violence exists. |
| **Priority** | Low |

### Accessibility Requirements

| ID : AC-1 | Type : Non-Functional (Accessibility) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Slu/Hri |
| **Description:** | The game will not have any flashing visuals to avoid triggering epilepsy.  |
| **Rationale** | We want to make the game playable to as many people as possible. |
| **Fit Criterion** | There aren’t any flashing visuals. |
| **Priority** | High |

| ID : AC-2 | Type : Non-Functional (Accessibility) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Slu/Hri |
| **Description:** | Assets will have high colour contrast to help mitigate troubles with colour blindness. |
| **Rationale** | We want to make the game playable to as many people as possible. |
| **Fit Criterion** | Players will not have trouble differentiating between different objects. |
| **Priority** | Medium |

## Performance Requirements

### Speed and Latency Requirements
| ID : SLR-1 | Type : Non-functional Requirements (Speed and Latency) |
| :----: | ---------------- |
| **Related PUC:** 1 | **Originator:** Zack |
| **Description:** | The game must be able to calculate the camera position in real-time. |
| **Rationale** | If the game can not calculate and move the camera in real time the delay will prohibit the player from optimal gameplay |
| **Fit Criterion** | The camera moves in response to the player’s camera control input in real-time. |
| **Priority** | Very High |

| ID : SLR-2 | Type : Non-functional Requirements (Speed and Latency) |
| :----: | ---------------- |
| **Related PUC:** 5 | **Originator:** Zack |
| **Description:** | The game must be able to move to the battlefield scene within 10 seconds |
| **Rationale** | If the player declares war on an enemy God they should not have to wait for a long time to engage in battle |
| **Fit Criterion** | The game changes to combat mode. |
| **Priority** | High |

| ID : SLR-3 | Type : Non-functional Requirements (Speed and Latency) |
| :----: | ---------------- |
| **Related PUC:** 18 | **Originator:** Zack |
| **Description:** | A defeated gods worshippers and village will become the victorious players within 10 seconds. |
| **Rationale** | Once a player defeats a rival god, they should not have to wait long to take over their village and their worshippers. |
| **Fit Criterion** | The player becomes more powerful due to their victory. |
| **Priority** | High |

### Precision or Accuracy Requirements

| ID : PAR-1 | Type : Non-functional Requirements (Precision or Accuracy) |
| :----: | ---------------- |
| **Related PUC:** 4 | **Originator:** Harri |
| **Description:** | Resources should be accurately calculated. |
| **Rationale** | Much of the gameplay revolves around resource management so it is imperative that resources are precisely calculated. |
| **Fit Criterion** | Resource amount is calculated correctly. |
| **Priority** | Very High |

### Reliability and Availability Requirements

| ID : RAR-1 | Type : Non-functional Requirements (Reliability and Availability) |
| :----: | ---------------- |
| **Related PUC:** N/A | **Originator:** Slu/Hai |
| **Description:** | The game should very rarely crash (if ever). |
| **Rationale** | Game crashing = bad. |
| **Fit Criterion** | The game does not crash frequently on multiple systems. |
| **Priority** | Very High |

### Robustness or Fault Tolerance Requirements

| ID : RFTR-1 | Type : Non-functional Requirements (Robustness or Fault Tolerance) |
| :----: | ---------------- |
| **Related PUC:** 9 | **Originator:** Sully/Harri |
| **Description:** | In the event of a crash, save files will not be corrupted. |
| **Rationale** | Since there are no automatic save checkpoints, save files should not be affected in the event of a crash. |
| **Fit Criterion** | The player will be able to load from their most recent save file. |
| **Priority** | Very High |

### Capacity Requirements

| ID : CR-1 | Type : Non-functional Requirements (Capacity) |
| :----: | ---------------- |
| **Related PUC:** 2, 4 | **Originator:** Harri |
| **Description:** | The system should be able to handle at least two hundred (200) buildings on one map.  |
| **Rationale** | Each of the ten villages should have four types of buildings. The system should not be experiencing noticeable lag. |
| **Fit Criterion** | The system does not experience noticeable decrease in performance. |
| **Priority** | Low |

### Scalability and Extensibility Requirements

This project does not have any scalability and extensibility requirements concerning it.

### Longevity Requirements

| ID : LOR-1 | Type : Non-functional Requirements (Longevity) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game must have a total play time of at least 15 minutes. |
| **Rationale** | This was the minimum defined by Dr. Carette for the completion of the project and therefore it is very important that the final product plays for at least this amount of time.|
| **Fit Criterion** | The player will be able to perform all features of the game until having beaten the game in no less than 15 minutes. |
| **Priority** | Very High |

## Operational and Environmental Requirements

### Release Requirements

| ID : RR-1 | Type : Non-functional Requirements (Release) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will be designed using Unity and will be made to run on Windows 10 and Mac OS. |
| **Rationale** | We have decided as a group that we are only developing for Windows 10 and Mac OS because that is what is easily available to us. |
| **Fit Criterion** | The game will successfully run on Windows 10 and Mac OS. |
| **Priority** | Very High |

### Expected Physical Environment

There are no expected physical environment requirements for this project.

## Maintainability and Support Requirements

### Maintenance Requirements

This product has no maintenance requirements as after grading no further updates are planned to be implemented on this game.

### Supportability Requirements

There are no expected supportability requirements for this project. 

### Adaptability Requirements

There are no expected adaptability requirements for this project.

## Security Requirements

| ID : SR-1 | Type : Non-functional Requirements (Security) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Sully/Hri |
| **Description:** | No personal details will be asked of the player. |
| **Rationale** | We don’t need any details about the player for them to play the game. |
| **Fit Criterion** | No personal details are asked for. |
| **Priority** | Low |

## Cultural Requirements

| ID : CU-1 | Type : Non-functional Requirements (Cultural) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will contain no content that is purposefully offensive to any ethnic or religious groups. |
| **Rationale** | Offensive content can damage the reputation of the designers as well as McMaster University. |
| **Fit Criterion** | No ethnic or religious group will find offensive by any of the content within the product. |
| **Priority** | High |

## Legal Requirements

### Compliance Requirements

| ID : CO-1 | Type : Non-functional Requirements (Compliance) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will adhere to all terms and conditions of using Unity to develop it. |
| **Rationale** | Unity’s terms and conditions need to be followed from a legal standpoint.|
| **Fit Criterion** | All terms and conditions will be followed. |
| **Priority** | Very High |

| ID : CO-2 | Type : Non-functional Requirements (Compliance) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will comply with all terms and conditions of McMaster’s Integrity policies and this course as a whole. |
| **Rationale** | McMaster’s terms and conditions in all these matters need to be followed from a legal standpoint.|
| **Fit Criterion** | All terms and conditions will be followed. |
| **Priority** | Very High |

| ID : CO-3 | Type : Non-functional Requirements (Compliance) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will comply with all terms and conditions of Creative Commons License. |
| **Rationale** | Creative Commons’ terms and conditions need to be followed from a legal standpoint.|
| **Fit Criterion** | All terms and conditions will be followed. |
| **Priority** | Very High |

### Standards Requirements
| ID : STR-1 | Type : Non-functional Requirements (Compliance) |
| :----: | ---------------- |
| **Related PUC:**  N/A | **Originator:** Elijah |
| **Description:** | The game will comply with all standards set out by the course and its professor. |
| **Rationale** | The university and professor expect these standards to be followed. |
| **Fit Criterion** | All standards for this project will be followed. |
| **Priority** | High |


## Project Schedule

**Week of** | **Mode** | **What do?**
--- | --- | ---
Jan 28 | All | Test plan deliverable, Organize issues
. | CM |
. | MM |
Feb 4 | All | Address issues concerning currently broken features, Clean up code, Group code review, Refactor, Conventions, Create generic tooltip/information box/confirmation box, Detailed UI design for Main Menu (sound included)
. | CM | Fix looping of music, Lock camera to the map, Add a skybox, Implement end-all units’ turn, Move all of UI into canvas space
. | MM |
Feb 11 | All | Next deliverable, Detailed UI design for Options Menu (Includes Hotkeys), Detailed sound design for Options Menu (feedback mostly)
. | CM | Implement Gods going into battle, Implement auto-ending of a unit’s turn, Implement Surrender and its associated calculations, Rebalance unit movement and map size
. | MM | Implement Blacksmith and worshipper upgrades, Implement different map textures for different gods
Feb 18 | All |  
. | CM | Unit selection/distribution before a battle, Finish the skeleton for Godly abilities
. | MM | Implement controlling god, god stats, and hidden treasures, Add audio/visual feedback for HUD, Improve HUD design, Add animations to Movable gods
Feb 25 | All |
. | CM | Create a different kind of map for each God, Add models, Add sounds
. | MM | Implement Fog of War, Detailed UI design for Tier Rewards
March 4 | All | Implement New Game Tutorial, Implement Tutorial Glossary
. | CM | Add tooltips to everything
. | MM |
March 11 | All | Add any missing models, Add any missing sound effects
. | CM | Add pre-combat conversations, Make UI visually consistent with the rest of the UI, All the puns (!!!)
. | MM | Add animations to buildings (placement, movement, upgrade), Add animations to being challenged, Add animations to Tier rewards/blacksmith, Add animation to victory/defeat/game over/game complete
March 18 | All | Catch up. Extra time in case you fell behind.
. | CM |
. | MM |
March 25 | All | Catch up. Extra time in case you fell behind. FINISH NOW.
. | CM |
. | MM |



## Risks

The only risks to the success of the project are if the time is not allocated for each portion of this project to be completed. If the effort is not applied then it could result in a lack of quality gameplay and affect the grading received for the game as a whole.


## Costs

- There are no firm costs associated with the project. However as stated in the budget constraints section if the group decides to allocate money to purchase assets then those will fall into this domain. All of the applications used to create this project (such as the UDK) are free and therefore add no cost to this project.

## User Documentation and Training

### User Documentation Requirements

Due to McMaster owning creative rights to this project, there needs to exist some forms of documentation for this project such as outlines of its features, gameplay and other necessary background information. These documentation need to exist in order for possible future showcases of this project in future capstones even if this stream is ending soon :(

### Training Requirements

Tutorials for all aspects of the game will be implemented towards the end when all core mechanics and assets are very close to their final form. In addition to the tutorials, many actions or buildings, for example, will have tooltips to remind players of their uses in case they forgot since the tutorial.

## Waiting Room

Specific assets for each worshipper unit. Each unit should be, ideally, distinctive and unique. You should be able to immediately recognize a different unit however it has been put into the waiting room for now until the group finds they have an appropriate amount of time to devote to unique assets.

## Ideas for Solutions

* Using free unity assets that fit our art style. This will help decrease amount of time spent creating assets and allow more time to be given to the core mechanics of the game. 


***
The requirements document has taken into account the sales demo feedback.

This document has been updated taking into account information from the issues received.

