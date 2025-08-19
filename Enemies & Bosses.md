# Enemies & Bosses System

## Enemy Archetypes

### Basic Enemies
- **Goblin**: Low health, basic melee attacks, weak to all damage types
- **Skeleton Archer**: Ranged attacks, low health, vulnerable to melee
- **Slime**: Medium health, slow movement, resistant to physical damage
- **Bat**: Fast movement, low health, weak to ranged attacks
- **Zombie**: High health, slow movement, weak to fire damage

### Specialized Enemies
- **Mage**: Casts spells, low health, vulnerable to physical attacks
- **Shield Bearer**: High defense, low damage, weak to magic
- **Assassin**: High damage, low health, vulnerable to area attacks
- **Healer**: Supports other enemies, low health, priority target
- **Berserker**: High damage, low defense, weakens over time

## Enemy AI Behavior

### Basic AI Patterns
- **Aggressive**: Attacks on sight, chases player
- **Defensive**: Attacks only when approached
- **Patrol**: Moves in set patterns, attacks if disturbed
- **Ambush**: Hides until player is close, then attacks

### Advanced AI Behaviors
- **Formation Fighting**: Enemies coordinate attacks
- **Tactical Retreat**: Enemies withdraw when health is low
- **Calling Reinforcements**: Some enemies summon help
- **Environmental Awareness**: Enemies use terrain advantages

## Boss Encounters

### Floor Bosses
- **Floor 1**: Goblin King - Basic boss with minion spawning
- **Floor 2**: Skeleton Lord - Undead boss with ranged attacks
- **Floor 3**: Slime Queen - Acid-based attacks and splitting
- **Floor 4**: Bat Swarm - Multiple enemies with coordination
- **Floor 5**: Zombie Horde - Wave-based boss fight

### Boss Mechanics
- **Phase Transitions**: Bosses change behavior at health thresholds
- **Special Abilities**: Unique attacks and defensive moves
- **Minion Spawning**: Bosses create additional enemies
- **Environmental Hazards**: Boss rooms with dangerous terrain

### Boss Difficulty Scaling
- **Health Increase**: Each floor boss has more health
- **Damage Increase**: Boss attacks deal more damage
- **Ability Unlocks**: New boss abilities on higher floors
- **Minion Scaling**: More and stronger minions

## Combat Encounters

### Room Types
- **Combat Rooms**: Multiple enemies with strategic positioning
- **Elite Rooms**: Single powerful enemy with special abilities
- **Ambush Rooms**: Enemies appear after player enters
- **Boss Rooms**: Large areas designed for boss fights

### Enemy Spawning
- **Fixed Enemies**: Predetermined enemy placement
- **Random Spawning**: Enemies appear during combat
- **Wave-based**: Multiple waves of enemies
- **Conditional**: Enemies spawn based on player actions

## Enemy Progression

### Difficulty Scaling
- **Floor-based**: Enemies get stronger each floor
- **Health Scaling**: Enemy health increases with floor level
- **Damage Scaling**: Enemy attacks deal more damage
- **Ability Unlocks**: New enemy abilities on higher floors

### Enemy Variants
- **Basic Variants**: Standard enemies with different stats
- **Elite Variants**: Stronger versions with special abilities
- **Boss Variants**: Different boss types for variety
- **Seasonal Variants**: Special enemies for specific events

## Integration with Core Systems

### Combat Impact
- **Turn-based Mechanics**: Enemies follow turn-based rules
- **Parry Opportunities**: Different enemy attacks provide parry chances
- **Party Tactics**: Enemy types require different party strategies

### Progression Impact
- **Experience Rewards**: Enemies provide XP for character growth
- **Item Drops**: Enemies drop equipment and consumables
- **Challenge Scaling**: Difficulty increases with player progression

### Roguelike Elements
- **Permadeath**: Enemy encounters can end runs
- **Meta-progression**: Learning enemy patterns improves future runs
- **Randomization**: Enemy combinations vary between runs

## Tags
#enemies #bosses #combat #ai #difficulty #roguelike