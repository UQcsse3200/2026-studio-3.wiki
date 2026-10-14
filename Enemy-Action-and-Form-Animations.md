# Enemy Action and Form Animations

> Owner: `@jianghuichen0918` · Ticket: #438 (Sprint 4) · Code side of forms: #436 (`@1109TT`) · Last updated: 2026-10-14

## Why this page exists

Until Sprint 4 only the Boss had `defend` and `cast` animations. Every other enemy fell back to
`idle` when it raised a shield or applied an effect, so it looked like it was standing still. The two
elites also had a mechanic with no visual: the Riven Knight's enrage and the Tomb Guardian's taunt.
This page lists the animations added in #438, how the game plays them, and how to rebuild the art.

## What each enemy now has

| Enemy (`id`) | New regions | Played when |
| --- | --- | --- |
| Lesser Shade (`lesser_shade`) | `defend` | it defends (wraps itself in a translucent purple bubble) |
| Bone Crawler (`bone_crawler`) | `defend` | it defends (rolls up inside its bone plating) |
| Dark Acolyte (`dark_acolyte`) | `defend` | it defends (raises a golden ward) |
| Tomb Guardian (`tomb_guardian`) | `defend` | it defends (braces behind its tower shield) |
| | `cast` | it taunts (laughs at the player) |
| | `idle_taunt` ×2, `hurt_taunt` | taunting form, held while its taunt is on the player |
| Riven Knight (`void_knight`) | `idle_enraged` ×2, `attack_enraged`, `hurt_enraged` | enraged form; the cyan cracks in its armour glow red |

The Riven Knight only ever attacks, so it has no `defend` or `cast`. The Boss is unchanged.

## Region naming convention (shared with #436)

- Actions: `defend`, `cast` (same names as the Boss).
- Forms: `<animation>_<form>`, e.g. `idle_enraged`, `attack_enraged`, `hurt_enraged`, `idle_taunt`,
  `hurt_taunt`.
- Several frames of one animation share a name and use `index: 0, 1, …` (e.g. `idle_taunt` ×2).

`EnemyAnimationController` looks regions up by name. A missing form animation falls back to the
normal animation of the same name (#436), and a missing `defend`/`cast` falls back to `idle`, so a
misspelt name never crashes; it just silently shows the wrong pose. `EnemyAtlasRegionsTest` checks
the names above so a repack can't break them unnoticed.

## How the game plays them

- `EnemyBehaviourComponent` fires `enemyDefend` / `enemyCast`, and `EnemyAnimationController` plays
  `defend` / `cast` once, then returns to `idle`.
- `EnemyFactory` registers `cast` and `defend` for **every** enemy (it used to be Boss only).
  Atlases without them are skipped with a log warning.
- Non-boss `defend` and `cast` are a single held pose, shown for **0.8 s**. The Boss keeps its
  multi-frame versions at 0.1 s per frame.
- Switching into and out of the taunting and enraged forms is #436's code.

## Things other teams rely on

- **Bestiary (Team 5):** the bestiary shows the `default` region. It still points at the first
  `idle` frame at `xy: 0, 0`, and the original five frames are pixel-for-pixel unchanged.
- **Status orbit and attack lunge (Team 7):** the orbit is sized from the *current frame's* visible
  bounds, so it follows the new poses automatically (e.g. it grows a little around the Lesser Shade
  bubble while it defends). The lunge only moves the entity and is unaffected.

## Sheets

New frames are added after the original five, four per row. Sheets with more than eight frames
grow from 2048×1024 to **2048×2048** (`tomb_guardian` has 10 frames, `void_knight` 9). All frames are
512×512 pixel art on a 4 px grid, `filter: Nearest,Nearest`.

## Rebuilding the art

All tools are single-file Java under `assets/enemies/tools/` (run with `java <Tool>.java`, JDK 11+).
`assets/enemies/README.md` has every command and parameter.

1. **Source:** the new poses are transparent PNGs in `assets/enemies/<enemy>/source/`
   (`defend.png`, `cast.png`, `idle_taunt.png`).
2. **Place:** `PlaceFrame.java` scales the pose into a 512 frame lined up with `idle_0`, feet on the
   ground line. The Tomb Guardian poses are matched by eye-to-feet distance so the body size doesn't jump.
3. **Pixelate:** `Pixelate.java --palette <idle_0>,<attack_0>` reuses the colours of the enemy's
   existing pixel frames, so tones match and the existing frames are not regenerated. `--soft-alpha`
   keeps the translucency of the Lesser Shade bubble and the Dark Acolyte ward.
4. **Recolour (enrage):** `Recolor.java` turns the Riven Knight's cyan glow red in its existing
   `idle_0` and `attack_0`. No new drawing is needed.
5. **Derive:** `DerivePixel.java --form taunt|enraged` makes the second idle frame and the hurt frame
   of a form.
6. **Pack:** `PackEnemy.java` collects every `<enemy>_<animation>_<index>.png` and writes the sheet and
   `.atlas`.

## Testing

- `EnemyAtlasRegionsTest`: every region above exists with the right frame count, and `default` is
  still the first `idle` frame.
- `EnemyFactoryTest`: non-boss enemies register `defend`/`cast` when the atlas has them, and skip
  them cleanly when it doesn't.
- Manual: in a battle, use `F1` → `goto 1 combat` (normal enemies) or `goto <floor> elite`, wait for a
  shield intent and watch the pose play for about a second before returning to idle.
