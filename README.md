# Pawsy temas

Estilos de pieza ("temas") de **Pawsy 3D** que se bajan desde la **Tienda** de la compu del juego.
Este repositorio es público y no tiene código: solo el catálogo, los paquetes y las fotos.
El código y las herramientas para armar los temas están en el repositorio principal, `ROD3R1K/pawsy` (carpeta `estilo3d/`).

## Cómo lo usa el juego (desde la v0.91)

- Cada vez que se abre la Tienda, el juego baja `temas.json` y las fotos que todavía no tiene. Los guarda en el celu, así que sin internet muestra lo último que vio.
- Si en el catálogo hay un tema que no conoce, aparece en la Tienda con el cartel **NUEVO** y el botón **BAJAR**.
- Si la `version` de un tema es mayor que la que el jugador tiene bajada, aparece **ACTUALIZAR**. Mientras tanto puede seguir usando la vieja.
- Si la versión nueva es la del tema que está usando, al terminar de bajar la pieza se vuelve a armar sola.
- No hace falta un APK nuevo para sumar o actualizar temas, salvo que el tema use algo que el juego todavía no sabe hacer (ver `requiere`).
- Las direcciones que usa el juego son:
  - catálogo: `https://raw.githubusercontent.com/ROD3R1K/pawsy-temas/main/temas.json`
  - paquete: `…/main/<id>-<version>.pck`
  - foto: `…/main/<foto>`

## Archivos

| Archivo | Qué es |
|---|---|
| `temas.json` | El catálogo: la lista de temas que muestra la Tienda. |
| `<id>-<version>.pck` | El paquete del tema: la pieza horneada (modelo, texturas, luz). Se baja la primera vez que se usa. |
| `fotos/<id>-<version>.png` | Foto para la Tienda, de **132 × 99 píxeles**. |

Los paquetes viejos (`-1`, `-2`…) se dejan, porque los usan las versiones viejas del juego.

## El catálogo (`temas.json`)

```json
{
  "formato": 1,
  "temas": [
    {"id": "japones", "nombre": "Japonesa", "desc": "Tatami, shoji y faroles de papel",
     "version": 3, "mb": 10, "foto": "fotos/japones-3.png"},
    {"id": "espacial", "nombre": "Espacial", "desc": "Tu pieza es una nave: ojo de buey",
     "version": 3, "mb": 9, "foto": "fotos/espacial-3.png", "opciones": {"espacio": true}}
  ]
}
```

| Campo | Obligatorio | Qué es |
|---|---|---|
| `id` | sí | Nombre interno: minúsculas, sin espacios, tildes ni guiones (ej: `bosque`, `playa_noche`). **Tiene que coincidir con la carpeta de adentro del paquete**: `models/room_<id>/`. No se cambia nunca. |
| `nombre` | sí | Lo que se lee en la Tienda (corto, mejor hasta 9 letras para que entre grande). |
| `desc` | sí | Una frase corta (la pantalla es chica; la letra pixelada no tiene tildes ni ñ). |
| `version` | sí | Número entero. El paquete se llama `<id>-<version>.pck` y la foto conviene que sea `fotos/<id>-<version>.png`. Para actualizar un tema se sube el número. |
| `mb` | sí | Tamaño del paquete en MB, redondeado (se muestra en el botón BAJAR). |
| `foto` | sí | Ruta de la foto dentro de este repositorio. |
| `requiere` | no | Nivel mínimo del juego (hoy el juego es nivel **1**). Si el tema usa algo nuevo del juego, se pone 2 y los juegos viejos muestran "ACTUALIZÁ EL JUEGO" en vez de bajarlo. |
| `opciones` | no | Cosas especiales del tema (abajo). |

La `minimal` está en el catálogo con `"version": 0`: viene adentro del APK y no se baja.

### Opciones que el juego entiende (nivel 1)

