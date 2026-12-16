<p align="center"><img src="docs/cover.png" alt="Moonlight-Switch Gyro" width="100%"></p>

# Moonlight-Switch Gyro

Fork de [Moonlight-Switch](https://github.com/XITRIX/Moonlight-Switch) que envía al PC el giroscopio y el acelerómetro de **cada mando** conectado a la Nintendo Switch, incluido un Joy-Con suelto en horizontal, para jugar en streaming a juegos con control por movimiento con varios jugadores.

[![Licencia](https://img.shields.io/badge/licencia-GPL--3.0-blue)](LICENSE)
[![Lenguaje](https://img.shields.io/badge/C%2B%2B-17-informational)](#tecnologías)
[![Plataforma](https://img.shields.io/badge/plataforma-Nintendo%20Switch-red)](#puesta-en-marcha)
[![Estado](https://img.shields.io/badge/estado-funcional-brightgreen)](#estado-y-siguientes-pasos)

> **Créditos.** Moonlight-Switch es obra de [XITRIX](https://github.com/XITRIX) y sus colaboradores, y es un port del
> [Moonlight Game Streaming Project](https://github.com/moonlight-stream). La interfaz usa
> [borealis](https://github.com/XITRIX/borealis) (fork de XITRIX del proyecto de natinusala/xfangfang).
> Todo el mérito de la aplicación es suyo; este fork solo añade el cambio descrito abajo.
> Licencia GPL-3.0, la misma que el original. El README original está en [README.upstream.md](README.upstream.md).

## Qué hace

Moonlight-Switch original solo leía el sensor de movimiento del **jugador 1** (modo portátil, mando Pro o los dos
Joy-Con juntos) y lo mandaba siempre como mando 0. Con este fork:

- **Giroscopio por jugador:** cada mando conectado manda su propio movimiento al host, con el mismo índice que sus
  botones (modo portátil primero, luego jugadores 1..N). Dos personas con un Joy-Con cada una pueden apuntar o
  conducir con el movimiento a la vez.
- **Joy-Con suelto en horizontal:** un Joy-Con izquierdo o derecho usado solo (estilo `NpadJoyLeft`/`NpadJoyRight`)
  también envía movimiento, girado 90 grados para que el PC vea un mando normal sujeto en horizontal (la misma
  convención que SDL).
- **Sensores bajo demanda:** los sensores de seis ejes se arrancan cuando aparece un mando o cambia de estilo, y se
  paran cuando se desconecta, en lugar de abrir 4 handles fijos del jugador 1 al arrancar.
- **Unidades correctas:** la aceleración se convierte de G a m/s², que es lo que espera `LiSendControllerMotionEvent`
  de moonlight-common-c (y SDL en el lado del PC).

## Capturas

No hay capturas propias: el cambio no altera la interfaz, solo los datos de movimiento que viajan al PC. Las capturas
de la aplicación están en el [README original](README.upstream.md#screenshots).

Lo que sí se comprobó en real (Switch con CFW, PC con Windows 11 y Sunshine, dos Joy-Con sueltos, uno por jugador):
el registro del juego en el PC mostró `motion sensors on for player 1` y `motion sensors on for player 2`, y el giro
de cada Joy-Con movía a su jugador.

## Arquitectura

```mermaid
flowchart LR
    subgraph Switch
        HID["HID de libnx<br/>(seis ejes por mando)"] --> B["borealis<br/>SwitchInputManager"]
        B -- "SensorEvent{indice, ACCEL/GYRO}" --> M["Moonlight-Switch<br/>MoonlightInputManager"]
        M -- "LiSendControllerMotionEvent" --> C["moonlight-common-c"]
    end
    C -- "red (protocolo GameStream)" --> S["Sunshine en el PC"]
    S --> V["Mando virtual con<br/>giroscopio por jugador"]
```

El cambio vive entero en **borealis** (`library/lib/platforms/switch/switch_input.cpp` y su cabecera), la capa que
traduce la entrada de libnx a eventos genéricos. Moonlight-Switch ya reenviaba cualquier `SensorEvent` con su
`controllerIndex`, así que en la aplicación solo cambia el submódulo:

| Pieza | Repositorio | Rama |
|---|---|---|
| Aplicación (este repo) | [pau-olive/moonlight-switch-gyro](https://github.com/pau-olive/moonlight-switch-gyro) | `gyro-por-jugador` (por defecto) |
| Submódulo borealis con el cambio | [pau-olive/borealis](https://github.com/pau-olive/borealis/tree/gyro-por-jugador) | `gyro-por-jugador` |
| Original | [XITRIX/Moonlight-Switch](https://github.com/XITRIX/Moonlight-Switch) | `master` |

El diff completo frente al original está en [docs/gyro-por-jugador.patch](docs/gyro-por-jugador.patch)
(2 ficheros, ~130 líneas). Se puede ver también comparando ramas:
[XITRIX/borealis@moonlight_wiliwili...pau-olive/borealis@gyro-por-jugador](https://github.com/XITRIX/borealis/compare/moonlight_wiliwili...pau-olive:borealis:gyro-por-jugador).

## Tecnologías

- C++17, CMake
- [libnx](https://github.com/switchbrew/libnx) (HID: `hidGetSixAxisSensorHandles`, `hidStartSixAxisSensor`, `hidGetSixAxisSensorStates`)
- [borealis](https://github.com/XITRIX/borealis) (UI y capa de entrada)
- [moonlight-common-c](https://github.com/moonlight-stream/moonlight-common-c) (protocolo de streaming)
- devkitPro / devkitA64 (toolchain de Switch), Docker para compilar sin instalar nada

## Puesta en marcha

### Requisitos

- Una Nintendo Switch capaz de ejecutar homebrew (hbmenu).
- Un PC con [Sunshine](https://github.com/LizardByte/Sunshine) (u otro host GameStream con soporte de movimiento).
- Para compilar: Docker (o devkitPro instalado a mano).

### Compilar con Docker

```bash
git clone --recursive https://github.com/pau-olive/moonlight-switch-gyro.git
cd moonlight-switch-gyro
docker run --rm -v "$PWD":/src -w /src devkitpro/devkita64:latest bash -c '
  rm -rf resources/font                      # igual que la CI original: usa la fuente del sistema
  dkp-pacman --noconfirm -R switch-enet || true
  cmake -B build/switch -DCMAKE_BUILD_TYPE=Release -DPLATFORM_SWITCH=ON -DUSE_DEKO3D=ON
  make -C build/switch Moonlight.nro -j$(nproc)'
```

El resultado es `build/switch/Moonlight.nro`. Si ya tenías el repo clonado sin `--recursive`:
`git submodule update --init --recursive`.

### Instalar

1. Copia `Moonlight.nro` a `sdcard:/switch/Moonlight-Switch/Moonlight-Switch.nro`.
2. Abre hbmenu en modo *title redirection* (con RAM completa) y lanza Moonlight.

No hay configuración extra: el movimiento se manda siempre que el mando tenga sensores.

## Uso

1. Empareja la Switch con Sunshine como en el Moonlight normal.
2. Conecta los mandos: modo portátil, mando Pro, dos Joy-Con juntos o Joy-Con sueltos (uno por jugador).
3. Abre un juego que use giroscopio. Cada mando aparece en el PC como un mando virtual con su propio movimiento.

Para comprobarlo en el PC, el registro de Sunshine o de SDL (por ejemplo `testcontroller` de SDL3) muestra los
eventos de sensor por mando.

## Estructura del repositorio

```
app/                      Código de la aplicación (sin cambios respecto al original)
extern/borealis/          Submódulo -> pau-olive/borealis@gyro-por-jugador (aquí está el cambio)
extern/moonlight-common-c Submódulo del original
docs/gyro-por-jugador.patch  Diff del cambio frente a XITRIX/borealis
docs/cover.png            Portada
README.upstream.md        README original de XITRIX
LICENSE                   GPL-3.0 (original)
```

## Decisiones técnicas

- **Cambiar borealis y no la aplicación.** La aplicación ya mandaba `event.controllerIndex` a moonlight-common-c; el
  límite estaba en borealis, que solo leía el jugador 1 y lo etiquetaba como 0. Arreglarlo en la capa de entrada deja
  la aplicación intacta y hace el cambio reutilizable por cualquier otra app basada en borealis.
- **Mismo índice para botones y movimiento.** El índice se calcula igual que en `getControllersConnectedCount()` y
  `updateControllerState()` (portátil primero, luego jugadores). Si no coincidiera, el PC asignaría el giro de un
  jugador al mando de otro.
- **Handles perezosos por estilo.** Los handles de seis ejes dependen del estilo del mando (Pro, JoyDual, Joy-Con
  izquierdo/derecho). Una primera versión abría todos los estilos para los 8 jugadores al arrancar (40 handles); la
  versión final guarda un `MotionSource` por jugador y solo crea, arranca y para los handles del estilo actual cuando
  cambia. Menos llamadas a HID y sin sensores encendidos para mandos que no existen.
- **Rotación del Joy-Con en horizontal.** Un Joy-Con suelto está girado 90 grados sobre el eje que sale de su cara.
  Se rotan aceleración y giro (izquierdo y derecho en sentidos opuestos) para que el host vea un mando nivelado, la
  convención de SDL. Se probaron builds con y sin rotación antes de quedarse con esta.
- **G a m/s².** HID da la aceleración en G y moonlight-common-c documenta m/s² (con gravedad incluida). Sin el factor
  9,80665 el host recibía una gravedad 10 veces menor, lo que confunde a los juegos que usan el acelerómetro para
  estabilizar el giro.

## Estado y siguientes pasos

- Funcional y probado en una Switch real con dos Joy-Con sueltos contra Sunshine en Windows.
- Compilación comprobada desde cero en GitHub Actions: el workflow `Switch` lanzado a mano sobre la rama
  `gyro-por-jugador` (con el submódulo borealis de este fork) termina en verde para Switch 1 y Switch 2
  ([ejecución del 16/12/2026](https://github.com/pau-olive/moonlight-switch-gyro/actions/runs/49882925342)). Los
  workflows heredados solo saltan solos en `master`; para repetirlo: `gh workflow run switch.yml --ref gyro-por-jugador`.
- Solo cubre la Switch 1 (backend `platforms/switch` de borealis). El backend de Switch 2 no se ha tocado.
- Siguiente paso natural: proponer el cambio al original (pull request a XITRIX/borealis) y sincronizar el fork con
  `master` cuando haya versiones nuevas.

## Licencia

GPL-3.0, heredada de [Moonlight-Switch](https://github.com/XITRIX/Moonlight-Switch). Ver [LICENSE](LICENSE). Los
cambios de este fork se publican bajo la misma licencia. El submódulo [borealis](https://github.com/pau-olive/borealis)
conserva su licencia original, Apache 2.0, con sus avisos de copyright y los ficheros modificados marcados.

## Autor

Cambio de giroscopio por jugador: Pau Olivé - https://pau-olive.github.io - https://github.com/pau-olive

Aplicación original: [XITRIX](https://github.com/XITRIX) y colaboradores de Moonlight-Switch.
