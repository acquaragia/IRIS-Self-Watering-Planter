# IRIS — Self-Watering Planter

An Arduino-based automatic watering system for a single planter.  
IRIS detects dry soil via a capacitive moisture sensor and delivers water from an integrated reservoir using a relay-switched DC pump.

---

## Overview

| Aspect | Details |
|--------|---------|
| **Controller** | Arduino UNO R3 |
| **Sensor** | Capacitive soil moisture sensor (digital output, adjustable threshold) |
| **Actuator** | 9 V mini DC pump, switched via relay module |
| **Power** | USB (Arduino + sensor + relay logic) + 9 V battery (pump) |
| **Control logic** | 2 s pump pulse → 5 s pause → re-read sensor |

---

## Repository Structure

```
.
├── IRIS_Self_Watering_Planter.tex   # LaTeX source (compile with pdfLaTeX)
├── IRIS_Self_Watering_Planter.pdf   # Compiled report
├── figures/
│   ├── iris_assembled.png           # CAD assembled view
│   └── iris_exploded.png            # CAD exploded view
└── .gitignore
```

---

## Building the Report

Requires a TeX distribution (TeX Live, MiKTeX, etc.) with `pdfLaTeX`.

```bash
pdflatex IRIS_Self_Watering_Planter.tex
```

The document uses only standard packages (`geometry`, `tikz`, `booktabs`, `tabularx`, `listings`, `hyperref`, `fancyhdr`, `xcolor`, `graphicx`) and TikZ libraries (`arrows.meta`).

---

## Hardware & Wiring

See **Figure 2** in the report for the full schematic. Key connections:

| From | To | Notes |
|------|-----|-------|
| Sensor DO | UNO D6 | HIGH = dry, LOW = wet |
| UNO D3 | Relay IN | Active-low (LOW = pump on) |
| UNO 5 V / GND | Sensor VCC/GND, Relay VCC/GND | Shared logic supply |
| 9 V Battery + | Relay COM | |
| Relay NO | Pump + | |
| Pump – | Battery – | Direct return |
| 1N4007 diode | Across pump | Cathode (band) to pump + |

---

## Control Logic (Reference Sketch)

```cpp
const byte relayPin   = 3;
const byte sensorPin  = 6;
const byte pumpOn     = LOW;
const byte pumpOff    = HIGH;
const byte soilDry    = HIGH;
const unsigned long pumpTimeMs = 2000;
const unsigned long pauseTimeMs = 5000;

void setup() {
  digitalWrite(relayPin, pumpOff);
  pinMode(relayPin, OUTPUT);
  pinMode(sensorPin, INPUT);
}

void loop() {
  if (digitalRead(sensorPin) == soilDry) {
    digitalWrite(relayPin, pumpOn);
    delay(pumpTimeMs);
    digitalWrite(relayPin, pumpOff);
    delay(pauseTimeMs);
  }
}
```

---

## Calibration

1. Insert probe at fixed depth in target soil, away from water stream.
2. Adjust sensor module potentiometer at desired watering threshold.
3. Verify stable `HIGH` when soil needs water, `LOW` after water disperses.

---

## Validation Checklist (Before Unattended Use)

- [ ] **Measure dose** — Collect several 2 s pulses in a graduated container at different reservoir levels; confirm repeatable volume.
- [ ] **Check failure behaviour** — Relay stays off at power-up; no leaks/siphoning after shutdown; response to disconnected probe and empty reservoir.
- [ ] **Qualify single supply** — Test with candidate battery pack (e.g., 6× AA + 5 V regulator); verify pump voltage under load across charge range.

---

## Project Status

Prototype stage. Bench records document the control sequence and several electrical faults resolved (separate supplies, flyback diode, relay contact issues).  
**Remaining:** repeatable water delivery, enclosure testing, long-term operation with a plant.

---

## License

This project is released under the **MIT License** — see `LICENSE` for details.  
(Add a `LICENSE` file if you want to formalize this.)

---

## Author

**Matteo Fratini** — Design, controls, and bench testing.  
Report date: 28 November 2026.