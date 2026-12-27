<div align="center">

**🇪🇸 Español** · [🇬🇧 English](README.en.md)

# 🛰️ Albatastic Compact

**1 W de Meshtastic en 53 × 30 mm.**<br>
Radio por un lado, Pro Micro por el otro. A batería o con su hat solar.

![Estado](https://img.shields.io/badge/V1.2-testeada-3fb950)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)

<img src="docs/hero.png" alt="Albatastic Compact por arriba, con la radio E22P, y por abajo, con el Pro Micro nRF52840" width="100%">

### [🧩 Móntala en 3D, paso a paso](https://sqtactical.github.io/mesh-configurator/?board=compact)

Elige versión, radio y alimentación, y te da la lista de la compra y el montaje guiado.

[Versiones](#-qué-versión-pido) · [En uso](#-ya-está-en-marcha) · [Radios](#-elige-la-radio) · [Hat solar](#-hat-solar) · [Materiales](#-lista-de-materiales) · [Firmware](#-firmware) · [Montaje](docs/montaje.md)

</div>

## ✨ Qué tiene

- 📏 **Pequeña:** poco más que la propia radio.
- 📻 **Hasta 1 W** con E22 o E22P alimentados a 5 V.
- 🔋 **Lee la batería** con un divisor de tensión en la placa.
- ☀️ **Hat solar** del mismo tamaño, para ponerlo encima o debajo.
- 📍 **GPS opcional**, que el firmware apaga para ahorrar batería.
- 🔧 **Pocas piezas** y fácil de soldar a mano.

## 🔀 ¿Qué versión pido?

**Si dudas, la V1.2**: es la última testeada.

| Versión | Estado | Pro Micro | Elígela si… | Gerbers |
|---|---|---|---|---|
| ⭐ **V1.2** | ✅ Testeada | Con pines | Usas E22, E22P o HT-RA62 | [Descargar](Archivos%20V1.2/v1.2.rar) |
| **V1.3.1** | 🚧 Por testear | Con pines | Quieres además plano de masa y pads I2C | [Descargar](Archivos%20V1.3/Compact_v1.3.1.zip) |
| **V2.2.1** | 🚧 Por testear | Plano, sin pines | La quieres más fina, con E80 o E28, o con el boost en la placa | [Descargar](Archivos%20V2.2/Compact_v2.2.1.zip) |
| **2.4G V1.1** | 🚧 Por testear | Con pines | Sólo quieres 2,4 GHz, con el E28 | [Descargar](Compact%202.4Ghz/Compact_2.4G_V1.1.zip) |

> [!WARNING]
> **No pidas la 2.4G V1.0**: tiene un cortocircuito entre 3,3 V y GND, corregido en la V1.1. Si usas el HT-RA62, evita también la V1.3 y la V2.2 y pide la V1.3.1 o la V2.2.1.

Las V1.x llevan el Pro Micro con pines, así que puedes ponerlo en un zócalo. En las V2.x va soldado plano contra la placa.

## 📸 Ya está en marcha

<table>
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/0920ba4b-05ae-433d-bf34-e13ad7d18f07" alt="Antena del nodo Molatower junto a la torre del Molatón"></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/09a3cbc4-8b2f-423a-9920-03a9aa4e50d8" alt="Interior de la caja del nodo Molatower"></td>
</tr>
</table>

**⛰️ Molatower.** En la cima del Molatón (Higueruela, Albacete), montado por `@ivansanchezfue4` con una V1.0. Ha unido **Murcia, Alicante y Valencia con Albacete**.

<table>
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/58af8261-e498-4823-8ab5-ed7a57613fe7" alt="Compact V1.1 de EA3HGP, cara de la radio"></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/061514d3-30f2-4292-9f17-3906b0814990" alt="Compact V1.1 de EA3HGP, cara del Pro Micro"></td>
</tr>
</table>

**📡 EA3HGP.** Una V1.1 montada y desplegada por Francesc.

¿Has montado la tuya? [Mándanos una foto](https://github.com/sqtactical/mesh-configurator/issues/new) y la añadimos.

## 📻 Elige la radio

<img src="docs/radios.png" alt="La V2.2.1 con cada radio: E22/E22P, HT-RA62, E80 y E28" width="100%">

| Radio | Banda | Versiones | Alimentación | Comprar |
|---|---|---|---|---|
| **E22P** | 433 / 868 / 915 MHz, con filtros | V1.x y V2.2.1 | 5 V para dar 1 W; con la batería directa da menos | [Enlace](https://es.aliexpress.com/item/1005010297548005.html) |
| **E22** | Sub-GHz, más bandas, sin filtros | V1.x y V2.2.1 | Como el E22P | [Enlace](https://es.aliexpress.com/item/1005009741346732.html) |
| **HT-RA62** | Sub-GHz, bajo consumo | V1.2, V1.3.1 y V2.2.1 | Del Pro Micro | [Enlace](https://es.aliexpress.com/item/1005008363549136.html) |
| **E80** | Sub-GHz y 2,4 GHz | V2.2.1 | Del Pro Micro | [Enlace](https://es.aliexpress.com/item/1005009119868850.html) |
| **E28** | 2,4 GHz | V2.2.1 y 2.4G V1.1 | Del Pro Micro, con menos potencia. En la 2.4G V1.1 también con un buck-boost | [Enlace](https://es.aliexpress.com/item/1005010288386483.html) |

> [!CAUTION]
> **No enciendas nunca el nodo sin la antena puesta**: puedes quemar la radio.

## 🌞 Hat solar

<img src="docs/hat.png" alt="La Compact con el hat solar encima y debajo" width="100%">

Una segunda placa del mismo tamaño con cargador MPPT (SD05CRMA o CN3791), condensadores y boost a 5 V. Se une a la Compact con cuatro separadores de latón M3 de 20 mm.

[Gerbers del hat](Archivos%20Placa%20alimentaci%C3%B3n/hat%20solar%20v1.0.rar) · [Montaje guiado con el hat](https://sqtactical.github.io/mesh-configurator/?board=compact&power=hat)

> [!WARNING]
> **Los separadores llevan corriente** (5 V, B+ y GND). Tienen que ser de metal, y las dos placas van en la misma orientación.

## 📦 Lista de materiales

El [configurador](https://sqtactical.github.io/mesh-configurator/?board=compact) te da sólo lo que necesita tu combinación. Los enlaces no son de afiliado.

| Pieza | Cant. | Comprar | Notas |
|---|:---:|---|---|
| Pro Micro nRF52840 | 1 | [Enlace](https://es.aliexpress.com/item/1005007383375306.html) | **Evita el de PCB roja**: da bastantes problemas |
| Radio | 1 | [Ver tabla](#-elige-la-radio) | |
| Antena de tu banda, con su cable | 1 | | Imprescindible |
| Resistencias 1206 | 2 | [Enlace](https://es.aliexpress.com/item/1005002991902748.html) | 1 MΩ + 680 kΩ, o 2 × 1 MΩ. Miden la batería |
| Batería Li-ion o LiPo 1S | 1 | | |

<details>
<summary><b>Opcionales</b></summary>
<br>

| Pieza | Comprar | Para qué |
|---|---|---|
| Pulsador de reset | [Enlace](https://es.aliexpress.com/item/4001125532910.html) | |
| Boost HW-085 | [Enlace](https://es.aliexpress.com/item/1005007013856492.html) | Que el E22 dé toda su potencia a batería. La V2.2.1 tiene hueco para él |
| Condensador de tántalo, 100 µF, 10 V, caja B | [Enlace](https://es.aliexpress.com/item/1005005601758490.html) | V1.3.1 y V2.2.1. Recomendable con E22 y E22P. Tiene polaridad |
| GPS ATGM336H | [Enlace](https://es.aliexpress.com/item/1005009691244562.html) | Va con cables a los pads GPS |
| MOSFET AO3400 y resistencia de 10 kΩ | | Encienden el GPS: sin ellos no funciona |
| Tiras de pines hembra | | Pro Micro en zócalo, en las V1.x |

</details>

## 💾 Firmware

| Radio | Firmware |
|---|---|
| E22, E22P, HT-RA62 | El oficial: elige **NRF52 Pro-micro DIY** en el [instalador de Meshtastic](https://flasher.meshtastic.org) |
| E28 | [El modificado de este repositorio](Compact%202.4Ghz/2.4%20-%20firmware-nrf52_promicro_diy_tcxo-2.7.25.dffda4a.uf2), para la V2.2.1 y la 2.4G V1.1. El oficial no sirve |

Para grabarlo:

1. Conecta el Pro Micro por USB.
2. Une RST y GND dos veces seguidas, rápido, o pulsa dos veces el botón de reset. Aparecerá como una unidad USB.
3. Arrastra el fichero `.uf2` a esa unidad.

## 🔩 Montaje

1. 🧩 **[Montaje guiado en 3D](https://sqtactical.github.io/mesh-configurator/?board=compact)**, adaptado a tu versión y tus piezas.
2. 📖 **[Guía con fotos](docs/montaje.md)** de las V1.x, para seguirla sin conexión o imprimirla.

## 📋 Historial de cambios

<details>
<summary><b>V1.x: Pro Micro con pines</b></summary>
<br>

**🚧 V1.3.1 · por testear**
- Corregida la conexión del HT-RA62.

**🚧 V1.3 · por testear**
- Plano de masa completo.
- Selector E22/E22P fuera de la zona que tapa el Pro Micro.
- Puente para separar de GND el negativo del divisor de batería.
- Puente para alimentar el Pro Micro a 5 V (no compatible con 5 V y batería a la vez).
- Pads I2C y hueco para un condensador de tántalo de 100 µF.

**✅ V1.2 · testeada**
- Pines para el puerto serie.
- Pistas de 5 V y GND más gruesas.
- Eliminado el condensador electrolítico.

**✅ V1.1.1 · testeada**
- Corregida la conexión del HT-RA62.

**⚠️ V1.1 · funciona en parte**
- GPS externo con su MOSFET, HT-RA62 y conexiones para el hat solar.
- Condensador de 470 µF y pad BAT− independiente.

**✅ V1.0 · testeada**
- Primera versión: E22/E22P, Pro Micro y divisor de batería.

</details>

<details>
<summary><b>V2.x: Pro Micro plano, sin pines</b></summary>
<br>

**🚧 V2.2.1 · por testear**
- Corregida la conexión del HT-RA62.

**🚧 V2.2 · por testear**
- Añadido el E28, de 2,4 GHz.

**🚧 V2.1 · por testear**
- Corregido el conflicto al alimentar por 5 V y BAT+ a la vez: ahora va por BAT+, con un puente para usar 5 V.

**⚠️ V2.0 · funciona en parte**
- Pro Micro soldado plano, con una ventana en la PCB para llegar a su selector de carga.
- Hueco para el boost HW-085 y compatibilidad con el E80.

</details>

<details>
<summary><b>Compact 2.4G: sólo E28</b></summary>
<br>

**🚧 V1.1 · por testear**
- Corregido el cortocircuito entre 3,3 V y GND.
- Opción de buck-boost para el E28, porque el Pro Micro no basta para la potencia máxima.
- Selector de alimentación para el E28 y el Pro Micro.

**❌ V1.0 · no la pidas**
- Tiene un cortocircuito entre 3,3 V y GND.
- TX EN pasa al pin 106 del Pro Micro.

**⚠️ Beta 1.0 · funciona en parte**
- Primera versión con el E28.

</details>

## 🧬 Origen y uso

La Compact deriva de la V1.1 de **[MichTastic](https://github.com/Hamspiced/MichTastic_Node)**, de Hamspiced, publicada **sólo para uso no comercial**. Puedes usarla, modificarla y compartirla en esas condiciones. **No está permitido vender placas basadas en este diseño sin autorización previa.**

---

<sub>Se ofrece sin ninguna garantía. Cumplir la normativa de radio de tu país (banda, potencia y ciclo de trabajo) es responsabilidad tuya. Las imágenes 3D son del configurador y usan modelos simplificados. Proyecto independiente, sin relación con Meshtastic ni con los fabricantes de los módulos.</sub>
