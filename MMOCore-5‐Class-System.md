# MMOCore 5-Class System - Complete Design Document v2

## Table of Contents
1. [Design Philosophy](#design-philosophy)
2. [Progression Options Comparison](#progression-options-comparison)
3. [Final Choice: Option B (50/50 Split)](#final-choice-option-b-5050-split)
4. [Attributes System](#attributes-system)
5. [Skill Tree System](#skill-tree-system)
6. [Skills System](#skills-system)
7. [Class Overviews](#class-overviews)
8. [Detailed Class Breakdowns](#detailed-class-breakdowns)
9. [Trigger Configuration](#trigger-configuration)
10. [Gear Integration](#gear-integration)
11. [Balance Summary](#balance-summary)

---

# RPG Comparison & Philosophy

## How Other Games Handle Progression

| Game | System | Total Points | Completion % |
|------|--------|--------------|--------------|
| **Path of Exile** | Passive Tree | 123 | **~9%** |
| **Diablo 4** | Skill Tree | 58 | **~70%** |
| **Diablo 4** | Paragon Board | 225 | **~60-70%** |
| **WoW Dragonflight** | Class Tree | 31 | **~78%** |
| **WoW Dragonflight** | Spec Tree | 30 | **~75%** |
| **FFXIV** | Job Abilities | All | **100%** |

## Design Philosophy Spectrum

```
← More Choices / Harder                    Easier / Less Choices →

   PoE (9%)     D4 (65%)     WoW (75%)     FFXIV (100%)
      │            │             │              │
      │            │             │              │
   Extreme      Balanced      Guided        Fixed
   Freedom      Choices       Path          Build
```

## Our Target

- **Attributes**: 33% completion (max 1 of 3)
- **General Tree**: ~48% completion (3-4 of 7 branches)
- **Class Tree**: ~67% completion (4-5 of 7 branches)
- **Skills**: 8 available, only 5 equipped (choice)

## Core Principles

1. **Meaningful Choices** - Can't have everything
2. **Class Identity** - Each class feels unique
3. **Gear Dependency** - Equipment provides ~50% of power
4. **Grind Curve** - Progression slows at higher levels

- ✅ Can max ONE attribute fully
- ✅ Can complete SOME general tree branches
- ✅ Can complete MOST class tree branches
- ❌ Cannot max everything
- ❌ Cannot be good at all roles

---

# Progression Systems Overview

## Three Separate Systems

| System | Currency | How Earned | Purpose |
|--------|----------|------------|---------|
| **Attributes** | Attribute Points | Every 5 levels (×2) | STR/DEX/INT via `/attributes` |
| **General Tree** | General Tree Points | Every 10 levels | Universal passives (all classes) |
| **Class Tree** | Class Tree Points | Every 7 levels | Class-specific passives |

## Also Exists (Separate)

| System | Currency | How Earned | Purpose |
|--------|----------|------------|---------|
| **Skills** | Skill Points | Every level | Upgrade active ability power |
| **Skill Slots** | Quest Unlocks | Complete quests | Bind active abilities |

---

| Option | Name | Philosophy | At Lvl 50 | Grind Feel |
|--------|------|------------|-----------|------------|
| **Old** | Easy | Front-loaded | 75-80% | Minimal after 50 |
| **A** | Moderate | Slightly front-loaded | 57-60% | Light grind 50-100 |
| **B** | Balanced | Even split | 50% | Equal effort throughout |
| **C** | Grindy | Back-loaded | 40-43% | Heavy grind 50-100 |

---

## Option: EASY (Original)

### Distribution

| System | Total | At Lvl 50 | At Lvl 100 | % at 50 |
|--------|-------|-----------|------------|---------|
| Skills | 8 | 8 | 8 | **100%** |
| Attributes | 40 | 32 | 40 | **80%** |
| General Tree | 10 | 8 | 10 | **80%** |
| Class Tree | 14 | 10 | 14 | **71%** |

### Pros & Cons

| Pros | Cons |
|------|------|
| ✅ Players feel powerful quickly | ❌ Levels 50-100 feel unrewarding |
| ✅ New player friendly | ❌ No sense of progression late game |
| ✅ Less frustration | ❌ Too easy, no challenge |
| ✅ Can experiment early | ❌ Endgame is just "finishing touches" |

### Visual

```
Level 50 Completion:
Skills      ████████████████████ 100%
Attributes  ████████████████░░░░  80%
General     ████████████████░░░░  80%
Class Tree  ██████████████░░░░░░  71%
```

---

## Option A: MODERATE (60/40 Split)

### Distribution

| System | Total | At Lvl 50 | At Lvl 100 | % at 50 |
|--------|-------|-----------|------------|---------|
| Skills | 8 | 6 | 8 | **75%** |
| Attributes | 40 | 24 | 40 | **60%** |
| General Tree | 10 | 6 | 10 | **60%** |
| Class Tree | 14 | 8 | 14 | **57%** |

### Pros & Cons

| Pros | Cons |
|------|------|
| ✅ Good early progression | ❌ Still somewhat front-loaded |
| ✅ Endgame has meaning | ❌ 50-100 might feel slower |
| ✅ Balanced for casual players | ❌ Hardcore players finish too fast |
| ✅ Most skills available at 50 | ❌ Only 2 skills left to unlock |

### Visual

```
Level 50 Completion:
Skills      ███████████████░░░░░  75%
Attributes  ████████████░░░░░░░░  60%
General     ████████████░░░░░░░░  60%
Class Tree  ███████████░░░░░░░░░  57%
```

### Point Distribution

**Skills:**
| Level | 1 | 10 | 20 | 30 | 40 | 50 | 70 | 90 |
|-------|---|----|----|----|----|----|----|-----|
| Skill # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

**Attributes (40 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 2 levels | 24 |
| 51-100 | 1 per 3 levels | 16 |

**General Tree (10 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 8 levels | 6 |
| 51-100 | 1 per 12 levels | 4 |

**Class Tree (14 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 6 levels | 8 |
| 51-100 | 1 per 8 levels | 6 |

---

## Option B: BALANCED (50/50 Split) ⭐ RECOMMENDED

### Distribution

| System | Total | At Lvl 50 | At Lvl 100 | % at 50 |
|--------|-------|-----------|------------|---------|
| Skills | 8 | 5 | 8 | **62%** |
| Attributes | 40 | 20 | 40 | **50%** |
| General Tree | 10 | 5 | 10 | **50%** |
| Class Tree | 14 | 7 | 14 | **50%** |

### Pros & Cons

| Pros | Cons |
|------|------|
| ✅ Both halves of leveling matter | ❌ Slower early game |
| ✅ True sense of progression | ❌ May frustrate impatient players |
| ✅ Endgame is rewarding | ❌ Takes longer to feel "complete" |
| ✅ Balanced grind throughout | ❌ Must commit to reach potential |
| ✅ Encourages long-term play | ❌ Alt characters take time |

### Visual

```
Level 50 Completion:
Skills      ████████████░░░░░░░░  62%
Attributes  ██████████░░░░░░░░░░  50%
General     ██████████░░░░░░░░░░  50%
Class Tree  ██████████░░░░░░░░░░  50%
```

### Point Distribution

**Skills:**
| Level | 1 | 12 | 25 | 38 | 50 | 65 | 80 | 95 |
|-------|---|----|----|----|----|----|----|-----|
| Skill # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

**Attributes (40 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 2.5 levels | 20 |
| 51-100 | 1 per 2.5 levels | 20 |

**General Tree (10 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 10 levels | 5 |
| 51-100 | 1 per 10 levels | 5 |

**Class Tree (14 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 7 levels | 7 |
| 51-100 | 1 per 7 levels | 7 |

---

## Option C: GRINDY (40/60 Split)

### Distribution

| System | Total | At Lvl 50 | At Lvl 100 | % at 50 |
|--------|-------|-----------|------------|---------|
| Skills | 8 | 5 | 8 | **62%** |
| Attributes | 40 | 16 | 40 | **40%** |
| General Tree | 10 | 4 | 10 | **40%** |
| Class Tree | 14 | 6 | 14 | **43%** |

### Pros & Cons

| Pros | Cons |
|------|------|
| ✅ Endgame is very rewarding | ❌ Early game feels weak |
| ✅ Long-term engagement | ❌ High player drop-off risk |
| ✅ Hardcore players love it | ❌ Casual players may quit |
| ✅ Prestige in max level | ❌ Alt characters are painful |

### Visual

```
Level 50 Completion:
Skills      ████████████░░░░░░░░  62%
Attributes  ████████░░░░░░░░░░░░  40%
General     ████████░░░░░░░░░░░░  40%
Class Tree  █████████░░░░░░░░░░░  43%
```

### Point Distribution

**Skills:**
| Level | 1 | 12 | 25 | 38 | 50 | 65 | 80 | 95 |
|-------|---|----|----|----|----|----|----|-----|
| Skill # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

**Attributes (40 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 3 levels | 16 |
| 51-100 | 1 per 2 levels | 24 |

**General Tree (10 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 12 levels | 4 |
| 51-100 | 1 per 8 levels | 6 |

**Class Tree (14 total):**
| Level Range | Rate | Points |
|-------------|------|--------|
| 1-50 | 1 per 8 levels | 6 |
| 51-100 | 1 per 6 levels | 8 |

---

## Side-by-Side Comparison

### At Level 25

| System | Easy | Moderate | Balanced | Grindy |
|--------|------|----------|----------|--------|
| Skills | 4/8 | 3/8 | 2/8 | 2/8 |
| Attributes | 16/40 | 12/40 | 10/40 | 8/40 |
| General | 4/10 | 3/10 | 2/10 | 2/10 |
| Class | 5/14 | 4/14 | 3/14 | 3/14 |

### At Level 50

| System | Easy | Moderate | Balanced | Grindy |
|--------|------|----------|----------|--------|
| Skills | 8/8 | 6/8 | 5/8 | 5/8 |
| Attributes | 32/40 | 24/40 | 20/40 | 16/40 |
| General | 8/10 | 6/10 | 5/10 | 4/10 |
| Class | 10/14 | 8/14 | 7/14 | 6/14 |

### At Level 75

| System | Easy | Moderate | Balanced | Grindy |
|--------|------|----------|----------|--------|
| Skills | 8/8 | 7/8 | 6/8 | 6/8 |
| Attributes | 36/40 | 32/40 | 30/40 | 28/40 |
| General | 9/10 | 8/10 | 7/10 | 7/10 |
| Class | 12/14 | 11/14 | 10/14 | 10/14 |

### At Level 100

| System | Easy | Moderate | Balanced | Grindy |
|--------|------|----------|----------|--------|
| Skills | 8/8 | 8/8 | 8/8 | 8/8 |
| Attributes | 40/40 | 40/40 | 40/40 | 40/40 |
| General | 10/10 | 10/10 | 10/10 | 10/10 |
| Class | 14/14 | 14/14 | 14/14 | 14/14 |

---

## Visual Comparison: Progression Curves

```
EASY (Original):
Level:  1─────────25─────────50─────────75─────────100
Power:  ████████████████████████████████████░░░░░░░░░
                                        ↑ 80% at 50

MODERATE (Option A):
Level:  1─────────25─────────50─────────75─────────100
Power:  ██████████████████████████░░░░░░░░░░░░░░░░░░░
                              ↑ 60% at 50

BALANCED (Option B): ⭐ CHOSEN
Level:  1─────────25─────────50─────────75─────────100
Power:  ████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░
                        ↑ 50% at 50

GRINDY (Option C):
Level:  1─────────25─────────50─────────75─────────100
Power:  ██████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
                  ↑ 40% at 50
```

---

# Final Choice: Option B (50/50 Split)

## Summary

| System | Total | At Lvl 50 | At Lvl 100 | Completion % |
|--------|-------|-----------|------------|--------------|
| **Skills** | 8 | 5 | 8 | 62% → 100% |
| **Attributes** | 40 | 20 | 40 | 50% → 100% |
| **General Tree** | 10 | 5 | 10 | 50% → 100% |
| **Class Tree** | 14 | 7 | 14 | 50% → 100% |

## Why Option B?

1. **Fair Progression**: Both halves of the game (1-50 and 51-100) feel equally important
2. **Rewarding Endgame**: Players still have significant power to gain after 50
3. **Not Too Harsh**: 50% at halfway is intuitive and fair
4. **Skill Pacing**: Ultimate abilities unlock at high levels (80, 95) as rewards
5. **Retention**: Players have reasons to keep playing past 50

---
# Attributes System

## Default MMOCore Attributes

```yaml
strength:
  name: Strength
  max-points: 40
  buff:
    weapon_damage: 2      # +2 flat weapon damage per point
    max_health: 1%        # +1% max health per point

dexterity:
  name: Dexterity
  max-points: 40
  buff:
    physical_damage: 1.5  # +1.5% physical damage per point
    projectile_damage: 1  # +1% projectile damage per point
    attack_speed: 0.5%    # +0.5% attack speed per point

intelligence:
  name: Intelligence
  max-points: 40
  buff:
    magical_damage: 2     # +2% magic damage per point
    cooldown_reduction: 1 # +1% cooldown reduction per point
```

## Attribute Bonuses at Max (40 Points)

| Attribute | Full Investment (40 pts) |
|-----------|--------------------------|
| **Strength** | +80 Weapon Damage, +40% Max Health |
| **Dexterity** | +60% Physical Damage, +40% Projectile Damage, +20% Attack Speed |
| **Intelligence** | +80% Magic Damage, +40% Cooldown Reduction |

## Attribute Point Budget

| Setting | Value |
|---------|-------|
| Points earned | 2 per 5 levels |
| Total at level 100 | **40 points** |
| Can max | **1 of 3 attributes** (100%) |
| Or spread | 13/13/14 across all three (33% each) |

## Attribute Priority by Class

| Class | Primary | Secondary | Tertiary |
|-------|---------|-----------|----------|
| ⚔️ **Warrior** | **Strength** | Dexterity | Intelligence |
| 🛡️ **Paladin** | **Strength** | Intelligence | Dexterity |
| 🏹 **Marksman** | **Dexterity** | Intelligence | Strength |
| 🗡️ **Rogue** | **Dexterity** | Strength | Intelligence |
| 🔮 **Mage** | **Intelligence** | Dexterity | Strength |

---

# Skill Tree System

## Structure

Each class has access to **2 skill trees**:

```
skill-trees:
  - 'general'     # Shared by ALL classes
  - 'CLASS_NAME'  # Unique to each class (warrior/paladin/marksman/rogue/mage)
```

## Tree Dimensions

| Tree | Branches | Nodes per Branch | Total Nodes |
|------|----------|------------------|-------------|
| General | 7 | 3 | 21 |
| Class-Specific | 7 | 3 | 21 |
| **Combined** | 14 | 3 | **42** |

## Point Budget

| Tree | Points at Lvl 100 | Nodes | Completion |
|------|-------------------|-------|------------|
| General | 10 | 21 | **~48%** (3-4 branches) |
| Class | 14 | 21 | **~67%** (4-5 branches) |
| **Total** | **24** | **42** | **~57%** |

## Completion Philosophy

- **General Tree (48%)**: Forces tough choices on universal stats
  - Do I want Health OR Speed?
  - Do I want Defense OR Cooldown Reduction?
  
- **Class Tree (67%)**: Strong class identity but still must choose
  - Rogue: Max Crit Chance + Crit Power OR Max Dodge + Lifesteal?
  - Mage: Max Magic Damage OR Max Mana Regen?

---

# General Skill Tree (All Classes)

## Branch Layout

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Additional EXP | +2% | +3% | +5% | **+10%** |
| **B** | Max Health | +3% | +5% | +7% | **+15%** |
| **C** | Health Regen | +8% | +10% | +12% | **+30%** |
| **D** | Movement Speed | +2% | +3% | +5% | **+10%** |
| **E** | Cooldown Reduction | +3% | +5% | +7% | **+15%** |
| **F** | Defense | +2% | +3% | +5% | **+10%** |
| **G** | Max Resource (Mana/Rage/etc) | +5% | +7% | +8% | **+20%** |

## Player Choices (10 Points = 3 Full Branches + 1 Node)

**Tanky Build**: B (Health) + C (Regen) + F (Defense) = 9 pts
**DPS Build**: A (EXP) + E (Cooldown) + G (Resource) = 9 pts
**Mobile Build**: D (Speed) + E (Cooldown) + G (Resource) = 9 pts

---

# Class Summaries

| Class | Role | Weapon | Armor | Resource | Primary Attr |
|-------|------|--------|-------|----------|--------------|
| ⚔️ **Warrior** | Melee DPS / Bruiser | Mace | Heavy | Rage | Strength |
| 🛡️ **Paladin** | Tank / Healer | Sword + Shield | Heavy | Mana | Strength |
| 🏹 **Marksman** | Ranged DPS | Bow / Crossbow | Light | Focus | Dexterity |
| 🗡️ **Rogue** | Burst DPS / Assassin | Daggers | Light | Energy | Dexterity |
| 🔮 **Mage** | AoE DPS / Utility | Staff | Cloth | Mana | Intelligence |

---

# Detailed Class Breakdowns

---

## ⚔️ WARRIOR

**Fantasy**: Brute force fighter who charges into battle, dealing massive damage and knocking enemies around.

**Playstyle**: High damage, moderate survivability, excels in prolonged fights.

### Base Stats (Level 1)

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 22 | +0.2 | 42 |
| Health Regen | 0.15 | +0.005 | 0.65 |
| Max Rage | 20 | +0.3 | 50 |
| Movement Speed | 0.095 | 0 | 0.095 |
| Attack Damage | 2 | +0.05 | 7 |
| Attack Speed | 3.8 | 0 | 3.8 |

### Resource: Rage
- Builds when dealing/taking damage
- Decays out of combat
- Powers heavy-hitting abilities

### Skill Tree: Warrior (21 Nodes)

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Physical Damage | +3% | +5% | +7% | **+15%** |
| **B** | Attack Damage (flat) | +2 | +3 | +5 | **+10** |
| **C** | Block Rating | +3% | +5% | +7% | **+15%** |
| **D** | Block Power | +5% | +7% | +8% | **+20%** |
| **E** | Knockback Resistance | +5% | +8% | +12% | **+25%** |
| **F** | Lifesteal | +2% | +3% | +3% | **+8%** |
| **G** | Armor | +3% | +5% | +7% | **+15%** |

### Skills (8 Total - Bind 5)

| Skill | Level | Type | Description |
|-------|-------|------|-------------|
| HEAVY_STRIKE | 1 | Active | Powerful single-target hit |
| GROUND_SLAM | 1 | Active | AoE knockback around self |
| WAR_CRY | 10 | Buff | Increase damage temporarily |
| CHARGE | 20 | Mobility | Rush forward, stun first target |
| WHIRLWIND | 35 | Active | Spin attack hitting all nearby |
| SHIELD_BASH | 45 | Active | Stun + damage |
| BERSERK | 60 | Buff | Massive damage boost |
| EARTHQUAKE | 80 | Ultimate | Massive AoE knockdown |

---

## 🛡️ PALADIN

**Fantasy**: Holy warrior who protects allies, heals the party, and smites evil with divine power.

**Playstyle**: Tanky support, can solo but excels in groups.

### Base Stats (Level 1)

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 24 | +0.3 | 54 |
| Health Regen | 0.2 | +0.008 | 1.0 |
| Max Mana | 25 | +0.5 | 75 |
| Mana Regen | 0.2 | +0.01 | 1.2 |
| Movement Speed | 0.09 | 0 | 0.09 |
| Attack Damage | 1.5 | +0.03 | 4.5 |
| Defense | 5% | +0.1% | 15% |

### Resource: Mana
- Regenerates over time
- Powers healing and buff abilities

### Skill Tree: Paladin (21 Nodes)

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Magic Damage | +3% | +5% | +7% | **+15%** |
| **B** | Max Health | +5% | +7% | +8% | **+20%** |
| **C** | Block Rating | +3% | +5% | +7% | **+15%** |
| **D** | Health Regen | +10% | +15% | +25% | **+50%** |
| **E** | Mana Regen | +8% | +10% | +12% | **+30%** |
| **F** | Skill Damage | +2% | +3% | +5% | **+10%** |
| **G** | Damage Reduction | +2% | +3% | +5% | **+10%** |

### Skills (8 Total - Bind 5)

| Skill | Level | Type | Description |
|-------|-------|------|-------------|
| HOLY_STRIKE | 1 | Active | Magic damage melee attack |
| HEAL | 1 | Heal | Restore health to self/ally |
| DIVINE_SHIELD | 10 | Buff | Temporary invulnerability |
| CONSECRATE | 20 | AoE | Ground AoE damage + heal |
| BLESSING | 35 | Party Buff | Increase party stats |
| TAUNT | 45 | Utility | Force enemies to attack you |
| HOLY_NOVA | 60 | AoE | Burst heal + damage |
| RESURRECTION | 80 | Ultimate | Revive fallen ally |

---

## 🏹 MARKSMAN

**Fantasy**: Precise ranged fighter who picks off enemies from a distance with deadly accuracy.

**Playstyle**: High sustained ranged damage, mobile, avoids close combat.

### Base Stats (Level 1)

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 18 | 0 | 18 |
| Health Regen | 0.1 | +0.003 | 0.4 |
| Max Focus | 20 | +0.4 | 60 |
| Focus Regen | 0.15 | +0.008 | 0.95 |
| Movement Speed | 0.11 | 0 | 0.11 |
| Projectile Damage | 1 | +0.1 | 11 |
| Dodge Rating | 5% | +0.05% | 10% |

### Resource: Focus
- Regenerates over time
- Builds faster on projectile hits

### Skill Tree: Marksman (21 Nodes)

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Projectile Damage | +3% | +5% | +7% | **+15%** |
| **B** | Arrow Velocity | +10% | +15% | +25% | **+50%** |
| **C** | Crit Strike Chance | +2% | +4% | +6% | **+12%** |
| **D** | Crit Strike Power | +5% | +8% | +12% | **+25%** |
| **E** | Dodge Rating | +3% | +5% | +7% | **+15%** |
| **F** | Lifesteal | +1% | +2% | +3% | **+6%** |
| **G** | Attack Speed | +2% | +3% | +5% | **+10%** |

### Skills (8 Total - Bind 5)

| Skill | Level | Type | Description |
|-------|-------|------|-------------|
| FIREBOLT | 1 | Active | Ranged fire projectile |
| ITEM_THROW | 5 | Active | Throw object at enemy |
| SWIFTNESS | 21 | Buff | Speed boost |
| SLOW | 30 | Debuff | Slow enemy movement |
| LIGHT_DASH | 41 | Mobility | Dash through enemies |
| BLINK | 50 | Mobility | Short teleport |
| FIRE_METEOR | 65 | Ultimate | AoE meteor strike |
| DEATH_MARK | 80 | Debuff | DoT + slow hex |

---

## 🗡️ ROGUE

**Fantasy**: Stealthy assassin who strikes from the shadows, dealing devastating critical hits.

**Playstyle**: High burst damage, hit-and-run tactics, high skill ceiling.

### Base Stats (Level 1)

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 16 | 0 | 16 |
| Health Regen | 0.08 | +0.002 | 0.28 |
| Max Energy | 25 | +0.3 | 55 |
| Energy Regen | 0.25 | +0.01 | 1.25 |
| Movement Speed | 0.105 | 0 | 0.105 |
| Attack Speed | 4.2 | +0.02 | 6.2 |
| Crit Chance | 5% | +0.1% | 15% |
| Crit Power | 50% | +0.2% | 70% |

### Resource: Energy
- Fast regeneration
- Powers quick combo abilities

### Skill Tree: Rogue (21 Nodes)

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Physical Damage | +2% | +4% | +6% | **+12%** |
| **B** | Attack Speed | +3% | +5% | +7% | **+15%** |
| **C** | Crit Strike Chance | +3% | +5% | +7% | **+15%** |
| **D** | Crit Strike Power | +8% | +12% | +15% | **+35%** |
| **E** | Dodge Rating | +3% | +5% | +7% | **+15%** |
| **F** | Lifesteal | +1% | +2% | +3% | **+6%** |
| **G** | Cooldown Reduction | +2% | +4% | +6% | **+12%** |

### Skills (8 Total - Bind 5)

| Skill | Level | Type | Description |
|-------|-------|------|-------------|
| DEEP_WOUND | 1 | Active | Bleed DoT |
| SNEAKY_PICKY | 5 | Passive | Stealth damage bonus |
| BACKSTAB | 21 | Active | Bonus damage from behind |
| EMPOWERED_ATTACK | 30 | Active | Charged heavy strike |
| FURTIVE_STRIKE | 41 | Active | Teleport + strike |
| EVADE | 50 | Mobility | Dodge with i-frames |
| COMBO_ATTACK | 65 | Active | Rapid multi-hit |
| SHADOW_VEIL | 80 | Ultimate | Invisibility |

---

## 🔮 MAGE

**Fantasy**: Master of the arcane arts, wielding devastating spells to destroy groups of enemies.

**Playstyle**: High AoE damage, crowd control, party utility. Very squishy.

### Base Stats (Level 1)

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 16 | 0 | 16 |
| Health Regen | 0.08 | +0.002 | 0.28 |
| Max Mana | 35 | +0.8 | 115 |
| Mana Regen | 0.25 | +0.015 | 1.75 |
| Movement Speed | 0.1 | 0 | 0.1 |
| Magic Damage | 5% | +0.2% | 25% |
| Spell Crit Chance | 5% | +0.1% | 15% |

### Resource: Mana
- Large pool
- Moderate regeneration
- Powers all spells

### Skill Tree: Mage (21 Nodes)

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Magic Damage | +5% | +7% | +8% | **+20%** |
| **B** | Spell Crit Chance | +2% | +4% | +6% | **+12%** |
| **C** | Spell Crit Power | +5% | +8% | +12% | **+25%** |
| **D** | Max Mana | +8% | +10% | +12% | **+30%** |
| **E** | Mana Regen | +10% | +12% | +18% | **+40%** |
| **F** | Spell Vampirism | +2% | +3% | +3% | **+8%** |
| **G** | Cooldown Reduction | +3% | +5% | +7% | **+15%** |

### Skills (8 Total - Bind 5)

| Skill | Level | Type | Description |
|-------|-------|------|-------------|
| ARCANE_BOLT | 1 | Active | Basic magic projectile |
| FROST_NOVA | 1 | AoE | Freeze nearby enemies |
| TELEPORT | 10 | Mobility | Blink to location |
| FIREBALL | 20 | Active | Explosive fire damage |
| SLOW_FIELD | 35 | CC | AoE slow zone |
| ARCANE_SHIELD | 45 | Buff | Magic damage shield |
| BLIZZARD | 60 | AoE | Sustained AoE + slow |
| PARTY_TELEPORT | 80 | Ultimate | Teleport party to you |

---

# Skills Per Class (Summary)

## Skill Unlock Tiers (Matches Gear Progression)

| Tier | Levels | Gear | Skills Unlocked |
|------|--------|------|-----------------|
| **Wood** | 1-20 | Leather/Wood | 2 skills |
| **Copper** | 21-40 | Chainmail/Copper | 2 skills |
| **Silver** | 41-60 | Iron/Silver | 2 skills |
| **Gold** | 61-80 | Gold | 1 skill |
| **Emerald** | 81-100 | Diamond/Emerald | 1 skill |

## Skill Slots (Quest-Locked)

| Slot | Unlock Method |
|------|---------------|
| 1 | Class Initiation Quest |
| 2 | Trial Quest |
| 3 | Master Quest |
| 4 | Grand Master Quest |
| 5 | Legendary Quest |

**Result**: 8 skills available, only 5 can be equipped = build diversity

---

# Gear Progression Integration

## 5-Tier System (Already Implemented for Marksman)

| Tier | Level | Material | Example Stats |
|------|-------|----------|---------------|
| **Wood** | 1-20 | Leather | Movement Speed, Stamina Regen |
| **Copper** | 21-40 | Chainmail | Projectile Damage, Dodge Rating |
| **Silver** | 41-60 | Iron | Crit Chance, Projectile Protection |
| **Gold** | 61-80 | Gold | Elemental Resistance, Utility |
| **Emerald** | 81-100 | Diamond | Max Stats, All Utility |

## Stat Source Distribution

| Source | Contribution |
|--------|--------------|
| Base Class Stats | ~15% |
| Skill Trees | ~20% |
| Attributes | ~15% |
| **Gear (MMOItems)** | **~50%** |

**Philosophy**: Gear is the primary power source. Class/trees provide framework.

---

# Point Distribution Triggers

## Final Configuration

```yaml
triggers:
  # =========================================
  # SKILL POINTS (Active ability upgrades)
  # Every level = 1 skill point
  # Total: 100 points at level 100
  # =========================================
  level-up:
    - 'command{format="mmocore admin skill-points give %player% 1"}'
    - 'sound{sound=ENTITY_PLAYER_LEVELUP}'
    - 'message{format="&e▲ &7You are now level &e%level%&7!"}'

  # =========================================
  # ATTRIBUTE POINTS (STR/DEX/INT)
  # Every 5 levels = 2 attribute points
  # Total: 40 points at level 100
  # Can max: 1 of 3 attributes (40/40)
  # =========================================
  level-up-5:
    - 'command{format="mmocore admin attribute-points give %player% 2"}'
    - 'message{format="&b★ &7You gained &b2 Attribute Points&7!"}'

  # =========================================
  # GENERAL SKILL TREE POINTS
  # Every 10 levels = 1 point
  # Total: 10 points at level 100
  # Completion: ~48% (3-4 of 7 branches)
  # =========================================
  level-up-10:
    - 'command{format="mmocore admin skill-tree-points give %player% general 1"}'
    - 'message{format="&a★ &7You gained a &aGeneral Tree Point&7!"}'

  # =========================================
  # CLASS SKILL TREE POINTS
  # Every 7 levels = 1 point
  # Total: ~14 points at level 100
  # Completion: ~67% (4-5 of 7 branches)
  # =========================================
  level-up-7:
    - 'command{format="mmocore admin skill-tree-points give %player% CLASS_NAME 1"}'
    - 'message{format="&d★ &7You gained a &dClass Tree Point&7!"}'

  # =========================================
  # CLASS SELECTION
  # =========================================
  class-chosen:
    - 'sound{sound=UI_TOAST_CHALLENGE_COMPLETE}'
    - 'message{format="&6⟫ &7You are now a &6CLASS_NAME&7!"}'
```

## Points Summary Table

| System | Earned | Total at 100 | Max Possible | Completion |
|--------|--------|--------------|--------------|------------|
| Skill Points | Every level | 100 | Varies | Upgrade skills |
| Attribute Points | 2 per 5 levels | 40 | 120 (3×40) | **33%** |
| General Tree | 1 per 10 levels | 10 | 21 | **48%** |
| Class Tree | 1 per 7 levels | 14 | 21 | **67%** |

---

# Balance Checklist

## Cross-Class Comparison

| Class | Single Target | AoE | Survivability | Utility |
|-------|---------------|-----|---------------|---------|
| ⚔️ Warrior | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| 🛡️ Paladin | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 🏹 Marksman | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| 🗡️ Rogue | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| 🔮 Mage | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ |

## Skill Tree Total Value (Each ~110%)

| Class | Offensive | Defensive | Utility |
|-------|-----------|-----------|---------|
| Warrior | ~48% | ~68% | 0% |
| Paladin | ~25% | ~95% | 0% |
| Marksman | ~62% | ~21% | ~27% |
| Rogue | ~62% | ~21% | ~27% |
| Mage | ~57% | ~8% | ~55% |

## Attribute Synergy Check

| Class | Primary Attr | What It Gives | Synergy |
|-------|--------------|---------------|---------|
| Warrior | STR (40) | +80 Wpn Dmg, +40% HP | ✅ Perfect |
| Paladin | STR (40) | +80 Wpn Dmg, +40% HP | ✅ Good for tank |
| Marksman | DEX (40) | +40% Proj Dmg, +20% Atk Spd | ✅ Perfect |
| Rogue | DEX (40) | +60% Phys Dmg, +20% Atk Spd | ✅ Perfect |
| Mage | INT (40) | +80% Magic Dmg, +40% CDR | ✅ Perfect |

---

# Example Player Builds

## Level 100 Rogue - "Glass Cannon Assassin"

**Attributes (40 pts):**
- Dexterity: 35 (+52.5% Phys, +35% Proj, +17.5% Atk Spd)
- Strength: 5 (+10 Wpn Dmg, +5% HP)

**General Tree (10 pts):**
- Branch E: Cooldown Reduction (+15%)
- Branch D: Movement Speed (+10%)
- Branch G: Max Resource (+15%) - 1 node only

**Class Tree (14 pts):**
- Branch C: Crit Chance (+15%)
- Branch D: Crit Power (+35%)
- Branch B: Attack Speed (+15%)
- Branch A: Physical Damage (+8%) - 2 nodes only

**Result**: Extreme crit burst, very squishy, fast cooldowns

---

## Level 100 Paladin - "Unkillable Tank"

**Attributes (40 pts):**
- Strength: 30 (+60 Wpn Dmg, +30% HP)
- Intelligence: 10 (+20% Magic Dmg, +10% CDR)

**General Tree (10 pts):**
- Branch B: Max Health (+15%)
- Branch C: Health Regen (+30%)
- Branch F: Defense (+10%) - 2 nodes only

**Class Tree (14 pts):**
- Branch B: Max Health (+20%)
- Branch D: Health Regen (+50%)
- Branch C: Block Rating (+15%)
- Branch G: Damage Reduction (+7%) - 2 nodes only

**Result**: Massive HP pool, incredible sustain, low damage

---

# Files Needed

## Skill Trees (plugins/MMOCore/skill-trees/)
- [ ] `general.yml` - All classes
- [ ] `warrior.yml` - Warrior only
- [ ] `paladin.yml` - Paladin only
- [ ] `marksman.yml` - Marksman only
- [ ] `rogue.yml` - Rogue only
- [ ] `mage.yml` - Mage only

## Classes (plugins/MMOCore/classes/)
- [ ] `warrior.yml`
- [ ] `paladin.yml`
- [ ] `marksman.yml`
- [ ] `rogue.yml`
- [ ] `mage.yml`

## Gear (plugins/MMOItems/item/)
- [x] `bow.yml` - Marksman weapons (done)
- [x] `helmet.yml`, `chestplate.yml`, etc. - Marksman armor (done)
- [ ] All other class weapons/armor (TODO)

---

# Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                    MMOCore 5-Class System                    │
├─────────────────────────────────────────────────────────────┤
│  ATTRIBUTES (40 pts) → Can max 1 of 3 (STR/DEX/INT)         │
│  GENERAL TREE (10 pts) → ~48% completion (3-4 branches)     │
│  CLASS TREE (14 pts) → ~67% completion (4-5 branches)       │
│  SKILLS (8 available) → Only 5 can be equipped              │
├─────────────────────────────────────────────────────────────┤
│  Warrior  │ STR │ Rage   │ Mace      │ Heavy  │ Melee DPS  │
│  Paladin  │ STR │ Mana   │ Sword     │ Heavy  │ Tank/Heal  │
│  Marksman │ DEX │ Focus  │ Bow       │ Light  │ Range DPS  │
│  Rogue    │ DEX │ Energy │ Daggers   │ Light  │ Burst DPS  │
│  Mage     │ INT │ Mana   │ Staff     │ Cloth  │ AoE/Util   │
└─────────────────────────────────────────────────────────────┘
```


