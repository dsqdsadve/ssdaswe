# Shadow Boost (Fabric, Minecraft Java 26.3)

Menú con la tecla **+** (teclado numérico, tecla "+" del teclado español, o Shift+= en US). **Sin comandos**: todo se maneja desde los botones.

- **Boost de FPS**: baja render/simulación, sombras, mezcla de biomas, quita el límite de FPS; restaura tus valores al apagarlo. Local, funciona en cualquier servidor.
- **Invencible**, **Cultivos bajo ti**, **Ver seed**, **Guía a un bloque** (diamante, hierro, oro, carbón, esmeralda, redstone, lapislázuli, cobre, escombros ancestrales, spawner): las ejecuta el **servidor**, solo para quien tenga permiso (operador) o esté en la lista. Los mensajes van solo a tu chat/barra de acción.
- **Solo tú**: crea `config/shadowboost-users.txt` en el servidor con tu nombre de jugador (uno por línea). Si tiene nombres, solo ellos pueden usar el mod. En un mundo en solitario el anfitrión siempre puede.

## Instalar
Servidor y cada jugador que quiera el menú: Fabric Loader 0.20.1+, Fabric API 0.170.0+26.3, y `shadowboost-1.0.0.jar` en `mods/`.
(En el servidor basta con el mod; el menú solo hace falta en el cliente de quien lo use.)

## Obtener el .jar (sin instalar nada)
1. Crea un repositorio en GitHub (gratis) y sube **todo el contenido de esta carpeta** (incluida la carpeta oculta `.github`).
2. Pestaña **Actions** -> el workflow "build" corre solo -> al terminar, abajo en **Artifacts** descarga `Artifacts`.
3. Dentro del zip está `shadowboost-1.0.0.jar` (el otro, `-sources`, no se usa).

Si el build falla, abre el job, copia el error y pásamelo.

## Estado
Sin compilar ni probar: escrito sin poder descargar Minecraft. Los nombres de la API los contrasté con el código fuente de Fabric API 26.3 (permisos nuevos, `Identifier`, `setScreenAndShow`, `sendOverlayMessage`, paquetes). Sin contrastar (podrían fallar al compilar): `ServerChunkCache.getChunkNow`, `LevelChunkSection.maybeHas`, `CropBlock.isMaxAge/getStateForAge`, opciones de vídeo de `Options`, `ServerLevel.getSeed`.

## Sobre el "triple de FPS"
No se puede prometer. Para ganar FPS de verdad en gráfica integrada instala **Sodium** (y Lithium/FerriteCore en el servidor).
