# 🛰️ Albatastic Compact

> ⚠️ **Aviso de Responsabilidad / Legal Disclaimer:**  
> **🇪🇸:** Queda bajo la responsabilidad exclusiva del usuario final garantizar que la fabricación, configuración y uso de estas placas o dispositivos cumpla con la legislación y normativa de telecomunicaciones aplicable en su país o región.  
> **🇬🇧:** It is the sole responsibility of the end user to ensure that the assembly, configuration, and operation of these PCBs comply with applicable local telecommunications laws and regulations.

---

### PCB compacta para módulos E22 / E22P con nRF52840

Placa base sencilla y optimizada para montar un módulo de radio **E22 o E22P** junto a un microcontrolador **nRF52840 Pro Micro**. Incluye circuitería integrada con resistencias para el monitoreo nativo del voltaje de la batería, ideal para nodos compactos y eficientes.

<p align="center">
  <img width="400" alt="Preview Delante" src="ArchivosV1.0/Preview_delante.png" />
  <img width="400" alt="Preview Detrás" src="ArchivosV1.0/Preview_detrás.png" />
</p>

> 🧬 **Créditos y Origen:** La versión V1.0 fue desarrollada tomando como base la V1.1 del proyecto **MichTastic** ([Hamspiced / MichTastic_Node](https://github.com/Hamspiced/MichTastic_Node/tree/main)).

---

## 🚦 Guía de Selección de Versión

Utiliza esta tabla para decidir qué versión enviar a fabricar según tus necesidades de montaje y el estado del proyecto:

> 💡 **Nota sobre la nomenclatura:**  
> - **V1.X:** Utilizan el Pro Micro en formato *THT* (Pines pasantes). Recomendado para nodos fijos, ya que permite montar el MCU en zócalos extraíbles.  
> - **V2.X:** Migran al formato *SMD* (Montaje superficial).  
> - **V3.X:** (Futuro) Integrarán el chip NRF52 directamente en la placa (*embedded*).

| Versión | Formato Pro Micro | Estado HW | Características Destacadas | Recomendación |
| :--- | :---: | :---: | :--- | :--- |
| **V1.2** | Estándar (THT) | ✅ Estable | Pistas gruesas, salida Serial. | 🏆 **Principal recomendada** para nodos fijos (Ante la duda, elige esta). |
| **V1.3** | Estándar (THT) | 🚧 Por testear | Plano GND, bus I2C, aislamiento BAT-, jumper 5V. | Versión actualizada con pads I2C. *Falta testeo real.* |
| **V2.2** | Superficie (SMD) | 🚧 Por testear | Base V2.1 + pads para **E28-2G4M27SX** (2.4GHz). | **Recomendada para nodos portátiles** ultraplanos. |

---

## 🛠️ Guía de Montaje Paso a Paso (V1.0 / V1.2)

> ⚠️ **¡MUY IMPORTANTE!** Conecta siempre la antena antes de energizar o encender el nodo. Transmitir sin antena dañará de forma irreversible el amplificador del módulo de radio E22/E22P.

Se recomienda seguir este orden para facilitar el ensamblaje:

### 1️⃣ Paso 1: Módulos SMD
- Suelda el módulo de radio **E22 o E22P** y las resistencias SMD.
- **Método:** Puedes usar soldador de mano, placa caliente (*hot plate*) o estación de aire caliente.
- *Atención:* Presta mucha atención a la orientación y posicionamiento exacto del módulo antes de aplicar calor.

### 2️⃣ Paso 2: Selector de Radio
- Suelda el *jumper* selector correspondiente a tu módulo (E22 o E22P) en la parte trasera de la placa. Un pequeño punto de estaño uniendo los pads es suficiente.

### 3️⃣ Paso 3: Preparación de Pines (Truco de alineación)
- Corta **1 espadín** de la tira de pines y alinéalo con el primer agujero (notarás que es más pequeño y entrará ajustado).
- Coloca la otra tira de pines en los agujeros opuestos, asegurándote de que el **lado largo** de los pines quede introducido en la PCB de Albatastic.
- Coloca el Pro Micro encima para mantener todo perfectamente alineado y **suelda SÓLO los pines a la PCB de Albatastic**, NO al Pro Micro todavía.
- Retira el Pro Micro temporalmente y quita los separadores de plástico negro de los pines con cuidado.

### 4️⃣ Paso 4: Soldadura del Pro Micro
- Empuja el Pro Micro hacia abajo por los pines hasta que quede a ras de la placa.
- Suéldalo de forma definitiva y corta los sobrantes metálicos de los pines al acabar.

### 5️⃣ Paso 5: Alimentación y Monitoreo
- **Opciones de alimentación:** La placa admite voltaje directo de batería (ten en cuenta que el E22 no emitirá a 1W pleno a este voltaje) o 5V regulados. En ambos casos, el positivo va al pad marcado como **5V**, y el negativo a **GND**.
- **Monitoreo (BAT):** Para que el nodo mida su propia batería, conecta el positivo de la celda al pad **BAT**. *Si alimentas todo directamente con el voltaje de la batería, simplemente suelda el pequeño jumper integrado en la placa diseñado para este propósito.*

### 6️⃣ Paso 6: Verificación Final
- Conecta la antena (¡Obligatorio!).
- Enciende el nodo y verifica el correcto funcionamiento, conexión y lectura de batería en el firmware.

---

<details>
<summary><b>📸 Casos de Éxito y Ejemplos de Uso </b><i>(Haz clic para desplegar)</i></summary>
<br>

### ⛰️ Versión 1.0 - Nodo "Molatower"
Ubicado estratégicamente en la cima del **Molatón (Higueruela, Albacete)**. Diseñado y montado por el compañero `@ivansanchezfue4`.

<p align="center">
  <img width="400" alt="Molatower 1" src="https://github.com/user-attachments/assets/09a3cbc4-8b2f-423a-9920-03a9aa4e50d8" />
  <img width="400" alt="Molatower 2" src="https://github.com/user-attachments/assets/0920ba4b-05ae-433d-bf34-e13ad7d18f07" />
</p>

> 🌍 **Logro:** Este nodo ha servido de puente estratégico, logrando unir las provincias de **Murcia, Alicante y Valencia con Albacete**. ¡Si tienes fotos de tus despliegues, envíanoslas para añadirlas a la galería!

### 📡 Versión 1.1 - Despliegue EA3HGP
Placa montada y desplegada por el compañero **Francesc (EA3HGP)**:

<p align="center">
  <img width="400" alt="EA3HGP 1" src="https://github.com/user-attachments/assets/58af8261-e498-4823-8ab5-ed7a57613fe7" />
  <img width="400" alt="EA3HGP 2" src="https://github.com/user-attachments/assets/061514d3-30f2-4292-9f17-3906b0814990" />
</p>

</details>

---

<details>
<summary><b>📜 Historial de Cambios / Changelog </b><i>(Haz clic para desplegar)</i></summary>
<br>

#### 🚧 V2.2.1 (En desarrollo - Sin testear)
- **Corregido:** Error de ruteado en las trazas de conexión con el chip RA62 (otra vez).

#### 🚧 V2.2 (Fabricada - Sin testear)
- **Añadido:** Pads y ruteado para el módulo **E28-2G4M27SX** a 2.4GHz (Requiere firmware modificado).

#### 🚧 V2.1 (En desarrollo - Sin testear)
- **Corregido:** Conflicto al alimentar simultáneamente por 5V y BAT+. Ahora se prioriza la alimentación por BAT+ con opción de usar un jumper para entornos conectados a red (5V).

#### ⚠️ V2.0 (Testeada - Funcionamiento parcial)
- **Cambio Estructural:** Migración del Pro Micro de formato THT a **SMD** (con ventana calada en la PCB para acceder al selector de carga de 300mA trasero).
- **Añadido:** Espacio para Booster integrado **HW-085** (específico para subir el E22/E22P a 5V).
- **Añadido:** Compatibilidad con el módulo de radio **E80**.

#### 🚧 V1.3.1 (En desarrollo - Sin testear)
- **Corregido:** Error de ruteado en las trazas de conexión con el chip RA62.

#### 🚧 V1.3 (En desarrollo - Sin testear)
- **Mejora:** Añadido plano de tierra completo (GND plane) para mejor rendimiento de RF.
- **Mejora:** El selector E22/E22P se desplaza fuera del área oculta por el Pro Micro para mejor acceso.
- **Añadido:** Jumper para aislar el negativo del divisor de tensión de monitoreo de la masa común.
- **Añadido:** Jumper selector para alimentar el Pro Micro a 5V (incompatible con uso simultáneo de 5V y batería).
- **Añadido:** Pads para expansión mediante bus **I2C**.
- **Añadido:** *Footprint* para condensador de tántalo opcional de 100uF.

#### ✅ V1.2 (Testeada con éxito)
- **Añadido:** Salida de pines para conexión Serial.
- **Eliminado:** Condensador electrolítico SMD.
- **Mejora:** Incrementado notablemente el grosor de las pistas críticas de potencia (5V y GND).
- **Mejora:** Optimización estética general de la serigrafía.

#### ✅ V1.1.1 (Testeada con éxito)
- **Corregido:** Error de ruteado en las trazas de conexión con el chip RA62.

#### ⚠️ V1.1 (Testeada - Funcionamiento parcial)
- **Añadido:** Soporte nativo para módulo GPS externo + Mosfet dedicado para el apagado/control de energía del mismo.
- **Añadido:** Pines de expansión para conectar un Hat/Shield con MPPT solar y USB-C.
- **Añadido:** Compatibilidad y huella para radio **RA62**.
- **Añadido:** Condensador SMD de 470uF integrado en la zona de radio.
- **Añadido:** Pad independiente `BAT-` para aislar la masa del divisor si fuera necesario.
- **Mejora:** Mayor grosor en pistas de alimentación.

#### ✅ V1.0 (Versión Inicial)
- **Lanzamiento:** Primera versión funcional de la placa base compacta para E22/E22P.
- **Características:** Divisor de tensión para medir batería y zócalo THT estándar para nRF52840 Pro Micro.

</details>

---

### 📝 Licencia
Proyecto Open Source **No Comercial**. Queda prohibida la venta de placas basadas en este diseño sin autorización previa.
