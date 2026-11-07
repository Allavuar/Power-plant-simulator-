# GPP-160 Operator Trainer

Interactive training simulator of a gas-engine power plant: 8 gensets × 20 MW, 35 kV switchgear, 4 feeders via 35/110 kV transformers.

Open `index.html` in a browser. No server and no build step. Works on PC, tablet (iPad) and phone.

## Version 2

- Control dock is always visible: right column on PC and iPad, bottom bar on phone (tap ▴ to expand).
- Control room screen: window to the engine hall (8 animated gensets) and 8 generator control panels with gauges, lamps and E-stop, plus a station panel.
- Sound (Web Audio, no files): engine hum, start air, breakers, alarm horn until ACK, trip siren, button clicks. Mute, volume and per-category switches.
- Genset overview: analog gauges and 10-minute trends. Animated flow in pipes.
- Last 5 events always visible under the work area.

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
