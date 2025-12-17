# 🏘 Towny Claims & Land Control

This page explains how **land ownership and protection** work using Towny.
It does not cover beginner camps or early survival setup.

---

## How Land Control Works

Land on this server is controlled in two main ways:

- **Towny Campfires** — temporary, beginner-friendly protection  
- **Towny Claims** — permanent, paid land ownership

Both exist by design, and they serve different stages of play.

---

## Beginner Land: Towny Campfires

New players are expected to start with **Towny Campfires**.

Campfires provide:
- Temporary land protection
- A safe place to learn the server
- No upfront land claim costs

Campfires are intentionally limited.
They are **not meant to replace towns or permanent claims**.

Once you are established, you are expected to move on.

---

## Permanent Land: Towny Claims

Towny claims are **paid, permanent land ownership**.

Claims are:
- Owned by towns or residents
- Protected from griefing
- Required for long-term builds and infrastructure

Land costs exist **on purpose**.
They slow expansion and make location decisions meaningful.

---

## Claim Permissions

Permissions control what players can do on claimed land.

### Permission Types

- **Build** — place blocks  
- **Destroy** — break blocks  
- **Switch** — interact with blocks (chests, doors, buttons)  
  - View affected blocks: `/towny switches`
- **ItemUse** — use items (boats, minecarts, ender pearls, etc)  
  - View affected items: `/towny itemuse`

---

## Permission Groups

Each permission can be set for different groups:

- **Resident / Friend**
- **Town / Nation**
- **Ally**
- **Outsider**

Permission lines are shown as:

- **FTAO** on player-owned plots  
- **RNAO** on town-owned plots  

Outsiders are anyone not in your town, nation, or allied nations.

---

## Setting Claim Permissions

Permissions are managed using these base commands:

- `/town set perm`
- `/resident set perm`
- `/plot set perm`

These commands set **defaults**.  
Individual plots can override them.

---

### Town Claims (Unowned Plots)

- `/town set perm <on/off>`
- `/town set perm ally <on/off>`
- `/town set perm resident build <on/off>`

---

### Player-Owned Claims

- `/resident set perm <on/off>`
- `/resident set perm friend <on/off>`
- `/resident set perm ally <on/off>`
- `/resident set perm outsider switch <on/off>`

---

### Individual Plots

- `/plot set perm <on/off>`
- `/plot set perm friend <on/off>`
- `/plot set perm ally <on/off>`
- `/plot set perm outsider switch <on/off>`

---

## Town & Plot Protections

### Town-Level Toggles (Mayors)

- `/town toggle explosion`
- `/town toggle fire`
- `/town toggle pvp`
- `/town toggle mobs`

---

### Plot-Level Toggles

- `/plot toggle explosion`
- `/plot toggle fire`
- `/plot toggle pvp`
- `/plot toggle mobs`

---

## Trust & Overrides

### Town Trust

- `/town trust add <name>`
- `/town trust remove <name>`
- `/t trusttown add <town name>`

Trusted players act like town staff on **town-owned land only**.

---

### Plot Trust

- `/plot trust add <name>`
- `/plot trust remove <name>`

Trusted players have the **same permissions as the plot owner**.

---

### Permission Overrides

Overrides take precedence over all other permissions.

- Add/remove player:  
  `/plot perm add <name>`  
  `/plot perm remove <name>`

- Adjust permissions:  
  `/plot perm gui`

---

## Notes

- Campfires are for **starting out**
- Claims are for **long-term control**
- Land costs are intentional
- Expansion should be planned, not rushed
