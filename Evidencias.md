# Evidencias

Esta página resume lo que pasó durante la integración y el ensamble: los problemas que encontramos, cómo los resolvimos y lo que aprendimos.

## Proceso de integración

| Etapa | Qué pasó | Cómo se resolvió / qué aprendimos |
| --- | --- | --- |
| Elección del proyecto | La primera idea fue un sistema de riego simple | Se descartó por un proyecto con más impacto social: el wearable háptico |
| Pruebas en clase | Se probó en protoboard un LED cuyo brillo variaba con la distancia medida por el HC-SR04 | Validó el esquema de PWM que luego se usó para el motor |
| Diseño de la PCB | La primera PCB era de doble cara, con señales arriba y alimentación abajo | — |
| Fabricación | El taller **no hacía agujeros metalizados**. Sin metalizado, 37 pads de la cara superior (incluidas todas las señales del ESP32) quedaban sin conexión bajo los zócalos | Se **rediseñó a una sola cara**: todas las pistas abajo, sin vías, usando resistencias verticales como puentes para los cruces |
| Gerbers | El DRC mostró advertencias de librería no encontrada, serigrafía recortada y texto pequeño | Ninguna afectaba el cobre; se exportaron solo B.Cu, Edge.Cuts y el taladrado para dejar claro que es una placa de una cara |
| Motor | El motor no arrancaba con ciclos útiles bajos | Se midió la zona muerta (~200 de 1023) y el firmware arranca desde 230 |
| Batería | La propuesta pedía una LiPo de 800 mAh con módulo TP4056 | Se usó una de 300 mAh que trae su propio adaptador de carga USB; el TP4056 dejó de ser necesario |
| Elevador MT3608 | Viene de fábrica con un voltaje de salida desconocido, que podía dañar el sensor y el ESP32 | Se calibró a 5,0 V con el multímetro **antes** de conectarlo a la PCB |
| ESP32 | Soldarlo directo impediría retirarlo | Se montó en zócalos hembra; se soldaron todos los pines por resistencia mecánica y se revisó continuidad entre GND–VIN y GND–3V3 |
| Archivos de KiCad | La PCB se llamaba distinto al esquemático y KiCad no los reconocía como un mismo proyecto | Se renombraron los tres archivos con el mismo nombre base |

## Aciertos

- El divisor resistivo protege el pin del ESP32 de los 5 V del sensor y quedó a pocos milímetros del conector del HC-SR04.
- El filtrado, la histéresis y la rampa hacen que la vibración sea estable y suave, sin titileos.
- El `try / finally` del firmware deja todo apagado si el programa se detiene.
- Usar zócalos permite reprogramar o cambiar el ESP32 sin desoldar.

## Desaciertos y pendientes

- La autonomía con 300 mAh es de cerca de 1 hora, no las 4 horas planteadas inicialmente, esto depende completamente de la capacidad de la bateria en mAh.

- La propuesta planteaba pulsos más rápidos según la distancia; el firmware actual solo varía la intensidad.

<!-- Agregar fotos o videos del proceso (soldadura, calibración del MT3608, pruebas en protoboard, la PCB funcionando), cada uno con una línea de descripción. -->

## Drive con videos e imagenes del proyecto:

https://drive.google.com/drive/folders/1PAWTKHCZwBfAuEPPM1B_ztStIEuMo2Ee?usp=drive_link
