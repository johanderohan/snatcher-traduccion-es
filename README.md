# Snatcher (PlayStation) — Traducción al castellano

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/playstation/snatcher)**.

Traducción al *español de España* de **Snatcher** para **PlayStation (SLPS-00154)**, realizada a partir del japonés original del disco.

Descarga: [v1.0 — Parche xdelta](https://github.com/johanderohan/snatcher-traduccion-es/releases/tag/v1.0).

Se distribuye como parche xdelta. Necesitas tu propia copia del juego; la descarga no incluye una imagen de disco.

## Estado

**Versión 1.0, en revisión.** Se han traducido 11.794 entradas de texto revisadas, 59 nombres de personajes, 52 recursos gráficos y el prólogo en vídeo completo. Las voces originales se conservan en japonés con subtítulos provisionales.

| Parte | Trabajo incluido |
|---|---|
| Texto | 11.794 entradas revisadas en 39 bancos; dos borradores y 386 entradas de referencia/datos conservadas en japonés. |
| Nombres | 59 nombres del banco NSZ revisados. |
| Gráficos | 52 recursos traducidos: menús, interfaz, campo de tiro, galería y pantallas del juego. |
| Prólogo en vídeo | 33 páginas narrativas, 22 composiciones de créditos, cinco cartelas y tres titulares de periódico. |
| Subtítulos | 1.086 clips de voz con subtítulos provisionales preparados. Sincronía y transcripción pendientes de cotejo auditivo. |
| Teclado | Teclado de letras latinas (sin tildes ni eñe) para las búsquedas y contraseñas, que se responden en castellano. |
| Castellano | Minúsculas, tildes, diéresis, ñ, ¡ y ¿. |

Se han probado el arranque completo, el prólogo, las seis voces iniciales, el campo de tiro, la galería, el teclado, el guardado y la carga, y la navegación hasta la fábrica con la opción «Movimiento» corregida.

En la 1.0 se han probado además en el emulador, entrando directamente en cada escena, las dos llamadas a Napoleon y las respuestas BENSON y OLEEN.

**Falta una partida completa**, el cotejo auditivo de todos los subtítulos, la revisión de sincronía del vídeo del prólogo y la comprobación en consola física. Las pruebas parciales no acreditan el cien por cien del juego.

Se conservan las voces originales japonesas, los créditos del juego y todos los materiales de Konami sin modificación.

## Descarga e instalación

Descarga `snatcher-psx-castellano-v1.0.xdelta` de la sección [Releases](https://github.com/johanderohan/snatcher-traduccion-es/releases). Es el único archivo publicado en la descarga.

La base debe ser el **BIN japonés original de 573.702.192 bytes** (SLPS-00154), sin parches previos. También necesitas el CUE correspondiente.

| Archivo | SHA-256 |
|---|---|
| BIN original japonés | `b42c7273bb5f8802363938a15fffa1fb811425c4094500720aa369d3a118a991` |
| BIN resultante, 575.388.576 bytes | `cf43bf2d4b9a03c7f4a2bb1723fa8400063fc9045ae340a33c9fc5711b58faad` |
| Parche xdelta | `e6f37e87bcd2e67c510307e86d6ee148c0f6f0daacb0ad78330e654cb8e0367a` |

1. Comprueba que tu copia del BIN coincide con la huella del original japonés.
2. Aplica el parche xdelta al BIN y guarda el resultado en un archivo nuevo.
3. Comprueba que el BIN resultante tiene el tamaño y la huella indicados arriba.
4. Edita el CUE para que apunte al nombre del nuevo BIN. Conserva una copia del original.
5. Cárgalo en el emulador e inicia una partida nueva.

## Cambios

### 1.0 (21/12/2026)

- Corregido el bloqueo en la contraseña de Napoleon: el campo solo admitía cuatro letras y seguía esperando la respuesta en japonés. Ahora tiene once y acepta respuestas en castellano en sus dos llamadas.
- Corregido otro bloqueo posterior: BENSON no cabía en el campo de la historia clínica.
- Retocadas 13 frases: ya no se pide escribir en kana y la ficha de Gaudy permite deducir la respuesta.

Para actualizar, aplica el parche al BIN japonés original, no al ya traducido, y continúa desde una partida guardada en la tarjeta de memoria. Los estados guardados del emulador conservan el código anterior y no sirven.

<details><summary>Contraseñas de Napoleon (destripe)</summary>

- «¿La revolución…?»: TERMINADO
- «¿Los cien días…?»: REINADO

</details>

### 0.1-dev (19/09/2026)

- Primera publicación de desarrollo.

## Errores

Para comunicar un error, abre una incidencia con la versión del parche, el emulador y la pantalla o frase afectada. No adjuntes la imagen de disco.

Traducción no oficial, sin vinculación con Konami ni con los titulares del juego. Se conservan sus créditos. Este repositorio contiene únicamente el README; los archivos descargables están en Releases.