- `"espacio": true` → por la ventana se ve el espacio (estrellas, sol de día, luna de noche, la Tierra abajo) y no hay clima (ni lluvia, ni nubes, ni tormenta).
- `"pc_btn": {"z": -1.0255, "color": [r, g, b], "luz": [r, g, b]}` → botón de apagado de la compu en otra profundidad o de otro color (0 a 1). Se usa si el monitor del tema tapa el botón rojo de siempre (z normal: -1.03).

Las lucecitas que titilan (como los paneles de la nave) no van acá: salen del propio paquete (`live.json`, lo arma la herramienta con la lista `LIVE` del tema).

## Cómo hacer y subir un tema nuevo

Todo se hace en el repositorio principal (`ROD3R1K/pawsy`, carpeta `estilo3d/`). Ahí también está explicado en `estilo3d/ESTRUCTURA.md`.

1. **Diseño**: un tema es la pieza entera con otro estilo, con el **mismo plano** (las cosas en el mismo lugar), porque Michi, la cámara, la heladera, el arenero, el baño y la compu dependen de esas medidas. El plano fijo está en `tools/build_room_theme.py` (sección "plan fijo") y tiene ayudas para las partes que se mueven (`fridge_box`, `fridge_doors`, `drawer_std`, `bath_niche`, `bath_door`, `tub_inner`, `screen`, `shell`...).
2. **Texturas**: `tools/themes/<id>_tex.py <carpeta>` (dibujadas con código; ver `japones_tex.py`, `retro_tex.py`, `espacial_tex.py`).
3. **Pieza**: `tools/themes/<id>.py` arma todos los grupos (ver los tres de ejemplo). Los materiales que se prenden y apagan tienen nombre fijo: `shade` (velador), `ceilglass` (luz del techo), `liner` (adentro de la heladera), `screen`.
4. **Probar sin hornear**: `THEME=<id> PREVIEW=1 python3 tools/build_room_theme.py <texturas> /tmp/prev` saca 4 fotos rápidas.
5. **Hornear** (unos 50 minutos): `THEME=<id> SAMPLES=32 python3 tools/build_room_theme.py <texturas> /tmp/room_<id>`.
6. **Empaquetar la luz**: `python3 tools/room_pack.py /tmp/room_<id> /tmp/room_<id>p`.
7. **Instalar en el proyecto** (para probarlo en la compu): `tools/install_theme.sh <id> /tmp/room_<id> /tmp/room_<id>p`. Para mirarlo: `tools/room_shot.gd` (ver `ESTRUCTURA.md`) y correr la prueba de humo `tools/smoke.gd` con ese tema elegido.
8. **Paquete**: agregar un preset `Tema <id>` en `export_presets.cfg` (copiar el de `Tema japones` y cambiar el id) y correr `tools/export_theme.sh <id> <version>`. Sale `build/temas/<id>-<version>.pck`.
9. **Foto**: una captura de la pieza de día, recortada y achicada a 132 × 99 (como `textures/themes/*.png` del proyecto).
10. **Subir acá**: el `.pck` en la raíz, la foto en `fotos/` y una entrada nueva en `temas.json`. Revisar que el JSON sea válido (`python3 -c "import json;json.load(open('temas.json'))"`). Commit y push a `main`.
11. Listo: la próxima vez que alguien abra la Tienda, el tema aparece. GitHub puede tardar unos minutos en servir el archivo nuevo.

### Para actualizar un tema que ya existe

Rehornear, exportar con el número siguiente (`tools/export_theme.sh <id> <version+1>`), subir `<id>-<version+1>.pck` y `fotos/<id>-<version+1>.png`, y cambiar `version`, `mb` y `foto` en `temas.json`. No borrar los paquetes viejos.

### Cuidado

- No cambiar el `id` de un tema publicado (el juego guarda el elegido por `id`).
- Si un tema necesita algo nuevo en el juego (un shader nuevo, una opción nueva), primero sale el APK con eso, después se sube el tema con `"requiere"` subido.
- No hace falta un APK nuevo para sumar temas, pero conviene agregar el tema también a `BUILTIN` en `room/themes.gd` del juego la próxima vez que salga uno (es la lista de respaldo antes de bajar el catálogo por primera vez).
