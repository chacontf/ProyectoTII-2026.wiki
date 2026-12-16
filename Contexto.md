# Contexto

## Problemática

En las ciudades, las personas con discapacidad visual enfrentan barreras constantes para moverse de forma autónoma. El bastón blanco es efectivo para el suelo, pero no detecta obstáculos aéreos o a media altura (ramas, letreros que sobresalen, espejos de vehículos, marcos de puertas). Esto causa golpes en la cabeza y el torso, desorientación y dependencia de acompañantes.

**Marco de referencia global (ODS):**

- **ODS 10 – Reducción de las desigualdades:** una solución asistiva accesible y de bajo costo favorece la inclusión y la autonomía de las personas con discapacidad.
- **ODS 11 – Ciudades y comunidades sostenibles:** contribuye a espacios públicos más inclusivos y seguros para personas con percepción reducida.

## Objetivos

**Objetivo general:** diseñar y construir un prototipo wearable que detecte obstáculos frontales y avise al usuario mediante vibración proporcional a la distancia.

**Objetivos específicos:**

1. Medir la distancia a obstáculos frontales con un sensor ultrasónico en un rango de 2 a 400 cm.
2. Variar la intensidad de la vibración mediante PWM de forma inversamente proporcional a la distancia.
3. Diseñar y fabricar una PCB propia que integre el controlador, el sensor, la etapa de potencia y la alimentación.
4. Alimentar el sistema con una batería recargable para que sea portátil.
5. Transmitir la distancia y el nivel de batería por Bluetooth BLE a un dispositivo móvil.

## Alcance

**El prototipo incluye:**

- Detección de obstáculos frontales con un solo sensor HC-SR04.
- Tres niveles de aviso: libre (más de 60 cm), aviso (20–60 cm, vibración proporcional) y peligro (menos de 20 cm, vibración máxima).
- Indicadores LED de estado del motor.
- Medición del nivel de batería y envío de datos por BLE.
- PCB de una sola cara fabricada y soldada.

**Queda por fuera de esta versión:**

- Detección lateral o en varias direcciones (un solo sensor de haz cónico).
- Carcasa definitiva resistente al agua.
- Autonomía de una jornada completa (la batería actual da cerca de 1 hora).
- Certificaciones médicas o electromagnéticas.

## Ruta del proyecto (roadmap)

| # | Etapa | Resultado |
| --- | --- | --- |
| 1 | Definición de la idea | Se descartó un sistema de riego y se eligió el wearable háptico |
| 2 | Propuesta | Documento con problemática, ODS, arquitectura, requerimientos (RF/RNF) y modelo de negocio |
| 3 | Pruebas en clase | Montaje en protoboard: ESP32 + HC-SR04 + LED con intensidad variable por PWM |
| 4 | Diseño electrónico | Esquemático y PCB en KiCad |
| 5 | Rediseño de la PCB | Paso de doble cara a una sola cara, porque el taller no metalizaba agujeros |
| 6 | Fabricación y montaje | PCB fabricada, componentes soldados, elevador calibrado a 5 V |
| 7 | Firmware | Programa en MicroPython con filtrado, estados, rampa, batería y BLE |
| 8 | Documentación | Informe, diagrama de bloques y esta wiki |

<!-- Si el curso pide fechas, agrega una columna "Fecha" con las fechas reales de cada etapa. -->
