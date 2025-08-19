# Goblin Enemy - Floor 1

## Enemy Overview
**Goblin** is the basic enemy type found on Floor 1, serving as the player's introduction to combat mechanics. Goblins are weak individually but can become dangerous in groups or at higher levels.

## Base Goblin Stats (Level 1)

### Core Stats
- **Health**: 50 HP
- **Mana**: 0 MP (goblins don't use magic)
- **Strength**: 8 (affects physical damage)
- **Dexterity**: 6 (affects accuracy and evasion)
- **Intelligence**: 2 (very low, no magical abilities)
- **Vitality**: 6 (affects health and resistance)
- **Speed**: 8 (affects turn order and movement)
- **Luck**: 4 (low critical hit chance)

### Combat Stats
- **Attack Accuracy**: 14 (8 strength + 6 dexterity)
- **Attack Damage**: 12-22 (8 strength × 0.5 + 1-10 random + 4 base weapon)
- **Defense**: 12 (6 dexterity + 6 armor)
- **Evasion**: 6 (dexterity-based)
- **Critical Hit Chance**: 2% (4 luck × 0.5%)

## Level Scaling

### Level 2 Goblin (+25% stats)
- **Health**: 63 HP
- **Strength**: 10
- **Dexterity**: 8
- **Intelligence**: 3
- **Vitality**: 8
- **Speed**: 10
- **Luck**: 5
- **Attack Accuracy**: 18
- **Attack Damage**: 15-25
- **Defense**: 14

### Level 3 Goblin (+50% stats)
- **Health**: 75 HP
- **Strength**: 12
- **Dexterity**: 9
- **Intelligence**: 3
- **Vitality**: 9
- **Speed**: 12
- **Luck**: 6
- **Attack Accuracy**: 21
- **Attack Damage**: 18-28
- **Defense**: 15

## Combat Behavior

### AI Patterns
- **Aggressive**: Attacks on sight, chases player
- **Simple Tactics**: Basic melee attacks, no special abilities
- **Group Behavior**: Multiple goblins coordinate basic attacks
- **Retreat**: May flee when health drops below 25%

### Attack Patterns
- **Basic Attack**: Standard melee strike
- **Charge Attack**: Moves 2 spaces then attacks (uses 2 AP)
- **Group Attack**: Multiple goblins attack same target

### Movement Patterns
- **Patrol**: Moves in simple patterns when not engaged
- **Chase**: Follows player when spotted
- **Formation**: Groups of 2-3 goblins maintain close proximity

## Combat Calculations

### Goblin vs Player Example
```
Level 1 Goblin attacks Level 1 Player:
- Goblin Attack Roll: 14 (accuracy) + Random(1-20) = 28
- Player Defense Roll: 12 (dexterity + armor) + Random(1-20) = 25
- Result: HIT (28 > 25)

Damage Calculation:
- Base Damage: 4 (weapon) + 4 (strength × 0.5) + Random(1-10) = 12
- Final Damage: 9-22 damage range
```

### Player vs Goblin Example
```
Level 1 Player attacks Level 1 Goblin:
- Player Attack Roll: 15 (intelligence) + Random(1-20) = 30
- Goblin Defense Roll: 12 (dexterity + armor) + Random(1-20) = 20
- Result: HIT (30 > 20)

Damage Calculation:
- Base Damage: 6 (staff) + 7.5 (intelligence × 0.5) + Random(1-10) = 20.5
- Final Damage: 20-30 damage range
```

## Encounter Design

### Room Placement
- **Solo Goblins**: 1 goblin in small rooms
- **Goblin Pairs**: 2 goblins in medium rooms
- **Goblin Groups**: 3-4 goblins in large rooms
- **Mixed Encounters**: Goblins with other enemy types

### Difficulty Scaling
- **Early Floor 1**: Mostly Level 1 goblins
- **Mid Floor 1**: Mix of Level 1-2 goblins
- **Late Floor 1**: Mix of Level 2-3 goblins
- **Boss Rooms**: Level 3 goblins as minions

## Rewards and Drops

### Experience Points
- **Level 1 Goblin**: 10 XP
- **Level 2 Goblin**: 15 XP
- **Level 3 Goblin**: 20 XP

### Item Drops
- **Common**: Basic health potions, small coins
- **Uncommon**: Basic equipment pieces, crafting materials
- **Rare**: Better equipment, special items (1% chance)

### Drop Rates
- **Health Potion**: 30% chance
- **Small Coin Pouch**: 50% chance
- **Basic Equipment**: 15% chance
- **Crafting Material**: 25% chance

## Balance Considerations

### Player Threat Assessment
- **Level 1 Player vs Level 1 Goblin**: 70/30 player advantage
- **Level 1 Player vs Level 2 Goblin**: 50/50 balanced
- **Level 1 Player vs Level 3 Goblin**: 30/70 goblin advantage
- **Multiple Goblins**: Each additional goblin +25% threat

### Combat Duration
- **1v1 Fights**: 2-3 turns
- **1v2 Fights**: 3-4 turns
- **1v3 Fights**: 4-5 turns
- **Group Fights**: 5-7 turns

## Integration with Core Systems

### Combat System
- **Turn-Based**: Goblins follow standard turn order
- **Parry Opportunities**: All goblin attacks can be parried
- **Formation Effects**: Multiple goblins gain coordination bonuses

### Party System
- **Role Effectiveness**: Tanks excel against goblin groups
- **Mage Advantage**: Magic staff effective against goblin armor
- **Ranger Tactics**: Bow users can kite goblins effectively

### Equipment System
- **Early Gear**: Basic equipment sufficient for Level 1 goblins
- **Mid Gear**: Better equipment needed for Level 2-3 goblins
- **Advanced Gear**: Superior equipment trivializes goblin encounters

## Tags
#enemy #goblin #floor-1 #combat #scaling #balance #roguelike