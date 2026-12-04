SimDron Web v5.4h — CONTROLLER CALIBRATION
===========================================

Se agrega al demostrador:
- Inversión manual por eje:
  INV ROLL
  INV PITCH
  INV THR
  INV YAW

- Botón CALIBRATE CONTROLLER
  Secuencia:
  1. Throttle arriba
  2. Yaw derecha
  3. Pitch adelante
  4. Roll derecha

El objetivo de la calibración es detectar el sentido de cada eje.
El mapeo de ejes sigue dependiendo del perfil seleccionado:
AUTO / GAMEPAD / STARTRC.

Esto permite corregir fácilmente:
- gamepads con signo invertido
- STARTRC S8
- adaptadores USB que reporten sentidos distintos

ACRO
No se modifica la física actual.
El modo ACRO del demostrador sigue siendo una representación conceptual simplificada,
adecuada para dar una noción básica del comportamiento sin pretender reemplazar
la simulación física completa de SimDron.

REEMPLAZAR
- flight-demo.js
- styles.css
