# Wearable Háptico de Navegación Asistida

## Integrantes

- Martin Alejandro Ospina Teatino
- Cristian Leonardo Caceres
- Tomas Felipe Chacon Diaz

Taller de Ingeniería Electrónica · Facultad de Ingeniería · Universidad Nacional de Colombia · 2026

## Descripción y/o Introducción

Las personas con discapacidad visual usan el bastón blanco para detectar obstáculos a nivel del suelo, pero el bastón no advierte los que están a media altura o elevados: ramas, letreros salientes, espejos de vehículos o marcos de puertas. Estos golpes generan accidentes, desorientación y dependencia de terceros.

Nuestro proyecto es un **wearable de bajo costo**, para llevar en pulsera o cinturón, que detecta obstáculos frontales con ultrasonido y avisa al usuario con **vibración**: entre más cerca está el obstáculo, más fuerte vibra. Así el usuario recibe el aviso por el tacto y conserva libre el oído, que es su principal sentido de orientación.

El sistema usa un **ESP32** como controlador, un sensor ultrasónico **HC-SR04**, un motor de vibración tipo moneda manejado por un transistor **2N2222A**, dos LEDs indicadores y una batería **LiPo** con elevador de voltaje **MT3608**. Todo está montado en una **PCB propia de una sola cara diseñada en KiCad**. El firmware, en **MicroPython**, filtra las lecturas del sensor, clasifica la situación en tres estados (libre, aviso y peligro) y envía la distancia y el nivel de batería por **Bluetooth BLE** a un celular.

## Palabras clave

ESP32 · HC-SR04 · ultrasonido · retroalimentación háptica · PWM · wearable · tecnología asistiva · discapacidad visual · MicroPython · KiCad · Bluetooth BLE · ODS 10 · ODS 11
## Video del proyecto

[![Video del wearable háptico funcionando](https://img.youtube.com/vi/G4mEtKo_FtU/0.jpg)](https://youtube.com/shorts/G4mEtKo_FtU)

*Haz clic en la imagen para ver el video en YouTube. Se muestra el funcionamiento del wearable: la vibración aumenta a medida que el obstáculo se acerca.*