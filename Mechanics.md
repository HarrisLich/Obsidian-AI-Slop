# Game Mechanics

## Movement System

### Core Movement
- **Real-time movement** with smooth, responsive controls
- **Room-based exploration** similar to Binding of Isaac
- **Grid-based positioning** for tactical combat decisions
- **Collision detection** with walls, obstacles, and enemies

### Combat Triggering
- **Enemy Contact**: Touching an enemy initiates turn-based combat
- **Aggressive Monsters**: Some enemies attack on sight, triggering combat
- **Room Clearing**: Combat ends when all enemies in a room are defeated

## Combat System

### Turn-Based Combat (Chrono Trigger Style)
- **Initiative System**: Turn order based on character stats and equipment
- **Action Selection**: Choose attack, ability, item, or movement
- **Party Actions**: All party members act before enemy turn

### Interactive Defense - Parry System
- **Enemy Turn Engagement**: Players can parry enemy attacks during NPC turns
- **Timing-Based**: Successful parries require precise timing
- **Risk/Reward**: Failed parries result in increased damage
- **Party-Wide**: All party members can attempt parries

### Combat Phases
1. **Player Turn**: Select actions for all party members
2. **Action Resolution**: Execute player actions with visual feedback
3. **Enemy Turn**: Enemy actions with player parry opportunities
4. **Turn End**: Status effects and turn completion

### Party Combat
- **Maximum Party Size**: 3 characters
- **Character Specializations**: Mage, Tank, Ranger (expandable later)
- **Formation Bonuses**: Strategic positioning provides combat advantages
- **Shared Resources**: Party-wide health and status management

## Roguelike Loop

### Floor Structure
- **Multiple Rooms**: Each floor contains multiple combat and exploration rooms
- **Increasing Difficulty**: Each floor gets progressively harder
- **Boss Fights**: Every floor ends with a mandatory boss encounter
- **Floor Completion**: Defeating the boss unlocks the next floor

### Permadeath Mechanics
- **Character Death**: Individual party members can die permanently
- **Run Continuation**: Surviving members can continue or restart
- **Party Recovery**: Recruit new members to replace fallen comrades
- **Meta Progression**: Permanent upgrades and unlocks across runs

## Progression Systems

### Health System
- **Starting Health**: Fixed base health for each character
- **Maximum Health**: Can be increased through multiple systems
- **Health Sources**: Items, NPC interactions, story choices, achievements

### Equipment System (RuneScape Inspired)
- **Helmet Slot**: Head protection and bonuses
- **Chestplate Slot**: Body armor and core stats
- **Legs Slot**: Lower body protection
- **Boots Slot**: Footwear and movement bonuses
- **Quiver/Arrows Slot**: Ammunition for ranged weapons
- **Main Hand Slot**: Primary weapon
- **Off Hand Slot**: Shield or secondary weapon
- **Ring Slot**: Magical enhancements
- **Amulet Slot**: Necklace bonuses
- **Braces/Gloves/Bracelet Slot**: Hand protection and bonuses
- **Cloak Slot**: Back item with special properties

### Weapon Classes
- **Bow**: Ranged physical damage, requires arrows
- **2-Handed Sword**: High damage, no off-hand equipment
- **Magic Staff**: Magical damage, mana-based abilities

## Core Systems

### Resource Management
- **Health**: Individual character health pools
- **Mana**: Used for magical abilities and staff attacks
- **Arrows**: Consumable ammunition for bows
- **Inventory**: Limited space requiring strategic choices

### Randomization
- **Item Drops**: Procedurally generated equipment and consumables
- **Enemy Spawns**: Varied enemy types and combinations per floor
- **Room Layouts**: Different room configurations and challenges
- **Boss Variants**: Multiple boss types with different patterns

## Integration with Inspirations

### From Binding of Isaac
- **Room-based exploration** and clearing
- **Floor progression** with boss fights
- **Item synergies** creating powerful combinations
- **Roguelike permadeath** and meta-progression

### From Chrono Trigger
- **Turn-based combat** system
- **Party management** and character roles
- **Pixel art aesthetic** and visual style
- **Strategic depth** in combat decisions

### From RuneScape
- **Clear equipment slots** with distinct purposes
- **Simple stat system** that's easy to understand
- **Equipment progression** as core advancement