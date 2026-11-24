## Electrical Specifications of 3D Printer Components

| # | Part | Qty | Operating Voltage | Approx. Current | Power Consumption |
|---|------|:---:|-------------------|----------------:|------------------:|
| 1 | Heated Bed (MK2B / MK3 Aluminum) | 1 | 12V | 10 A | 120 W |
| 2 | LCD Display | 1 | 5V | 100–300 mA | 0.5–1.5 W |
| 3 | NEMA 17 Stepper Motor (Extruder) | 1 | 12V / 24V driver supply | Driver-dependent | 5–10 W |
| 4 | Hotend Thermistor (NTC 3950) | 1 | 3.3V / 5V | Very low | Negligible |
| 5 | ESP32 Control Board | 1 | 3.3V / 5V input | 100–300 mA | 0.5–1.5 W |
| 6 | Heat-break Cooling Fan | 1 | 12V | 0.17 A | 2 W |
| 7 | NEMA 17 Stepper Motor (Z-axis) | 2 | 12V / 24V driver supply | Driver-dependent | 10–20 W |
| 8 | MicroSD Module | 1 | 3.3V / 5V | 20–100 mA | 0.1–0.5 W |
| 9 | E3D V6 Clone Hotend (40W Heater Cartridge) | 1 | 12V | 3.33 A | 40 W |
| 10 | Endstop Switches (X, Y, Z) | 3 | 3.3V / 5V | Very low | Negligible |
| 11 | NEMA 17 Stepper Motor (X-axis) | 1 | 12V / 24V driver supply | Driver-dependent | 5–10 W |
| 12 | Power Supply Losses | 1 | AC to DC | Load-dependent | Approx. 10–15% |
| 13 | Part Cooling Fan | 1 | 12V | 0.17 A | 2 W |
| 14 | NEMA 17 Stepper Motor (Y-axis) | 1 | 12V / 24V driver supply | Driver-dependent | 5–10 W |

# Total Power Consumption of Each Component

| **Component group** | **Estimated power** |
|---------------------|--------------------:|
| Two cooling fans | 3–4 W |
| Five stepper motors (X, Y, dual Z, Extruder) | 30–48 W |
| Sensors and endstops | 0.2–1 W |
| Hotend heater (12 V, 40 W) | 40 W |
| Control electronics (ESP32, LCD, MicroSD) | 3–5 W |
| **Total** | **76.2–98 W** |


MOTOR SIZING OF FDM 3D PRINTER

Build Volume = 184 × 184 × 184 mm

1. STEP ANGLE

Number of steps per revolution = 200

Step angle = 360 / 200

Step angle = 1.8 degree


2. X - AXIS MOTOR SIZING

Voltage = 24 V
Step angle = 1.8 degree
Steps per revolution = 200

Moving mass (m) = 0.35 kg
Acceleration (a) = 1 m/s²

Number of pulley teeth = 16
Belt pitch = 2 mm
Safety factor = 1.5

Circumference = Number of teeth × Belt pitch

= 16 × 2

= 32 mm

Pulley radius = Circumference / (2 × 3.14)

= 32 / (2 × 3.14)

= 5.09 mm

Force = Mass × Acceleration

F = 0.35 × 1

F = 0.35 N

Torque = Force × Radius

T = 0.35 × 5.09

T = 1.7815 Nmm

T = 0.178 Ncm

Required torque = 0.178 × 1.5

Required torque = 0.267 Ncm


3. Y - AXIS MOTOR SIZING

Voltage = 24 V
Step angle = 1.8 degree
Steps per revolution = 200

Moving mass (m) = 0.8 kg
Acceleration (a) = 1 m/s²

Number of pulley teeth = 16
Belt pitch = 2 mm
Pulley radius = 5.09 mm
Safety factor = 1.5

Force = Mass × Acceleration

F = 0.8 × 1

F = 0.8 N

Torque = Force × Radius

T = 0.8 × 5.09

T = 4.072 Nmm

T = 0.4072 Ncm

Required torque = 0.4072 × 1.5

Required torque = 0.6108 Ncm


4. Z - AXIS MOTOR SIZING

Voltage = 24 V
Step angle = 1.8 degree
Steps per revolution = 200

Total moving mass = 1.5 kg
Number of Z-axis motors = 2

Lead screw lead = 8 mm/revolution
Lead screw efficiency = 30% = 0.30

Gravity = 9.81 m/s²
Safety factor = 1.5

Total force = Mass × Gravity

F = 1.5 × 9.81

F = 14.715 N

Force per motor = 14.715 / 2

F = 7.3575 N

Torque = (Force × Lead) / (2 × 3.14 × Efficiency)

T = (7.3575 × 0.008) / (2 × 3.14 × 0.30)

T = 0.0312 Nm

T = 3.12 Ncm

Required torque = 3.12 × 1.5

Required torque = 4.68 Ncm per motor


5. EXTRUDER MOTOR SIZING

Voltage = 24 V
Step angle = 1.8 degree
Steps per revolution = 200

Filament diameter = 1.75 mm
Filament pushing force = 10 N

Drive gear radius = 5 mm
Safety factor = 1.5

Torque = Force × Radius

T = 10 × 5

T = 50 Nmm

T = 5 Ncm

Required torque = 5 × 1.5

Required torque = 7.5 Ncm


6. FINAL MOTOR SIZING SUMMARY

X-axis = 0.267 Ncm

Y-axis = 0.6108 Ncm

Z-axis = 4.68 Ncm per motor

Extruder = 7.5 Ncm


7. MOTOR SELECTION

Selected motor = NEMA 17 Stepper Motor

Holding torque = Approximately 40 Ncm

Step angle = 1.8 degree

Steps per revolution = 200

Supply voltage = 24 V through suitable stepper driver

Total number of motors = 5

X-axis = 1 motor
Y-axis = 1 motor
Z-axis = 2 motors
Extruder = 1 motor
