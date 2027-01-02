<div align="center">
  <img src="https://gnao20.github.io/CheatSweep-frontend/assets/icon.svg" alt="CheatSweep: anticheat y escáner de cheats multi-juego" width="96">
  <p><b>Escáner anti-cheat multi-juego</b> (CS 1.6, CS2, GTA V/FiveM, Minecraft, Roblox y más) · informe en la PC, plugin de servidor, panel web y app Android.</p>
</div>

**CheatSweep** es un **escáner anti-cheat (anti trampas) multi-juego** que revisa la **PC del jugador** en busca de software de trampa y devuelve un informe con un puntaje y cada hallazgo explicado. **[SentinelBan](https://sentinelban.duckdns.org/)** es el **anticheat para servidores de Counter-Strike 1.6 / CS2**: agente en el servidor, panel web y app Android.

Todo lo relacionado con el **escáner multi-juego** y el anticheat de servidores: el escáner de la PC (**CS 1.6, CS:S, CS:GO, CS2, GTA V y FiveM, Minecraft, Roblox** y cualquier juego), el plugin para servidores, la app de Android y las páginas web.

> Este repositorio es la **página de presentación y descargas**. El código del proyecto es privado.

## Descargar

| Programa | Para qué sirve | Enlace |
|---|---|---|
| **CheatSweep (PC)** | Escanea tu computadora y te devuelve un informe con puntaje y cada hallazgo explicado. | [**Descargar el instalador (.exe)**](https://github.com/GNAO20/CheatSweep-frontend/releases/latest/download/CheatSweep-Setup.exe) |
| **App Android (SentinelBan)** | Llevás tu comunidad en el celular: bans, avisos, estadísticas y más. | [Ver descargas](https://sentinelban.duckdns.org/descargar) |
| **Plugin de servidor** | Anti-cheat para CS 1.6 (AMX Mod X) y CS2 (CounterStrikeSharp), con escaneo automático. | [Ver descargas](https://sentinelban.duckdns.org/descargar) |

> El instalador de la PC todavía **no está firmado digitalmente**, así que Windows SmartScreen o el antivirus pueden avisar la primera vez. Es normal.

## Qué detecta CheatSweep

CheatSweep corre **en la PC** del jugador y **no modifica ni borra archivos**: solo revisa y entrega un informe. Es **multi-juego**: reconoce el juego por el **proceso y su carpeta**. Busca:

- **Procesos** sospechosos en ejecución y **DLLs** cargadas dentro del juego.
- **Archivos** por nombre, hash y contenido.
- **Firmas por juego**: mod menus de **GTA V / FiveM** (Stand, Lynx, Dawn…), ejecutores de exploits de **Roblox**, cheats de **shooters** (CoD, Apex, PUBG, Rust), mods de **Minecraft** y cheats de **CS**.
- **Trucos de hardware** (KMBox, Makcu, Ferrum, Cronus) y **drivers vulnerables**.
- **Rastros del sistema**: Prefetch y registro.
- **Cualquier juego** que corra desde una carpeta de juegos.

Para cualquier juego podés crear una **línea base** con el juego recién instalado y detectar cualquier `.dll` o `.exe` nuevo o modificado — así salen también los cheats que todavía no conocemos.

Corre en **Windows** (y en Linux/macOS con menos funciones).

## Cómo se usa (3 pasos)

1. **Escaneá** la PC con CheatSweep y mirá el informe con puntaje y hallazgos.
2. **Instalá** el plugin en tu servidor de CS 1.6 (AMX Mod X) o CS2 (CounterStrikeSharp).
3. **Sumá SentinelBan** para el escaneo automático, los bans y los avisos en el celular.

## Escaneo dentro del servidor (con plugin AMXX)

CheatSweep.exe no es solo un escáner de escritorio: se integra con tu servidor de **CS 1.6** a través del **plugin de AMX Mod X** para escanear **en plena partida**.

- **El jugador** puede escanearse por su cuenta cuando quiera.
- **El admin** le pide el escaneo al jugador en medio del partido y es **obligatorio** para seguir jugando.

Para que funcione, el jugador **debe tener CheatSweep instalado** y **el juego abierto**: el escaneo corre **de forma local** en su PC. Cuando termina, **el informe se sube solo a la web**, así el admin lo ve al instante.

> **Importante:** el escaneo dentro del servidor **solo funciona con SentinelBan** y **requiere un plan mensual**. El escaneo manual de la PC sigue siendo gratis.

## Análisis de demos (DemoScan) — gratis

Con **DemoScan** podés analizar una **demo (`.dem`) de CS 1.6** y ver, jugador por jugador, posibles indicios de trampa. Es **gratis y sin plan**, y **corre en tu PC**: la demo **nunca se sube**.

- Lee demos **POV** (la del propio jugador) y **HLTV** (la del servidor).
- Busca indicios de **aimbot** (snap, flick, suavizado, tiempo de reacción), **wallhack/visión** (prefire sin ver, seguimiento a través de paredes), **movimiento asistido o scripts** (bhop, autostrafe, longjump, giros fijos) y **exploits** (salir del mapa, teletransporte, volar).
- Genera un informe **HTML y PDF** con una **ficha por jugador**, los hallazgos ordenados por severidad y la **evidencia** de cada uno (el momento del demo y qué se midió).
- **Solo lee y reporta**: no modifica ni borra archivos.

> **Todo hallazgo es una sospecha estadística, no una prueba.** Una demo es la grabación del *stream de red* (posiciones y ángulos), así que el informe dice "patrón compatible con…", nunca "usa X", y puede tener falsos positivos y falsos negativos.

En el **modo servidor** (con SentinelBan), el agente graba cada mapa por **HLTV** y DemoScan lo analiza al terminar; a la nube sube **solo el resumen** del informe (la demo queda local).

## Novedades: lo que el escáner aporta a SentinelBan

El escáner **CheatSweep** no solo entrega un informe: alimenta a **SentinelBan** con todo lo que ve en la PC del jugador. Estas son las novedades que ya implementamos gracias al escáner y a su **catálogo de firmas**.

### Firmas en dos puertas (catálogo 50/50)

Las firmas se reparten según **quién las puede medir**:

- **Puerta 1 — agente (en el servidor):** firmas **conductuales** (bhop, strafe, aim, pared, scripts, exploits). El agente las mide **en plena partida**.
- **Puerta 2 — escáner CheatSweep (en la PC):** firmas de **artefacto** (hash de archivo, módulo inyectado, ventana/overlay). El escáner las detecta **en el equipo**.

Con las dos puertas el catálogo queda cubierto (**35 firmas conductuales + 15 de artefacto**). El panel muestra qué **puerta** mide cada firma.

### Firmas que se calibran con el uso real (con aprobación humana)

Dos firmas conductuales dependen de la población de tu servidor y se **calibran solas**, pero **nunca sin que vos lo apruebes**:

- `bhop-mwheel` (salto atado a la rueda del mouse).
- `aim-smoothness-unhuman` (giro demasiado parejo).

El agente acumula **histogramas** (solo **conteos** por bucket, **sin** SteamID ni IP). La nube los suma por comunidad, el panel **propone un umbral** y el owner lo **aprueba**; el agente lo aplica **en vivo**.

### Baneo por hardware (Hardware ID del escáner)

El escáner publica un **Hardware ID** —una huella **opaca del equipo**— en el `userinfo` del jugador (`setinfo _sb_hwid`). Con esa señal, el **ban por hardware** alcanza al **equipo** aunque el tramposo cambie de cuenta, IP, nick e incluso Tracking ID. Se dispara desde el panel con el botón **Banear por hardware**.

### Identidad anti-evasión ampliada

Además del SteamID, la IP y el nick, SentinelBan suma el **Tracking ID** (persistente en el cliente) y el **Hardware ID** del escáner como **cuarta y quinta señal**. Cualquier señal que coincida vuelve a enganchar al jugador con su **huella** conocida: cambiar un dato ya no evade el ban.

### Perfiles de firmas por servidor

Cada firma tiene una **acción** configurable por servidor (su **perfil**): **registrar (log)**, **expulsar (kick)** o **banear (ban)**. Así podés tener un servidor más permisivo y otro más estricto usando la misma base de firmas.

### Federación de firmas entre comunidades (opt-in)

Las comunidades pueden **compartir e importar firmas** entre ellas, siempre que ambas lo acepten. Una firma nueva que descubre una comunidad sirve para todas.

## SentinelBan: anticheat para tu servidor

Sistema anti-cheat y de administración para comunidades de Counter-Strike: **agente en el servidor**, **panel web** y **app Android**. Incluye baneos (temporales y permanentes), avisos de evasión y de servidor caído, resumen semanal, estadísticas y notificaciones con acciones directas (banear o expulsar).

## Preguntas frecuentes

**¿Cómo sé si alguien usa cheats en CS 1.6?**
Escaneá su PC con CheatSweep: te devuelve un puntaje y cada hallazgo explicado. Con SentinelBan, el escaneo se puede disparar automáticamente desde el servidor.

**¿Se puede escanear a un jugador en plena partida?**
Sí. Con **SentinelBan** (y un plan mensual), el admin pide el escaneo desde el servidor y el jugador —que debe tener **CheatSweep instalado** y el juego abierto— lo corre al instante; el informe se sube solo a la web.

**¿CheatSweep es gratis?**
La descarga y el escaneo manual de la PC son gratis. El **análisis de demos (DemoScan)** también es **gratis y sin plan**. El **escaneo dentro del servidor** (con el plugin y SentinelBan) **requiere un plan mensual**.

**¿Sirve para otros juegos?**
Sí. El escáner es **multi-juego**: cubre **CS 1.6, CS:S, CS:GO, CS2, GTA V (y FiveM), Minecraft, Roblox** y **cualquier juego** por su carpeta.

**¿Cambia o borra archivos?**
No. CheatSweep solo revisa y genera un informe.

## Webs oficiales
- **CheatSweep — Centro de reportes:** [gnao20.github.io/CheatSweep-frontend](https://gnao20.github.io/CheatSweep-frontend/)
- **SentinelBan — web y panel:** [sentinelban.duckdns.org](https://sentinelban.duckdns.org/)
- **Descargas (app y plugin):** [sentinelban.duckdns.org/descargar](https://sentinelban.duckdns.org/descargar)

## Aviso legal y derechos de autor
© 2026-2035 **Akanetendo**. Todos los derechos reservados.

Este proyecto **NO es software libre ni de código abierto**. Es una **idea y un desarrollo propios de su autor**.

Queda **completamente prohibido** vender, alquilar, sublicenciar o redistribuir este software o sus webs, total o parcialmente, ni hacerlo pasar por propio; darle **mal uso** (acosar, difamar o perjudicar a terceros, o publicar resultados falsos o manipulados); o usarlo con fines comerciales sin autorización previa y por escrito del autor.

Los textos, la identidad visual, los nombres **"CheatSweep"** y **"SentinelBan"** y la idea quedan reservados a su autor desde su primera publicación (2026).

Leé la licencia completa en el archivo [LICENSE](LICENSE) del repositorio.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "SentinelBan",
  "alternateName": "CheatSweep",
  "applicationCategory": "SecurityApplication",
  "operatingSystem": "Windows, Android",
  "description": "CheatSweep: escáner anti-cheat multi-juego (CS 1.6, CS:S, CS:GO, CS2, GTA V y FiveM, Minecraft, Roblox y más). SentinelBan: anticheat de servidores con agente, panel web y app Android.",
  "url": "https://sentinelban.duckdns.org/",
  "downloadUrl": "https://sentinelban.duckdns.org/descargar",
  "sameAs": [
    "https://gnao20.github.io/CheatSweep-frontend/"
  ],
  "publisher": {
    "@type": "Organization",
    "name": "Akanetendo"
  }
}
</script>
