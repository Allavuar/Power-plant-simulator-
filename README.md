# GPP-160 Operator Trainer

Interactive training simulator of a gas-engine power plant: 8 gensets × 20 MW, 35 kV switchgear, 4 feeders via 35/110 kV transformers.

Open `index.html` in a browser. No server and no build step. Works on PC, tablet (iPad) and phone.

## Screens

- **Overview**: 35 kV single-line diagram, bus tie and feeder breakers, plant power control (Auto dispatch), output trend, genset cards.
- **Genset** (G1–G8):
  - Control: start conditions, start/stop sequence, valve proving test, generator measurements, Start / Stop / Reset / E-stop, Auto / Manual, P and Q set-points.
  - Fuel gas: header, filter, flow totaliser, SOV-1 / SOV-2, vent, pressure control, gas quality.
  - Lube oil: engine-driven and prelube pumps, cooler, thermostatic valve, auto filter with backflush.
  - Cooling: HT and LT circuits, 3-way valves, radiator bank with 5 fans, preheater.
  - Exhaust: two-stage turbocharging (LP / HP) per bank, charge air, NOx and O₂.
  - Cylinders: 16 cylinders (A1–A8, B1–B8) — exhaust temperature, peak pressure, knock, spark voltage.
- **Event log**: alarms and events with ACK, filters per genset.
- **Instructor**: fault injection (knock, misfire, SOV-2 leak, LO filter clogging, radiator fan failure, relay link fault), ambient temperature, training scenarios.

## Files

- `index.html` — standalone page (open this).
- `app.html` — same page as a fragment for the Claude artifact.

## Disclaimer

Training model. Values, set-points and logic are simplified and do not reproduce any manufacturer's control system or HMI.
