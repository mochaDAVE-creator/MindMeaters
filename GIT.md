# GIT.md — read before your first commit

## The Daily Ritual (both of you, every session)
1. **Pull before you touch anything.** `git pull` is the first command of every session.
2. Announce in Discord what you're working on — especially WHICH SCENE.
3. Work. Commit when a thing works, not just at the end: `git add -A && git commit -m "player dash + cooldown"`
4. Push at end of session. **Every session ends with a push, even ugly ones.**
5. One line in CHANGELOG.md per session.

## The Unity Law: ONE PERSON PER SCENE
Unity scenes are giant YAML files. If you both edit the same scene and merge,
git produces a conflict neither of you can read, and someone loses their work.
This is the #1 way two-person Unity teams destroy a week.
- Announce scene ownership in Discord before opening it.
- Build everything possible as **prefabs** (separate files → clean merges).
  Player, enemies, hitboxes, UI panels: all prefabs.
- If a scene conflict happens anyway: don't guess. Call each other, pick whose
  version wins, `git checkout --theirs/--ours` the scene file, redo the loser's
  change by hand. 20 minutes, not a day.

## Setup Checklist (Day 0, Devin drives)
- [ ] Copy `.gitignore` and `.gitattributes` from this folder to repo root
- [ ] `git lfs install` (both machines — it's per-machine, not per-repo)
- [ ] Unity: Edit → Project Settings → Editor →
      Asset Serialization = **Force Text**, Version Control = **Visible Meta Files**
      (modern Unity defaults, but VERIFY — wrong settings make git useless)
- [ ] Both commit + push + pull once to prove the loop

## Rules of Conduct
- Everyone commits to `main`. No branches yet — branches are a Week 4+ skill,
  and the scene rule + task ownership prevents most collisions anyway.
- **Never** `git push --force`. If git suggests it, stop and call the other person.
- Commit `.meta` files always (they're in Assets/ — the .gitignore handles this).
  A missing .meta file breaks every reference to that asset.
- Never commit `Library/` — it's gigabytes of machine-specific cache and it's
  regenerated. If your first push is uploading forever, you committed Library.
- LFS is already configured in `.gitattributes` for images/audio. It activates
  automatically when Week 2's asset packs land. Placeholder-shape Week 1 barely
  needs it, but `git lfs install` now so it's invisible later.

## Commit Message Convention (keep it this simple)
`what changed, in plain words` — "enemy chases player", "fix dash through walls",
"import dungeon tileset". Anyone reading the log should see the game being built.
