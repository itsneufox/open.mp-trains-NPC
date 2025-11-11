# open.mp Train NPC System

Example filterscript showing 5 automated train NPCs driving in continuous loops across San Andreas.

**Made by itsneufox for open.mp**

## What it does

5 trains follow a circular route through all major cities:
Unity (LS) → Market (LS) → Cranberry (SF) → Yellow Bell (LV) → Linden (LV) → Unity (LS)

## Requirements

- open.mp server with NPC component
- Recording files in `npcmodes/recordings/` (included)

## Installation

1. Add to `config.json`:
   ```json
   "pawn": {
        "side_scripts": ["npc_trains"]
   }
   ```
2. Start server

## Configuration

Edit [npc_trains.pwn](filterscripts/npc_trains.pwn):

```pawn
#define TRAIN_DEBUG false          // Enable debug logs
#define ENABLE_NPC_MARKER false    // Show NPC markers on map
```
