SimDron Web v5.4g — GAMEPAD / STARTRC INPUT
============================================

Objetivo
El demostrador de vuelo acepta ahora:
- Teclado
- Sticks táctiles en celular/tablet
- Gamepad USB / Bluetooth
- STARTRC S8 / control RC USB reconocido por el navegador como joystick

MODE 2
- Stick izquierdo vertical: THROTTLE
- Stick izquierdo horizontal: YAW
- Stick derecho vertical: PITCH
- Stick derecho horizontal: ROLL

PERFILES
AUTO
- Detecta STARTRC por nombre.
- Si el dispositivo usa Gamepad Standard Mapping, usa perfil GAMEPAD.
- Otros joysticks usan un fallback genérico.

GAMEPAD
- axes 0/1 = left stick
- axes 2/3 = right stick

STARTRC
Basado en el orden documentado por STARTRC:
- Roll     Axis 1 -> Gamepad API axis 0
- Pitch    Axis 2 -> Gamepad API axis 1 (invertido)
- Throttle Axis 3 -> Gamepad API axis 2
- Yaw      Axis 4 -> Gamepad API axis 3

La UI muestra el dispositivo detectado y permite forzar:
AUTO / GAMEPAD / STARTRC

IMPORTANTE
- Browsers normally require a button/stick interaction before exposing a gamepad.
- Different USB adapters can enumerate axes differently. The STARTRC profile is
  specifically intended for the documented S8 channel order.
- This patch does not alter the simplified flight dynamics.

ARCHIVOS A REEMPLAZAR
- flight-demo.js
- styles.css
