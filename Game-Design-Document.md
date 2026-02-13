# **Game Design Document**

> **Note:** This document describes the full game vision. See [Current Features](Home) for what's implemented in the latest release.

## **Project Vision**

Create a game that simulates the experience of being a necromancer running a kingdom with both living and undead citizens. The game blends RPG character progression with base-building and strategic management, while allowing for moral choices and character development. While the primary focus is on the necromancer gameplay, the architecture supports multiple playable factions (such as nature-based factions) that could serve as either allies or enemies. The necromancer faction should also be implementable as an AI-controlled ally or enemy, allowing for diverse gameplay experiences.

## **Core Requirements**

* Character is not necessarily evil due to being a necromancer, with meaningful moral choices  
* Ability to have living beings side by side with undead, including regular citizens  
* Kingdom/settlement management with strategy elements and base building  
* Player character exists in the game world as an agent whose activities and priorities you manage 
* Followers (both living and undead) have personalities, needs, and desires \- not just mindless pawns  
* Map system for long term planning/strategy and thinking about things you can't currently see

## **Game Elements**

### **2D tile-based graphics**

* Basic animated tiles for terrain, objects, and entities  
* Buildings are built out of individual tiles. Pre-made buildings for each major culture/style with the ability to make custom ones as well.  
* Buildings have pretty tile-based roofs, but you can see through the roof when the inside of the building is in your LOS(through windows or being inside it)  
* Buildings and rooms have "levels" based on various stats  
* Multiple z-levels with stairs/teleportation allowing access to them  
* Player can only see what is in their line of sight by default

### **Time System & Simulation**

* Based on a calendar system with 28-day months and 13-month years
* Game time flows at a configurable rate, with multiple speed options:
  * Paused (0x): For detailed planning and complex decisions
  * Normal (1x): Standard gameplay pace for routine activities
  * Fast (2x) to Ultra Fast (8x): For time-intensive activities or waiting periods
* Time ticks advance the simulation for all entities simultaneously
  * Player character's activities progress automatically based on the activity queue
  * Simulation continues during dialogue and menu interactions
  * Entities act according to their needs, personalities, and current goals
* Time-based resource consumption and production
* Daily, monthly, and seasonal cycles affecting gameplay elements

### **Activity-Priority Control System**

```mermaid
graph TD
    %% Title 
    title[Player Character Control System]
    style title fill:#f9f9f9,stroke:#999,stroke-width:1px,stroke-dasharray: 5 5,color:black

    classDef autonomous fill:#d4f1f9,stroke:#05a,stroke-width:2px,color:black
    classDef queue fill:#d5e8d4,stroke:#082,stroke-width:2px,color:black
    classDef immediate fill:#ffe6cc,stroke:#d79b00,stroke-width:2px,color:black
    classDef manual fill:#f8cecc,stroke:#b85450,stroke-width:2px,color:black
    classDef ui fill:#e1d5e7,stroke:#9673a6,stroke-width:2px,color:black

    %% Main Control Modes
    AutonomyProfiles[Autonomy Profiles<br>Character acts based on priorities]
    ActivityQueue[Activity Queue<br>Ordered sequence of specific tasks]
    ImmediateAction[Immediate Action Mode<br>Do this now, then resume queue]
    ManualOverride[Manual Override<br>Direct moment-to-moment control]

    AutonomyProfiles -->|Influences priorities<br>and decision-making| ActivityQueue
    ActivityQueue -->|"I need to do this first!"| ImmediateAction
    ImmediateAction -->|Tasks completed| ActivityQueue
    ActivityQueue -->|Precise control needed| ManualOverride
    ImmediateAction -->|Situation requires<br>direct control| ManualOverride
    ManualOverride -->|Situation resolved| ActivityQueue
    
    %% UI Elements connected to these modes
    ProfileEditor[Profile Editor<br>Configure behavior thresholds]
    QueueManager[Queue Manager<br>Add/remove/reorder tasks]
    DirectiveSystem[Directive System<br>Set high-level goals]
    VisualFeedback[Visual Feedback<br>Animations & indicators]

    ProfileEditor -->|Create and modify<br>behavior profiles| AutonomyProfiles
    QueueManager -->|Directly manage<br>task sequence| ActivityQueue
    DirectiveSystem -->|Generates activities<br>to achieve goals| ActivityQueue
    VisualFeedback -.->|Provides status information| ActivityQueue
    VisualFeedback -.->|Shows current focus| AutonomyProfiles
    
    %% Examples and use cases
    ExampleResearch[Example: Research Focus<br>Prioritizes study over eating]
    ExampleQueue[Example: Craft potion, then read book]
    ExampleImmediate[Example: Grab that rare ingredient]
    ExampleManual[Example: Combat or precise interactions]

    ExampleResearch -->|Type of| AutonomyProfiles
    ExampleQueue -->|Type of| ActivityQueue
    ExampleImmediate -->|Type of| ImmediateAction
    ExampleManual -->|Type of| ManualOverride
    
    %% Styling
    class AutonomyProfiles,ExampleResearch autonomous
    class ActivityQueue,ExampleQueue,QueueManager queue
    class ImmediateAction,ExampleImmediate immediate
    class ManualOverride,ExampleManual manual
    class ProfileEditor,VisualFeedback,DirectiveSystem ui
```

