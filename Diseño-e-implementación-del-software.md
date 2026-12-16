# Diseño e implementación del software

El firmware está escrito en **MicroPython** y corre en el ESP32 como `main.py`. Está en [`firmware/main.py`](https://github.com/chacontf/ProyectoTII-2026/blob/main/firmware/main.py) y las pruebas unitarias en [`firmware/pruebas/`](https://github.com/chacontf/ProyectoTII-2026/tree/main/firmware/pruebas).

## Diagrama de flujo del programa principal

El programa repite este ciclo cada 40 ms, unas 25 veces por segundo. Las tareas lentas (batería y BLE) se hacen con cronómetros, sin detener el ciclo.

```mermaid
flowchart TD
    I(["Inicio: configura pines, PWM, ADC y BLE"]) --> M["Medir distancia con el HC-SR04"]
    M --> F["Filtrar: tolerancia a fallos,<br/>mediana y promedio asimétrico"]
    F --> S["Actualizar estado:<br/>LIBRE, AVISO o PELIGRO"]
    S --> O["Calcular nivel objetivo (0 a 1)"]
    O --> R["Rampa: subir rápido, bajar lento"]
    R --> P["Aplicar PWM al motor<br/>y encender el LED correspondiente"]
    P --> B{"¿Pasaron 2 s desde<br/>la última lectura de batería?"}
    B -- Sí --> BB["Leer batería (D34)"]
    BB --> C
    B -- No --> C{"¿Pasó 1 s desde<br/>el último envío BLE?"}
    C -- Sí --> CC["Enviar distancia y batería por BLE"]
    CC --> W
    C -- No --> W["Esperar 40 ms"]
    W --> M
```

## Máquina de estados

El sistema siempre está en uno de tres estados. Los límites de salida son 5 cm mayores que los de entrada (histéresis), para que el aviso no titile cuando el obstáculo está justo en un límite.

```mermaid
stateDiagram-v2
    [*] --> LIBRE
    LIBRE --> AVISO: distancia menor a 60 cm
    LIBRE --> PELIGRO: distancia menor a 20 cm
    AVISO --> PELIGRO: distancia menor a 20 cm
    AVISO --> LIBRE: distancia mayor a 65 cm o sin eco
    PELIGRO --> AVISO: distancia mayor a 25 cm
    PELIGRO --> LIBRE: sin eco
```

| Estado | Nivel de vibración | LED |
| --- | --- | --- |
| LIBRE | 0 (motor apagado) | Rojo |
| AVISO | Proporcional: 0 a 60 cm, 1 a 20 cm, con nivel = (60 − d) / 40 | Verde mientras el motor vibra |
| PELIGRO | 1 (máximo) | Verde |

## Partes principales del código

| Función | Qué hace |
| --- | --- |
| `medir_una_vez()` | Pulso de 10 µs en TRIG, mide la duración del ECHO (límite de 30 ms) y calcula d = t × 0,0343 / 2 cm. Descarta lecturas fuera de 2–400 cm |
| `actualizar_distancia()` | Tolera hasta 3 ecos perdidos seguidos; usa la mediana de las 3 últimas lecturas; filtra con α = 0,8 cuando algo se acerca (reacción rápida) y α = 0,5 cuando se aleja |
| `actualizar_estado(d)` | Máquina de estados con histéresis de 5 cm |
| `calcular_objetivo(d)` | Convierte el estado y la distancia en un nivel de 0 a 1 |
| `acercar(actual, objetivo)` | Rampa: de 0 a 1 en unos 150 ms y de 1 a 0 en unos 500 ms |
| `aplicar_salidas(n)` | Convierte el nivel en duty de 230 a 1023 (230 = zona muerta del motor) y actualiza los LEDs |
| `leer_bateria()` | Promedia 8 lecturas calibradas del ADC, multiplica por 2 por el divisor y calcula el porcentaje entre 3,3 V y 4,2 V |
| `BLEUart` | Servicio Bluetooth Nordic UART con el nombre "Wearable-UNAL" |
| `try / finally` | Apaga motor, LEDs y Bluetooth si el programa se detiene o falla |

## Pruebas unitarias de sensores y actuadores

Cada script prueba una sola pieza. Se ejecuta desde Thonny con el ESP32 conectado por USB.

### Sensor HC-SR04 — `prueba_sensor.py`

Imprime la distancia cada 200 ms para compararla con una cinta métrica.

```python
from machine import Pin, time_pulse_us
from time import sleep_us, sleep_ms

TRIG = Pin(5, Pin.OUT)    # D5  -> TRIG
ECHO = Pin(18, Pin.IN)    # D18 <- ECHO (por el divisor 3 x 1 kΩ)

def medir_cm():
    TRIG.value(0); sleep_us(2)
    TRIG.value(1); sleep_us(10)          # pulso de disparo de 10 µs
    TRIG.value(0)
    t = time_pulse_us(ECHO, 1, 30000)    # duración del eco, máximo 30 ms
    if t < 0:
        return None                      # no llegó eco
    return t * 0.0343 / 2                # cm (ida y vuelta)

while True:
    d = medir_cm()
    print("sin eco" if d is None else "{:.1f} cm".format(d))
    sleep_ms(200)
```

### Motor de vibración — `prueba_motor.py`

Sube el ciclo útil en pasos de 50 para encontrar la zona muerta: el valor a partir del cual el motor empieza a vibrar.

```python
from machine import Pin, PWM
from time import sleep_ms

motor = PWM(Pin(19), freq=1000, duty=0)   # D19 -> R4 -> base de Q1

try:
    for duty in range(0, 1024, 50):
        motor.duty(duty)
        print("duty =", duty, "({:.0f} %)".format(duty / 1023 * 100))
        sleep_ms(1500)
    motor.duty(1023)
    print("duty = 1023 (100 %)")
    sleep_ms(1500)
finally:
    motor.duty(0)
    print("Motor apagado")
```

### LEDs — `prueba_leds.py`

Alterna el LED verde y el rojo cada medio segundo.

```python
from machine import Pin
from time import sleep_ms

verde = Pin(21, Pin.OUT)   # D21 -> R5 -> LED verde
rojo = Pin(22, Pin.OUT)    # D22 -> R6 -> LED rojo

for i in range(10):
    verde.value(1); rojo.value(0)
    sleep_ms(500)
    verde.value(0); rojo.value(1)
    sleep_ms(500)

verde.value(0); rojo.value(0)
print("Prueba de LEDs terminada")
```

### Medición de batería — `prueba_bateria.py`

Imprime el voltaje calculado para compararlo con el multímetro.

```python
from machine import Pin, ADC
from time import sleep_us, sleep_ms

adc = ADC(Pin(34))
adc.atten(ADC.ATTN_11DB)          # rango de lectura hasta ~3,3 V en el pin

while True:
    total = 0
    for _ in range(8):
        total += adc.read_uv()
        sleep_us(200)
    v_pin = total / 8 / 1_000_000
    v_bat = v_pin * 2             # x2 por el divisor 100 kΩ / 100 kΩ
    print("Pin D34: {:.3f} V  ->  batería: {:.2f} V".format(v_pin, v_bat))
    sleep_ms(1000)
```

## Interacción con otras interfaces: Bluetooth BLE

El ESP32 publica el servicio **Nordic UART (NUS)** con el nombre **Wearable-UNAL**. Cada segundo envía por la característica TX un mensaje de hasta 20 bytes:

```
D:35.2 B:3.95V 72%     <- distancia 35,2 cm, batería 3,95 V (72 %)
D:-- B:USB             <- sin obstáculo, alimentado por USB
```

| Elemento | UUID | Dirección |
| --- | --- | --- |
| Servicio NUS | `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` | — |
| TX | `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` | ESP32 → celular (lectura y notificación) |
| RX | `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` | Celular → ESP32 (reservado para ajustes futuros) |

**Cómo leerlo en el celular:**

1. Instalar **Serial Bluetooth Terminal** (Android) o **nRF Connect for Mobile** (Android e iPhone).
2. En Serial Bluetooth Terminal: menú → Devices → Bluetooth LE → Scan → **Wearable-UNAL**. Los mensajes aparecen solos cada segundo.
3. En nRF Connect: Scan → Connect → Nordic UART Service → activar notificaciones en TX y mostrar el valor como texto (UTF-8).

## Otras herramientas usadas

| Herramienta | Uso |
| --- | --- |
| MicroPython | Lenguaje del firmware del ESP32 |
| Thonny | Cargar `main.py`, ejecutar las pruebas y ver la consola |
| KiCad | Esquemático, PCB, Gerbers y visor 3D |
| draw.io | Diagrama de bloques del sistema |
| Serial Bluetooth Terminal / nRF Connect | Lectura de los datos BLE en el celular |
