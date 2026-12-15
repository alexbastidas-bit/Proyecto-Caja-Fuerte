# SafeGuard

Prototipo de fin de curso de una caja fuerte domótica con **ESP32**, cerradura eléctrica de 12 V y avisos al móvil. Estado actual: diseño y planificación de pruebas.

## Entrega

[Ver Memoria Caja Fuerte (PDF)](Memoria%20Caja%20Fuerte.pdf) · [Descargar Word editable](Memoria%20Caja%20Fuerte.docx)

### Índice de prácticas

| Punto | Apartado | Páginas del PDF |
| --- | --- | --- |
| P01 | Idea y propuesta inicial | 2 |
| P02 | Viabilidad técnica, tecnológica y económica | 3 |
| P03 | Diagrama de bloques y arquitectura | 4 |
| P04 | Esquema eléctrico y simulación | 5–8 |
| P05 | Planificación y diagrama de Gantt | 9 |
| P06 | Materiales, presupuesto, prevención y residuos | 10–11 |

La portada del PDF tiene enlaces a cada práctica. El anexo de viabilidad empieza en la página 12.

Archivos editables de la P04: [esquema de KiCad](P04/SafeGuard_P04.kicad_sch) y [modelo ngspice](P04/SafeGuard_P04.cir). La captura y las gráficas están en el Word.

## Funcionamiento previsto

1. El HC-SR04 detecta presencia cerca de la caja.
2. Para abrir, se presenta una tarjeta autorizada al lector RC522 y se introduce una secuencia con el joystick.
3. El ESP32 acciona la cerradura comercial de 12 V mediante una etapa de potencia con un pulso limitado.
4. Después de tres intentos fallidos se activa la alarma y el acceso se bloquea temporalmente. El contacto magnético, la LDR y el sensor de vibración supervisan la puerta, la entrada de luz y los golpes.

La OLED muestra los mensajes de acceso, cierre y alarma. Blynk muestra el estado y envía avisos por Wi-Fi. La apertura se realiza desde la caja y la alarma local debe funcionar también sin internet.

## Diseño y montaje

La memoria plantea una carcasa impresa en 3D con la impresora del centro. Las dimensiones iniciales de **35 × 30 × 30 cm** se ajustarán al volumen útil de la impresora y al montaje. El coste del filamento queda pendiente de confirmar. El reparto de pines se validará cuando se elija la placa exacta. La entrada ECHO del HC-SR04 requiere adaptación de nivel antes de conectarse al ESP32.

## Plan de trabajo

- [ ] Validar la placa, la alimentación y las conexiones de los módulos.
- [ ] Probar la lectura RFID, el joystick y los mensajes de la OLED.
- [ ] Montar la cerradura y verificar el pulso de apertura y su duración.
- [ ] Integrar los sensores, la alarma local y el bloqueo tras tres fallos.
- [ ] Configurar Blynk y verificar los avisos con Wi-Fi y la alarma local sin conexión.
- [ ] Montar la estructura y registrar los resultados de las pruebas.

## Criterios de prueba

| Prueba | Resultado esperado |
| --- | --- |
| Tarjeta autorizada y combinación correcta | La cerradura recibe el pulso de apertura. |
| Tres intentos fallidos | Se activa la alarma y el acceso queda bloqueado temporalmente. |
| Apertura inesperada, entrada de luz o golpes | Se registra la alerta y se activa el aviso correspondiente. |
| Fin del pulso de apertura | La salida de mando vuelve al estado de reposo. |
| Pérdida de Wi-Fi | El control de acceso y la alarma local siguen funcionando. |

Proyecto educativo en fase de prototipo.
