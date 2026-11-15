# Zigbee light switches

Two open-source DIY projects that make ordinary lights controllable from [Home Assistant](https://www.home-assistant.io/) over Zigbee, with 3D-printed enclosures.

| Project | What it switches | Electronics | Zigbee role |
|---|---|---|---|
| [Fairy light box](fairy-light-box/) | battery LED fairy lights (2–3 × AA), outdoors | Seeed XIAO nRF52840 with [ESPHome](https://esphome.io/components/zigbee/) firmware, MOSFET | sleepy end device, runs on the light's batteries |
| [230 V inline switch](inline-switch-230v/) | lamps with a mains cord, indoors | Sonoff ZBMINI R2 (certified, no custom firmware) | router |

Both enclosures share the same construction: corner posts with M3 heat-set inserts outside the seal, a screwed lid, and a holder for WAGO 221 lever connectors so existing wires can simply be clamped in.

> **Status: design draft.** The models are checked in CAD and the firmware compiles, but nothing has been printed or tested on hardware yet. Feedback and test reports are welcome.

| Fairy light box | 230 V inline switch |
|---|---|
| ![Fairy light box](fairy-light-box/images/interior.png) | ![230 V inline switch](inline-switch-230v/images/interior.png) |

## Requirements

- A Zigbee coordinator with [Zigbee2MQTT](https://www.zigbee2mqtt.io/) or ZHA in Home Assistant
- A 3D printer: ASA for the outdoor box, UL94 V-0 filament for the mains enclosure
- [SolidCraft](https://github.com/tangency-labs/solidcraft) to edit the parametric models; STEP and STL files are included for everything else
- ESPHome 2026.1 or later to build the fairy light firmware

## Safety

The 230 V enclosure carries mains voltage. Only build and install it if you are qualified to work on mains wiring. It is a DIY design without certification. See the [safety notes](inline-switch-230v/README.md#safety).

## License

[MIT](LICENSE), covering the CAD models, firmware and documentation.
