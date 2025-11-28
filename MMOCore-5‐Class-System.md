# MMOCore 5-Class System - Complete Design Document v2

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
    weapon_damage: 2      # +2 flat per point
    max_health: 1%        # +1% per point

dexterity:
  name: Dexterity
  max-points: 40
  buff:
    physical_damage: 1.5  # +1.5% per point
    projectile_damage: 1  # +1% per point
    attack_speed: 0.5%    # +0.5% per point

intelligence:
  name: Intelligence
  max-points: 40
  buff:
    magical_damage: 2     # +2% per point
    cooldown_reduction: 1 # +1% per point
```

## At Max Investment (40 Points)

| Attribute | Bonuses |
|-----------|---------|
| **Strength** | +80 Weapon Damage, +40% Max Health |
| **Dexterity** | +60% Physical Damage, +40% Projectile Damage, +20% Attack Speed |
| **Intelligence** | +80% Magic Damage, +40% Cooldown Reduction |

## Point Progression (Option B)

| Level | Points Earned | Cumulative | % of Max |
|-------|---------------|------------|----------|
| 5 | 2 | 2 | 5% |
| 10 | 2 | 4 | 10% |
| 15 | 2 | 6 | 15% |
| 20 | 2 | 8 | 20% |
| 25 | 2 | 10 | 25% |
| 30 | 2 | 12 | 30% |
| 35 | 2 | 14 | 35% |
| 40 | 2 | 16 | 40% |
| 45 | 2 | 18 | 45% |
| 50 | 2 | **20** | **50%** |
| 55 | 2 | 22 | 55% |
| 60 | 2 | 24 | 60% |
| 65 | 2 | 26 | 65% |
| 70 | 2 | 28 | 70% |
| 75 | 2 | 30 | 75% |
| 80 | 2 | 32 | 80% |
| 85 | 2 | 34 | 85% |
| 90 | 2 | 36 | 90% |
| 95 | 2 | 38 | 95% |
| 100 | 2 | **40** | **100%** |

## Attribute Priority by Class

| Class | Primary | Secondary | Tertiary |
|-------|---------|-----------|----------|
| ⚔️ Warrior | **Strength** | Dexterity | Intelligence |
| 🛡️ Paladin | **Strength** | Intelligence | Dexterity |
| 🏹 Marksman | **Dexterity** | Intelligence | Strength |
| 🗡️ Rogue | **Dexterity** | Strength | Intelligence |
| 🔮 Mage | **Intelligence** | Dexterity | Strength |

---

# Skill Tree System

## Structure

- **General Tree**: 7 branches × 3 nodes = 21 nodes (all classes)
- **Class Tree**: 7 branches × 3 nodes = 21 nodes (class-specific)
- **Total**: 42 nodes across both trees

## Point Progression (Option B)

### General Tree (10 Points Total)

| Level | Points | Cumulative | % of Tree |
|-------|--------|------------|-----------|
| 10 | 1 | 1 | 5% |
| 20 | 1 | 2 | 10% |
| 30 | 1 | 3 | 14% |
| 40 | 1 | 4 | 19% |
| 50 | 1 | **5** | **24%** |
| 60 | 1 | 6 | 29% |
| 70 | 1 | 7 | 33% |
| 80 | 1 | 8 | 38% |
| 90 | 1 | 9 | 43% |
| 100 | 1 | **10** | **48%** |

**At Max (10 pts)**: Can complete 3 full branches + 1 extra node

### Class Tree (14 Points Total)

| Level | Points | Cumulative | % of Tree |
|-------|--------|------------|-----------|
| 7 | 1 | 1 | 5% |
| 14 | 1 | 2 | 10% |
| 21 | 1 | 3 | 14% |
| 28 | 1 | 4 | 19% |
| 35 | 1 | 5 | 24% |
| 42 | 1 | 6 | 29% |
| 49 | 1 | **7** | **33%** |
| 56 | 1 | 8 | 38% |
| 63 | 1 | 9 | 43% |
| 70 | 1 | 10 | 48% |
| 77 | 1 | 11 | 52% |
| 84 | 1 | 12 | 57% |
| 91 | 1 | 13 | 62% |
| 98 | 1 | **14** | **67%** |

**At Max (14 pts)**: Can complete 4 full branches + 2 extra nodes

---

## General Tree: All Classes

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Additional EXP | +2% | +3% | +5% | **+10%** |
| **B** | Max Health | +3% | +5% | +7% | **+15%** |
| **C** | Health Regen | +8% | +10% | +12% | **+30%** |
| **D** | Movement Speed | +2% | +3% | +5% | **+10%** |
| **E** | Cooldown Reduction | +3% | +5% | +7% | **+15%** |
| **F** | Defense | +2% | +3% | +5% | **+10%** |
| **G** | Max Resource | +5% | +7% | +8% | **+20%** |

---

## Class Trees

### ⚔️ Warrior Tree

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Physical Damage | +3% | +5% | +7% | **+15%** |
| **B** | Attack Damage | +2 | +3 | +5 | **+10** |
| **C** | Block Rating | +3% | +5% | +7% | **+15%** |
| **D** | Block Power | +5% | +7% | +8% | **+20%** |
| **E** | Knockback Resist | +5% | +8% | +12% | **+25%** |
| **F** | Lifesteal | +2% | +3% | +3% | **+8%** |
| **G** | Armor | +3% | +5% | +7% | **+15%** |

### 🛡️ Paladin Tree

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Magic Damage | +3% | +5% | +7% | **+15%** |
| **B** | Max Health | +5% | +7% | +8% | **+20%** |
| **C** | Block Rating | +3% | +5% | +7% | **+15%** |
| **D** | Health Regen | +10% | +15% | +25% | **+50%** |
| **E** | Mana Regen | +8% | +10% | +12% | **+30%** |
| **F** | Skill Damage | +2% | +3% | +5% | **+10%** |
| **G** | Damage Reduction | +2% | +3% | +5% | **+10%** |

### 🏹 Marksman Tree

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Projectile Damage | +3% | +5% | +7% | **+15%** |
| **B** | Arrow Velocity | +10% | +15% | +25% | **+50%** |
| **C** | Crit Chance | +2% | +4% | +6% | **+12%** |
| **D** | Crit Power | +5% | +8% | +12% | **+25%** |
| **E** | Dodge Rating | +3% | +5% | +7% | **+15%** |
| **F** | Lifesteal | +1% | +2% | +3% | **+6%** |
| **G** | Attack Speed | +2% | +3% | +5% | **+10%** |

### 🗡️ Rogue Tree

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Physical Damage | +2% | +4% | +6% | **+12%** |
| **B** | Attack Speed | +3% | +5% | +7% | **+15%** |
| **C** | Crit Chance | +3% | +5% | +7% | **+15%** |
| **D** | Crit Power | +8% | +12% | +15% | **+35%** |
| **E** | Dodge Rating | +3% | +5% | +7% | **+15%** |
| **F** | Lifesteal | +1% | +2% | +3% | **+6%** |
| **G** | Cooldown Reduction | +2% | +4% | +6% | **+12%** |

### 🔮 Mage Tree

| Branch | Stat | Node 1 | Node 2 | Node 3 | Total |
|--------|------|--------|--------|--------|-------|
| **A** | Magic Damage | +5% | +7% | +8% | **+20%** |
| **B** | Spell Crit Chance | +2% | +4% | +6% | **+12%** |
| **C** | Spell Crit Power | +5% | +8% | +12% | **+25%** |
| **D** | Max Mana | +8% | +10% | +12% | **+30%** |
| **E** | Mana Regen | +10% | +12% | +18% | **+40%** |
| **F** | Spell Vampirism | +2% | +3% | +3% | **+8%** |
| **G** | Cooldown Reduction | +3% | +5% | +7% | **+15%** |

---

# Skills System

## Skill Unlock Progression (Option B)

| Level | Skill # | Tier | Description |
|-------|---------|------|-------------|
| **1** | 1 | Wood | Starting ability |
| **12** | 2 | Wood | Early utility |
| **25** | 3 | Copper | Core combo piece |
| **38** | 4 | Copper | Tactical option |
| **50** | 5 | Silver | Midgame power spike |
| **65** | 6 | Gold | Advanced technique |
| **80** | 7 | Gold | Powerful ability |
| **95** | 8 | Emerald | **Ultimate** |

## Skill Slots (Quest-Locked)

| Slot | Unlock Method |
|------|---------------|
| 1 | Class Initiation Quest |
| 2 | Trial Quest |
| 3 | Master Quest |
| 4 | Grand Master Quest |
| 5 | Legendary Quest |

**Result**: 8 skills available, only 5 can be equipped = meaningful choices

---

## Skills Per Class

### ⚔️ Warrior Skills

| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | HEAVY_STRIKE | Active | Powerful single hit |
| 12 | GROUND_SLAM | AoE | Knockback around self |
| 25 | WAR_CRY | Buff | Damage increase |
| 38 | CHARGE | Mobility | Rush + stun |
| 50 | WHIRLWIND | AoE | Spin attack |
| 65 | SHIELD_BASH | CC | Stun + damage |
| 80 | BERSERK | Buff | Massive damage boost |
| 95 | EARTHQUAKE | **Ultimate** | Massive AoE knockdown |

### 🛡️ Paladin Skills

| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | HOLY_STRIKE | Active | Magic melee attack |
| 12 | HEAL | Heal | Restore health |
| 25 | DIVINE_SHIELD | Buff | Invulnerability |
| 38 | CONSECRATE | AoE | Ground heal/damage |
| 50 | BLESSING | Party Buff | Increase party stats |
| 65 | TAUNT | Utility | Force aggro |
| 80 | HOLY_NOVA | AoE | Burst heal + damage |
| 95 | RESURRECTION | **Ultimate** | Revive ally |

### 🏹 Marksman Skills

| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | FIREBOLT | Active | Ranged fire projectile |
| 12 | ITEM_THROW | Active | Throw object |
| 25 | SWIFTNESS | Buff | Speed boost |
| 38 | SLOW | Debuff | Enemy slow |
| 50 | LIGHT_DASH | Mobility | Dash through enemies |
| 65 | BLINK | Mobility | Short teleport |
| 80 | FIRE_METEOR | AoE | Meteor strike |
| 95 | DEATH_MARK | **Ultimate** | DoT + slow hex |

### 🗡️ Rogue Skills

| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | DEEP_WOUND | Active | Bleed DoT |
| 12 | SNEAKY_PICKY | Passive | Stealth damage bonus |
| 25 | BACKSTAB | Active | Bonus from behind |
| 38 | EMPOWERED_ATTACK | Active | Charged strike |
| 50 | FURTIVE_STRIKE | Active | Teleport + strike |
| 65 | EVADE | Mobility | Dodge with i-frames |
| 80 | COMBO_ATTACK | Active | Rapid multi-hit |
| 95 | SHADOW_VEIL | **Ultimate** | Invisibility |

### 🔮 Mage Skills

| Level | Skill | Type | Description |
|-------|-------|------|-------------|
| 1 | ARCANE_BOLT | Active | Magic projectile |
| 12 | FROST_NOVA | AoE | Freeze nearby |
| 25 | TELEPORT | Mobility | Blink |
| 38 | FIREBALL | Active | Explosive fire |
| 50 | SLOW_FIELD | CC | AoE slow zone |
| 65 | ARCANE_SHIELD | Buff | Damage shield |
| 80 | BLIZZARD | AoE | Sustained AoE |
| 95 | PARTY_TELEPORT | **Ultimate** | Teleport party |

---

# Class Overviews

| Class | Role | Weapon | Armor | Resource | Primary Attr |
|-------|------|--------|-------|----------|--------------|
| ⚔️ **Warrior** | Melee DPS | Mace | Heavy | Rage | Strength |
| 🛡️ **Paladin** | Tank/Healer | Sword+Shield | Heavy | Mana | Strength |
| 🏹 **Marksman** | Ranged DPS | Bow | Light | Focus | Dexterity |
| 🗡️ **Rogue** | Burst DPS | Daggers | Light | Energy | Dexterity |
| 🔮 **Mage** | AoE/Utility | Staff | Cloth | Mana | Intelligence |

---

# Detailed Class Breakdowns

## ⚔️ Warrior

**Fantasy**: Brute force fighter, knocking enemies around with massive damage.

### Base Stats

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 22 | +0.2 | 42 |
| Health Regen | 0.15 | +0.005 | 0.65 |
| Max Rage | 20 | +0.3 | 50 |
| Movement Speed | 0.095 | 0 | 0.095 |
| Attack Damage | 2 | +0.05 | 7 |
| Attack Speed | 3.8 | 0 | 3.8 |

---

## 🛡️ Paladin

**Fantasy**: Holy warrior protecting allies and smiting evil.

### Base Stats

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 24 | +0.3 | 54 |
| Health Regen | 0.2 | +0.008 | 1.0 |
| Max Mana | 25 | +0.5 | 75 |
| Mana Regen | 0.2 | +0.01 | 1.2 |
| Movement Speed | 0.09 | 0 | 0.09 |
| Attack Damage | 1.5 | +0.03 | 4.5 |
| Defense | 5% | +0.1% | 15% |

---

## 🏹 Marksman

**Fantasy**: Precise ranged fighter picking off enemies from distance.

### Base Stats

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 18 | 0 | 18 |
| Health Regen | 0.1 | +0.003 | 0.4 |
| Max Focus | 20 | +0.4 | 60 |
| Focus Regen | 0.15 | +0.008 | 0.95 |
| Movement Speed | 0.11 | 0 | 0.11 |
| Projectile Damage | 1 | +0.1 | 11 |
| Dodge Rating | 5% | +0.05% | 10% |

---

## 🗡️ Rogue

**Fantasy**: Stealthy assassin dealing devastating critical hits.

### Base Stats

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

---

## 🔮 Mage

**Fantasy**: Master of arcane arts with devastating AoE spells.

### Base Stats

| Stat | Base | Per Level | Max (100) |
|------|------|-----------|-----------|
| Max Health | 16 | 0 | 16 |
| Health Regen | 0.08 | +0.002 | 0.28 |
| Max Mana | 35 | +0.8 | 115 |
| Mana Regen | 0.25 | +0.015 | 1.75 |
| Movement Speed | 0.1 | 0 | 0.1 |
| Magic Damage | 5% | +0.2% | 25% |
| Spell Crit Chance | 5% | +0.1% | 15% |

---

# Trigger Configuration

## Complete YAML Configuration

```yaml
triggers:
  # =========================================
  # SKILL POINTS
  # Every level = 1 skill point
  # Total: 100 at level 100
  # =========================================
  level-up:
    - 'command{format="mmocore admin skill-points give %player% 1"}'
    - 'sound{sound=ENTITY_PLAYER_LEVELUP}'
    - 'message{format="&e▲ &7You are now level &e%level%&7!"}'

  # =========================================
  # ATTRIBUTE POINTS
  # Every 5 levels = 2 points
  # Total: 40 at level 100 (can max 1 of 3)
  # =========================================
  level-up-5:
    - 'command{format="mmocore admin attribute-points give %player% 2"}'
    - 'message{format="&b★ &7You gained &b2 Attribute Points&7!"}'

  # =========================================
  # GENERAL SKILL TREE POINTS
  # Every 10 levels = 1 point
  # Total: 10 at level 100 (~48% of tree)
  # =========================================
  level-up-10:
    - 'command{format="mmocore admin skill-tree-points give %player% general 1"}'
    - 'message{format="&a★ &7You gained a &aGeneral Tree Point&7!"}'

  # =========================================
  # CLASS SKILL TREE POINTS
  # Every 7 levels = 1 point
  # Total: 14 at level 100 (~67% of tree)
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

**Note**: Replace `CLASS_NAME` with the actual class tree ID (warrior, paladin, marksman, rogue, mage).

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

*Document Version: 2.0*
*Final Choice: Option B (50/50 Split)*
