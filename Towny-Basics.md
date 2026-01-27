# 🏘 Towny Basics — Permissions & Protection

This page explains how **Towny permissions and protections** work.
It does not cover politics, economy, or town creation.

Don't worry, there is a menu for everything. 

<img width="430" height="170" alt="image" src="https://github.com/user-attachments/assets/07334386-666d-4983-92b6-858badd1a95c" />


---

## Permission Types

Permissions control what players can do on land.

- **Build**  
  Place blocks.

- **Destroy**  
  Break blocks.

- **Switch**  
  Interact with blocks you click on (chests, furnaces, buttons, etc).  
  View affected blocks with: `/towny switches`

- **ItemUse**  
  Use items such as boats, minecarts, leads, ender pearls, etc.  
  View affected items with: `/towny itemuse`

---
Town Menu

<img width="430" height="350" alt="image" src="https://github.com/user-attachments/assets/0de495bc-2a89-49a8-bfc4-d47491dbdba4" />

## Permission Groups

Each permission type can be set for different groups.

- **Friend / Resident**
- **Town / Nation**
- **Ally**
- **Outsider**

---

### How Groups Are Displayed

- On **player plots**, permissions show as **FTAO**  
  - F = Friend  
  - T = Town  
  - A = Ally  
  - O = Outsider  

  For residents:
  - **Friend** = players on your friend list  
  - **Town** = members of your town  

- On **town plots**, permissions show as **RNAO**  
  - R = Residents (your town)  
  - N = Nation  
  - A = Allies  
  - O = Outsiders  

Outsiders are anyone not part of your town, nation, or allied nations.

---

## Setting Permissions

Permissions are set using these base commands:

- `/town set perm`
- `/resident set perm`
- `/plot set perm`

A full command list is available on the **Towny Commands** page.

---

### Unowned Town Plots

- `/town set perm <on/off>`  
  Toggle all permissions for all groups.

- `/town set perm ally <on/off>`  
  Toggle all permissions for town allies.

- `/town set perm resident build <on/off>`  
  Toggle build permissions for town residents.

---

### Personally Owned Plots

- `/resident set perm <on/off>`  
  Toggle all permissions for all groups.

- `/resident set perm friend <on/off>`  
  Toggle all permissions for your friend list.

- `/resident set perm ally <on/off>`  
  Toggle all permissions for allied players.

- `/resident set perm outsider switch <on/off>`  
  Toggle switch permissions for outsiders.

---

### Individual Plots

Defaults can be overridden per-plot.

- `/plot set perm <on/off>`  
  Toggle all permissions on the plot.

- `/plot set perm friend <on/off>`  
  Toggle permissions for your friend list.

- `/plot set perm ally <on/off>`  
  Toggle permissions for allies.

- `/plot set perm outsider switch <on/off>`  
  Toggle switch access for outsiders.

---

## Town & Plot Protections

### Town-Level Toggles (Mayors)

- `/town toggle explosion`
- `/town toggle fire`
- `/town toggle pvp`
- `/town toggle mobs`

---

### Plot-Level Toggles (Mayors & Residents)

- `/plot toggle explosion`
- `/plot toggle fire`
- `/plot toggle pvp`
- `/plot toggle mobs`

---

## Trust & Permission Overrides

### Town Trust

- `/town trust add <name>`
- `/town trust remove <name>`

Mayors may also trust an entire town:

- `/t trusttown add <town name>`

This has **very limited use**.

Trusted players:
- Can act like town staff on **town-owned plots**
- Do **not** gain access to personally owned plots

---

### Plot Trust

- `/plot trust add <name>`
- `/plot trust remove <name>`

Trusted players on a plot have the **same permissions as the plot owner**.

---

### Plot Permission Overrides

Overrides allow per-player control beyond normal permissions.

1. Add or remove a player:
   - `/plot perm add <name>`
   - `/plot perm remove <name>`

2. Adjust their permissions:
   - `/plot perm gui`

Overrides **take precedence over all other permission settings**.

---

## Notes

- Permissions are powerful — use them deliberately  
- Defaults are safer than constant per-plot changes  
- Trust overrides everything except ownership

To continue on town claims: go to 
More commands and tips: [TownyAdvanced Wiki](https://wiki.townyadvanced.org/)
