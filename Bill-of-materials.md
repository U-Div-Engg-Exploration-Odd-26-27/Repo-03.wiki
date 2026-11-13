# 3D printer electronics: Bill of materials

`ESP32 + 2 drivers from college` · `12V` · `5 × NEMA 17` · `E3D V6 clone`

## 1. Motion and Extrusion Components

| # | Part | Qty | Notes | Unit price | Line total |
|---|------|:---:|-------|-----------:|-----------:|
| 1 | NEMA 17 stepper motor (1.5–1.7A, 42mm) | 5 | X, Y, Extruder, and two Z motors (dual Z axis) | ₹700 | ₹3,500 |
| 2 | A4988 stepper driver with heatsink | 3 (+1 spare) | The college kit supplies 2 motor driver modules, so you only buy 3 more for 5 motors | ₹120 | ₹480 |
| 3 | Mechanical endstop switch (with cable) | 3 | X, Y, Z homing | ₹40 | ₹120 |
| | **Subtotal** | | | | **₹4,100** |

## 2. Temperature Components

| # | Part | Qty | Notes | Unit price | Line total |
|---|------|:---:|-------|-----------:|-----------:|
| 4 | E3D V6 clone hotend kit (12V, 40W heater cartridge) | 1 | Check that it includes heater, thermistor, heatsink, 0.4mm nozzle, and fan | ₹1,100 | ₹1,100 |
| 5 | Heated bed, 12V (MK2B or MK3 aluminum, 220×220mm) | 1 | Draws about 10A | ₹900 | ₹900 |
| 6 | Thermistor, 100K NTC 3950 | 2 (+1 spare) | One for the hotend, one for the bed | ₹70 | ₹210 |
| 7 | IRLZ44N MOSFET | 1 | Hotend switch (about 3.3A is fine) | ₹40 | ₹40 |
| | **Subtotal** | | | | **₹2,250** |

## 3. Materials

| # | Part | Qty | Notes | Unit price | Line total |
|---|------|:---:|-------|-----------:|-----------:|
| 8 | PLA filament (1.75mm) | 1 | 1 kg spool for test prints | ₹700 | ₹700 |
| | **Subtotal** | | | | **₹700** |

### Estimated total (items 1–8, including spares): **₹7,050**