# UnderGods Requirements Document (Rev 0)

Prepared by: *Team Name*

Team Member 1 - Student \#

Team Member 2 - Student \#

Team Member 3 - Student \#

Team Member 4 - Student \#

Team Member 5 - Student \#

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 13-10-2018

## The Purpose of the Project

### Background

- Why are you making this game?

The Game, "UnderGods", is being created as a capstone project for the 4GP6 capstone course at McMaster University. UnderGods will be created by The Mushroom Gods, a team consisting of the authors of this document, listed above. Completion of a capstone course is a requirement for graduation.

### Goals

- What do you want to get out of this? What do you want your audience to get out of this? etc.

This capstone project is an opportunity for the team to use the skills that have been gained throughout their University education to create a impressive demonstration of what has been learned, highlighting their creative and technical skills. 


## Stakeholders

Players, Dev Team, Instructor, Judges, etc.  
What is their stake in this?  

- Dr. Jacques Carette  
Dr. Carette is the professor for the capstone course this project is being created for and will be grading the final product.

- Sasha (That's her name right?)  
Sasha is the teaching assistant for the capstone course mentioned above and will be giving feedback and assistance through the academic year.

- The Mushroom Gods  
The Mushroom Gods is the team responsible for the design and development of the proposed project. The project will be graded as a capstone project for the team members.

- Students taking SFWR ENG 4GP6B  
The other students taking the capstone course will need to submit bug reports for the project at some later point in the semester.



## Mandated Constraints

Constraints that are imposed on you by external forces (ex. Dr. Carette)  
- Can't come up with any, tbh. Someone else plzz.

### Solution Constraints

Game engine, etc.  
- The project must be created using the Unity Game engine.

### Implementation Environment of the Current System

OS, input, etc. constraints  
- The project must be made to run on a computer running the Windows 10 OS.
- Input devices required must be commonly available, such as mouse and keyboard or a USB controller. More unusal control devices (such as VR headsets) are not to be used.

### Partner or Collaborative Applications

Constraints imposed by third party Applications you are using  
#### Unity
- The computers being used to develop this project must meet the minimum requirements for the Unity 3D and must adhere to any addition constraints that this software imposes.

### Off-the-Shelf Software

Third party Software Applications you must use  
#### Unity
- Unity must be used to create the project. No other game engine or library may be used.
#### Stuff to draw stuff we plan on using (Maya? Inkscape? Aseprite?)

### Schedule Constraints

- A fully featured 'Version 0' of the project must be ready by a yet unspecified date in December, 2018.
- The project must be completed by a yet unspecified date in April, 2019.

### Budget Constraints

- A rough asset budget of $50 has been assigned to this project for assets, for example. If the entire development team agrees, this budget may be extended.

## Naming Conventions and Terminology
- Abbreviations and specific (game/dev-related) terminology
- 4X: a genre of strategy-based video game. It abbreviates eXplore, eXpand, eXploit, and eXterminate.
- God: A deity of a specific object or concept. These gods exist in their distinct tiers, ranging from least to most powerful. The player will take the role of one of the least powerful gods.
- Worshiper: A person who worships a specific god. If that god is the player, the worshiper is under the players control and can be used in combat or to construct buildings.
- Unit: A single worshiper, a group of worshipers or a god specific unit. Units can engage in combat with other units.
- Unique Unit: A unit that can only be constructed by one specific god. These units have a unique appearance and a niche use. 
- Village: A place where worshipers live. A village is associated with a specific god. All worshipers in that village worship that god.
- Gameplay Mode: A certain perspective that the player is viewing the game from. A gameplay mode provides gameplay options relevant to what the player is currently trying to do in the game.

## Relevant Facts and Assumptions
- Ex. Assumptions about game genre, controller support on OS, etc.

### Relevant Facts
- This game will only be playable with a mouse and keyboard. Controllers will not be supported.
- The project should function on both Windows 10 and Mac OS, but the Windows 10 version is being prioritized. Mac OS support is merely a coincidence, as the Unity engine allows projects to be built for either Windows or Mac Operating Systems. 

### Assumptions
- It is assumed that the player of this game has experience using a computer and at least some experience playing 4X and strategy video games.

## The Scope of the Work

### Existing Inspirations
Games that inspired this one.  
This game is inspired by the likes of Civilization, various 4X games and combat-strategy games (such as Hearthstone and Fire Emblem).

### Context of the Work
Motivating factors to keep in mind during development 
What is expected of you, this game, etc.?  
- This project will be graded for the 4GP6 capstone course.
- Development after the final grade has been assigned is not necessary.


## The Scope of the Product

### Product Boundary
Project boundaries identify what should be included in the project as well as what should not be included.  
- The project will include two gameplay modes; management mode and combat mode.
#### Management Mode
- In management mode, the player will able to view the world and interact will the villages that are in their control. The player will also be able to build additional buildings in their villages, choose to construct unique units or combine worshipers into stronger units.
- The player can also move their units in management mode. Moving a combat unit such that it meets an enemies combat unit or village will result in combat, changing the game to Combat Mode.

#### Combat Mode
- In combat mode the player will be presented with a view of the small area where combat will take place. The players and the enemies units will be arranged on a grid, with the players god and the enemies god displayed above. The player and the enemy will take turn moving each of their units. Moving one unit onto another will result in those units fighting 


### Product Use Case (PUC) Table
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
| | | | |

### Individual Product Use Cases
- Give each use case number, name, trigger condition, preconditions, procedure, and outcome.

| PUC No. 1 | Event: Move Camera |
|:---------:| ------------------ |
|Trigger| The player indicates which direction they would like to move. |
|Preconditions| The player is in control of their god in the game world and the map exists to explore. |
|Procedure| 1. Get the direction of movement. <br> 2. Continue to move camera until no further player input. |
|Outcome| The camera has been moved to the new position selected by the player. | 

| PUC No. 2 | Event: Create Building |
|:---------:| ---------------------- |
|Trigger| The player has opened build menu and selected building type. |
|Preconditions| The player is in control of their god in the game world.|
|Procedure| 1. Determine if player has the resources to build the building. <br> 2. Determine where player is choosing to build building and if it is valid. |
|Outcome| The chosen building is built in the chosen location. |


## Functional Requirements
- Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.

### Core Mechanics
- Functional reqs related to the core mechanics of your game

| ID : CM-1 | Type : 1  |
| :----: | ---------------- |
| **Related PUC: 1** | **Originator:** Elijah |
| Description: | Here |
| Rationale | Here |
| Fit Criterion | Here |


#### Primary Gameplay Mode
- FRs related to the main game mode
- Don't forget game progression/win conditions/etc (link to high-concept if possible)

#### Alternate Game Modes
- FRs related to alternate game modes if applicable

### Menus and other Systems
- FRs related to other system interactions (ex. "Clicking the play button on the menu starts the game")


## Look and Feel Requirements
- Requirements relating to feel, style, and theme. Should include ID, related PUC,
Originator, Description, Rationale, Fit Criterion, and Priority.

### Appearance Requirements

### Style Requirements
- "Feel" / Theme related requirements

### Requisite Assets 
- List all required assets with rationale

#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 7 | We have 6 levels with unique look and feel, plus our menu/pause screen, therefore we require at least 6 distinct pieces of background audio for the levels and one for the menu. |

#### Visual (Models, Sprites, Menu icons, etc.)


## Usability and Humanity Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Ease of Use Requirements

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

### Learning Requirements

### Understandability and Politeness Requirements

### Accessibility Requirements


## Performance Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Speed and Latency Requirements

### Precision or Accuracy Requirements

### Reliability and Availability Requirements

### Robustness or Fault Tolerance Requirements

### Capacity Requirements

### Scalability and Extensibility Requirements

### Longevity Requirements


## Operational and Environmental Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Release Requirements
Ex. Hardware, audio levels, lighting levels, etc.

### Expected Physical Environment


## Maintainability and Support Requirements

### Maintenance Requirements

### Supportability Requirements

### Adaptability Requirements


## Security Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Cultural Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Legal Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Compliance Requirements
- Do you need your product to comply with any licensing requirements or other
imposed requirements?

### Standards Requirements
- Do you need your product to comply with existing standards (or standards
constrained by an external party)?


## Project Schedule
- Break project down into a list of tasks and schedule them appropriately


## Risks
- Identify any risks to the success of your project or its quality


## Costs
- Identify any costs (money/time) necessary for you to complete your project


## User Documentation and Training

### User Documentation Requirements

### Training Requirements


## Waiting Room
- Things you would like to implement if there is time


## Ideas for Solutions

