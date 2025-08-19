# Player Stats & Combat Math System

## Starting Player Stats

### Base Character Stats (Level 1)
- **Health**: 100 HP
- **Mana**: 50 MP
- **Strength**: 10 (affects physical damage)
- **Dexterity**: 10 (affects accuracy and evasion)
- **Intelligence**: 10 (affects magical damage and mana)
- **Vitality**: 10 (affects health pool and resistance)
- **Speed**: 10 (affects turn order and movement)
- **Luck**: 10 (affects critical hits and rare drops)

### Starting Equipment Bonuses
- **Basic Weapon**: +5 to relevant attack stat
- **Basic Armor**: +3 to relevant defense stat
- **Basic Accessories**: +1 to various stats

## Core Combat Equations

### Attack Accuracy Calculation
```
Attack Roll = (Attacker's Accuracy Stat + Random(1-20)) vs (Defender's Defense Stat + Random(1-20))

Accuracy Stat = Primary Attack Stat + Weapon Bonus + Equipment Bonuses
Defense Stat = Dexterity + Armor Bonuses + Equipment Bonuses

If Attack Roll > Defense Roll = HIT
If Attack Roll <= Defense Roll = MISS
```

### Damage Calculation
```
Base Damage = Weapon Damage + Stat Bonus + Random(1-10)

For Physical Attacks:
- Stat Bonus = Strength × 0.5
- Weapon Damage = Base weapon damage (varies by type)

For Magical Attacks:
- Stat Bonus = Intelligence × 0.5
- Weapon Damage = Base staff damage

Final Damage = Base Damage + Critical Hit Bonus (if applicable)
```

### Critical Hit System
```
Critical Hit Chance = Luck × 0.5%
Critical Hit Damage = Base Damage × 1.5
```

### Defense System
```
Defense Roll = Dexterity + Armor Bonuses + Random(1-10)

If Defense Roll > Attack Roll by 5+ = BLOCK (0 damage)
If Defense Roll > Attack Roll by 1-4 = REDUCED damage
If Defense Roll <= Attack Roll = FULL damage
```

## Equipment Impact on Stats

### Weapon Bonuses
- **Basic Bow**: +5 Dexterity, +3 Attack Damage
- **Basic 2-Handed Sword**: +5 Strength, +8 Attack Damage
- **Basic Magic Staff**: +5 Intelligence, +6 Magical Damage

### Armor Bonuses
- **Basic Helmet**: +2 Defense, +1 Vitality
- **Basic Chestplate**: +4 Defense, +2 Vitality
- **Basic Legs**: +2 Defense, +1 Speed
- **Basic Boots**: +1 Defense, +2 Speed

### Accessory Bonuses
- **Basic Ring**: +1 to random stat
- **Basic Amulet**: +1 to random stat
- **Basic Bracelet**: +1 to random stat

## Level 1 Player Example

### Starting Character (Mage Example)
- **Base Stats**: All 10
- **Equipment**: Basic Magic Staff, Basic Robes
- **Final Stats**:
  - Health: 100 HP
  - Mana: 55 MP
  - Intelligence: 15 (10 base + 5 staff)
  - Defense: 12 (10 dexterity + 2 robes)
  - Magical Attack: 13.5 (15 intelligence × 0.5 + 6 staff + 1-10 random)

### Combat Example
```
Player attacks Goblin:
- Player Attack Roll: 15 (intelligence) + Random(1-20) = 25
- Goblin Defense Roll: 8 (dexterity) + Random(1-20) = 18
- Result: HIT (25 > 18)

Damage Calculation:
- Base Damage: 6 (staff) + 7.5 (intelligence × 0.5) + Random(1-10) = 20.5
- Final Damage: 20-30 damage range
```

## Scaling Principles

### Player Progression
- **Level 2**: +2 to all stats
- **Level 3**: +2 to all stats
- **Equipment Upgrades**: +2-5 to relevant stats
- **Health Scaling**: +10 HP per level

### Enemy Scaling
- **Level 1**: Base stats (weak)
- **Level 2**: +25% to all stats
- **Level 3**: +50% to all stats
- **Boss Scaling**: +100% to all stats

## Combat Balance Guidelines

### Player vs Enemy Power Curve
- **Level 1 Player vs Level 1 Enemy**: 60/40 player advantage
- **Level 1 Player vs Level 2 Enemy**: 40/60 enemy advantage
- **Level 1 Player vs Level 3 Enemy**: 25/75 enemy advantage
- **Well-Equipped Player**: +20% advantage across all encounters

### Health Balance
- **Player Health**: 100-130 HP (Level 1-3)
- **Enemy Health**: 50-150 HP (Level 1-3)
- **Combat Duration**: 3-5 turns for balanced encounters
- **Risk Level**: Player can die in 3-4 hits if poorly equipped

## Tags
#player-stats #combat-math #equations #balance #progression #roguelike