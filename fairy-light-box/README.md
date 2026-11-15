# Fairy light box

A sealed, 3D-printed outdoor box that turns an ordinary battery LED fairy light (2–3 × AA) into a Zigbee switch for Home Assistant. Schedule it with sunset, timers or any automation.

Inside: the AA holder, a Seeed XIAO nRF52840 running [ESPHome](https://esphome.io/components/zigbee/) as a sleepy Zigbee end device, one logic-level MOSFET and two WAGO lever connectors, so the light's wires just clamp in.

> **Status: design draft.** Checked in CAD, firmware compiles. Not printed or tested on hardware yet.

![Base without lid: gasket groove, WAGO holder, cable gland hole](images/interior.png)

## Files

| Path | Content |
|---|---|
| `cad/fairy-light-box.sc` | Parametric [SolidCraft](https://github.com/tangency-labs/solidcraft) model (base and lid) |
| `cad/fairy-light-box.step` | Both parts as STEP |
| `stl/base.stl` | Base, print floor down |
| `stl/lid.stl` | Lid, print flat |
| `firmware/fairy-light.yaml` | ESPHome firmware |
| `homeassistant/automation-example.yaml` | Example automation |

## Dimensions

| | |
|---|---|
| Inside | 110 × 51 × 24 mm (parameters `Li`, `Wi`, `Hi`) |
| Outside | 119 × 60 × 27 mm plus 3 mm lid; 138.5 × 75 mm including corner posts and tab |
| Wall / floor | 4.5 mm / 3 mm |

The batteries take one end (room for a 3 × AA holder of 58 × 47 mm). The WAGO connectors and the XIAO sit at the end with the cable gland.

## Features

- **Gasket:** lay 1.75 mm TPU filament as a cord into the groove around the rim (1.9 × 1.4 mm) and butt the ends. It stands 0.35 mm proud and is compressed by the lid.
- **Screws:** 4 × M3 heat-set inserts (hole Ø 4.5, 7 mm deep) in the corner posts, 4 × M3 screws through the lid (Ø 3.4). The screws sit outside the seal.
- **Cable entry:** PG7 cable gland in the end wall (Ø 12.7 mm). Hang the box gland-down and give the cable a drip loop.
- **Pressure equalisation:** Ø 4 hole next to the gland; stick a self-adhesive ePTFE vent membrane over it from the inside.
- **Terminals:** 2 × WAGO 221-412 slide into the holder (pockets 13.3 × 19.5 mm), openings towards the gland. One for plus, one for minus.
- **Hanging tab** at the opposite end, Ø 5 hole.

## Material

ASA for UV resistance. Coloured PETG lasts a season. The box is not IP65 certified; test it with a garden hose before you trust it.

## Bill of materials

| Part | Qty | Note |
|---|---|---|
| Seeed XIAO nRF52840 (102010448) | 1 | not the Sense variant, it draws more current |
| AA battery holder 2× (or 3×) with leads | 1 | 3× only if the light needs 4.5 V, see below |
| AO3400A N-MOSFET, SOT-23, logic level | 1 | on a SOT-23 breakout or perfboard |
| Resistor 100 Ω | 1 | gate series resistor |
| Resistor 100 kΩ | 1 | gate pull-down, keeps the lights off at start-up |
| WAGO 221-412 | 2 | |
| Tactile push button 6 × 6 mm | 1 | optional, inside the box |
| PG7 cable gland | 1 | for 3–6.5 mm cable |
| Self-adhesive ePTFE vent membrane, ≥ Ø 6 mm | 1 | e.g. Hygrosens DAM-AD7 |
| M3 heat-set insert, M3 × 8 screw | 4 each | |
| TPU filament 1.75 mm | ~35 cm | gasket cord |
| Lithium AA (Li-FeS2) | 2 | much better than alkaline in the cold |

## Wiring

```
 Battery +  ──┬──────────────── XIAO 3V3
              └── WAGO "+" ──── light +
 Battery −  ──┬──────────────── XIAO GND
              └── AO3400A source
 AO3400A drain ── WAGO "−" ──── light −
 AO3400A gate  ── 100 Ω ── XIAO D0 (P0.02)
 AO3400A gate  ── 100 kΩ ── GND
 Button        ── XIAO D1 (P0.03) and GND (optional)
```

- **2 × AA straight into 3V3:** the nRF52840 runs from 1.7 to 3.6 V, no regulator needed. Fresh lithium AA cells deliver up to 3.6 V, still within range.
- **Never connect batteries and USB at the same time.** The XIAO's regulator would push 3.3 V into the cells. Remove the batteries for flashing.
- **Lights that need 3 × AA (4.5 V):** keep powering the XIAO from two of the three cells (tap between cell 2 and 3); the light runs on all three. The lower two cells drain a little faster.
- **Load:** typical fairy lights draw 20–100 mA. The AO3400A switches several amps at 2–3 V gate voltage, plenty of margin.
- Set the light's own switch to "on" or bridge it. If it has a built-in timer or flash mode, leave it on steady.

## Firmware

[`firmware/fairy-light.yaml`](firmware/fairy-light.yaml) for ESPHome 2026.1 or later (compiled with 2026.10.2):

- sleepy Zigbee end device (`sleepy: true`, `power_source: BATTERY`)
- switch "Fairy light" on D0; after a battery swap the lights are off
- battery voltage (VDD) once per hour
- button on D1: short press toggles, hold 5 s to reset Zigbee and pair again

**Flash:** remove the batteries, plug in USB-C, double-tap reset (the XIAO-BOOT drive appears), then:

```bash
esphome run firmware/fairy-light.yaml
```

**Pair:** start "add device" in Zigbee2MQTT or ZHA, then power the XIAO from the batteries. It joins on first boot. If it does not, hold the button for 5 s.

## Home Assistant

ESPHome exposes switches on nRF52 through a generic cluster rather than the standard on/off cluster. Zigbee2MQTT accepts the device without a converter; whether it shows up as a `switch` or needs a small external converter is still to be verified. ZHA accepts a single-endpoint device without a quirk. Because the device sleeps, commands arrive at the next poll, a few seconds late.

See [`homeassistant/automation-example.yaml`](homeassistant/automation-example.yaml) for a sunset-to-22:30 schedule. Add a low-battery alert on the battery voltage sensor below 2.4 V.

## Open points

- Test print: WAGO pocket fit, gasket hose test
- Measure sleep current on the finished build (target below 20 µA)
- Check how the switch appears in Zigbee2MQTT
