# LEARNING.md — Week 1 only. Nothing else exists yet.

The rule: learn each thing the day you need it for a task, not in advance.
Tutorial content is fuel for YOUR task, never a project you follow along with.
If you've watched 30 minutes without touching your own project, close the video.

## Both (Days 0–1, ~2 hrs)
- [ ] Unity Learn → "Unity Essentials" pathway: editor navigation, Scene vs Game
      view, GameObjects & Components, the Inspector. Stop after those sections.
- [ ] Concept check you can explain to each other: a GameObject is an empty
      container; ALL behavior comes from components attached to it; your C#
      scripts ARE components. (This is the mental model everything else hangs on.)
- [ ] What a prefab is: a saved GameObject template. Make one, drag two copies
      into the scene, edit the prefab, watch both change.

## Devin (alongside tasks 1, 3, 4, 7, 8)
- [ ] MS Learn C# Part 1 (types/variables) + Part 3 (logic/loops) — you've
      started; finish Part 1 this week. Part 5 (methods) next week.
- [ ] Unity-specific C#: MonoBehaviour lifecycle — Awake → Start → Update →
      FixedUpdate. Rule: input in Update, physics in FixedUpdate.
- [ ] Rigidbody2D + Collider2D: dynamic vs kinematic, what a trigger is.
- [ ] The Physics2D Layer Collision Matrix (Project Settings → Physics 2D) —
      you need this for the attack hitbox, task 7.
- [ ] SceneManager.LoadScene — one line, for task 8.

## Shane (alongside tasks 2, 5, 6)
- [ ] JS → C# bridge (this is smaller than it looks): `let/const` → typed
      declarations (`float speed = 5f;`), functions → methods inside a class,
      `console.log` → `Debug.Log`, `===` → `==`, semicolons everywhere,
      and the compiler yells BEFORE you run instead of at runtime — that
      yelling is a feature.
- [ ] MS Learn C# Part 1, skim at speed (you know these concepts from JS;
      you're learning the spelling). Part 3 properly.
- [ ] Transform basics: position, `Vector2`, `Vector2.MoveTowards` — that's
      your entire enemy AI for task 5.
- [ ] OnCollisionEnter2D vs OnTriggerEnter2D — the difference matters for task 6.
- [ ] Browse itch.io/game-assets and kenney.nl for 16×16 dungeon tilesets —
      shortlist 3 candidates for the Week 2 art decision. (Look for CC0 or
      clear license terms.)

## Explicitly not this week
Animation · state machines · ScriptableObjects · UI system · audio · shaders ·
"Unity architecture" videos · anything with "advanced" in the title.
