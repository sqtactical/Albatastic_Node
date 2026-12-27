<div align="center">

[🇪🇸 Español](README.md) · **🇬🇧 English**

# 🛰️ Albatastic Compact

**1 W of Meshtastic in 53 × 30 mm.**<br>
Radio on one side, Pro Micro on the other. On battery or with its solar hat.

![Status](https://img.shields.io/badge/V1.2-tested-3fb950)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)

<img src="docs/hero.png" alt="Albatastic Compact: top side with the E22P radio and bottom side with the nRF52840 Pro Micro" width="100%">

### [🧩 Build it in 3D, step by step](https://sqtactical.github.io/mesh-configurator/?board=compact&lang=en)

Pick a version, a radio and a power source, and get the shopping list and a guided build.

[Versions](#-which-version-should-i-order) · [In use](#-already-out-there) · [Radios](#-choose-the-radio) · [Solar hat](#-solar-hat) · [Parts](#-bill-of-materials) · [Firmware](#-firmware) · [Assembly](docs/assembly.md)

</div>

## ✨ What it offers

- 📏 **Small:** little more than the radio itself.
- 📻 **Up to 1 W** with an E22 or E22P powered at 5 V.
- 🔋 **Reads the battery** through a voltage divider on the board.
- ☀️ **Solar hat** of the same size, to mount above or below.
- 📍 **Optional GPS**, which the firmware switches off to save battery.
- 🔧 **Few parts** and easy to solder by hand.

## 🔀 Which version should I order?

**If in doubt, V1.2**: it is the latest tested one.

| Version | Status | Pro Micro | Choose it if… | Gerbers |
|---|---|---|---|---|
| ⭐ **V1.2** | ✅ Tested | On headers | You use an E22, E22P or HT-RA62 | [Download](Archivos%20V1.2/v1.2.rar) |
| **V1.3.1** | 🚧 Untested | On headers | You also want a ground plane and I2C pads | [Download](Archivos%20V1.3/Compact_v1.3.1.zip) |
| **V2.2.1** | 🚧 Untested | Flat, no headers | You want it thinner, with an E80 or E28, or with the boost on the board | [Download](Archivos%20V2.2/Compact_v2.2.1.zip) |
| **2.4G V1.1** | 🚧 Untested | On headers | You only want 2.4 GHz, with the E28 | [Download](Compact%202.4Ghz/Compact_2.4G_V1.1.zip) |

> [!WARNING]
> **Don't order the 2.4G V1.0**: it has a short circuit between 3.3 V and GND, fixed in V1.1. If you use the HT-RA62, also avoid V1.3 and V2.2 and order V1.3.1 or V2.2.1.

The V1.x boards have the Pro Micro on headers, so you can socket it. On the V2.x boards it is soldered flat against the PCB.

## 📸 Already out there

<table>
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/0920ba4b-05ae-433d-bf34-e13ad7d18f07" alt="Antenna of the Molatower node next to the tower on El Molatón"></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/09a3cbc4-8b2f-423a-9920-03a9aa4e50d8" alt="Inside the Molatower node's enclosure"></td>
</tr>
</table>

**⛰️ Molatower.** At the top of El Molatón (Higueruela, Albacete, Spain), built by `@ivansanchezfue4` with a V1.0. It has linked **Murcia, Alicante and Valencia with Albacete**.

<table>
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/58af8261-e498-4823-8ab5-ed7a57613fe7" alt="EA3HGP's Compact V1.1, radio side"></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/061514d3-30f2-4292-9f17-3906b0814990" alt="EA3HGP's Compact V1.1, Pro Micro side"></td>
</tr>
</table>

**📡 EA3HGP.** A V1.1 built and deployed by Francesc.

Built yours? [Send us a photo](https://github.com/sqtactical/mesh-configurator/issues/new) and we'll add it.

## 📻 Choose the radio

<img src="docs/radios.png" alt="The V2.2.1 with each radio: E22/E22P, HT-RA62, E80 and E28" width="100%">

| Radio | Band | Versions | Power | Buy |
|---|---|---|---|---|
| **E22P** | 433 / 868 / 915 MHz, with filters | V1.x and V2.2.1 | 5 V to reach 1 W; less on a direct battery | [Link](https://es.aliexpress.com/item/1005010297548005.html) |
| **E22** | Sub-GHz, more bands, no filters | V1.x and V2.2.1 | Same as the E22P | [Link](https://es.aliexpress.com/item/1005009741346732.html) |
| **HT-RA62** | Sub-GHz, low power | V1.2, V1.3.1 and V2.2.1 | From the Pro Micro | [Link](https://es.aliexpress.com/item/1005008363549136.html) |
| **E80** | Sub-GHz and 2.4 GHz | V2.2.1 | From the Pro Micro | [Link](https://es.aliexpress.com/item/1005009119868850.html) |
| **E28** | 2.4 GHz | V2.2.1 and 2.4G V1.1 | From the Pro Micro, with less power. On the 2.4G V1.1 also with a buck-boost | [Link](https://es.aliexpress.com/item/1005010288386483.html) |

> [!CAUTION]
> **Never power the node without the antenna connected**: you can destroy the radio.

## 🌞 Solar hat

<img src="docs/hat.png" alt="The Compact with the solar hat above and below" width="100%">

A second board of the same size with an MPPT charger (SD05CRMA or CN3791), capacitors and a 5 V boost. It joins the Compact through four 20 mm M3 brass standoffs.

[Hat Gerbers](Archivos%20Placa%20alimentaci%C3%B3n/hat%20solar%20v1.0.rar) · [Guided build with the hat](https://sqtactical.github.io/mesh-configurator/?board=compact&power=hat&lang=en)

> [!WARNING]
> **The standoffs carry current** (5 V, B+ and GND). They must be metal, and both boards go in the same orientation.

## 📦 Bill of materials

The [configurator](https://sqtactical.github.io/mesh-configurator/?board=compact&lang=en) lists only what your combination needs. Links are not affiliate links.

| Part | Qty | Buy | Notes |
|---|:---:|---|---|
| nRF52840 Pro Micro | 1 | [Link](https://es.aliexpress.com/item/1005007383375306.html) | **Avoid the red PCB one**: it causes quite a few problems |
| Radio | 1 | [See table](#-choose-the-radio) | |
| Antenna for your band, with its cable | 1 | | Essential |
| 1206 resistors | 2 | [Link](https://es.aliexpress.com/item/1005002991902748.html) | 1 MΩ + 680 kΩ, or 2 × 1 MΩ. They measure the battery |
| 1S Li-ion or LiPo battery | 1 | | |

<details>
<summary><b>Optional</b></summary>
<br>

| Part | Buy | What for |
|---|---|---|
| Reset button | [Link](https://es.aliexpress.com/item/4001125532910.html) | |
| HW-085 boost | [Link](https://es.aliexpress.com/item/1005007013856492.html) | Full E22 power on battery. The V2.2.1 has a footprint for it |
| Tantalum capacitor, 100 µF, 10 V, case B | [Link](https://es.aliexpress.com/item/1005005601758490.html) | V1.3.1 and V2.2.1. Recommended with the E22 and E22P. Polarized |
| ATGM336H GPS | [Link](https://es.aliexpress.com/item/1005009691244562.html) | Wired to the GPS pads |
| AO3400 MOSFET and 10 kΩ resistor | | They power the GPS: it doesn't work without them |
| Female pin headers | | Socketed Pro Micro, on the V1.x boards |

</details>

## 💾 Firmware

| Radio | Firmware |
|---|---|
| E22, E22P, HT-RA62 | The official one: choose **NRF52 Pro-micro DIY** in the [Meshtastic flasher](https://flasher.meshtastic.org) |
| E28 | [The modified one in this repository](Compact%202.4Ghz/2.4%20-%20firmware-nrf52_promicro_diy_tcxo-2.7.25.dffda4a.uf2), for the V2.2.1 and the 2.4G V1.1. The official one doesn't work |

To flash it:

1. Connect the Pro Micro over USB.
2. Short RST and GND twice in quick succession, or double-press the reset button. It will show up as a USB drive.
3. Drag the `.uf2` file onto that drive.

## 🔩 Assembly

1. 🧩 **[Guided 3D build](https://sqtactical.github.io/mesh-configurator/?board=compact&lang=en)**, adapted to your version and parts.
2. 📖 **[Guide with photos](docs/assembly.md)** for the V1.x boards, to follow offline or print.

## 📋 Changelog

<details>
<summary><b>V1.x: Pro Micro on headers</b></summary>
<br>

**🚧 V1.3.1 · untested**
- Fixed the HT-RA62 connection.

**🚧 V1.3 · untested**
- Full ground plane.
- E22/E22P selector moved out from under the Pro Micro.
- Jumper to separate the battery divider's negative from GND.
- Jumper to power the Pro Micro at 5 V (not compatible with 5 V and battery at the same time).
- I2C pads and a footprint for a 100 µF tantalum capacitor.

**✅ V1.2 · tested**
- Serial port pins.
- Thicker 5 V and GND traces.
- Electrolytic capacitor removed.

**✅ V1.1.1 · tested**
- Fixed the HT-RA62 connection.

**⚠️ V1.1 · partly working**
- External GPS with its MOSFET, HT-RA62 and connections for the solar hat.
- 470 µF capacitor and separate BAT− pad.

**✅ V1.0 · tested**
- First version: E22/E22P, Pro Micro and battery divider.

</details>

<details>
<summary><b>V2.x: flat Pro Micro, no headers</b></summary>
<br>

**🚧 V2.2.1 · untested**
- Fixed the HT-RA62 connection.

**🚧 V2.2 · untested**
- Added the 2.4 GHz E28.

**🚧 V2.1 · untested**
- Fixed the conflict when powering from 5 V and BAT+ at once: it now runs from BAT+, with a jumper to use 5 V.

**⚠️ V2.0 · partly working**
- Pro Micro soldered flat, with a cut-out in the PCB to reach its charge selector.
- Footprint for the HW-085 boost, and E80 support.

</details>

<details>
<summary><b>Compact 2.4G: E28 only</b></summary>
<br>

**🚧 V1.1 · untested**
- Fixed the short circuit between 3.3 V and GND.
- Buck-boost option for the E28, because the Pro Micro is not enough for full power.
- Power selector for the E28 and the Pro Micro.

**❌ V1.0 · don't order it**
- It has a short circuit between 3.3 V and GND.
- TX EN moved to pin 106 of the Pro Micro.

**⚠️ Beta 1.0 · partly working**
- First version with the E28.

</details>

## 🧬 Origin and use

The Compact is derived from V1.1 of **[MichTastic](https://github.com/Hamspiced/MichTastic_Node)**, by Hamspiced, released **for non-commercial use only**. You can use it, modify it and share it under those conditions. **Selling boards based on this design is not allowed without prior permission.**

---

<sub>Provided without any warranty. Complying with your country's radio regulations (band, power and duty cycle) is your responsibility. The 3D images come from the configurator and use simplified models. Independent project, not affiliated with Meshtastic or the module manufacturers.</sub>
