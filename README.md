# Pokémon Arena Fighters — descargas y animaciones

Repositorio de **distribución** del juego (fan, gratuito, sin fines de lucro): aquí van las *Releases* con los
instaladores/ZIP que descarga el launcher, más los créditos, la licencia y las animaciones separadas.

> ## AVISO: SIN PERMISOS TODAVÍA — NO ES DE USO PÚBLICO
> Este juego **no cuenta todavía con permisos** de terceros: no hay confirmación del equipo de Cobblemon sobre la
> licencia de sus modelos, texturas y animaciones, ni permiso de los artistas de la música, ni autorización de los
> dueños de Pokémon. **El juego no es de uso público hasta nuevo aviso**: no lo compartas, no lo redistribuyas y no
> lo publiques en otros sitios. Es un proyecto de fans, gratuito y sin fines de lucro, que solo se prueba con un
> grupo reducido de personas invitadas por el autor.

> El código del juego vive en otro repositorio (privado). Este repositorio es público solo para que el launcher pueda
> descargar las Releases; eso no convierte al juego en algo de uso público (ver el aviso de arriba).

## Qué hay

| Ruta | Para qué |
|---|---|
| [`CREDITS.md`](CREDITS.md) | Créditos y pendientes de licencias. |
| [`LICENSE`](LICENSE) | Licencia (borrador). |
| [`licenses/`](licenses/) | Textos de las licencias de terceros (CC BY-NC 3.0, MPL 2.0, MIT, OFL). |
| [`animations/cobblemon/`](animations/cobblemon/) | Animaciones de **Cobblemon**, sin modificar. |
| [`animations/reworked/`](animations/reworked/) | Animaciones que carga el juego: las del autor + solo los clips de Cobblemon que se usan. |
| [`animations/MANIFEST.md`](animations/MANIFEST.md) | Lista, por especie, de qué clip es propio y cuál es de Cobblemon (usado / quitado). |

## Releases (plan)

Cada versión sube un ZIP del juego para Windows. El launcher lee un `version.json` publicado en la última Release
(versión, URL del ZIP y notas) para avisar de actualizaciones.

## Regenerar la separación de animaciones

Desde el repositorio del juego:

```
Godot --headless --path . --script tools/dump_wanted_clips.gd -- --out=wanted.json
python tools/split_cobblemon_animations.py --wanted wanted.json --cobblemon <carpeta con los originales de Cobblemon> --current-dir <carpeta con los archivos completos del autor> --out <este repositorio>
```