-   Control your character through a strategic activity queue rather than direct moment-to-moment control
    -   Right-click on objects and entities to reveal contextual actions
    -   Activities display estimated completion time and resource requirements
    -   Queue visualized with drag-and-drop reordering
-   Create and customize autonomy profiles to guide character behavior
    -   Set thresholds for addressing various needs
    -   Configure reaction policies for different events
    -   Save and quickly switch between profiles based on situation
-   Set high-level directives that your character autonomously works to achieve
    -   Character determines best sequence of activities to meet goals
    -   Progress tracking and milestone notifications
-   **Immediate Action Mode** - middle ground between queue and direct control
    -   Temporarily pause ongoing queue to perform specific short-term actions
    -   "Do this now, then resume" functionality for urgent but simple tasks
    -   Character completes the immediate actions in sequence, then returns to previous queue
    -   Perfect for quick adjustments without disrupting long-term plans
-   Manual override mode for combat and precise control situations
    -   Time dilation options during manual control (slow-motion, pause)
    -   Tactical overlay showing environmental factors
    -   Quick return to autonomy with single button press
-   Visual feedback through character animations, thought bubbles, and status indicators


### **Combat System**

* During regular gameplay, combat handled through activity system with strategic directions
* Option to enter detailed manual control mode for critical combat situations
* Turn-based with turn order determined by entity speed
* With large speed differences, faster entities may get multiple turns
* Combat transitions preserve ongoing simulation for uninvolved entities

### **Montage Mode**

* "Time skip" mode where full simulation is simplified
* Completely configurable, allowing in-depth customization of character/kingdom activities
* Event-based system where periodically you make meaningful decisions
* Can be canceled at any time to resume normal gameplay
* Primary method for long-term character development and skill acquisition

### **Kingdom Design**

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

## **Development Strategy**

Phased approach with increasing complexity:

### **Phase 1: Core Mechanics**

* Basic grid/tile system  
* Time system and simulation framework
* Activity-priority control system
* Simple building placement

### **Phase 2: Entity Framework**

* Character stats and attributes  
* AI behavior systems for NPCs
* Inventory and need systems
* Basic autonomy profiles

### **Phase 3: Necromancy Systems**

* Spell casting mechanics  
* Undead creation and control  
* Magic progression and research  
* Specialization paths

### **Phase 4: Personality Implementation**

* Trait-based character attributes  
* Needs and desires system  
* Relationship networks  
* Decision-making AI based on personality

### **Phase 5: Kingdom Management**

* Resource gathering and processing  
* Advanced building functionality  
* Population management  
* Economy system  
* Map system for strategic planning  
* Add the familiar system to extend player ability to affect their kingdom

### **Phase 6: Progression and Choices**

* Level-up style system with meaningful choices  
* Story/event system with moral decisions  
* Consequences system for choices  
* Multiple development paths

### **Phase 7: Multi-Faction Framework (Long-term)**

* Abstract faction system supporting various ideologies/themes  
* AI controllers for all faction types  
* Diplomatic relationships and interactions between factions  
* Nature-based and other thematic factions as alternatives to necromancer