# Conclusiones y recomendaciones

## Conclusiones

- El prototipo demuestra que un dispositivo de bajo costo puede advertir obstáculos a media altura con retroalimentación táctil proporcional a la distancia, sin ocupar el oído del usuario.
- Cada decisión del circuito responde a un límite real: el divisor protege al ESP32 de los 5 V del sensor, el transistor entrega la corriente que un pin no puede dar, y el diodo protege al transistor de los picos inductivos del motor.
- Adaptar la PCB a una sola cara mostró que el diseño debe partir de las capacidades reales de fabricación. Usar los componentes como puentes evitó vías y alambres.
- El firmware convierte una medición ruidosa en un aviso estable gracias al filtrado, la histéresis y la rampa, y empieza a vibrar en el primer ciclo después de detectar el obstáculo (menos de 100 ms).
- La principal limitación es la autonomía: con 300 mAh dura cerca de 1 hora.

## Recomendaciones para trabajos futuros

- Usar una batería de 800 mAh o más para cumplir las 4 horas de autonomía.
- Probar y documentar la conexión BLE, y usar el canal RX para ajustar los umbrales desde el celular.
- Agregar patrones de pulsos (más rápidos al acercarse) para diferenciar mejor el aviso del peligro.
- Diseñar una carcasa impresa en 3D con orificios para el sensor, contacto del motor con la piel y protección contra sudor.
- Medir formalmente el error del sensor contra una cinta métrica cada 10 cm (RF1) y pesar el conjunto (RNF2).
- Agregar más sensores (laterales o LiDAR de bajo costo) para cubrir más direcciones.
- Reemplazar el motor ERM por un LRA con driver DRV2605L para una respuesta más rápida y patrones más finos.
- En una versión comercial: PCB multicapa con componentes SMD y fabricación con agujeros metalizados.

## Referentes

- Hoja de datos del sensor ultrasónico HC-SR04.
- Hoja de datos del ESP32 (Espressif Systems) y pinout del ESP32 DevKit V1 de 30 pines.
- Hojas de datos del transistor 2N2222A, del diodo 1N4148 y del elevador MT3608.
- Documentación de MicroPython para ESP32: [docs.micropython.org/en/latest/esp32/quickref.html](https://docs.micropython.org/en/latest/esp32/quickref.html).
- Documentación de KiCad: [docs.kicad.org](https://docs.kicad.org).
- Especificación del servicio Nordic UART Service (NUS) para Bluetooth Low Energy.
- Objetivos de Desarrollo Sostenible de las Naciones Unidas (ODS 10 y 11).
- Contenidos y prácticas del curso Taller de Ingeniería Electrónica, Universidad Nacional de Colombia.
