# Manifiesto de animaciones

Generado por `tools/split_cobblemon_animations.py` (proyecto del juego). Para cada especie:

- `cobblemon/<id>/<id>.animation.json`: copia **sin modificar** del archivo de Cobblemon.
- `reworked/<id>/<id>_reworked.animation.json`: clips **propios** (nuevos o modificados respecto a Cobblemon) + los clips de Cobblemon que el juego usa de verdad. Los clips de Cobblemon que el juego no usa se quitaron de este archivo (siguen en la copia original).

| Especie | Clips en Cobblemon | Reworked | Propios nuevos | Propios modificados | De Cobblemon usados | De Cobblemon quitados | Origen de la copia de Cobblemon |
|---|---:|---:|---:|---:|---:|---:|---|
| pikachu | 60 | 62 | 46 | 12 | 4 | 40 | GitLab (main) |
| dugtrio | 13 | 19 | 13 | 0 | 6 | 7 | GitLab (main) |
| charizard | 34 | 16 | 1 | 0 | 15 | 19 | GitLab (main) |
| greninja | 41 | 13 | 1 | 5 | 7 | 5 | GitLab (main) |
| lucario | 15 | 9 | 1 | 0 | 8 | 5 | GitLab (main) |
| snorlax | 9 | 7 | 1 | 0 | 6 | 3 | GitLab (main) |
| gengar | 5 | 6 | 1 | 1 | 4 | 0 | GitLab (main) |
| gardevoir | 6 | 6 | 1 | 1 | 4 | 1 | GitLab (main) |

## pikachu

- **Propios nuevos** (46): `jump`, `jump_fall`, `crouch`, `tackle`, `thunder_wave`, `iron_tail`, `nair_spin`, `land`, `walk_back`, `spark`, `knockback_air`, `knockdown_getup`, `dash_back`, `electro_web`, `volt_tackle_charge`, `volt_tackle_release`, `volt_tackle_hit`, `tail_whip`, `thunder`, `thunder_punch`, `knockdown_fall`, `knockdown_idle`, `volt_tackle_down`, `cmd_medium`, `thunderbolt`, `thunder_shock_down`, `quick_attack`, `iron_tail_air`, `idle`, `idle_fidget`, `idle_base`, `volt_tackle_fail`, `take_damage`, `pikaturbo_rush`, `ultimate_cinematic`, `pikaturbo_tackle`, `pikaturbo_turn`, `pikaturbo_finish`, `thunder_fang`, `block`, `block_crouch`, `parry`, `parry_perfect`, `guard_break`, `grab`, `electro_ball`
- **Propios modificados a partir de Cobblemon** (12): `cry`, `alolan_cry`, `faint`, `ground_walk`, `ground_run`, `status`, `physical`, `special`, `alolan_battle_cry`, `recoil`, `dance2`, `dance3`
- **De Cobblemon, sin cambios y usados por el juego** (4): `ground_idle`, `battle_idle`, `shocked`, `render`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (40): `ground_idle_hat`, `battle_quirk1`, `battle_quirk2`, `look_quirk`, `battle_idle_base`, `ground_idle_base`, `walkspeed`, `runspeed`, `volttackle`, `rave`, `sleep`, `happy`, `happy_yellow`, `angry`, `sad`, `hurt`, `determined`, `inspired`, `disinterested`, `ivysaur`, `squirtle`, `mudkip`, `wobbuffet`, `loudred`, `cyndaquil`, `lotad`, `buneary`, `psyduck`, `meowth`, `turtwig`, `blacephalon`, `ditto`, `cheeks_active`, `hold_item`, `surfacewater_idle`, `surfacewater_swim`, `shoulder_left`, `shoulder_right`, `SCALE`, `dance`

## dugtrio

- **Propios nuevos** (13): `render`, `idle`, `crouch`, `idle_fidget`, `walk_back`, `tackle`, `fury_attack`, `tri_attack`, `take_damage`, `knockback_out`, `knockdown_fall`, `knockdown_idle`, `knockdown_getup`
- **Propios modificados a partir de Cobblemon** (0): —
- **De Cobblemon, sin cambios y usados por el juego** (6): `ground_idle`, `ground_walk`, `battle_idle`, `physical`, `faint`, `cry`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (7): `blink`, `blink2`, `blink3`, `sleep`, `quirk_idle`, `quirk_idle2`, `quirk_idle3`

## charizard

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (0): —
- **De Cobblemon, sin cambios y usados por el juego** (15): `ground_idle`, `ground_walk`, `ground_run`, `battle_idle`, `battle_cry`, `physical`, `special`, `status`, `recoil`, `air_idle`, `air_fly`, `air_physical`, `air_special`, `air_recoil`, `sleep`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (19): `cry`, `idle_quirk`, `ground_quirk`, `battle_quirk`, `sleep_quirk`, `air_fly_quirk`, `air_battle_cry`, `air_status`, `surfacewater_idle`, `surfacewater_swim`, `blink`, `runspeed`, `ground_run_unbaked`, `air_glide`, `ride_air_fly`, `ride_air_dive`, `hold_item`, `ride_ground_run`, `ride_jump`

## greninja

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (5): `water_idle`, `water_swim`, `physical`, `status`, `battle_cry`
- **De Cobblemon, sin cambios y usados por el juego** (7): `ground_walk`, `ground_run`, `special`, `watershuriken_2hit`, `watershuriken_3hit`, `watershuriken_5hit`, `recoil`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (5): `watershuriken_4hit`, `quirk_look_left`, `quirk_look_right`, `water_basepose`, `surfacewater_location`

## lucario

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (0): —
- **De Cobblemon, sin cambios y usados por el juego** (8): `ground_idle`, `ground_walk`, `ground_run`, `battle_idle`, `battle_quirk`, `idle_quirk`, `sleep`, `cry`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (5): `idle_quirk2`, `sleep_quirk`, `item_hold`, `blink`, `ditto_face`

## snorlax

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (0): —
- **De Cobblemon, sin cambios y usados por el juego** (6): `ground_idle`, `battle_idle`, `ground_walk`, `cry`, `recoil`, `sleep`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (3): `sleep_intro`, `quirk_idle`, `walkspeedtest`

## gengar

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (1): `cry`
- **De Cobblemon, sin cambios y usados por el juego** (4): `ground_idle`, `air_idle`, `air_fly`, `blink`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (0): —

## gardevoir

- **Propios nuevos** (1): `render`
- **Propios modificados a partir de Cobblemon** (1): `cry`
- **De Cobblemon, sin cambios y usados por el juego** (4): `ground_idle`, `ground_walk`, `battle_idle`, `sleep`
- **De Cobblemon, sin cambios y NO usados (quitados del reworked)** (1): `blink`
