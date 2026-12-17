# Código de adquisición de la estación de monitoreo urboambiental

Universidad del Valle, Seccional Cartago. Trabajo de grado de Ingeniería Electrónica 

Este script corre en una Raspberry Pi 4 y lee nueve sensores Rika (serie RK) conectados a un mismo bus RS485 con protocolo Modbus RTU. La Raspberry es el maestro y consulta a los sensores uno por uno, así que no hay colisiones en el bus.

## Qué hace

- Abre el puerto `/dev/ttyS0` a 9600 baudios y recorre los esclavos con ID 1 a 9.
- Lee dirección y velocidad del viento, ruido, temperatura, humedad y presión, PM1.0, PM2.5 y PM10, índice UV, lluvia, radiación solar e iluminancia.
- Marca la dirección del viento como no válida cuando la velocidad está por debajo de 0,5 m/s.
- Si un sensor no responde, deja ese campo como `NaN` y sigue con el siguiente, sin detener el ciclo.
- Guarda una fila por ciclo en un CSV diario (`datos_AAAA-MM-DD.csv`) y fuerza la escritura a disco con `fsync` para no perder datos si se va la energía.

Un ciclo completo dura unos 6,8 s.

## Sensores

| ID | Sensor | Variable |
|---|---|---|
| 1 | RK110-02 | Dirección del viento |
| 2 | RK100-02 | Velocidad del viento |
| 3 | RK300-06 | Ruido |
| 4 | RK330-01 | Temperatura, humedad y presión |
| 5 | RK300-02 | PM1.0, PM2.5, PM10 |
| 6 | RK200-07 | Índice UV |
| 7 | RK400-04 | Lluvia |
| 8 | RK200-04 | Radiación solar |
| 9 | RK210-01 | Iluminancia |

## Cómo se ejecuta

Requiere Python 3 y la librería `minimalmodbus`:

```
pip install minimalmodbus pyserial
python3 adquisicion.py
```

En la estación el script corre como servicio de systemd, para que arranque solo al encender la Raspberry y se reinicie si se detiene. Los CSV se suben a Google Drive cada 30 minutos con rclone, por un módem 4G.

## Resultados

Entre el 8 y el 13 de noviembre de 2026 el sistema registró 20.552 ciclos. De 266.934 transacciones Modbus intentadas respondieron bien el 99,89 %.
