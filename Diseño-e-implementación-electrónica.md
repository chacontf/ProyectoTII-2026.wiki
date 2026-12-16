# Diseño e implementación electrónica

Los archivos del proyecto de KiCad (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`) están en la carpeta [`hardware/`](../tree/main/hardware) del repositorio.

## Cálculos de diseño

No se usaron simulaciones; los valores de los componentes se definieron con estos cálculos.

**Divisor del ECHO.** El HC-SR04 entrega el ECHO a 5 V y los pines del ESP32 toleran como máximo 3,6 V. Con R1 = 1 kΩ arriba y R2 + R3 = 2 kΩ abajo:

```math
V_{D18} = 5\,\text{V} \cdot \frac{R_2 + R_3}{R_1 + R_2 + R_3} = 5 \cdot \frac{2\,\text{k}\Omega}{3\,\text{k}\Omega} \approx 3{,}33\,\text{V}
```

**Transistor del motor.** Un pin del ESP32 entrega con seguridad unos 12–20 mA y el motor pide unos 75 mA, por eso se usa un 2N2222A como interruptor:

```math
I_B = \frac{3{,}3 - 0{,}7}{1\,\text{k}\Omega} \approx 2{,}6\,\text{mA} \qquad \beta_{forzado} = \frac{75\,\text{mA}}{2{,}6\,\text{mA}} \approx 29
```

Como β forzado ≈ 29 es mucho menor que la ganancia del 2N2222A (h_FE ≥ 75), el transistor queda saturado y el motor recibe casi los 3,3 V completos.

**LEDs.** (3,3 V − 2,0 V) / 330 Ω ≈ 4 mA, suficiente para verse y seguro para el pin.

**Medición de batería.** El divisor R7 = R8 = 100 kΩ entrega la mitad de BAT+: una LiPo llena (4,2 V) llega al pin D34 como 2,1 V, dentro del rango del ADC. El divisor consume solo 21 µA.

**Autonomía.** El circuito consume unos 150 mA a 5 V. Con el elevador (≈ 85 % de eficiencia), la batería entrega:

```math
I_{bat} \approx \frac{5\,\text{V} \cdot 0{,}15\,\text{A}}{0{,}85 \cdot 3{,}7\,\text{V}} \approx 0{,}24\,\text{A} \quad\Rightarrow\quad \frac{300\,\text{mAh}}{240\,\text{mA}} \approx 1{,}2\,\text{h}
```

## Esquemático

El circuito tiene seis bloques:

| Bloque | Componentes | Función |
| --- | --- | --- |
| 1. Microcontrolador | U1: ESP32 DevKit V1 (30 pines) en zócalos | Controla todo el sistema |
| 2. Sensor ultrasónico | U2: conector 1×4 para el HC-SR04 (VCC, TRIG, ECHO, GND) | Mide la distancia |
| 3. Divisor del ECHO | R1, R2, R3 = 1 kΩ | Baja el ECHO de 5 V a 3,33 V |
| 4. Etapa de potencia | Q1 = 2N2222A, R4 = 1 kΩ, D1 = 1N4148, C1 = 100 nF (no montado), M1 = conector del motor | Conmuta el motor y lo protege de picos inductivos |
| 5. Indicadores | D2 = LED verde, D3 = LED rojo, R5 = R6 = 330 Ω | Muestran si el motor está encendido o apagado |
| 6. Alimentación | J5 = conector 1×3 (5V, BAT+, GND), R7 = R8 = 100 kΩ | Recibe 5 V del MT3608 y mide la batería |

[Descargar el esquemático en PDF](../blob/main/hardware/imagenes/Esquematico.pdf)

![Esquemático del wearable háptico](../raw/main/hardware/imagenes/Esquematico.png)
*Esquemático completo: alimentación (J5, divisor de batería), ESP32, indicadores LED, etapa de potencia del motor, sensor HC-SR04 y divisor del ECHO.*
## Lista de componentes



### Asignación de pines del ESP32

| Pin | GPIO | Conectado a | Función |
| --- | --- | --- | --- |
| VIN | — | +5V (J5) | Entrada de 5 V al regulador interno |
| 3V3 | — | Motor y cátodo de D1 | Salida de 3,3 V que alimenta el motor |
| GND (×2) | — | GND | Tierra común |
| D5 | GPIO5 | TRIG del HC-SR04 | Pulso de disparo de 10 µs |
| D18 | GPIO18 | ECHO (por el divisor) | Lectura del eco |
| D19 | GPIO19 | R4 → base de Q1 | PWM del motor |
| D21 | GPIO21 | R5 → LED verde | Motor encendido |
| D22 | GPIO22 | R6 → LED rojo | Motor apagado |
| D34 | GPIO34 (ADC1) | Divisor R7/R8 | Voltaje de la batería |

<!-- Agregar aquí el esquemático: en KiCad (editor de esquemático) → Archivo → Trazar → PDF. Para el PNG: Archivo → Exportar → Imagen PNG, o una captura. Ejemplo:
![Esquemático del wearable háptico](../raw/main/hardware/esquematico.png)
*Esquemático completo: microcontrolador, sensor, divisor del ECHO, etapa de potencia, LEDs y alimentación.* -->

## Diseño de la PCB (layout)

La PCB mide 99 × 58 mm y tiene **todas las pistas en una sola cara** (capa inferior, B.Cu), sin vías ni puentes de alambre.

**Por qué una sola cara:** el taller donde se fabricó no hacía agujeros metalizados. En una placa de doble cara sin metalizar, las pistas de la cara superior solo hacen contacto si se sueldan por arriba. Los pines del ESP32 quedan bajo el plástico de los zócalos, así que habrían quedado desconectados.

**Decisiones de diseño:**

- **Resistencias como puentes:** R1 a R6 van verticales y las pistas de TRIG, ECHO y GND pasan entre sus dos pads. Así se resuelven los cruces de pistas sin una segunda capa.
- **Divisor junto al sensor:** el tramo del ECHO a 5 V mide pocos milímetros; la pista larga hacia el ESP32 ya lleva 3,3 V.
- **ESP32 en zócalos hembra:** se puede retirar para programarlo o reemplazarlo sin desoldar.
- **Pistas de 0,6 mm (señal) y 0,8 mm (potencia)**, con separación mínima de 0,75 mm: aptas para fabricación casera.
- **Componentes THT** soldados por la cara inferior; 4 agujeros de montaje M3.

**Fabricación:** se exportaron los Gerbers de B.Cu y Edge.Cuts y el archivo de taladrado (Excellon) desde KiCad. Los agujeros son de 0,8 mm (resistencias, diodos, transistor y condensador), 0,9 mm (LEDs), 1,0 mm (headers y zócalos) y 3,2 mm (montaje).

<!-- Agregar aquí:
1. Imagen del ruteo: en el editor de PCB, captura de pantalla o Archivo → Exportar → PNG.
2. Imagen 3D: Ver → Visor 3D → Archivo → Exportar imagen actual como PNG.
3. Fotos de la PCB fabricada, con componentes soldados, y con sensor, motor y batería conectados.
Cada imagen con una línea de descripción debajo, en cursiva. -->

### Imágenes de la PCB

![Ruteo de la PCB](../raw/main/hardware/imagenes/PCB.png)
*Ruteo de la PCB de una sola cara: todas las pistas en la capa inferior (B.Cu), sin vías.*

![Vista 3D de la PCB](../raw/main/hardware/imagenes/PCB 3D.png)
*Vista 3D generada en KiCad con los componentes montados.*

![PCB fabricada](../raw/main/hardware/imagenes/PCB fabricada.jpeg)
*PCB fabricada, vista por el lado del cobre, antes de soldar.*

![PCB con componentes soldados](../raw/main/hardware/imagenes/PCB soldada.png)
*PCB con todos los componentes de inserción soldados y el ESP32 en sus zócalos.*

![PCB con sensor, motor y batería conectados](../raw/main/hardware/imagenes/PCB con gafas.jpeg)
*Sistema completo: PCB con el sensor HC-SR04, el motor de vibración y la batería conectados.*

| Cant. | Componente | Referencia |
| --- | --- | --- |
| 1 | ESP32 DevKit V1, 30 pines | U1 |
| 2 | Espadín hembra 1×15, paso 2,54 mm | Zócalos de U1 |
| 1 | Sensor ultrasónico HC-SR04 | U2 (con espadín macho 1×4) |
| 1 | Transistor 2N2222A (TO-92) | Q1 |
| 1 | Diodo 1N4148 | D1 |
| 1 | LED verde 5 mm | D2 |
| 1 | LED rojo 5 mm | D3 |
| 4 | Resistencia 1 kΩ, 1/4 W | R1, R2, R3, R4 |
| 2 | Resistencia 330 Ω, 1/4 W | R5, R6 |
| 2 | Resistencia 100 kΩ, 1/4 W | R7, R8 |
| 1 | Condensador cerámico 100 nF (opcional, no montado) | C1 |
| 1 | Motor de vibración tipo moneda 1030, 3 V | M1 (con espadín macho 1×2) |
| 1 | Elevador MT3608 | Conectado a J5 (espadín macho 1×3) |
| 1 | Batería LiPo 3,7 V, 300 mAh, con adaptador de carga USB | — |

## Alimentación y calibración

1. La batería se conecta a VIN+ y VIN− del MT3608.
2. Antes de conectar la PCB, se gira el potenciómetro del MT3608 hasta medir **5,0 V** entre VOUT+ y VOUT− con el multímetro en voltaje DC.
3. Se conecta VOUT+ a J5 "5V", VOUT− a J5 "GND", y el positivo de la batería a J5 "BAT+".
4. Para cargarla, la batería se desconecta del circuito y se conecta a su adaptador USB.
