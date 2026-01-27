On hold as I have not had time to balance it properly.

# MMOCore 6-Class System - Complete Design Document v2

# Table of Contents

- [Design Philosophy](#design-philosophy)
  - [RPG Comparison](#rpg-comparison)
  - [Our Target](#our-target)
  - [Core Principles](#core-principles)

- [Progression Options Comparison](#progression-options-comparison)
  - [Option: EASY (Original)](#option-easy-original)
  - [Option A: Moderate](#option-a-moderate)
  - [Option B: Balanced — Recommended](#option-b-balanced--recommended)
  - [Option C: Grindy](#option-c-grindy)
  - [Side-by-Side Comparison](#side-by-side-comparison)
  - [Visual Comparison: Progression Curves](#visual-comparison-progression-curves)

- [Final Choice: Option B](#final-choice-option-b-5050-split)

- [Attributes System](#attributes-system)
  - [Default MMOCore Attributes](#default-mmocore-attributes)
  - [At Max Investment](#at-max-investment-40-points)
  - [Point Progression](#point-progression-option-b)
  - [Attribute Priority by Class](#attribute-priority-by-class)

- [Skill Tree System](#skill-tree-system)
  - [Structure](#structure)
  - [Point Progression](#point-progression-option-b-1)
  - [General Tree](#general-tree-all-classes)
  - [Class Trees](#class-trees)

- [Skills System](#skills-system)
  - [Skill Unlock Progression](#skill-unlock-progression-option-b)
  - [Skill Slots](#skill-slots-quest-locked)
  - [Skills per Class](#skills-per-class)

- **Class Overviews**
  - [Warrior](#⚔️-warrior)
  - [Paladin](#🛡️-paladin)
  - [Marksman](#🏹-marksman)
  - [Rogue](#🗡️-rogue)
  - [Mage](#🔮-mage)

- **Detailed Class Breakdowns**
  - [Warrior Details](#⚔️-warrior-1)
  - [Paladin Details](#🛡️-paladin-1)
  - [Marksman Details](#🏹-marksman-1)
  - [Rogue Details](#🗡️-rogue-1)
  - [Mage Details](#🔮-mage-1)

- [Trigger Configuration](#trigger-configuration)
- [Gear Integration](#gear-integration)
- [Balance Summary](#balance-summary)

---

### Do you want:
✅ Clickable anchors cleaned up  
✅ Emoji-safe section headers removed (for GitHub compatibility)  
✅ A collapsible `<details>` style TOC  
or  
✅ A fully auto-generated TOC pasted at the top of your combined file?

Just say the word.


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

## Overview Table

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

# Final Choice: Option B/C Mixture (50/50 Split)

## Summary
| System | At Level 50 | At Level 100 | Rate |
|--------|-------------|--------------|------|
| **Skills** | 5/8 (62%) | 8/8 (100%) | Unlock at 1, 5, 12, 22, 34, 46, 54, 60 |
| **Attributes** | 20/40 (50%) | 40/40 (100%) | 2 pts every 5 levels |
| **General Tree** | 5/10 (50%) | 10/10 (100%) | 1 pt every 10 levels |
| **Class Tree** | 7/14 (50%) | 14/14 (100%) | 1 pt every 7 levels |

### Skill Slots
- **4 slots total** (quest-locked, not unlocked by default)
- 8 skills available per class
- Players choose which 4 to equip

---

## Why this Option?

1. **Fair Progression**: Both halves of the game (1-50 and 51-100) feel equally important
2. **Rewarding Endgame**: Players still have significant power to gain after 50
3. **Not Too Harsh**: 50% at halfway is intuitive and fair
4. **Skill Pacing**: Ultimate abilities unlock at high levels (80, 95) as rewards
5. **Retention**: Players have reasons to keep playing past 50

---

## Classes Summary

| Class | Role | Weapon | Resource | Primary Attr | Stellium |
|-------|------|--------|----------|--------------|----------|
| ⚔️ **Warrior** | Tank/DPS | Mace | Rage | Strength | 3 / 0.008 |
| 🛡️ **Paladin** | Healer/Support | Sword+Shield | Mana | STR/INT | 4 / 0.01 |
| 🏹 **Marksman** | Ranged DPS | Bow | Focus | Dexterity | 5 / 0.012 |
| 🗡️ **Rogue** | Burst DPS | Daggers | Energy | Dexterity | 5 / 0.015 |
| 🔮 **Mage** | AoE/Utility | Staff | Mana | Intelligence | 6 / 0.012 |

---

## Skills Per Class

### ⚔️ Warrior
| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | HEAVY_STRIKE | Active | Powerful single hit |
| 5 | GROUND_SLAM | AoE | Knockback around self |
| 12 | WAR_CRY | Buff | Damage increase |
| 22 | TAUNT | Utility | Force aggro |
| 34 | CHARGE | Mobility | Rush + stun |
| 46 | WHIRLWIND | AoE | Spin attack |
| 54 | BERSERK | Buff | Massive damage boost |
| 60 | EARTHQUAKE | Ultimate | AoE knockdown |

### 🛡️ Paladin
| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | HOLY_STRIKE | Active | Magic melee |
| 5 | HEAL | Heal | Restore health |
| 12 | DIVINE_SHIELD | Buff | Invulnerability |
| 22 | CONSECRATE | AoE | Ground heal/damage |
| 34 | BLESSING | Party Buff | Increase party stats |
| 46 | PURIFY | Utility | Remove debuffs |
| 54 | HOLY_NOVA | AoE | Burst heal + damage |
| 60 | DIVINE_WRATH | Ultimate | Massive holy AoE |

### 🏹 Marksman
| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | FIREBOLT | Active | Fire projectile |
| 5 | PIERCING_SHOT | Active | Multi-hit arrow |
| 12 | SWIFTNESS | Buff | Speed boost |
| 22 | SLOW | Debuff | Enemy slow |
| 34 | DISENGAGE | Mobility | Leap back + slow |
| 46 | FIRE_METEOR | AoE | Meteor strike |
| 54 | DEATH_MARK | Debuff | DoT + damage amp |
| 60 | SNIPER_SHOT | Ultimate | Long range burst |

### 🗡️ Rogue
| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | DEEP_WOUND | Active | Bleed DoT |
| 5 | SNEAKY_PICKY | Passive | Stealth damage |
| 12 | BACKSTAB | Active | Bonus from behind |
| 22 | EMPOWERED_ATTACK | Active | Charged strike |
| 34 | FURTIVE_STRIKE | Active | Teleport + strike |
| 46 | EVADE | Mobility | Dodge with i-frames |
| 54 | COMBO_ATTACK | Active | Rapid multi-hit |
| 60 | SHADOW_VEIL | Ultimate | Invisibility |

### 🔮 Mage
| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | ARCANE_BOLT | Active | Magic projectile |
| 5 | FROST_NOVA | AoE | Freeze nearby |
| 12 | TELEPORT | Mobility | Blink |
| 22 | FIREBALL | Active | Explosive fire |
| 34 | SLOW_FIELD | CC | AoE slow zone |
| 46 | ARCANE_SHIELD | Buff | Damage shield |
| 54 | BLIZZARD | AoE | Sustained AoE |
| 60 | PARTY_TELEPORT | Ultimate | Group teleport |

---

## Skill Trees

### General Tree (All Classes)
| Branch | Stat | Total Bonus |
|--------|------|-------------|
| Experience | Additional EXP | +10% |
| Vitality | Max Health | +15% |
| Recovery | Health Regen | +30% |
| Agility | Movement Speed | +10% |
| Haste | Cooldown Reduction | +15% |
| Fortitude | Defense | +10% |
| Reserves | Max Resource | +20% |

### Class-Specific Trees
Each class has 7 branches × 3 nodes = 21 nodes
With 14 points max, you can complete ~67% of tree

---

## Base Stats (All Halved)

### Health Regeneration (Halved)
| Class | Base | Max (Lvl 100) |
|-------|------|---------------|
| Warrior | 0.075 | 0.325 |
| Paladin | 0.1 | 0.5 |
| Marksman | 0.05 | 0.2 |
| Rogue | 0.04 | 0.14 |
| Mage | 0.04 | 0.14 |

### Starting Damage/Crit (Halved)
| Class | Stat | Value |
|-------|------|-------|
| Warrior | Attack Damage | 1 |
| Paladin | Attack Damage | 0.75 |
| Marksman | Projectile Damage | 0.5 |
| Rogue | Crit Chance | 2.5% |
| Rogue | Crit Power | 25% |
| Mage | Magic Damage | 2.5% |
| Mage | Spell Crit | 2.5% |

---

# Gear Integration

## 5-Tier System

| Tier | Levels | Material | Focus |
|------|--------|----------|-------|
| **Wood** | 1-20 | Leather | Basic stats |
| **Copper** | 21-40 | Chainmail | Damage/Dodge |
| **Silver** | 41-60 | Iron | Crit/Protection |
| **Gold** | 61-80 | Gold | Elemental/Utility |
| **Emerald** | 81-100 | Diamond | Max everything |

## Power Distribution

| Source | Contribution |
|--------|--------------|
| Base Class Stats | ~15% |
| Attributes | ~15% |
| Skill Trees | ~20% |
| **Gear (MMOItems)** | **~50%** |

---

# Balance Summary

## Cross-Class Comparison

| Class | Single Target | AoE | Survivability | Utility |
|-------|---------------|-----|---------------|---------|
| ⚔️ Warrior | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| 🛡️ Paladin | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 🏹 Marksman | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| 🗡️ Rogue | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| 🔮 Mage | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ |

## Final Numbers Summary

| System | Total | At Lvl 50 | At Lvl 100 | Max Completion |
|--------|-------|-----------|------------|----------------|
| Skills | 8 | 5 (62%) | 8 (100%) | 5 equipped |
| Attributes | 40 | 20 (50%) | 40 (100%) | 1 of 3 maxed |
| General Tree | 10 | 5 (50%) | 10 (100%) | ~48% of tree |
| Class Tree | 14 | 7 (50%) | 14 (100%) | ~67% of tree |

---

# Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│              MMOCore 5-Class System (Option B)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PROGRESSION (50/50 Split)                                      │
│  ─────────────────────────                                      │
│  At Level 50:  50% of everything                                │
│  At Level 100: 100% complete                                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  POINTS EARNED                                                  │
│  ─────────────                                                  │
│  Skill Points:    1 per level         = 100 total               │
│  Attribute Pts:   2 per 5 levels      = 40 total (max 1 attr)   │
│  General Tree:    1 per 10 levels     = 10 total (~48% tree)    │
│  Class Tree:      1 per 7 levels      = 14 total (~67% tree)    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SKILL UNLOCKS                                                  │
│  ─────────────                                                  │
│  Level:  1   12   25   38   50   65   80   95                   │
│  Skill:  1    2    3    4    5    6    7    8                   │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CLASSES                                                        │
│  ───────                                                        │
│  Warrior  │ STR │ Rage   │ Mace    │ Heavy │ Melee DPS         │
│  Paladin  │ STR │ Mana   │ Sword   │ Heavy │ Tank/Heal         │
│  Marksman │ DEX │ Focus  │ Bow     │ Light │ Range DPS         │
│  Rogue    │ DEX │ Energy │ Daggers │ Light │ Burst DPS         │
│  Mage     │ INT │ Mana   │ Staff   │ Cloth │ AoE/Utility       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

# Files Checklist

## Skill Trees (plugins/MMOCore/skill-trees/)
- [ ] `general.yml`
- [ ] `warrior.yml`
- [ ] `paladin.yml`
- [ ] `marksman.yml`
- [ ] `rogue.yml`
- [ ] `mage.yml`

## Classes (plugins/MMOCore/classes/)
- [ ] `warrior.yml`
- [ ] `paladin.yml`
- [ ] `marksman.yml`
- [ ] `rogue.yml`
- [ ] `mage.yml`

## Gear (plugins/MMOItems/)
- [x] Marksman bows (done)
- [x] Marksman armor (done)
- [ ] Warrior weapons/armor
- [ ] Paladin weapons/armor
- [ ] Rogue weapons/armor
- [ ] Mage weapons/armor

---

*Document Version: 2.1*
*Final Choice: Option B/C Mixture (50/50 Split)*
