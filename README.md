# Robot móvil con 3 servos sobre Raspberry Pi Pico W

![Pico W](https://img.shields.io/badge/Raspberry%20Pi-Pico%20W-A22846?logo=raspberrypi&logoColor=white) ![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?logo=micropython&logoColor=white) ![IoT](https://img.shields.io/badge/IoT-WiFi%20%2B%20JSON-blue)

> *Differential-drive robot with three servos on a Raspberry Pi Pico W (MicroPython): closed-loop straight and turning motion with slotted-disc encoders, smooth interpolated servo moves, and remote commands sent as JSON over a WiFi TCP socket to a publish/subscribe broker, including stored sequences that can be run immediately or scheduled.*

Proyecto del curso **Sistemas Embebidos I** (Ingeniería Electrónica, Universidad Distrital Francisco José de Caldas, 2025). El robot recibe órdenes por red: avanza o gira en lazo cerrado, coloca sus tres servos y ejecuta secuencias guardadas, en el momento o a una hora programada.

## Cómo funciona

```
Broker (TCP, JSON por líneas) ──WiFi──▶ Pico W ──▶ procesar_mensaje()
                                           │
                       ┌───────────────────┼───────────────────┐
                       ▼                   ▼                   ▼
               mover_recto / girar    mover_servos()      secuencias + agenda
               lazo cerrado con       3 servos, 50 Hz     create / add_state /
               encoders ranurados     interpolación       execute_now / schedule
```

| Módulo | Qué hace |
|---|---|
| [`main.py`](main.py) | Conecta al WiFi y al broker, se suscribe a dos tópicos y procesa los mensajes JSON. Gestiona secuencias de estados (crear, borrar, agregar estado, ejecutar ya y programar) y revisa la agenda cada 100 ms con `uselect.poll`. |
| [`robot_pid.py`](robot_pid.py) | Clase `Encoder`, que cuenta flancos con los callbacks de `picozero`. `mover_recto(v, t)` (dm/s) usa un PID por rueda, y `girar(ω, t)` (°/s), un PID sobre la velocidad angular; los dos actualizan cada 0,1 s. Rueda de 7 cm de radio, discos de 20 ranuras y 0,136 m entre ruedas. |
| [`robot_servos.py`](robot_servos.py) | Tres servos por PWM a 50 Hz, con movimiento suave en 40 pasos interpolados y una tabla que limita el rango del tercer servo según la posición del segundo. |
| [`wifi_lib.py`](wifi_lib.py) | Lee la configuración (`CLAVE=VALOR`) de un archivo de texto local y conecta la Pico W al WiFi. El SSID, la contraseña y la IP del broker salen de ese archivo, que no está en el repositorio. |
| [`rtc_lib.py`](rtc_lib.py) | Funciones para sincronizar el RTC por NTP, formatear la fecha y la hora (se imprimen en cada acción de secuencia) y convertir tiempos ISO a epoch. |
| [`picozero_stub.py`](picozero_stub.py) | Esbozo de clases al estilo de `picozero`. Ningún módulo lo importa y no reemplaza a la librería real: el robot usa `picozero`. |

## Protocolo

Cada mensaje es un JSON por línea con `topic` y `data`:

- `UDFJC/emb1/robot2/RPi/state`: estado inmediato. Campos `v` (dm/s), `w` (°/s), los ángulos `alfa0`, `alfa1` y `alfa2`, y `duration` (s). Se ejecutan en serie los servos, el avance y el giro, cada uno durante `duration`.
- `UDFJC/emb1/+/RPi/sequence`: `action` = `create`, `delete`, `add_state`, `execute_now` o `schedule`. Esta última lleva `time` en formato `AAAA-MM-DDTHH:MM:SS`, sin zona horaria.

## Limitaciones y mejoras pendientes

- **Escala del encoder:** la clase `Encoder` cuenta los dos flancos (40 cuentas por vuelta), pero las velocidades se calculan dividiendo entre `RANURAS_DISCO = 20`. Por eso la velocidad medida sale al doble de la real.
- **Velocidad angular en `girar`:** se calcula como `(v_e2 − v_e1)/L` con cuentas sin signo. En un giro sobre el eje las dos ruedas cuentan lo mismo, la ω medida es ≈ 0 y el integrador crece. Debería usarse `(v_e1 + v_e2)/L`. Además, `girar` no satura los comandos de los motores.
- **Derivativo de `mover_recto`:** multiplica el error anterior en vez de la diferencia entre errores, que sí usa `girar`. Conviene usar `KD·(e(k) − e(k−1))`.
- **Hora del RTC:** `main.py` no llama a `sincronizar_rtc()`, que además llama a `conectar_wifi()` sin el nombre del archivo de configuración. Así, las tareas programadas dependen de la hora que tenga el RTC al arrancar. Además, `obtener_fecha_hora_local()` todavía no aplica el desfase UTC−5 que anuncia.
- **Tabla de límites de los servos:** cuando el segundo servo está entre 1 y 14, el mínimo de la tabla es mayor que el máximo.
- El repositorio no incluye el código del broker ni mediciones del desempeño del control.
