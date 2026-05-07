# ndv-drugs — Project Design Document v0.1

## Overview
`ndv-drugs` is an illegal drug operation resource built on QBCore for FiveM. Players collect raw materials from fixed locations across the map, process them into a final product using a crafting system, and sell the product to NPC buyers at specific locations. Every action carries a risk of triggering a police alert, creating consequence and tension throughout the gameplay loop.

This resource is designed as a learning project with production-quality standards: modular structure, server-side validation, config-driven design, and clean integration with existing QBCore systems.

---

## Core Gameplay Loop
```
Collect raw materials → Process into product → Sell to NPC → Risk / Consequence
```

---

## Features

### Phase 1 — Collection
- Fixed harvest zones defined in `config.lua`
- Each zone has limited shared stock across all server players
- Stock resets after a configurable cooldown
- Player interacts with zone using `qb-target`
- Harvest triggers animation and item grant
- Zone becomes unavailable when stock is depleted, synced to all clients via server broadcast
- Cooldown and stock state managed server-side

### Phase 2 — Processing (Crafting)
- Fixed processing location defined in `config.lua`
- Player brings raw materials and crafts the final product
- Integration with `qb-crafting` for recipe management
- Crafting requires player to be at the location
- Server-side validation of ingredients before crafting

### Phase 3 — Selling
- NPC buyers at fixed locations defined in `config.lua`
- Sale price varies based on configurable factors
- Player must have product in inventory to sell
- NPC interaction via `qb-target`
- Server-side validation of inventory before payment

### Phase 4 — Risk & Consequence
- Each action has a configurable probability of triggering a police alert
- Alert fires a server broadcast event consumable by any police resource
- Wanted level applied via GTA native functions
- Hot zones: repeated activity in the same zone increases alert probability

---

## Technical Concepts to Learn

| Concept | Where it appears |
|---|---|
| `qb-target` zone and entity registration | Collection zones, processing location, NPC sellers |
| `TriggerAllClientsEvent` | Zone stock sync across all players |
| Shared server-side state | Zone stock and cooldown management |
| Reading and integrating external resources | `qb-crafting` recipe system |
| NPC spawning and management | Seller locations |
| Animation handling | Harvest action |
| Config-driven design | All locations, prices, probabilities, cooldowns |
| Server-side validation | Inventory checks, zone state, cooldowns |
| Modular file structure | Full resource architecture |
| Risk systems and native functions | Wanted level, alert broadcast |

---

## Milestones

### MVP — v0.1
Phase 1 complete and working. Player can harvest from zones with shared stock, zones sync correctly across clients, cooldown resets stock server-side.

### v0.2
Phase 2 complete. Player can process raw materials into product using qb-crafting integration.

### v0.3
Phase 3 complete. Player can sell product to NPC buyers and receive payment with server-side validation.

### v1.0
Phase 4 complete. Risk and consequence system implemented. Full gameplay loop functional with production-quality code.

### Post v1.0 (Potential expansions)
- Multiple drug types with separate loops
- Dynamic NPC buyer locations that rotate on a timer
- Drug quality system affecting sale price
- Heat system per zone visible to players
- Police job integration for active response

---

## Technical Rules
- No modifications to QBCore core files
- All validation server-side
- No hardcoded values, everything in `config.lua`
- Modular file structure, separate client/server/shared
- Dynamic sleep in loops where applicable
- Resource designed as if going to production