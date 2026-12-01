# SafeGuard

Prototipo de fin de curso de una caja fuerte domótica con **ESP32**, cierre motorizado y avisos al móvil. Estado actual: diseño y planificación de pruebas.

## Funcionamiento previsto

1. El HC-SR04 detecta presencia cerca de la caja.
2. Para abrir, se presenta una tarjeta autorizada al lector RC522 y se introduce una secuencia con el joystick.
3. El ESP32 acciona el motorreductor. Dos finales de carrera indican las posiciones del cerrojo. Si el recorrido se atasca o supera el tiempo permitido, el motor se detiene y se genera un aviso.
4. Después de tres intentos fallidos se activa la alarma y el acceso se bloquea temporalmente. El contacto magnético, la LDR y el sensor de vibración supervisan la puerta, la entrada de luz y los golpes.

La OLED muestra los mensajes de acceso, cierre y alarma. Blynk muestra el estado y envía avisos por Wi-Fi. La apertura se realiza desde la caja y la alarma local debe funcionar también sin internet.

## Diseño y montaje

La memoria plantea una caja de acero de **35 × 30 × 30 cm** como punto de partida, con puerta reforzada, cerrojo metálico y OLED detrás de metacrilato. El motor usa un driver y una fuente dimensionada para el montaje. El reparto de pines se validará cuando se elija la placa exacta. La entrada ECHO del HC-SR04 requiere adaptación de nivel antes de conectarse al ESP32.

## Plan de trabajo

- [ ] Validar la placa, la alimentación y las conexiones de los módulos.
- [ ] Probar la lectura RFID, el joystick y los mensajes de la OLED.
- [ ] Montar el cerrojo y probar ambos finales de carrera y la parada por tiempo máximo.
- [ ] Integrar los sensores, la alarma local y el bloqueo tras tres fallos.
- [ ] Configurar Blynk y verificar los avisos con Wi-Fi y la alarma local sin conexión.
- [ ] Montar la estructura y registrar los resultados de las pruebas.

## Criterios de prueba

| Prueba | Resultado esperado |
| --- | --- |
| Tarjeta autorizada y combinación correcta | El cerrojo se mueve hasta el final de carrera de apertura. |
| Tres intentos fallidos | Se activa la alarma y el acceso queda bloqueado temporalmente. |
| Apertura inesperada, entrada de luz o golpes | Se registra la alerta y se activa el aviso correspondiente. |
| Cerrojo detenido durante el recorrido | El motor se detiene al alcanzar el tiempo máximo y se registra el fallo. |
| Pérdida de Wi-Fi | El control de acceso y la alarma local siguen funcionando. |

Proyecto educativo en fase de prototipo.
