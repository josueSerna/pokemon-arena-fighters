# Créditos

> ## AVISO: SIN PERMISOS TODAVÍA — NO ES DE USO PÚBLICO
> Este juego **no cuenta todavía con permisos** de terceros: no hay confirmación del equipo de Cobblemon sobre la
> licencia de sus modelos, texturas y animaciones, ni permiso de los artistas de la música, ni autorización de los
> dueños de Pokémon. **El juego no es de uso público hasta nuevo aviso**: no lo compartas, no lo redistribuyas y no
> lo publiques en otros sitios. Es un proyecto de fans, gratuito y sin fines de lucro, que solo se prueba con un
> grupo reducido de personas invitadas por el autor.

> Este archivo solo afirma lo que se pudo comprobar; lo que no, está marcado como **PENDIENTE** al final.

**Pokémon Arena Fighters** es un juego de lucha fan, gratuito y sin fines de lucro, hecho por
**josueSerna**. Está hecho con [Godot Engine](https://godotengine.org).

## Pokémon

Pokémon y los nombres de los personajes Pokémon son marcas de Nintendo, Creatures Inc., GAME FREAK y The Pokémon
Company. Este es un proyecto de fans, sin ánimo de lucro, sin relación con ellos y sin su respaldo.

## Cobblemon

[Cobblemon](https://gitlab.com/cable-mc/cobblemon) es un mod de Pokémon para Minecraft, del equipo de Cobblemon
("Cobblemon Contributors"). Este juego usa, adaptados, sus **modelos 3D, texturas y animaciones** de los ocho
luchadores (Pikachu, Dugtrio, Charizard, Greninja, Lucario, Snorlax, Gengar y Gardevoir).

- **Licencia de esos modelos, texturas y animaciones.** El repositorio de Cobblemon **no contiene** un archivo que la
  declare (solo tiene la licencia del código, ver más abajo). El proyecto
  [PokeBrawl](https://github.com/xjoje6/PokeBrawl) afirma en su `CREDITS.md` que esos modelos, animaciones y
  texturas son **CC BY-NC 3.0** y que los usa "con la aprobación del equipo de Cobblemon". Este proyecto se rige por
  esa misma licencia mientras no se confirme otra cosa: **Creative Commons Atribución-NoComercial 3.0**
  (texto en [`licenses/CC-BY-NC-3.0.txt`](licenses/CC-BY-NC-3.0.txt), copia del texto oficial). Es decir: se pueden
  usar y adaptar **sin fines comerciales**, con atribución. Ver **PENDIENTE 1**.
- **Licencia del código de Cobblemon:** MPL 2.0, "Copyright (C) 2023 Cobblemon Contributors"
  ([`licenses/MPL-2.0-Cobblemon.txt`](licenses/MPL-2.0-Cobblemon.txt)). Este juego **no usa código de Cobblemon**.
- **Cambios hechos en este juego** (la licencia pide indicar que es una adaptación): los modelos se convierten del
  formato Bedrock a Godot; las animaciones se separaron en dos archivos por especie (ver más abajo) y muchos clips
  son del autor del juego. Detalle clip por clip en [`animations/MANIFEST.md`](animations/MANIFEST.md).

### Animaciones: qué es de Cobblemon y qué es del autor

Por cada especie hay dos archivos en [`animations/`](animations/):

| Archivo | Contenido |
|---|---|
| `animations/cobblemon/<especie>/<especie>.animation.json` | Copia **sin modificar** de la animación de Cobblemon (rama `main` de su repositorio). Está igual en `assets/cobblemon/<especie>/<especie>.animation.json` del juego, que el juego no carga. |
| `animations/reworked/<especie>/<especie>_reworked.animation.json` | Lo que carga el juego: los clips **propios** del autor (nuevos, o modificados a partir de uno de Cobblemon) **más** los clips de Cobblemon que el juego usa de verdad, sin cambios. Los clips de Cobblemon que el juego no usa se quitaron de este archivo. |

Los clips propios y los de Cobblemon se distinguen comparando con el archivo original: lo que no existe en el original
o difiere de él es del autor.

## PokeBrawl (MIT)

[PokeBrawl](https://github.com/xjoje6/PokeBrawl), de **xjoje6**, licencia MIT
([`licenses/MIT-PokeBrawl.txt`](licenses/MIT-PokeBrawl.txt), "Copyright (c) 2026 xjoje6"). De ahí se adaptó:

- el shader de renderizado de los modelos Bedrock (`pokemon.gdshader`) y el conversor `convert_cobblemon.py`
  (código, MIT);
- piezas de interfaz de Cobblemon que PokeBrawl ya traía recortadas (iconos de tipo, marcos y flechas de batalla,
  `assets/ui/pokebrawl/cobblemon/`), que PokeBrawl declara bajo MPL 2.0 (Cobblemon), y su fuente pixelada
  (`assets/ui/pokebrawl/font/`), que PokeBrawl declara como creación propia.

## Fuentes

- **Titan One** — Copyright (c) 2011 Rodrigo Fuenzalida (Reserved Font Name "Titan"), licencia SIL Open Font
  License 1.1 ([`licenses/OFL-TitanOne.txt`](licenses/OFL-TitanOne.txt)).

## Iconos de teclas y botones

- **Loftplay Pixel Input Pack** v1.0, © 2026 Loftplay. Se usa dentro del juego compilado, que es lo que su licencia
  permite. Su licencia **prohíbe publicar los archivos** donde otros puedan descargarlos como recursos (por ejemplo
  un repositorio público): por eso **no están** en este repositorio. Su carpeta `assets/ui/inputs/` tampoco debe
  subirse a un repositorio público del código del juego.

## Música

Arreglos de fans y bandas sonoras usados en el juego (título — artista, dónde suena). Las composiciones originales
son de los compositores de GAME FREAK. Los derechos de cada pista son de sus autores; ver **PENDIENTE 3**.

| Pista | Artista | Dónde suena |
|---|---|---|
| Pokémon Red Battle Theme - Epic Remix | GameBeat Studio | Lobby y menús |
| Pokémon Red and Blue - Lavender Town (Remix) | GlitchxCity y Naughty Cat | Torre Lavanda |
| Pokémon Mystery Dungeon - Mt. Blaze Peak Remix [Kamex] | Kamex | Mt. Blaze |
| Wyndon Stadium - Pokémon Sword & Shield | Pokémon Original Soundtrack | Wydon Stadium |
| Pokémon Gym (Lofi Remix) | Alter Loy | Sala de Entrenamiento |

## Efectos de sonido

Sintetizados por código para este juego; no se descargó ni se copió ningún sonido de terceros.

## Godot Engine

El juego se hace con [Godot Engine](https://godotengine.org), licencia MIT:

```
Copyright (c) 2014-present Godot Engine contributors.
Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur.
```

Godot incluye componentes de terceros (FreeType, ENet, Mbed TLS, entre otros). Las compilaciones del juego deben
acompañarse del texto completo de licencias de Godot (menú Ayuda > Derechos de autor en el editor; ver **PENDIENTE 5**).

---

## PENDIENTE antes de publicar el repositorio

1. **Licencia de los modelos/animaciones/texturas de Cobblemon.** No hay confirmación oficial: la única fuente es lo
   que dice PokeBrawl. Confirmarlo con el equipo de Cobblemon (su Discord, `discord.gg/cobblemon`, o su wiki) antes de
   publicar archivos derivados. Si fuera otra licencia, hay que cambiar este archivo.
2. **Orígenes no documentados en el proyecto**: la fuente `PokemonSolid.ttf`; los iconos de objetos
   `assets/items/Dream_*_Sprite.png`; las portadas de escenarios (`assets/ui/stage_covers/`); `region_map_bg.jpeg`;
   el modelo y la animación de la Poké Ball (`assets/pokeballs/`; las texturas de las demás Poké Balls); los Pokémon
   decorativos de `assets/cobblemon/pokemon_decoration/` (Eternatus, Gastly, Haunter) y el logo. Hay que anotar de
   dónde salió cada uno y bajo qué licencia, o reemplazarlo.
3. **Música**: confirmar el permiso de cada artista para este uso. PokeBrawl, por ejemplo, no resube las pistas de su
   artista sino que las incluye solo dentro del juego empaquetado; conviene hacer lo mismo y no subirlas sueltas.
4. **Nombre del autor**: ahora figura el usuario de GitHub (`josueSerna`); cambiarlo si se prefiere otro nombre o alias.
5. Añadir a cada compilación el texto de licencias de Godot y de sus componentes.
