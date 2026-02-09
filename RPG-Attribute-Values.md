## Hard Mode Regeneration – Comparison Table

### Original Hard Mode (Stamina-Based)

| Class    | Stamina Regen (Base) | Stamina Regen / Lvl | Max Stamina (Base) | Max Stamina / Lvl |
|----------|----------------------|---------------------|--------------------|-------------------|
| Guardian | 0.015                | 0.0002              | 120                | 0.15              |
| Warrior | 0.012                | 0.0002              | 120                | 0.15              |
| Mage    | 0.015                | 0.0003              | 150                | 0.20              |
| Mender  | 0.015                | 0.0003              | 150                | 0.20              |
| Rogue   | 0.012                | 0.0002              | 130                | 0.18              |
| Archer  | 0.015                | 0.0002              | 150                | 0.20              |
| Human   | 0.015                | 0.0002              | 150                | 0.20              |

**Issues Identified**
- Passive regeneration too forgiving
- Encouraged disengage-and-wait gameplay
- Reduced reliance on food, potions, and healers

---

### Corrected Hard Mode (Health + Mana-Based)

Calibrated against **Minecraft health regeneration**:
- Vanilla: `0.25 HP/sec`
- Half-vanilla: `0.125 HP/sec`
- Hard Mode target: `0.005–0.008 HP/sec`  
  (≈ **20× slower than half-vanilla**)

| Class    | Health Regen (Base) | Health Regen / Lvl | Mana Regen (Base) | Mana Regen / Lvl |
|----------|---------------------|--------------------|-------------------|------------------|
| Guardian | 0.008               | 0.00010            | 0.03              | 0.0010           |
| Warrior | 0.007               | 0.00010            | 0.01              | 0.0005           |
| Mage    | 0.005               | 0.00005            | 0.02              | 0.0010           |
| Mender  | 0.006               | 0.00008            | 0.04              | 0.0015           |
| Rogue   | 0.006               | 0.00008            | 0.01              | 0.0005           |
| Archer  | 0.006               | 0.00008            | 0.03              | 0.0012           |
| Human   | 0.006               | 0.00010            | 0.03              | 0.0012           |

---

### Design Outcome Comparison

| Aspect                | Original Stamina Model | Corrected Health/Mana Model |
|----------------------|------------------------|-----------------------------|
| Passive Sustain      | High                   | Extremely Low               |
| AFK Recovery         | Possible               | Not Viable                  |
| Combat Pacing        | Forgiving              | Lethal / Tactical           |
| Role Dependency      | Low                    | High (Healers Matter)       |
| Resource Pressure    | Moderate               | Constant                    |
| Difficulty Identity  | Soft Hard Mode         | True Hard Mode              |

---

### Design Intent

- **Health regeneration**
  - Exists only to prevent chip-damage softlocks
  - Never replaces healing sources

- **Mana regeneration**
  - Rage / stamina-style classes: minimal
  - Casters: moderate
  - Dedicated supports: highest

This enforces **resource management, party composition, and preparation** as core survival mechanics.
