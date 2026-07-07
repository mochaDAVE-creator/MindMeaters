# TASKS.md — Week 1: The Ugly Combat Room
Everything below uses placeholder shapes (squares, capsules). Zero art.
A task is DONE when its criterion is true in a fresh clone on the OTHER
person's machine.

## Day 0 — Setup (both, together on a call)
- [ ] Both: Unity Hub + same Unity 6 LTS version installed; version recorded in README
- [ ] Devin: create Unity project (Universal 2D template) at repo root `UnityProject/`
- [ ] Devin: add `.gitignore` + `.gitattributes` (in this folder), `git lfs install`, verify Editor settings (Force Text, Visible Meta Files)
- [ ] Both: clone / pull; both make one commit; both see each other's commit
- [ ] Both: read GIT.md out loud together (10 min, seriously)

## Build Order (dependencies matter — do these in sequence)
1. **Player moves** — owner: Devin
   `PlayerController.cs` — WASD/arrows via Rigidbody2D velocity.
   ✅ Capsule moves smoothly in all 8 directions, doesn't pass through a wall.
2. **Test room exists** — owner: Shane
   One scene: floor + 4 walls with Collider2D, static camera framing the room.
   ✅ Player collides with all walls. (No camera-follow needed — one room, one shot.)
3. **Player dashes** — owner: Devin
   Add to PlayerController: burst velocity in facing direction, ~2s cooldown.
   ✅ Dash feels distinct from walking; can't spam it.
4. **Health exists (the important one)** — owner: Devin, Shane reviews
   `Health.cs` — ONE reusable component: max HP, TakeDamage(), death event.
   Goes on player AND enemies unchanged. This is the component-architecture aha.
   ✅ Same script works on two different objects.
5. **Enemy chases** — owner: Shane (Devin pairs on his first script)
   `EnemyChase.cs` — move toward player's transform, simple speed value.
   ✅ Enemy square pursues the player around the room.
6. **Contact damage** — owner: Shane
   `DamageOnTouch.cs` — on collision, call Health.TakeDamage on the other thing.
   ✅ Enemy touching player reduces player HP (visible in Inspector).
7. **Player attacks** — owner: Devin
   `PlayerAttack.cs` — button press enables a short-lived hitbox in facing
   direction; hitbox damages enemy Health.
   ✅ 2–3 hits kill the enemy; enemy disappears via Health's death event.
8. **Death + restart** — owner: Devin
   `GameManager.cs` — player Health death event → reload scene (press R or auto).
   ✅ Die → restart → everything resets. Kill enemy → it stays dead until restart.
9. **Playtest + tag** — both
   ✅ Each of you plays 5 minutes on your own machine from a fresh pull.
   Commit, tag `week-1`, write one line each in CHANGELOG.md.

## Week 1 Gate
Player can move, dash, attack, kill, be killed, and restart, in one room,
on both machines, from the repo. If that's true, Week 1 is done — stop
polishing and go to sleep.

## Explicitly NOT This Week
Enemy variety · upgrades · UI beyond Inspector · sprites · sound · rooms 2+ ·
knockback/hit-flash (that's Week 3) · refactoring anything that already works.
