# Firmware precompilado

- Archivo: `sofle_rev1_elianSofle.hex`
- Teclado: `sofle/rev1`
- Keymap: `elianSofle`
- Código: rama `macos` de este repo
- Tamaño: 27 444 / 28 672 bytes (95,7 %, 1 228 libres; RAM 1 994 / 2 560 bytes, 77,9 %)
- SHA256: `562b0a06e0d8d1bed80408553e6c772406e783fe04fd090869a4d1cc7a2e136a`

## Flashear en otro equipo (sin compilar)

Requisitos: `avrdude` (macOS: `brew install avrdude`).

1. Desconecta el cable TRRS.
2. Conecta por USB **solo la mitad que vas a flashear**.
3. Ejecuta:

   ```bash
   ./firmware/flash.sh
   ```

4. Cuando el script muestre `Esperando el bootloader`, pulsa el botón **Reset** del Pro Micro
   (o mantén `Lower + Raise` y pulsa la tecla superior derecha si tienes las dos mitades unidas por TRRS).
5. Repite los pasos 1-4 con la otra mitad.

También puedes hacerlo a mano si el bootloader ya está en `/dev/cu.usbmodemXXXX`:

```bash
avrdude -p atmega32u4 -c avr109 -P /dev/cu.usbmodemXXXX \
  -U flash:w:firmware/sofle_rev1_elianSofle.hex
```

> No escribas `eeprom-lefthand.eep` ni `eeprom-righthand.eep`: con `MASTER_LEFT` no hacen falta y
> ponen a cero el *magic* del EEPROM, borrando el color, el brillo y el modo guardados.

## Verificar el archivo

```bash
cd firmware
shasum -a 256 -c SHA256SUMS
```

## Recompilar desde el código

Consulta la sección **Compilar** del `readme.md` principal. El `.hex` se genera con:

```bash
avr-objcopy -O ihex -R .eeprom \
  /tmp/sofle-build/sofle_rev1_elianSofle.elf \
  keyboards/sofle/keymaps/elianSofle/firmware/sofle_rev1_elianSofle.hex
```
