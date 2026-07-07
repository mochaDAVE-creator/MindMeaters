# SCRIPTS.md — Week 1 Script Inventory
Names, jobs, and hints. No code lives in this file — you write the code.
Rule of thumb: each script does ONE job. If you're writing "and" into a
script's description, it's two scripts.

## PlayerController.cs
**Job:** read input, move the player, handle dash.
**Hints:** read input in `Update()`, apply movement to `Rigidbody2D.linearVelocity`
in `FixedUpdate()`. Normalize the input vector so diagonals aren't faster.
Dash = temporarily multiply velocity + a cooldown timer counting down in Update.
**Gotcha you'll hit:** if the player jitters against walls, you're moving the
Transform directly instead of using the Rigidbody. Use the Rigidbody.

## Health.cs  ← the architecturally important one
**Job:** track HP for ANY object. Knows nothing about players or enemies.
**Public surface:** max HP (set in Inspector), `TakeDamage(int amount)`,
and a UnityEvent (or C# event) fired on death so OTHER scripts decide what
death means (enemy: destroy self; player: tell GameManager).
**Why it matters:** this is Unity's component philosophy in one file — write
once, attach anywhere. When the boss arrives in Week 5, it uses this same
script untouched.

## PlayerAttack.cs
**Job:** on attack button, activate a hitbox briefly in the facing direction.
**Hints:** simplest version = a child GameObject with a trigger Collider2D,
enabled for ~0.15s on attack. In `OnTriggerEnter2D`, look for a Health on the
other collider and call TakeDamage. Track facing from last movement direction.
**Gotcha:** the hitbox will hit the player too unless you use layers
(Player / Enemy / PlayerAttack) and the Physics2D collision matrix. Learning
the layer matrix IS this task.

## EnemyChase.cs
**Job:** move toward the player. That's the entire AI for Week 1.
**Hints:** find the player once in `Start()` (tag it "Player"), then
`Vector2.MoveTowards` or velocity toward them in FixedUpdate. Speed as a
public field so it's tunable in the Inspector.

## DamageOnTouch.cs
**Job:** when this object touches something with Health, damage it.
**Hints:** `OnCollisionEnter2D` → `GetComponent<Health>()` on the other
object → if found, TakeDamage. Add a damage amount field and, later, a
cooldown so contact doesn't melt HP in one frame. Layers matter here too:
this goes on enemies and should only affect the Player layer.

## GameManager.cs
**Job:** restart the run when the player dies.
**Hints:** subscribe to the player Health's death event; on death, either
wait for R or auto-reload via `SceneManager.LoadScene`. One GameManager
object in the scene, nothing fancier — no singletons yet, you don't need them.

## Not yet (and why)
- EnemySpawner / RoomController — Week 2 (room loop)
- Knockback, hit flash, camera shake — Week 3 (feel pass)
- UpgradeManager — Week 4
- BossController — Week 5
Anything you're tempted to build early: write its name here instead, and move on.
