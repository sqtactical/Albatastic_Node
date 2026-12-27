[← Back](../README.en.md) · [🇪🇸 Español](montaje.md) · **🇬🇧 English**

# 🔩 Building the Compact V1.x

For the V1.2 and V1.3.1. For the V2.2.1, or if you are fitting the solar hat or a GPS, use the [guided 3D build](https://sqtactical.github.io/mesh-configurator/?board=compact&lang=en).

> [!CAUTION]
> **Always connect the antenna before powering the node.** Transmitting without it can destroy the radio.

<p align="center">
  <img width="300" alt="Finished Compact V1.0, radio side" src="../imagenes/Montaje_3.jpg">
  <img width="300" alt="Finished Compact V1.0, Pro Micro side" src="../imagenes/Montaje_1.jpg">
</p>

<p align="center"><sub>A finished V1.0. Some pads change on the V1.2, but the assembly is the same.</sub></p>

## 1. Radio and resistors

1. Solder the radio with an iron, a hot plate or hot air. Check the orientation first.
2. Solder the two 1206 divider resistors: the 1 MΩ one (marked 1004) and the 680 kΩ one (marked 6803). Two 1 MΩ resistors also work.
3. On the V1.3.1 with an E22 or E22P, you can also solder capacitor C1. **It is a tantalum capacitor: the stripe marks the positive side**, which goes on the 5 V side.

## 2. E22 / E22P selector

Only if you use one of these radios. It is on the bottom side: bridge the centre pad to the one for your model with solder, following the silkscreen.

- E22-400, E22P-433 and E22-900
- E22P-868 and E22-170

> [!WARNING]
> **On the V1.2, do it now:** the Pro Micro covers the selector once soldered.

## 3. Headers

The radio already covers the holes on top, so the headers go in from the bottom side.

1. Cut off a single pin and insert it into the first hole, which is smaller and a tight fit: it helps with alignment.
2. Insert the strips with the **long side** into the PCB and place the Pro Micro on top, without soldering it, to keep everything straight.
3. **Solder the headers only to the Compact**, not to the Pro Micro.
4. Take the Pro Micro off and remove the black plastic spacers, without scratching the board.

## 4. Pro Micro

1. Push it down the pins until it sits against the board, with the USB-C towards the side shown on the silkscreen.
2. Solder it and trim the excess pin length.

<p align="center"><img width="600" alt="Side view: the Pro Micro sits against the board, with the radio on the other side" src="../imagenes/Detalle%20del%20montaje.jpg"></p>

> [!TIP]
> **Want it removable?** Fit female headers over the soldered pins and solder the Pro Micro on top of them. Don't trim the male pins.

Solder the reset button too, if you are fitting one.

## 5. Power

| Powered from… | Connections |
|---|---|
| **Direct battery** | Positive to the **5V** pad and negative to **GND**. Close the small jumper that links BAT, to measure it. The E22 doesn't reach 1 W |
| **Regulated 5 V** | 5 V to the **5V** pad and negative to **GND**. Run the battery positive to the **BAT+** pad, to measure it |

On the V1.3.1, also close JP2 so the divider measures against GND. Leave it open only if you run the battery negative separately to BAT−.

## 6. First power-on

1. Check with a multimeter that there are no shorts between the supply and GND.
2. Connect the antenna.
3. Power on and check in the app that the node connects and reads the battery correctly.

No firmware yet? [Here is how to flash it](../README.en.md#-firmware).
