# BLDC Motor Driver

Sensorless BLDC motor controller built on an Arduino UNO — a DIY ESC using back-EMF (BEMF) zero-crossing detection for commutation.

<img src="bldc_1.jpg" width="400"/>
<img src="bldc_2.png" width="400"/>

## How it works

The sketch runs six-step trapezoidal commutation across three half-bridge phases (pins 3–5 for low-side, pins 9–11 for high-side PWM). Instead of hall sensors, it uses the AVR's built-in analog comparator and ADC mux to detect BEMF zero-crossings on the floating phase, triggering commutation via interrupt.

On startup the motor is open-loop forced to spin up, then hands off to the BEMF ISR once it has enough back-EMF to detect. Direction is set at boot via a switch on pin 12. Speed is adjusted at runtime with two buttons (A0 = up, A1 = down), PWM range 50–255.

## Pins

| Function | Pin |
|---|---|
| Phase A/B/C low-side | 3, 4, 5 |
| Phase A/B/C high-side (PWM) | 9, 10, 11 |
| Direction switch | 12 |
| Speed up | A0 |
| Speed down | A1 |

## References

- https://simple-circuit.com/arduino-sensorless-bldc-motor-controller-esc/
- https://www.youtube.com/watch?v=F8l9Z1HGYcU
