# Diseño de la solución

## Diagrama de caja negra

Visto desde afuera, el wearable recibe la distancia al obstáculo y energía de la batería, y entrega vibración, una indicación visual y datos al celular.

```mermaid
flowchart LR
    E1["Distancia al obstáculo<br/>(eco ultrasónico)"] --> W["Wearable háptico"]
    E2["Energía<br/>(batería LiPo 3,7 V)"] --> W
    W --> S1["Vibración proporcional<br/>a la cercanía"]
    W --> S2["Indicación visual<br/>LED verde / rojo"]
    W --> S3["Datos por BLE<br/>distancia y batería"]
```

## Diagrama tecnológico

Cada bloque muestra el componente real y cada flecha la señal o el voltaje que viaja entre ellos, con el pin del ESP32 que usa.

```mermaid
flowchart LR
    BAT["Batería LiPo<br/>3,7 V · 300 mAh"] --> MT["Elevador MT3608<br/>ajustado a 5,0 V"]
    MT -->|"5 V (VIN)"| ESP["ESP32 DevKit V1"]
    MT -->|"5 V"| HC["Sensor HC-SR04"]
    ESP -->|"TRIG (D5)"| HC
    HC -->|"ECHO 5 V"| DIV["Divisor R1 + R2 + R3<br/>5 V a 3,33 V"]
    DIV -->|"ECHO 3,3 V (D18)"| ESP
    ESP -->|"PWM (D19)"| Q["Driver: 2N2222A + R4<br/>+ diodo 1N4148"]
    Q --> M["Motor de vibración<br/>tipo moneda 3 V"]
    ESP -->|"3,3 V (pin 3V3)"| M
    ESP -->|"D21 / D22"| L["LEDs verde / rojo"]
    BAT -->|"BAT+ por divisor R7/R8 (D34)"| ESP
    ESP -.->|"Bluetooth BLE"| CEL["Celular<br/>(app de terminal BLE)"]
```

El diagrama de bloques completo, con el entorno, las perturbaciones y la leyenda de colores, está en el repositorio: [`docs/Diagrama wearable haptico v2.drawio.svg`](../blob/main/docs/Diagrama%20wearable%20haptico%20v2.drawio.svg). Se puede abrir y editar en draw.io.

## Diagrama de flujo general (interacción con el usuario)

```mermaid
flowchart TD
    A(["El usuario enciende el wearable<br/>y camina"]) --> B["El sensor mide la distancia<br/>unas 25 veces por segundo"]
    B --> C{"¿Hay un obstáculo<br/>a menos de 60 cm?"}
    C -- No --> D["Motor quieto · LED rojo"]
    D --> B
    C -- Sí --> E{"¿Está a menos<br/>de 20 cm?"}
    E -- No --> F["Vibración proporcional:<br/>más cerca, más fuerte · LED verde"]
    E -- Sí --> G["Vibración máxima · LED verde"]
    F --> H["El usuario se detiene<br/>o esquiva el obstáculo"]
    G --> H
    H --> B
```

## Impacto ambiental y acciones de mitigación

| Impacto | Acción de mitigación |
| --- | --- |
| **Batería LiPo:** contiene litio y electrolitos; mal desechada contamina y puede incendiarse | Entregarla al final de su vida útil en un punto de recolección posconsumo de pilas y baterías; no perforarla ni tirarla a la basura común |
| **Residuos electrónicos:** la PCB y los módulos se convierten en chatarra electrónica | El ESP32 va en zócalos y se puede reutilizar en otro proyecto; los componentes son de inserción (THT), fáciles de desoldar y reparar |
| **Fabricación de la PCB:** el grabado químico del cobre genera residuos | PCB de una sola cara y tamaño reducido (99 × 58 mm), que minimiza el cobre removido; los residuos del grabado deben neutralizarse y entregarse a un gestor autorizado |
| **Consumo energético** | Bluetooth BLE (bajo consumo); motor apagado cuando no hay obstáculo; batería recargable en lugar de pilas desechables |
| **Carcasa (futura)** | Usar PLA, que es biodegradable en condiciones industriales, o TPU reciclable, e imprimir solo el volumen necesario |
