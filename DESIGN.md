# DESIGN.md — one page, then it's frozen

## Pitch
A fast 5–8 minute dungeon run: fight through 5–7 rooms, pick 3 upgrades along
the way, kill one boss, win or die, restart instantly. One location and one
faction lifted from Shane's world.

## Core Loop
Start run → enter room → fight → clear → (sometimes) choose upgrade → next room
→ boss → win/die → restart.

## Player Verbs (all of them)
Move · Dash (cooldown) · Attack (one melee weapon) · one Special ability.
Nothing else. No inventory, no interactions, no dialogue trees.

## Scope — IN
1 playable character · 1 weapon · 1 dash · 1 special · 3 enemy types · 1 boss
(2–3 attacks) · 5–7 handmade rooms · 3 upgrades (damage / dash cooldown / max HP)
· HP + damage system · title, pause, death, win screens · SFX + 1 music loop ·
itch.io page · devlog + postmortem.

## Scope — OUT (v1 will not contain)
Multiple characters · procedural generation · multiplayer · inventory · RPG
stats · dialogue system · crafting · save system · multiple biomes · lore codex
· custom shaders · anything not listed under IN.

## Art & Audio Decision (made Week 1, not Week 6)
**Default: free/credited asset packs.** One 16×16 dungeon tileset + one character
pack from itch.io or Kenney.nl, one CC0 SFX pack, one music loop. Chosen and
imported by end of Week 2 so sprites replace placeholder boxes gradually.
Hand-made pixel art happens ONLY if we are ahead of schedule in Week 6.
Credits listed on the itch.io page. Shane owns pack selection and integration.

## Lore Contract
Shane's world is source material. Every lore idea must convert into: an enemy,
the boss, the room theme, an upgrade, UI flavor, audio mood, or itch.io copy.
If it doesn't convert, it goes in `World-Bible/` for later — not in this game.

## Win / Lose
Win: boss dies → win screen → stats (time, rooms, upgrades) → restart.
Lose: HP hits 0 → death screen → instant restart. No penalty, no meta-progress.

## Definition of Shipped
A stranger downloads the Windows build from itch.io and finishes or dies
within 10 minutes without asking us anything.
