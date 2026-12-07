# Sofle RGB — keymap de Rorschard (macOS)

Keymap personal para Sofle RGB (QMK, `sofle/rev1`) pensado para macOS y trabajo de código, con Home Row Mods (GACS) y pulgares limpios.

## Estructura

| Ruta | Qué es |
|---|---|
| `keymap.c` | capas, símbolos, encoders, indicadores RGB y paneles OLED |
| `config.h` | ajustes del teclado (split, encoder, RGB Matrix, tapping/HRM) |
| `rules.mk` | módulos de QMK (OLED, encoder, Caps Word, WPM) |
| `firmware/` | `.hex` precompilado, script de flasheo y checksum |
| `macos/` | configuración equivalente para el teclado interno del MacBook (Kanata, Karabiner y LaunchDaemon) |
| `readme.md` | esta guía de uso y réplica |

## Capas

| Capa | Cómo se activa |
|---|---|
| `QWERTY` (base) | — |
| `LOWER` | pulgar izquierdo `LOWER` |
| `RAISE` | pulgar derecho `RAISE` |
| `NUMPAD` | pulgar izquierdo `NUMPAD` o mantener pulgar derecho `Bsp/N` (`LT(_NUMPAD, KC_BSPC)`) |
| `ADJUST` | `LOWER` + `RAISE` (tri-layer) |

Cada tecla `LOWER`/`RAISE` se mantiene; al soltarlas se sale de la capa. `ADJUST` sólo existe mientras ambas están pulsadas.

## QWERTY

```
,-------------------------------------------.                  ,-----------------------------------------.
|   `   |  1  |  2  |  3  |  4  |  5  |                  |  6  |  7  |  8  |  9  |  0  | Bspc |
|-------+-----+-----+-----+-----+-----|                  |-----+-----+-----+-----+-----+------|
|  Tab  |  Q  |  W  |  E  |  R  |  T  |                  |  Y  |  U  |  I  |  O  |  P  |  \   |
|-------+-----+-----+-----+-----+-----|                  |-----+-----+-----+-----+-----+------|
|  Esc  | A/⌘ | S/⌥ | D/⌃ | F/⇧ |  G  |------.    ,------|  H  | J/⇧ | K/⌃ | L/⌥ | ;/⌘ |  '   |
|-------+-----+-----+-----+-----+-----|Click |    | ⌘+F  |-----+-----+-----+-----+-----+------|
| LSFT  |  Z  |  X  |  C  |  V  |  B  |------|    |------|  N  |  M  |  ,  |  .  |  /  | LAlt |
`-------------------------------------/      /    \      \---------------------------------------'
        |CapsWd| Cmd |NUMPD|LOWER| /Space/       \Enter\ |RAISE|Bsp/N| Del |Hyper |
        `-------------------------'              '------''-----------------------'
```

- **Home Row Mods (GACS)** en `A S D F` / `J K L ;`: toque corto escribe la letra; mantener activa `⌘ Command` (`180 ms`), `⌥ Option` (`200 ms`), `⌃ Control` (`200 ms`) o `⇧ Shift` (`120 ms`).
- Protegidos con `CHORDAL_HOLD` (los pulgares quedan exentos con `'*'` para combinar libremente), `PERMISSIVE_HOLD` y `FLOW_TAP_TERM` (`150 ms`) para evitar disparos accidentales al tipear rápido.
- Respaldo directo: `⌘ Cmd` en el pulgar izquierdo, `⌥ Opt` (`KC_LALT`) abajo a la derecha y `Hyper` (`⌘⌥⌃⇧`, `KC_HYPR`) en el pulgar derecho exterior.
- `Bsp/N` (`LT(_NUMPAD, KC_BSPC)`): toque corto = `Backspace`; mantener = capa `NUMPAD`.

## LOWER — navegación estilo Vim y edición (macOS)

| Fila | Izquierda | Derecha |
|---|---|---|
| Números | `1`–`5` (transparentes) | `6`–`0` (transparentes), `Delete` |
| QWERTY | `⌘0`, `⌘←`, `⌘↓`, `⌘↑`, `⌘→` | `⌥←`, `⌘←`, `⌘→`, `⌥→`, `⌘⇧4` |
| Home | `⌥⌫`, `←`, `↓`, `↑`, `→` (`S D F G`) | `←`, `↓`, `↑`, `→` (`H J K L`), `⌥⌦`, `⌘⇧5` |
| Z | `⌘`, `⌥`, `⌃`, `⇧` (planos) | `Home`, `PgDn`, `PgUp`, `End`, `Backspace`, `Delete` |

## RAISE — símbolos

| Fila | Izquierda (acceso rápido) | Derecha (alineación US) |
|---|---|---|
| Números | `~ ! @ # $ %` | `^ & * ( ) _` |
| QWERTY | `` ` [ ] $ & `` | `- _ = + \|` |
| Home | `( ) = + -` | `^ { } ( ) "` |
| Z | `\ \| < > :` | `* [ ] < > ?` |

