# Systems Design Document

## Core Systems

### World System

* Tile-based map management
* Zone designation (rooms, territories)
* Resource distribution
* Dynamic weather and time system

### Entity System

* Modular component-based design
* Shared base for all characters (living, undead, player)
* Building entities with functional purposes
* Trait-based behavior modification

### Turn Management

* Hybrid system allowing both simulation and manual control
* Priority-based action queuing
* Time scale controls
* Event scheduling

### Personality System

* Trait-based character attributes
* Relationship networks between entities
* Memory and event-response systems
* Different need systems for living vs undead entities

### Magic & Necromancy

**Energy Types**

* **Arcane Energy**: Permeates the universe, can be channeled by practitioners
* **Unholy Energy**: From Alaku, fuels basic undead creation and maintenance
* **Profane Energy**: Concentrated form of Unholy energy from Alorum

### Character Attributes

* **Strength (STR)**: Physical power
* **Dexterity (DEX)**: Base level needed for casting due to hand movements, affects defense and speed
* **Constitution (CON)**: Physical resilience, determines tolerance to Divine energy, secondary for mental fortitude
* **Intelligence (INT)**: Mental acuity, affects spell complexity and memorization
* **Willpower (WIL)**: Primary determinant of arcane capacity/mental fortitude
* **Wisdom (WIS)**: Arcane/Primal magical efficiency and divine/primal magic aptitude
* **Charisma (CHA)**: Influence over living followers and conscious undead

### Magic Resource System

* **Mental Fortitude**: Mental stamina for spellcasting
* **Body Health**: Physical wellbeing, affected by Divine energies
* ???

### Spellcasting Mechanics

**Spells**: Quick castings with immediate effects
**Rituals**: Extended castings with more powerful/permanent effects

### Undead Creation & Control

* **Creation Process**: Requires appropriate components, energy, and skill
* **Autonomy System**: Semi-autonomous even for mindless undead
* **Direct Control**: Temporary mental control over mindless undead
* **Intelligent Undead**: Operate via loyalty, agreements, or binding rituals

### Necromantic Paths

* Basic Arcane Magic (Starting)
* Arcane Necromancy (Early Progression)
* Profane Studies (Mid Progression)
* True Necromancy (Advanced Progression)

### Future Expansions

* **Additional Energy Types**: Holy, Vital, Sacred
* **Additional Paths**: Sacred Necromancy, Eclectic Necromancy, Sovereign Necromancy
* **Expanded Casting System**: Academic, Intuitive, Ritualistic styles
* **Temporal Effects on Magic**: Moon phases, daily cycles, seasons

## Character Progression

### Time Skip System
* Players can issue long-term directives and fast-forward time
* Directive types: Study, Kingdom, Character, etc
* Time advancement options: 3 months, 6 months, 1 year, 5 years, etc
* Interruption events for critical situations/interesting situations

### Skill Development Timescales

* Basic Necromantic Techniques: 1-2 years
* Specialized Undead Creation: 3-5 years
* Greater Undead Control: 8-12 years
* Highest Necromantic Arts: 20+ years

### Attribute Improvement

* Minor Improvement (+1): 2-4 years
* Significant Improvement (+2): 7-10 years
* Maximum Natural Potential: 15-20 years to reach

### Lifespan & Immortality

* Natural Lifespans: Human (~80 years), Elf (~750), Dwarf (~350)
* Normal Magical Extension: Up to 3x natural lifespan
* Undeath Advantages: Unlimited duration, immunity to disease, enhanced magic attunement
* Undeath Drawbacks: Physical transformation, new vulnerabilities, potential personality changes

### Succession System

* Designate any sapient being as heir
* Seamless control transfer upon death
* Strategic implications with time skip system

### Post-Death Options

* Observation mode after game over
* Default 10-year observation period
* Full simulation continues to show kingdom's fate

## Kingdom Management
### Resource System

* Resource nodes visible in the world
* Various categories: Materials, Food, Magic, etc
* Storage in building containers
* Work orders for gathering

### ## Building System

* Pre-designed buildings in various styles
* Modular construction for custom buildings
* Interior customization with furniture/workstations
* Roof system that fades when player enters

### Population Management

* Mixed living/undead population
* Different need systems by being type
* Job assignments based on abilities
* Housing and services requirements

### Research & Development

* Technological/magical advancement trees
* Laboratory and study buildings
* Knowledge acquisition through books, artifacts, experiments
* Specialization paths