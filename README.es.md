[English](README.md) | **Español**

# FrostXL

**FrostXL** (anteriormente *Skyrim in Unity*) es un proyecto independiente que busca reimplementar por completo *The Elder Scrolls V: Skyrim Special Edition* en Unity, incorporando una **escala exterior ×1,5** e **interiores integrados sin pantallas de carga**.

El proyecto está en desarrollo activo. La versión actual es una build temprana jugable que cubre **Riverwood y sus alrededores** junto con los sistemas principales ya implementados, avanzando progresivamente hacia el juego completo.

- 🎥 **Avances y gameplay:** [YouTube (@FrostXLProject)](https://www.youtube.com/@FrostXLProject)
- 📦 **Descargas:** [GitHub Releases](../../releases)
- ☕ **Apoyar el desarrollo:** [Ko-fi (frostxlproject)](https://ko-fi.com/frostxlproject)

> [!IMPORTANT]
> **Este repositorio aloja únicamente los binarios de lanzamiento (GitHub Releases) y el seguimiento de errores.** El código fuente no es público.

> [!NOTE]
> **Aviso legal y requisito de propiedad:** FrostXL es un proyecto independiente gratuito y **no incluye ni redistribuye** modelos, texturas, audio, textos ni ningún archivo original de *Skyrim*. Requiere una copia local legítima y actualizada de **Skyrim Special Edition** (PC). Los archivos originales se leen exclusivamente en modo lectura para generar los datos locales en tu equipo. No está afiliado ni respaldado por Bethesda Game Studios ni ZeniMax Media.

---

## Alcance de la versión actual

Aunque el objetivo del proyecto es trasladar el juego completo, la versión actual incluye:

- **Zona jugable (Riverwood y alrededores):** 156 celdas de detalle reconstruidas automáticamente desde la instalación original, rodeadas por el terreno, árboles, agua y objetos lejanos de Tamriel.
- **Escala exterior ×1,5:** paisaje, caminos, ríos y relieve montañoso ampliados manteniendo la proporción arquitectónica 1× en edificios y asentamientos.
- **Interiores sin pantalla de carga (*seamless*):** las seis casas/locales de Riverwood (posada Sleeping Giant, Riverwood Trader y las casas de Alvor, Gerdur, Faendal y Sven/Hilde), el sótano de la cabaña de Anise y la mina de Embershard integrados directamente en el exterior.
- **Habitantes y fauna:** los 14 habitantes de Riverwood con horarios diarios, interacciones con muebles, diálogos, voces con sincronización labial y apertura de puertas, además de fauna ambiental y lobos hostiles.
- **Combate, sigilo y exploración:** cámara en primera y tercera persona, combate cuerpo a cuerpo (una mano, escudo, mandobles y hachas/martillos a dos manos), arco y ballesta, sigilo, habilidades y perks, inventario, espera de horas, guardado/carga, ciclo día/noche y clima dinámico.
- **Interfaz original y 9 idiomas:** menús reconstruidos desde los archivos originales (título, diario, mapa, inventario, habilidades, espera, HUD y pantallas de carga). Launcher y textos en los 9 idiomas oficiales (inglés, español, francés, alemán, italiano, polaco, ruso, japonés y chino) y selector independiente de voces (8 idiomas con audio).
- **Teclado/ratón y mando (XInput):** cambio automático con indicaciones dinámicas en pantalla.

---

## Requisitos

- **Sistema operativo:** Windows 10 / 11 (64 bits).
- **Juego base requerido:** instalación local actualizada de **Skyrim Special Edition** (incluyendo sus 3 expansiones oficiales y los 4 contenidos gratuitos de Creation Club incluidos en la actualización oficial).
  - *No soporta mods ni instalaciones con archivos oficiales modificados.*
- **Espacio en disco:** espacio libre adicional en la carpeta de FrostXL para los datos preparados que genera el importador local (`PreparedDemo/`).

---

## Seguridad y privacidad

- **100 % offline:** FrostXL no se conecta a internet, no recopila telemetría ni pide cuentas (puedes ejecutarlo sin conexión o bloqueado en el firewall de Windows sin que afecte nada).
- **Portable y sin permisos de administrador:** solo lee tu instalación de Skyrim en modo lectura y únicamente escribe dentro de su propia carpeta (`PreparedDemo/`, `Saves/`, `UserData/`).
- **Windows SmartScreen:** al no estar firmado con un certificado comercial, Windows SmartScreen mostrará una advertencia de *"Editor desconocido"* al ejecutarlo por primera vez. En las notas de cada Release encontrarás el enlace al análisis de VirusTotal.

---

## Instalación y primer inicio

1. Descarga el archivo `.zip` desde **[Releases](../../releases)**.
2. Extráelo en una carpeta con permisos de escritura (por ejemplo `C:\Juegos\FrostXL`; evita `C:\Program Files`).
3. Ejecuta **`FrostXL.exe`** *(o `SkyrimUnity.exe` si conservaste el nombre original del ejecutable)*.
   - *Si aparece Windows SmartScreen, pulsa **Más información → Ejecutar de todas formas**.*
4. En el **launcher**:
   - Selecciona la carpeta de instalación de *Skyrim Special Edition* (las bibliotecas de Steam se detectan automáticamente).
   - Elige el idioma de **Texto** y **Voces**, y ajusta resolución u opciones en la pestaña **Gráficos** si lo deseas.
   - Pulsa **Importar pendientes**. La primera importación convierte el contenido del juego y el mundo lejano (LOD); el LOD tarda varios minutos, pero solo se genera una vez y se reutiliza en las siguientes sesiones.
5. Cuando todas las categorías aparezcan al día, pulsa **Jugar**.

---

## Controles básicos

| Acción | Teclado y ratón | Mando (XInput) |
| --- | --- | --- |
| Moverse / Mirar | `WASD` / Ratón | Stick izq. / Stick der. |
| Caminar / Correr | `Shift izq.` (mantener) / `Bloq Mayús` | Inclinación del stick izq. |
| Sprint | `Alt izq.` | `LB` |
| Saltar | `Espacio` | `Y` |
| Sigilo | `Ctrl izq.` | `L3` |
| Interactuar | `E` | `A` |
| Desenvainar / Envainar | `R` | `X` |
| Atacar / Bloquear (o golpear bloqueando) | Clic izq. / Clic der. | `RT` / `LT` |
| Cambiar cámara (1.ª / 3.ª persona) | `F` | `R3` |
| Menú Tween / Inventario / Mapa | `Tab` / `I` / `M` | `B` (Menú Tween) |
| Diario / Pausa | `Esc` o `J` | `Start` |
| Esperar horas | `T` | `View` / `Back` |
| Guardado rápido / Carga rápida | `F5` / `F9` | — |
| Panel de rendimiento | `F3` | — |

---

## Reportar errores

Si encuentras un fallo, abre un **[Issue](../../issues)** indicando:

- Versión de FrostXL descargada.
- GPU, CPU y resolución.
- Pasos para reproducirlo (y, si corresponde, captura de pantalla y el archivo `SkyrimUnityLauncher.import.log` o el log del juego).

---

## Apoyar el proyecto

FrostXL es completamente gratuito. Si te gusta el proyecto y quieres apoyar de forma opcional su desarrollo continuo, puedes hacerlo en **[Ko-fi](https://ko-fi.com/frostxlproject)**.