`Ctrl+X`, `Ctrl+C` y `Ctrl+V` quedan libres: ya no se reasignan. `Tab`, `Esc`, `Shift` y los pulgares pasan transparentes.

## NUMPAD

- `F1`–`F12` en bloque `4×3` alineado a la izquierda (`F10`–`F12` arriba, `F1`–`F3` abajo), junto con modificadores planos `⇧ ⌥ ⌘ ⌃`.
- Bloque numérico `3×3` alineado a la derecha (`7-8-9 / 4-5-6 / 1-2-3`) con `=`, `0` y `.` en la columna del meñique.
- Operadores `+ - * /` en columna vertical en el índice derecho (`6 / Y / H / N`) y `Bspc` arriba a la derecha.

## ADJUST — RGB simétrico, media y boot

- Brillo de pantalla en ambas mitades: `BRID`/`BRIU`.
- RGB simétrico en ambas manos: `UG_SPDU`/`UG_SPDD`, `UG_SATU`/`UG_SATD`, `UG_HUEU`/`UG_HUED`, `UG_VALU`/`UG_VALD`, `UG_TOGG` y `UG_NEXT`.
- Media simétrica abajo (`Vol↑`, `Mute`, `Vol↓`, `Prev`, `Next`) y `Play` / `Stop` en los pulgares centrales.
- Encoders: izquierdo = tono, derecho = brillo.
- Pulsadores de encoder: izquierdo = siguiente efecto, derecho = encender/apagar.
- Los cambios de tono/brillo del encoder se guardan en EEPROM **al soltar Adjust** (una sola escritura, no una por clic).
- `QK_BOOT` y `EE_CLR` en las esquinas exteriores de filas 2 y 3 (en ambas mitades).

## Encoders

Convención: **horario = siguiente / derecha / arriba / subir**.

| Capa | Giro izquierdo | Pulsar izquierdo | Giro derecho | Pulsar derecho |
|---|---|---|---|---|
| QWERTY | `⌘Tab` / `⌘⇧Tab` | clic central | scroll ↑ / ↓ | `⌘F` |
| LOWER | `Ctrl+Tab` / `Ctrl+⇧+Tab` | `⌘W` | `⌥↓` / `⌥↑` (workspaces herdr/tmux) | `⌘T` |
| RAISE | `⌘Z` / `⌘⇧Z` | `?` | zoom `⌘=` / `⌘-` | `⌘S` |
| NUMPAD | volumen ↑ / ↓ | `Mute` | media siguiente / anterior | `Play/Pause` |
| ADJUST | tono ↑ / ↓ | siguiente efecto | brillo ↑ / ↓ | encender/apagar |

La dirección de los encoders se puede invertir con `ENCODER_DIRECTION_FLIP` en `config.h`.

## RGB Matrix e indicadores de capa

- Los ajustes manuales de tono, saturación y brillo en `ADJUST` se guardan en EEPROM **al salir de la capa** (una sola escritura, no una por detent del encoder).
- En capas distintas de `QWERTY` se atenúan los LEDs normales (el efecto sigue visible) y se encienden unos marcadores con el color actual al brillo real. Funciona con color sólido y con animaciones.

