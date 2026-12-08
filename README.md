# Juego co-op de terror (Roblox)

De 1 a 4 jugadores (pensado para 2) recorren un laberinto oscuro para encontrar 8 notas mientras un monstruo los caza. Con todas las notas se abre la salida y basta con que escape uno. Proyecto privado para jugar en familia.

Documento de diseño: [Diseño base: juego co-op de terror](https://claude.ai/artifact/NTs9aTBGRS3TyD3zZEaWu7)

## Estado actual

El juego ya está construido hasta el paso 4 en Roblox Studio (lugar `JuegoTerror.rbxl`), editado directamente en Studio con Claude a través del MCP de Studio. Ahora mismo **la fuente de verdad es el lugar de Studio**, y `src/` guarda copias de los scripts.

Hasta que los nombres de `src/` coincidan con la tabla de abajo, **no ejecutes `rojo serve` sobre ese lugar**: Rojo podría crear scripts duplicados o sustituir los que ya funcionan. Antes de usar Rojo, haz una copia del `.rbxl`.

## Cómo está organizado

El código vive en este repositorio y se sincroniza con Roblox Studio mediante [Rojo](https://rojo.space). Lo que se construye visualmente (laberinto, modelos, interfaz) se hace en Studio y se guarda en el lugar publicado en Roblox.

| Carpeta del repo | Aparece en Studio como | Qué va ahí |
|---|---|---|
| `src/server/` | `ServerScriptService` | `Main` (Script) y la carpeta `Servicios` con `NotasService`, `JugadoresService`, `MonstruoService` |
| `src/client/` | `StarterPlayer > StarterPlayerScripts` | `ClienteMain` (LocalScript: teclas F y Shift, HUD) |
| `src/shared/` | `ReplicatedStorage` | `Config` (ModuleScript con todos los números del diseño) |
| `default.project.json` | `ReplicatedStorage > Remotes` | Los RemoteEvent `AlternarLinterna`, `Correr` y `Aviso` |

Se quedan en Studio (Rojo no los toca): `Workspace` (Laberinto, PuntosNotas, PuntosRuta, Salida, Lobby), `ServerStorage` (Monstruo, PlantillaNota, PlantillaPila) y `StarterGui > HUD`.

### Nombres de archivo y tipo de script

Rojo decide el tipo de script por la extensión:

- `Main.server.luau` → **Script** (servidor)
- `ClienteMain.client.luau` → **LocalScript** (cliente)
- `NotasService.luau` → **ModuleScript**
- Una carpeta normal → **Folder**

## Preparar tu PC (una sola vez)

1. Instala [Git](https://git-scm.com/download/win). Si tu carpeta del juego ya existe con archivos (es el caso de `D:\Roblox_Game_Terror`), conéctala al repo sin perder nada:
   ```
   cd D:\Roblox_Game_Terror
   git init -b develop
   git remote add origin https://github.com/Alebald234/roblox-horror-game.git
   git fetch origin
   git reset origin/develop
   git branch -u origin/develop
   ```
   `git reset` (sin `--hard`) solo mueve Git a la versión del repo: tus archivos no se tocan y aparecen como cambios pendientes. En un PC nuevo basta con `git clone https://github.com/Alebald234/roblox-horror-game.git`.
2. Instala [Rokit](https://github.com/rojo-rbx/rokit) (gestor de herramientas de Roblox). Después, dentro de la carpeta del repo:
   ```
   rokit install
   ```
   Esto instala la versión de Rojo fijada en `rokit.toml`.
3. Instala el plugin de Rojo en Studio:
   ```
   rojo plugin install
   ```
4. (Recomendado) En VS Code instala las extensiones que sugiere el repo: **Rojo** y **Luau Language Server**.

## Trabajar cada día

1. Abre tu lugar en Roblox Studio.
2. En la carpeta del repo ejecuta:
   ```
   rojo serve
   ```
3. En Studio, pestaña **Plugins → Rojo → Connect**. Desde ese momento, cada archivo que guardes en `src/` aparece al instante en Studio.
4. Prueba con **Test → Clients and Servers** y 2 jugadores para simular la partida con tu hermano.
5. Cuando algo funcione, haz commit y push a tu rama.

Importante: edita los scripts **en los archivos del repo**, no dentro de Studio. Si cambias un script en Studio, Rojo lo sobrescribe en la siguiente sincronización. Lo que construyas en Workspace, ServerStorage o StarterGui guárdalo publicando el lugar en Roblox (**File → Publish to Roblox**).

### Con Claude editando Studio

El flujo previsto es una sesión de Claude Code en tu PC trabajando en esta misma carpeta (el clon del repo, p. ej. `D:\Roblox_Game_Terror`), con el servidor MCP oficial de Roblox Studio conectado:

- El **código** lo escribe Claude en los archivos de `src/` y Rojo lo lleva a Studio.
- Las **piezas de Studio** (paredes, Parts de PuntosNotas, modelos) las puede crear Claude a través del MCP de Studio.
- Así todo el código queda versionado en Git y lo puedes revisar antes de fusionarlo.

## Ramas

| Rama | Para qué |
|---|---|
| `main` | Versión estable: lo que se puede jugar. Solo recibe fusiones desde `develop`. |
| `develop` | Integración: aquí se juntan los pasos terminados antes de pasar a `main`. |
| `feature/prototipo` | Paso 2: laberinto a mano, notas, salida, Lobby → Partida → Fin, linterna y correr. |
| `feature/monstruo` | Paso 3: MonstruoService, derribo y revivir, sonidos. |
| `feature/pulido` | Paso 4: laberinto aleatorio, ambiente, dificultad, publicación privada. |

Flujo: trabaja en la rama del paso, abre un Pull Request hacia `develop`, y cuando una versión esté lista para jugar, fusiona `develop` en `main`. Antes de empezar un paso, actualiza su rama desde `develop`:

```
git checkout feature/monstruo
git merge develop
```
