# **Technical Design Document**

> **Note:** This document describes the full game vision. See [Current Features](Home) for what's implemented in the latest release.

## **Development Platform**

### **Godot Engine has been selected due to:**

* Free and open-source with no licensing restrictions  
* Excellent 2D support for tile-based games  
* Cross-platform compatibility  
* Node-based architecture suitable for complex entity relationships  
* Strong support for turn-based systems  
* Better resource efficiency compared to alternatives  
* Programmer-friendly with C\# support

## **Architecture Overview**

### **Core Systems Architecture**

* Entity-Component-System inspired design  
* Multi-threaded entity simulation  
* Data-driven configuration  
* Event-based communication system

### **Time System Architecture**

* Base-56 calendar system (28-day months, 13-month years)
* Tick-based simulation (4.6 game seconds per tick)
* Configurable time scale (paused through ultra-fast)
* Threaded simulation that continues during UI interactions
* Entity needs and status tracking on tick increments

### **Player Character Control System**

* Layered control architecture with four distinct modes:
  * Autonomy Profiles: Character follows behavior patterns and priorities
  * Activity Queue: Ordered sequence of specific tasks
  * Immediate Action Mode: Temporary queue interruption for urgent tasks
  * Manual Override: Direct moment-to-moment control
* Queue-based activity management system using direct manipulation UI
* Event-based interruption system for critical situations
* Visual feedback mechanisms for monitoring character status

## **Core Implementation Notes**

* Utilize Godot's scene system for modular design  
* Create flexible entity templates for easy modification  
* Use resource files for data definitions  
* Implement robust event system for interactions  
* Create clear interfaces between systems for maintainability
* Design with moddability in mind from the beginning
* Implement behavior tree system for autonomy profiles
* Activity queue backed by a priority-based task scheduler
* Central time controller managing simulation advancement

### **Activity System Implementation**

* Activities defined as composable data objects with:
  * Prerequisite conditions
  * Resource requirements
  * Estimated duration
  * Completion criteria
  * Interruption rules
* Activity factories for generating common task types
* Queue manager for handling interruptions and reprioritization
* Visual progress tracking for all queued activities

### **Autonomy Profile System**

* Profile configuration through weighted priority values
* Need threshold settings determining when actions are triggered
* Customizable response profiles for environmental events
* Saveable/loadable profile templates
* Dynamic adjustment based on character development

## **Performance Considerations**

* Multi-threaded entity thinking system  
* Spatial partitioning for efficient entity queries  
* Perception system with sensible limits  
* Time-based memory degradation  
* Scheduled thinking for less important entities
* Activity prediction and precalculation during idle cycles
* Simulation level-of-detail based on distance from player
* Incremental pathfinding for activity planning

## **Serialization Strategy**

* Entity state saving/loading  
* World persistence  
* Time skip storage formats  
* Savegame compatibility planning
* Activity queue serialization
* Profile settings persistence
* Directive history tracking

## **User Interface Approach**

### **Activity Management Interface**

* Right-click context menu on objects/entities for available actions
* Activity queue visualization with drag-and-drop reordering
* Real-time progress indicators for active tasks
* Visual distinction between automated and player-assigned activities
* Clear mode indicators for current control state
* Hover tooltips showing expected completion times

### **Profile Configuration Interface**

* Visual slider-based priority adjustment
* Preset templates for common play styles
* Need threshold visualization with warning indicators
* Toggle switches for optional behaviors
* Condition builder for complex priority rules

### **Directive Interface**

* High-level goal selection tools
* Progress tracking for directive completion
* Resource requirement visualization
* Estimated time-to-completion projections
* Sub-task breakdown and management

### **Immediate Action Interface**

* Quick-access hotbar for common immediate actions
* Temporary queue suspension visualization
* Return-to-queue confirmation options
* Priority override indicators

### **Manual Control Interface**

* Seamless transition from other control modes
* Combat-specific UI elements for tactical information
* Time dilation controls (slow/pause)
* Visible movement and action ranges
* One-click return to queue-based play

## **Implementation Priorities**

1. Core time and tick system framework
2. Basic entity behavior architecture
3. Activity queue implementation
4. Autonomy profile system
5. Manual override mode
6. Immediate action mode integration
7. UI components for each control mode
8. Visual feedback systems
9. Profile configuration tooling
10. Time dilation and simulation speed controls