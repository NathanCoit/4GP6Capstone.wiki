**BOLDED** means this needs to be changed in req doc

Combat Mode


CM - 1 The player and enemy will each takes turns making actions.
	
Test Cases: 
* Can create player unit
* Can create player unit
* End all player units’ turns prematurely
* End player turn by moving and ending turn prematurely
* End player turn by moving and attacking all units
* End player turn by moving and attacking some units while ending some unit’s turns prematurely


CM - 2 The player will be able to select from their units once per turn to perform an action 
	
Test Cases: 
* Make sure each player’s units’ turn ends upon hitting End Turn
* Make sure each player’s units’ turn ends upon performing an attack

CM - 3 A unit will be able to perform an **ATTACKING** action once per turn
	
Test Cases:
* Make sure unit that has attacked is not selectable again until end of round
* Check that units that only moved can still attack

CM - 4 A unit will be able to target **AN ENEMY** unit
	
Test Cases: 
* Check enemy unit’s worshiper count before and after an attack
* Check to make sure you can’t attack friendly units
* Check to make sure you can’t attack yourself

CM - 5 A unit is able to move **AT MOST TWO TILES** during their turn
	
Test Cases:
* Check if movable list is empty
* Check if unit can still move if they’ve only moved one tile

CM - 6 A God unit will be able to select from a list of abilities or actions on their turn
	
Test Cases: 
* Select God unit (fail) (ASSUMES FIRST UNIT SPAWNED WILL BE GOD)
* Select God unit’s Ability menu and specified ability (fail)
* Check to see if ability effect has taken place (fail)

CM - 7 A players god unit will generate faith for each turn in combat
	
Test Cases:
* Make sure faith is generated the start of each turn
* Make sure player faith does not increase during enemy turn
* Make sure enemy faith does not increase during player turn
* Make sure faith does not exceed cap
* Make sure faith cannot go below 0

CM - 8 A player will be able to group their worshippers into 1-10 group units at the start of each battle
	
Test Cases:
* Check if feature exists (it won’t)

CM - 9 The effectiveness of the worshippers in battle will be proportional to moral
	
Test Cases:
* Check attack strength at minimum morale (0.2 according MM) vs attack strength at maximum morale (1.0)
* Check attack strength of a unit before and after change in morale and make sure they are unequal (higher morale should be higher attack strength value)
* Make sure attack strength cannot be negative (i.e. check value at minimum morale)


CM - 10 Each unit will have an individual attack and health stat which is determined by the upgrades defined in the management mode. If a unit has no health, they will be considered dead.
	
Test Cases:
* Make sure a unit is alive, then decrease its worshiper to 0 and then check if it still exists (it shouldn’t)
* Compare two units with different worshiper counts and make sure they have different attack strength values
* Compare two units with the same worshiper count and make sure they have the same attack strength values

CM - 11 The player will be able to attempt to kill enemy units. If the enemy god unit is killed, the battle is considered a victory for the player 
	
Test Cases:
* Kill enemy unit and check if enemy unit list got shorter
* Kill enemy god unit and see if it ends battle
* Hit enemy unit (without killing them) and make sure enemy unit list is the same

CM - 12 A player’s unit will be able to die in battle

Test Cases:
* Have enemy kill player unit and make sure player unit list is shorter

CM - 13 The player will have the option to surrender on their turn

Test Cases:
* Make sure surrender function is called after clicking surrender button (FAIL)
* Make sure game goes back to management mode (FAIL)
* Make sure worshiper count is adjusted and morale is decreased (FAIL)

CM - 14 If a worshipper unit dies, a worshipper will be deducted from the total worshiper count of the player

Test Cases:
* Get total worshipper count before a unit dies, have a unit die, check value of total worshiper count (will fail for now with the way things are set up)


Management Mode
MM - 1: The player must have the ability to move the camera around the world

Test Cases:
* Compare position before and after wasd key press.
* Compare position before and after mouse movement by screen border.

MM - 2: The player must be able to interact with their village(s).

Test Cases:
* Clicking on a village highlights the village.
* Pressing the ‘u’ key when a village is highlighted should upgrade the village with the correct amount of resources and the village is not fully upgraded already.


MM - 3: The system must be able to calculate and display the location of villages on the world.

Test Cases:
* Each faction has a village building
* Village buildings are within the god’s territory
* Village buildings are randomly placed inside the owning god’s territory


