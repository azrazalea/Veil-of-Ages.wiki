# Veil of Ages: Time and Needs System

> **Note:** The time system fundamentals (calendar, day/night cycle, tick system, speed controls) are implemented. Need system details beyond hunger and energy are aspirational. See [Current Features](Home) for the latest release.

This document outlines the time system, need mechanics, and overall pacing design for Veil of Ages.

## Time System Fundamentals

### Game Time Structure
- **Base-56 System** aligned with the Riverside Calendar's 28-day months
- **Second**: Basic time unit
- **Minute**: 56 seconds
- **Hour**: 56 minutes
- **Day**: 14 hours (active period)
- **Month**: 28 days
- **Year**: 13 months (364 days)

### Day/Night Cycle

The day/night cycle is central to gameplay, especially for a necromancy-themed game where undead creatures thrive in darkness. Each 14-hour day is divided into four phases:

| Phase | Duration | Description |
|-------|----------|-------------|
| Dawn  | 1 hour   | Sunrise transition, always hour 0 |
| Day   | Varies   | Full daylight, safe for living |
| Dusk  | 1 hour   | Sunset transition |
| Night | Varies   | Darkness, undead advantage |

#### Seasonal Variation

Day and night lengths vary by season, creating strategic implications:

| Season        | Day Hours | Night Hours | Dusk Starts | Night Starts |
|---------------|-----------|-------------|-------------|--------------|
| Spring/Autumn | 5         | 7           | Hour 6      | Hour 7       |
| Summer        | 6         | 6           | Hour 7      | Hour 8       |
| Winter        | 4         | 8           | Hour 5      | Hour 6       |

This creates meaningful seasonal strategy:
- **Summer**: Living factions have more active daylight hours
- **Winter**: Undead factions thrive with extended darkness
- **Spring/Autumn**: Balanced, but still favoring darkness (necromancy theme)

#### Sunlight and Darkness

Certain creatures are affected by light conditions:
- **HasSunlight** (Dawn + Day): Dangerous for vampires, light-sensitive undead
- **IsDark** (Dusk + Night): Safe for undead, reduced visibility for living

#### Visual Representation

The `DaylightLevel` property provides smooth transitions:
- **Day**: 1.0 (full brightness)
- **Dawn/Dusk**: Gradual transition (0.1 to 1.0 or 1.0 to 0.1)
- **Night**: 0.1 (dim but not pitch black for gameplay)

### Tick System
- **Game Tick**: Basic simulation update unit
- **Tick Value**: 4.6 game seconds per tick
- **Tick Rate**: 8 ticks per real second (normal speed)
- **Game Time Flow**: 36.8 game seconds per real second (normal speed)

### Speed Options

| Speed Setting    | Game Ticks/Real Second | Game Time Per Real Second |
|------------------|--------------------------|---------------------------|
| Paused (0x)      | 0                        | 0 seconds                 |
| Slow (0.5x)      | 4                        | 18.4 game seconds         |
| Normal (1x)      | 8                        | 36.8 game seconds         |
| Fast (2x)        | 16                       | 73.6 game seconds         |
| Very Fast (4x)   | 32                       | 147.2 game seconds        |
| Ultra Fast (8x)  | 64                       | 294.4 game seconds        |

### Real Time Equivalents (Normal Speed)

| Game Time Unit    | Real Time Equivalent |
|-------------------|----------------------|
| 1 Hour            | 1.42 real minutes    |
| 1 Day (14 hours)  | 19.9 real minutes    |
| 1 Month (28 days) | 9.3 real hours       |
| 1 Year (13 months)| 5.02 real days       |

## Need System Design

### Primary Needs (Daily Attention)
- **Hunger**: 3 meals per day
- **Thirst**: 4 drinks per day
- **Energy**: 4 hours sleep per day
- **Hygiene**: 1 thorough grooming per day
- **Bladder**: 4 bathroom visits per day

### Secondary Needs (Multi-Day)
- **Social**: Gradual decay over 2-3 days
- **Fulfillment/Purpose**: Based on meaningful activities
- **Comfort**: Environmental and clothing-based

### Undead Variations
- **Zombies**: Replace food/drink with flesh hunger (1-2 times weekly)
- **Skeletons**: Replace biological needs with maintenance (weekly)
- **Liches**: Replace food/drink with magical energy consumption

## Daily Schedule and Pacing

### Time Budget Analysis

| Activity | Frequency | Total Time | % of Day | Real-Time (Normal) |
|----------|-----------|------------|----------|-------------------|
| Sleep | 1× | 4 hours | 28.6% | 5.7 minutes |
| Meals | 3× | 1 hour | 7.1% | 1.4 minutes |
| Hydration | 4× | 20 minutes | 2.4% | 0.5 minutes |
| Bathroom | 4× | 32 minutes | 3.8% | 0.7 minutes |
| Hygiene | 1× | 30 minutes | 3.6% | 0.7 minutes |
| Social | 2× | 1 hour | 7.1% | 1.4 minutes |
| Travel | Various | 1 hour | 7.1% | 1.4 minutes |
| Recreation | 1× | 1 hour | 7.1% | 1.4 minutes |
| Core Gameplay | Continuous | 5.2 hours | 37.1% | 7.4 minutes |

### Spatial Context
- Town crossing: ~27 game minutes (41.67 real seconds at normal speed)
- Home to work commute: ~15-20 game minutes one-way
- Need facilities distributed throughout settlements

## Movement and Action Implementation

### Movement System
- **Average Human**: 0.3 movement points per tick (3.33 ticks per tile)
- **Fast Entities**: 0.5 points per tick (2 ticks per tile)
- **Slow Entities**: 0.15 points per tick (6.67 ticks per tile)

### Movement Implementation
- Use accumulator pattern for fractional movement
- Visual position updates smoothly between grid positions
- Diagonal movement costs 1.4× more points (√2)
- Terrain modifiers affect movement point accumulation rate

### Action Timing
- **Quick Action**: 4 ticks (0.5 real seconds)
- **Standard Action**: 8 ticks (1 real second)
- **Complex Action**: 16 ticks (2 real seconds)
- **Extended Action**: 32 ticks (4 real seconds)

## Design Philosophy

The time system balances several key requirements:

1. **Realistic Daily Rhythm**: A day feels like a meaningful cycle with appropriate time for activities
2. **Need Management**: Needs are present and meaningful without dominating gameplay
3. **Progression Pacing**: A full year passes in about 5 real days, allowing for character development
4. **Tactical Detail**: Enough granularity for interesting combat and movement systems
5. **Performance Optimization**: Tick rate chosen to balance simulation detail with processing requirements

This system enables both intimate character control and broader kingdom development by providing flexible time scaling while maintaining a consistent underlying simulation.
