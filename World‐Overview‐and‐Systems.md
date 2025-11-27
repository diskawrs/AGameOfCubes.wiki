# A Game of Cubes — World Overview & Systems

It has been a while since our last public update, but the world of A Game of Cubes has been under constant development behind the scenes. We’ve been refining systems, building new features, rewriting core logic, and shaping the foundation for a long-lasting RPG world that actually feels alive.

Our current goal is to open the server to the public before **Christmas 2025**.

We will need:

- testers
- explorers
- people willing to give honest feedback

AGOC is and will remain **free to play**.  
There will be **no pay-to-win**, no gameplay-boost store, and no “donor advantages”.  
This server is about building a world that is inviting, fair, brutal when it should be, and fun for everyone who wants to play.

---

## World & Exploration Systems

### Spawn & Teleport Logic

We want the world to feel real. Just like early World of Warcraft or Guild Wars, you can’t teleport to places you’ve never visited. If you want a location on your map, you actually have to go there first.

As you progress, you will unlock portal skills and teleportation items tied to classes, dungeons and questlines. These tools let advanced players bend the rules a bit – but only after they’ve earned that power.

**Exploration matters here.** If you want to teleport somewhere, you must first prove you can reach it.

---

### Wilderness Camps & Early Settlements

Before you found a town, you start small – as a wanderer.

Towns are meant to be meaningful and expensive. You are not supposed to afford one on day one. Camps act as your first foothold in the world:

- a place to rest
- somewhere to stash loot
- a regroup point with friends
- a natural early-game progression step

You grow from wanderer → explorer → settler → leader of your own town.  
That progression is intentional.

---

## NPC Systems

### Citizens & Denizen (NPC Core)

Citizens and Denizen form the core of our NPC system. These two together power:

- quest givers
- teleporters
- effect triggers
- special item NPCs
- portals to main world & dungeon worlds
- story and flavour NPCs

If an NPC feels interactive or “smart”, it’s probably running on this combo.

---

### Questline Framework

We use Quests to build complex questlines faster and link everything together:

- Citizens NPCs
- MythicMobs encounters
- objectives and stages
- dungeon triggers

Quests lets us create multi-step stories, side missions and progression arcs without rewriting the universe every time.

---

## RPG Class & Combat Systems

### MMOCore — Skills, Classes & Progression

This is the core of our skills and progression gameplay. It brings back the good old RPG feel by giving each class a specific role and identity. Players will unlock skills through quests, gain progression over time, and face weapon restrictions based on their chosen path.

Active classes:

- Warrior
- Rogue
- Archer
- Mage
- Paladin

---

### MMOItems — Custom Weapons & Gear

This helps us link up all the various items and weapons from MythicMobs and other custom designs we’re working on, so gear progression actually feels like an RPG instead of just “whatever dropped this time”.

---

### MythicMobs — Custom Creatures & Biome Behaviour

MythicMobs overwrites how some default mob AI works in the game. We’ve added a few custom mobs and biome-restricted mobs; the list is ever-growing and will continue to expand. It’s meant to be a surprise, so no spoilers here.

---

### MythicLib — Shared Combat Engine

MythicLib is the shared engine for damage types, attributes and skill scaling between players and mobs. It lets us ensure that abilities across the whole system follow consistent rules.

---

### Unified Combat Scaling (Players & Mobs)

We are cross-linking MMOCore (player skills), MythicMobs (mob abilities) and MythicLib (the formula layer) to keep combat fair and consistent:

- players and mobs share similar rules
- damage types and scaling make sense on both sides
- no silly one-sided gimmicks

Everyone plays by the same physics.

---

### Mob & PvP Persistence System

To prevent “logoffski” gameplay, we use a persistence system for both mobs and PvP encounters. Logging off mid-fight no longer guarantees safety.

The world remembers your actions:

- mobs don’t instantly forget about you
- PvP engagements remain meaningful
- disengage exploits become much harder

If you choose to fight, be ready to commit.

---

## Town & Community Systems

### Towny — Towns, Nations & Plots

Towny is chosen because we’ve been long-term supporters of this plugin. It can feel intimidating at first, but with the menu options it becomes much easier to learn.

Towny powers:

- towns and nations
- extensive plot management
- plot rentals
- long-term town growth and structure

It’s the backbone of settlements and political structure on AGOC.

---

### Wilderness Camps (Early Game)

Wilderness camps exist because you are not supposed to own a town on day one. Towns are for players and groups who have earned them.

Camps give you time to roam, adventure and grow:

- you start as wanderers
- you become explorers
- eventually, you form proper towns

This is part of the core gameplay progression we want for AGOC.

---

### TownyHistories — Town Legacy

Every town ever built deserves to be remembered.

TownyHistories keeps a living record of each town’s story – who founded it, how it grew, leadership changes, major events, collapses and rebuilds. It preserves the legacy of settlements so players can look back and see the world’s history unfold over time.

---

## Economy Systems

### AGOC Economy — Physical Currency

We will be using physical currency to bring back that traditional RPG feel. Players beware: you carry this money with you when exploring the world. Do not forget to bank your earnings before heading into danger.

There is no invisible safety net. Money matters.

---

### Player Shops — Marketplace

We originally toyed with the idea of creating an entirely new trading system, but nobody wants to relearn how to do something other plugins already handle perfectly.

So we picked the best of the best and built:

- eight player-run shop plots in the hub
- evolving rent based on demand and competition
- proper RPG merchant gameplay

You can run your own shop and become the server’s go-to trader.

---

## Community Rules & Account Linking

### Community Conduct & Discord Link System

This one took some thought.

We come from harsh worlds: EVE Online, Darkfall, full-loot games where scamming, ambushing and deception are all part of the fun. We do not care if you trick someone, scam someone in-game, or outplay them in PvP.

But we do not tolerate antisocial behaviour:

- insults
- harassment
- racial slurs
- emotional or physical threats
- anything that crosses into real-life targeting

We want a world full of chaos, not a community full of assholes.

This system lets us focus on building the world instead of constantly policing it. Players must register via Discord before leaving the starting spawn. Instructions are provided both in-game and on Discord.

During early testing we already had someone (we all know who) spam swastikas and insults around spawn. That confirmed this system is required and non-negotiable.

**In short:**  
Brutal gameplay is allowed. Being a terrible human is not.

---

### Short Player Summary

The short changelog summary for this update can be found here:  
https://agameofcubes.com/updates.html#2025-11-27-world-update

### Internal Technical Notes (Admins Only)

For internal technical notes, plugin versions and deployment details, see:  
https://github.com/diskawrs/privatehub/wiki