MM - 4: The player must have the ability to generate materials and worshippers.

Test Cases:
* A village building will increase the player’s resources and worshippers proportional to the number of villages and upgrade levels of each
* The player faction will generate resources over time


MM - 5: The player must have the ability to declare war upon another god/village.

Test Cases:
* Must be able to select enemy village
* Pressing ‘b’ once selected should take them to war
* There will be transitional cutscene animation between modes when a player declares battle


MM - 6: The other gods will declare war upon the player if a set time has elapsed.

Test Cases:
* After time N, an enemy god will enter combat mode with the player
* The challenging enemy god is part of the current Tier
* A warning appears to alert the player that a challenge is about to begin once X time has elapsed


MM - 7: The game must “fog out” higher tier areas and villages that have not been reached yet.

Test Cases:
* Tiers above the current player’s tier should not be visible
* The next tier should pop in when a tier is beaten
* An animation will play once a new tier is unlocked

MM - 8: The enemy gods must gain strength at a rate proportional to the player.

Test Cases:
* Enemy gods upgrade their buildings
* Enemy gods build new buildings
* It costs them more than the player to build or upgrade



MM - 9: The player must be able to construct/place buildings in their village(s).

Test Cases:
* Attempt to place a building within the player’ territory with no other buildings 
* The player cannot place a building in an area not within their territory
* The player cannot place a building within range of another building
* The player will be able to move buildings within their territory and place


MM - 10: The player must be able to view their amount of materials, worshippers, and morale.

Test Cases:
* Resource counts displayed on UI (check text not null)
* Resource counts in UI match gameobject values
* Resource count starts at 0


MM - 11: The player must be able to start a new game.

Test Cases:
* A new game option is clickable in the main menu
* The player is given the option to choose a starting god and name
* Factions are generated to fill each tier with no god type being the same between gods
* Each god starts with buildings proportional to their difficulty
* The game starts with the play in tier 0
* The map is generated upon new game


MM - 12: The player must be able to choose from one of four core building types.

Test Cases:
* In build mode pressing ‘a’ selects altar
* In build mode pressing ‘s’ selects mine
* In build mode pressing ‘d’ selects house
* In build mode pressing ‘f’ selects blacksmith
* UI shows player which building is currently selected to build

MM - 13: The building type Blacksmith improves worshippers’ performance in battle.

Test Cases:
* A blacksmith building exists
* The player can place a blacksmith building on the map (MM12)
* Only one blacksmith can exist at a time for each faction
* The blacksmith is able to be upgraded
* The blacksmith will have an option to open a “shop” ui for buying upgrades for your worshippers
* The “shop” will allow the player to buy buffs that carry into combat mode
* Buying a worshipper buff will cost materials
* The blacksmith building can be moved within the player’s territory
* The “shop” ui can be closed by the “esc” key

MM - 14: The building type Altar generates worshippers over a period of unit time for your God. These can be upgraded to boost the rate of worshippers that follow your God.

Test Cases:
* An altar building will increase the player’s worshippers over time proportional to the number of villages and upgrade levels of each
* Altar will show how many worshippers it is generating upon selection
* Player can place Altar on map
* Can be upgraded
* Can be moved


MM - 15: The building type Mine generates materials over a period of unit time.

Test Cases:
* A mine building will increase the player’s resource generation over time proportional to the number of mines and the upgrade levels of each
* Mine will show how many materials it is generating upon selection
* Can be placed
* Can be upgraded
* Can be moved

MM - 16: The building type Housing holds a certain number of worshipers. Upon upgrading a Housing building, its capacity increases. If a village has more worshipers than it has space in terms of housing, morale starts to decrease.

Test Cases:
* A Housing building raise morale if there are enough houses for worshippers.
* Housing will show how many worshippers it can house
* Can be placed
* Can be upgraded
* Can be moved

**MM - 17: Upon coming back from a victory; resources, territory, buildings and abilities are calculated and taken from the enemy god as well as max morale being raised to its 100% max.**

Test Cases:
* We added this requirement but did not have a chance to test it due to it being added to late into completing our V & V.

**MM - 18: Upon retreating from battle; the player should loses the units they lost in battle and their maximum morale should go down.**

Test Cases:
* We added this requirement but did not have a chance to test it due to it being added to late into completing our V & V.