## Pantallas OLED

- **Maestro (vertical 32×128)**:

  ```
  RORS
  ----
  LYR
  LOWER

  SCAG        <- modificadores pulsados

  CW ON       <- sólo con Caps Word

  WPM
  42
  ```

- **Esclavo (horizontal 128×32)**: logo Berserk 2 segundos al encender y después:

  ```
      SOFLE RGB
  LAYER LOWER
  FX 12  HUE 123
  [######------] V120
  ```

El panel del esclavo recibe la capa y la configuración RGB por el enlace split, así que refleja lo que hagas en el maestro.

Cada línea se dibuja con ancho fijo y **no se limpia el buffer en cada frame**: el driver de QMK refresca un solo bloque por actualización, y limpiar el buffer cada vez reiniciaba la marca de "sucio" y dejaba los bloques inferiores sin actualizar (las partículas del borde inferior).

## Notas de implementación

- `tap_code16()` no puede enviar keycodes cuánticos como `UG_HUEU`: sólo manda el byte bajo (`0x7823` → `0x23` = `6`, `0x7827` → `0x27` = `0`). Por eso los encoders de Adjust llaman directamente a `rgb_matrix_increase_hue_noeeprom()` / `..._val_noeeprom()`.
- `MS_WHLU`/`MS_WHLD` sí funcionan con `tap_code16()` porque su valor (`0x00D9`) cabe en 8 bits y `register_code()` lo reconoce como mouse key.
- Las etiquetas de capa van en flash (`PSTR`) y se leen con `pgm_read_byte`; mezclar `oled_write_*_P` con cadenas en RAM produce los símbolos extraños que aparecieron al principio.

## Compilar

Con Docker (por ejemplo OrbStack, desde la raíz de este repo, sin instalar `avr-gcc` en macOS):

```bash
orbctl start
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp \
  -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0='*' \
  -v ~/Developer/qmk_firmware:/qmk_firmware \
  -v "$PWD:$PWD" \
  -w /qmk_firmware ghcr.io/qmk/qmk_cli \
  sh -c 'qmk compile -kb sofle/rev1 -km elianSofle -e BUILD_DIR=/tmp/qmk-build -e ALLOW_WARNINGS=yes && mv /qmk_firmware/sofle_rev1_elianSofle.hex /qmk_firmware/keyboards/sofle/keymaps/elianSofle/firmware/sofle_rev1_elianSofle.hex'
```

Si ya tienes `qmk` y `avr-gcc` nativos:

```bash
cd ~/Developer/qmk_firmware
qmk compile -kb sofle/rev1 -km elianSofle -t elf \
  -e BUILD_DIR=/tmp/sofle-build -e ALLOW_WARNINGS=yes
avr-objcopy -O ihex -R .eeprom \
  /tmp/sofle-build/sofle_rev1_elianSofle.elf \
  keyboards/sofle/keymaps/elianSofle/firmware/sofle_rev1_elianSofle.hex
avr-size /tmp/sofle-build/sofle_rev1_elianSofle.elf
```

El keymap vive en `~/Developer/qmk_firmware/keyboards/sofle/keymaps/elianSofle`, que apunta a este repo.

## Flashear

### Con el firmware precompilado (otro equipo, sin QMK)

El repo incluye `firmware/sofle_rev1_elianSofle.hex` y un script que espera el bootloader:

```bash
./firmware/flash.sh
```

Sólo necesitas `avrdude` (`brew install avrdude`). Desconecta el TRRS, conecta una sola mitad, ejecuta el script y pulsa **Reset** cuando aparezca la espera. Repite con la otra mitad.

A mano (reemplaza `/dev/cu.usbmodemXXXX` por el puerto que aparezca):

```bash
avrdude -p atmega32u4 -c avr109 -P /dev/cu.usbmodemXXXX \
  -U flash:w:firmware/sofle_rev1_elianSofle.hex
```

Comprueba la integridad con `cd firmware && shasum -a 256 -c SHA256SUMS`.

### Compilando desde el código

