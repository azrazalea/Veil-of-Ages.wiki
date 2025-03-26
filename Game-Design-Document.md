# Game Design Document

## Project Vision
Create a game that simulates the experience of being a necromancer running a kingdom with both living and undead citizens. The game blends RPG character progression with base-building and strategic management, while allowing for moral choices and character development.
While the primary focus is on the necromancer gameplay, the architecture supports multiple playable factions (such as nature-based factions) that could serve as either allies or enemies. The necromancer faction should also be implementable as an AI-controlled ally or enemy, allowing for diverse gameplay experiences.

## Core Requirements

* Character is not necessarily evil due to being a necromancer, with meaningful moral choices
* Ability to have living beings side by side with undead, including regular citizens
* Kingdom/settlement management with strategy elements and base building
* Player character exists in the game world as an RPG character who can move around and develop
* Followers (both living and undead) have personalities, needs, and desires - not just mindless pawns
* Map system for long term planning/strategy and thinking about things you can't currently see

## Game Elements

### 2D tile-based graphics
* Basic animated tiles for terrain, objects, and entities
* Buildings are built out of individual tiles. Pre-made buildings for each major culture/style with the ability to make custom ones as well.
* Buildings have pretty tile-based roofs, but you can see through the roof when the inside of the building is in your LOS(through windows or being inside it)
* Buildings and rooms have "levels" based on various stats
* Multiple z-levels with stairs/teleportation allowing access to them
* Player can only see what is in their line of sight by default

### Tick-based gameplay
* Simulation mode is simultaneous with the player's manual control. Time continuously advances regardless of player action.
  * May briefly pause for specific player UI reasons
  * Simulation continues during dialogue
  * Entities may end dialogue on their own impetus if they have a higher priority
  * Entities may refuse to talk to the player if they are too busy
  * All adjacent grid chunks are fully simulated
  * Further away, the simulation is simplified to not be fully grid-based and use less processing power
* Combat mode(only when the player is involved in combat) is turn-based with turn order determined by entity speed. With a large difference in speed, an entity may be able to have multiple turns per another entity's turns.
  * Debating still whether or not this mode is required. The current thought is player character auto-fights unless you enter this manual combat mode willingly with a button press. Possibly it will pop up and ask?
* Montage mode is a "Time skip" mode where the full simulation is turned off and even the local grid is run in the simplified simulation mode. This will be used if you start your character before they are an adult, or it can be manually activated if you want your character/kingdom to do something long-term.
  * Completely configurable, allowing you to have in-depth customization of what your character/kingdom does each day/week/month/year.
  * Event-based system where periodically you will be asked to make meaningful decisions to respond to situations your character has encountered
  * If used after being an adult, it can be canceled at any time if you decide you'd like to take back over
  * The primary intention of this mode is to break the usual game stereotype of "Sure, usually it would take 20 years of study to become good at X, but your player character is special and can gain the same abilities in 1 month". If you want to gain advanced skills for your character/build up your kingdom significantly, you'll want to use this mode.

### Kingdom design
* Player has limited information by default, and can only see what is in their character's LOS
  * Various methods to gain vision of more of the game world, including magic and direct minion control
* Player has limitations on their ability to tell other entities, including their own citizens, what to do.
  * By default, you must be close enough to be able to speak to an entity to give them orders
  * To make this easier, every faction has a easy to obtain/free "familiar" for the leader that can relay orders between citizens/intermediaries for the player at a relatively swift speed and report back responses and observations.
  * Using intermediaries (like supervisors/other leaders) and public communications methods becomes necessary
* The kingdom must take care of its citizens, and if they don't then the citizens will ignore player orders to take care of themselves
  * Living citizens will take care of their own basic needs (including buildings) if the kingdom does not provide, and will not work for the kingdom until these are met
  * Undead citizens will do similar, including feeding upon the living citizens indiscriminately
  * Setting up intermediaries to make decisions and keep things going properly for you gets more and more necessary as the kingdom grows
* Entities and/or the kingdom must gather resources like food, water, wood, metals, etc in order to maintain themselves
* Option to play in a true roguelike mode where the game ends with your death, or to use a succession system to pass on your legacy/kingdom
  * Successor must be chosen before death
  * Successor is an NPC like any other and can be ordered to focus in certain areas
  * If you die with no successor option to use a modified montage mode to watch where the kingdom goes after your death


## Development Strategy
Phased approach with increasing complexity:

### Phase 1: Core Mechanics

* Basic grid/tile system
* Tick-based simulation system
* Player character control
* Simple building placement


### Phase 2: Entity Framework

* Character stats and attributes
* Basic AI behaviors
* Inventory system
* Rudimentary needs system


### Phase 3: Necromancy Systems

* Spell casting mechanics
* Undead creation and control
* Magic progression and research
* Specialization paths


### Phase 4: Personality Implementation

* Trait-based character attributes
* Needs and desires system
* Relationship networks
* Decision-making AI based on personality


### Phase 5: Kingdom Management

* Resource gathering and processing
* Advanced building functionality
* Population management
* Economy system
* Map system for strategic planning
* Add the familiar system to extend player ability to affect their kingdom

### Phase 6: Progression and Choices

* Level-up style system with meaningful choices
* Story/event system with moral decisions
* Consequences system for choices
* Multiple development paths


### Phase 7: Multi-Faction Framework (Long-term)

* Abstract faction system supporting various ideologies/themes
* AI controllers for all faction types
* Diplomatic relationships and interactions between factions
* Nature-based and other thematic factions as alternatives to necromancer