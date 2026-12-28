<h1 align="center">PvZ Fusion</h1>
<p align="center"><strong>Port por Dani · R36S y R36 Max</strong><br>Fangame de Android · 4.1 Español v2</p>
<p align="center">
  <a href="https://github.com/Riosporteador124/pvz-fusion-r36s/releases/tag/pvz-fusion-2026-12-28"><img src="portada.webp" width="600" alt="Menú de Plants vs. Zombies Fusion"></a>
</p>
<p align="center">
  <a href="https://github.com/Riosporteador124/pvz-fusion-r36s/releases/download/pvz-fusion-2026-12-28/pvz-fusion.zip"><img src="https://img.shields.io/badge/Descargar_port-ZIP-c81f35?style=for-the-badge" alt="Descargar port en ZIP"></a>
  <a href="https://riosporteador124.github.io/ports-by-dani/#ports"><img src="https://img.shields.io/badge/Ports_by_Dani-Catálogo-24292f?style=for-the-badge" alt="Catálogo de Ports by Dani"></a>
</p>
<p align="center"><a href="#instalación">Instalación</a> · <a href="#controles">Controles</a> · <a href="#solución-de-problemas">Ayuda</a> · <a href="https://github.com/Riosporteador124/pvz-fusion-r36s/releases/tag/pvz-fusion-2026-12-28">Ver release</a></p>

Mueve el cursor con la cruceta, recoge soles y planta sin pantalla táctil. El port mantiene la proporción 4:3 y permite cambiar la velocidad del cursor mientras juegas.

## Qué necesitas

| Componente | Edición compatible |
|---|---|
| Plataforma de origen | Android · 4.1 Español v2 |
| Archivo del juego | `pvzrh4.1-Spanish-v2.apk` |
| Arquitectura del juego | ARM64 · Unity 2022.3.62f1 · IL2CPP |
| Consola | Linux ARM64 con PortMaster |
| Sistemas indicados por Dani | dArkOSClone · ArkOSClone · dArkOSRE · dArkOSEN · DavOS |
| Rendimiento | Promedio pendiente de medición |

Usa tu propia copia del fangame. El port se instala sin OBB. La imagen de referencia muestra otro idioma. El APK requerido es la edición en español.

## Instalación

> [!IMPORTANT]
> Guarda el APK original fuera de la microSD. Tanto en consola como en Windows, el preparador elimina de `gamedata/` los archivos usados cuando termina la verificación. Para reinstalar necesitarás volver a copiarlos.

1. [Descarga pvz-fusion.zip](https://github.com/Riosporteador124/pvz-fusion-r36s/releases/download/pvz-fusion-2026-12-28/pvz-fusion.zip). Si entras por Releases, elige este archivo en **Assets**.
2. Extrae `PvZ Fusion.sh` y la carpeta `pvzfusion/` juntos dentro de `ports/`.
3. Copia tu APK en `ports/pvzfusion/gamedata/`.
4. Abre **PvZ Fusion** desde Ports. La primera preparación muestra el progreso y funciona sin PC ni internet.
5. Para interrumpirla pulsa **Select + Start**. Al volver a abrir el port, la preparación continúa desde el último punto guardado.

Los siguientes arranques reutilizan los datos preparados. Si prefieres prepararlos en Windows x64, usa `pvzfusion/PREPARAR DATOS.cmd`.

## Controles

| Botón | Acción |
|---|---|
| Cruceta o sticks | Mover el cursor |
| Botón inferior (A o B) o L3 | Seleccionar, arrastrar, plantar y recoger soles |
| L1 | Cursor lento |
| R1 | Cursor rápido |
| R3 | Mostrar u ocultar los FPS |
| Select + Start | Salir de la partida |

**Para arrastrar una planta**, mantén pulsado el botón inferior o L3, mueve el cursor y suelta el botón sobre la casilla. Usa L1 para afinar la posición y R1 para recorrer el jardín. El contador de FPS empieza oculto en cada sesión.

## Imagen y rendimiento

- En un panel de 640 × 480 la imagen ocupa toda la pantalla. En uno de 720 × 720 se centra a 720 × 540 para mantener las proporciones.
- El preparador comprime 135 texturas grandes a ASTC 6×6 y reproduce las pistas largas de música en streaming para reducir el uso de memoria.
- La preparación genera `runtime-assets.apk` después de verificar las bibliotecas de Unity y los metadatos.

## Partidas y actualizaciones

Respalda las carpetas `home`, `userdata` y `saves` que tengas dentro de `pvzfusion/`. Conserva también los datos preparados. Cierra el juego antes de sustituir el lanzador y la carpeta del port.

## Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| El juego no aparece en Ports | Comprueba que `PvZ Fusion.sh` esté directamente en `ports/`, junto a `pvzfusion/`. |
| El instalador rechaza el archivo | Comprueba la edición y compara la huella del APK con la tabla de abajo. |
| El APK desapareció de gamedata | Si la preparación terminó, abre el port para usar los datos instalados. |
| El cursor se mueve demasiado rápido | Usa L1 para colocar la planta con precisión. Comprueba si el botón inferior de tu consola es A o B. |

<details>
<summary><strong>Verificar los archivos con SHA-256</strong></summary>

En PowerShell, abre la carpeta del archivo y ejecuta `Get-FileHash -Algorithm SHA256 -LiteralPath "nombre-del-archivo"`. En Linux usa `sha256sum "nombre-del-archivo"`. Compara cada resultado con su propia huella.

| Archivo | SHA-256 |
|---|---|
| ZIP del port | `aed7c3c1a5933f67c4ee4712d6b6363b9e3a3bc673612ea31310cb0b9694e81a` |
| APK de referencia | `05598a6235065b664db37432c269109bcefe5913f161d9121a43cc8f3073e86c` |

Identificador Android de la edición compatible · `com.LanPiaoPiao.PlantsVsZombiesES`

</details>

[Informar de un problema](https://github.com/Riosporteador124/pvz-fusion-r36s/issues) · Indica el modelo, el sistema, la versión y el paso que falla. Evita adjuntar el APK o tus partidas personales.

## Créditos y licencias

Port para portátiles Linux por **Dani**. Captura de PvZ Fusion difundida por Pikiran Rakyat. Los autores del fangame y los titulares de las marcas y los recursos conservan sus derechos. Los componentes de terceros mantienen sus propias licencias.
