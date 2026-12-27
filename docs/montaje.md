[← Volver](../README.md) · **🇪🇸 Español** · [🇬🇧 English](assembly.md)

# 🔩 Montaje de la Compact V1.x

Válida para la V1.2 y la V1.3.1. Para la V2.2.1, o si vas a poner el hat solar o el GPS, usa el [montaje guiado en 3D](https://sqtactical.github.io/mesh-configurator/?board=compact).

> [!CAUTION]
> **Conecta siempre la antena antes de encender el nodo.** Transmitir sin ella puede quemar la radio.

<p align="center">
  <img width="300" alt="Compact V1.0 montada, cara de la radio" src="../imagenes/Montaje_3.jpg">
  <img width="300" alt="Compact V1.0 montada, cara del Pro Micro" src="../imagenes/Montaje_1.jpg">
</p>

<p align="center"><sub>Una V1.0 terminada. En la V1.2 cambian algunos pads, pero el montaje es el mismo.</sub></p>

## 1. Radio y resistencias

1. Suelda la radio, con soldador, placa caliente o aire caliente. Comprueba antes la orientación.
2. Suelda las dos resistencias 1206 del divisor: la de 1 MΩ (marcada 1004) y la de 680 kΩ (marcada 6803). También valen dos de 1 MΩ.
3. En la V1.3.1 con E22 o E22P, suelda si quieres el condensador C1. **Es de tántalo: la banda marca el positivo**, que va al lado de 5 V.

## 2. Selector E22 / E22P

Sólo si usas una de estas radios. Está en la cara de abajo: une con estaño el pad central y el de tu modelo, según la serigrafía.

- E22-400, E22P-433 y E22-900
- E22P-868 y E22-170

> [!WARNING]
> **En la V1.2, hazlo ahora:** el Pro Micro tapa el selector una vez soldado.

## 3. Pines

La radio ya tapa los agujeros por arriba, así que los pines entran por la cara de abajo.

1. Corta un pin suelto y mételo en el primer agujero, que es más pequeño y entra ajustado: sirve para alinear.
2. Mete las tiras con el **lado largo** hacia la PCB y pon el Pro Micro encima, sin soldarlo, para que todo quede recto.
3. **Suelda los pines sólo a la Compact**, no al Pro Micro.
4. Retira el Pro Micro y quita los separadores de plástico negro, sin rayar la placa.

## 4. Pro Micro

1. Empújalo por los pines hasta que quede pegado a la placa, con el USB-C hacia el lado que indica la serigrafía.
2. Suéldalo y corta lo que sobre de los pines.

<p align="center"><img width="600" alt="Vista lateral: el Pro Micro queda pegado a la placa, con la radio al otro lado" src="../imagenes/Detalle%20del%20montaje.jpg"></p>

> [!TIP]
> **¿Lo quieres desmontable?** Encaja tiras hembra sobre los pines ya soldados y suelda el Pro Micro encima de ellas. No cortes los pines macho.

Suelda también el pulsador de reset, si lo vas a poner.

## 5. Alimentación

| Alimentas con… | Conexiones |
|---|---|
| **Batería directa** | Positivo al pad **5V** y negativo a **GND**. Cierra el pequeño puente que une BAT, para medirla. El E22 no llega a 1 W |
| **5 V regulados** | 5 V al pad **5V** y negativo a **GND**. Lleva el positivo de la batería al pad **BAT+**, para medirla |

En la V1.3.1, cierra además JP2 para que el divisor mida respecto a GND. Déjalo abierto sólo si llevas el negativo de la batería por separado a BAT−.

## 6. Primer encendido

1. Comprueba con el multímetro que no hay cortos entre la alimentación y GND.
2. Conecta la antena.
3. Enciende y comprueba en la app que el nodo conecta y que lee bien la batería.

¿Aún no tiene firmware? [Así se graba](../README.md#-firmware).