El keymap usa `MASTER_LEFT` (no `EE_HANDS`): la mitad izquierda conectada por USB es siempre la maestra y **no hace falta escribir el EEPROM de handedness**. Por eso se flashea con el objetivo `avrdude` normal, que **no toca la configuración guardada** (color, brillo, modo RGB):

```bash
cd ~/Developer/qmk_firmware
qmk flash -kb sofle/rev1 -km elianSofle -bl avrdude -e ALLOW_WARNINGS=yes
```

Desconecta el cable TRRS y flashea **una mitad cada vez**. Pulsa Reset cuando aparezca `Waiting for USB serial port`; la ventana del bootloader es corta. Repite con la otra mitad.

> No uses `avrdude-split-left` / `avrdude-split-right` salvo que cambies a `EE_HANDS`. Esos objetivos escriben `eeprom-lefthand.eep` / `eeprom-righthand.eep`, que ponen a cero el *magic* del EEPROM y hacen que QMK reinicialice toda la configuración en el siguiente arranque: el teclado vuelve al rojo por defecto y pierde el brillo.

## Límites de firmware

Medición actual (build macOS en rama `macos` con `ghcr.io/qmk/qmk_cli`, `avr-gcc 15.2.0`): **27 444 / 28 672 bytes (95,7 %, 1 228 libres)**, RAM **77,9 %** (1 994 / 2 560 bytes).
El máximo es 28 672 porque el bootloader Caterina ocupa los primeros 4 KB.

Para dejar margen de flash para Home Row Mods (`TAPPING_TERM_PER_KEY`, `CHORDAL_HOLD`, `FLOW_TAP_TERM`), en `config.h` se comentaron los 5 efectos reactivos extra (`SOLID_REACTIVE_WIDE`, `MULTIWIDE`, `MULTICROSS`, `NEXUS`, `MULTINEXUS`) dejando activo únicamente `ENABLE_RGB_MATRIX_SOLID_REACTIVE_SIMPLE` y se activaron `LAYER_STATE_8BIT` y `NO_ACTION_ONESHOT`; en `rules.mk` se desactivaron `RAW_ENABLE = no`, `COMMAND_ENABLE = no`, `SPACE_CADET_ENABLE = no` y `GRAVE_ESC_ENABLE = no`.

## Teclado interno del MacBook (Kanata + Karabiner)

La carpeta `macos/` replica la ergonomía de este layout en el teclado interno ANSI del MacBook:

- `macos/kanata/kanata.kbd`: Home Row Mods (`GACS`), `CHORDAL_HOLD` (`defhands` + `tap-hold-opposite-hand-release`), `FLOW_TAP_TERM 150`, `Caps Word` y capas `lower`, `raise`, `numpad`, `adjust` y `fn_row`.
- `macos/kanata/dev.kanata.kanata.plist`: definición del `LaunchDaemon` para arrancar Kanata como `root`.
- `macos/karabiner/karabiner.json`: mantiene únicamente el control de volumen por DDC (`m1ddc`) para dispositivos externos e ignora el teclado interno (`is_built_in_keyboard: true`) para evitar conflictos con Kanata.

### Enlazar configuraciones desde el repositorio

```bash
mkdir -p ~/.config/kanata ~/.config/karabiner
ln -sfn "$PWD/macos/kanata/kanata.kbd" ~/.config/kanata/kanata.kbd
ln -sfn "$PWD/macos/karabiner/karabiner.json" ~/.config/karabiner/karabiner.json
```

> El archivo `/Library/LaunchDaemons/dev.kanata.kanata.plist` debe copiarse como archivo regular propiedad de `root:wheel` (`install -m 644 -o root -g wheel`), no como symlink. Requiere Kanata `v1.13.0+` (compatible con `Karabiner-DriverKit-VirtualHIDDevice v8.x`) y permisos de **Input Monitoring** y **Accessibility** en macOS para `/usr/local/bin/kanata`.
> Si modificás reglas desde la interfaz gráfica de Karabiner-Elements, puede reemplazar `karabiner.json` por un archivo nuevo y romper el symlink; conviene editar `macos/karabiner/karabiner.json` en el repo.
