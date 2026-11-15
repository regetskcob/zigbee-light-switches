# 230 V inline switch

A 3D-printed enclosure that replaces the inline cord switch of a lamp, so any floor, table or decorative lamp with a cord can be switched over Zigbee from Home Assistant. It follows the same construction as the [fairy light box](../fairy-light-box/) (corner posts, heat-set inserts, WAGO holder), but has no gasket. **Dry indoor use only.**

> **Status: design draft.** Checked in CAD only, not printed yet.

![Base without lid: cable saddles with strain relief, module stops, PE connector](images/interior.png)

## Why an off-the-shelf module

Switching is done by a **Sonoff ZBMINI R2** (Zigbee 3.0, 10 A, 39.5 × 33 × 16.8 mm), not by a home-made PCB. The module is certified for mains voltage, has terminals for L in, L out and N, and needs no custom firmware. Being mains powered, it acts as a **Zigbee router** and strengthens the mesh, including for battery devices such as the fairy light box. Zigbee2MQTT and ZHA support it out of the box.

## Files

| Path | Content |
|---|---|
| `cad/inline-switch-230v.sc` | Parametric [SolidCraft](https://github.com/tangency-labs/solidcraft) model with base, lid and both clamp bars |
| `cad/inline-switch-230v.step` | All parts as STEP |
| `stl/base.stl` | Base, print floor down |
| `stl/lid.stl` | Lid |
| `stl/clamp.stl` | Strain-relief clamp bar, **print 2×**, cable groove facing up |

## Dimensions

| | |
|---|---|
| Inside | 104 × 40 × 22 mm (parameters `Li`, `Wi`, `Hi`) |
| Outside | 110 × 46 × 24.5 mm plus 2.5 mm lid; 123 × 59 mm including corner posts |
| Wall / floor | 3 mm / 2.5 mm |
| Cable entry | Ø 8.5 mm at both ends, for round cable H03VV-F/H05VV-F 2 × 0.75 to 3G1.0 (Ø 6–7.5 mm) |

## Construction

- **Strain relief at both ends:** the cable rests on a saddle and is clamped by a bar with two M3 screws into heat-set inserts. Pulling on the cable never loads the terminals. The cable sheath must reach under the bar.
- **Module** sits between two stops in the middle (40.5 mm clear), plus a strip of double-sided tape.
- **Protective earth:** WAGO 221-412 in the holder next to the module, PE in and PE out. For class II lamps (two-core cable) the holder stays empty.
- **Lid** with four M3 screws into heat-set inserts; it can only be opened with a tool.

## Bill of materials

| Part | Qty |
|---|---|
| Sonoff ZBMINI R2 (ZBMINIR2, **not** ZBMINIL2) | 1 |
| WAGO 221-412 | 1 |
| Ferrules 0.75 mm² | 6 |
| M3 heat-set inserts | 8 |
| M3 × 8 screws (lid) | 4 |
| M3 × 16 screws (clamp bars) | 4 |
| Flame-retardant filament, UL94 V-0 (PETG-V0, ASA-FR or PC-FR) | – |

## Wiring

```
 Mains side (plug)            Lamp side
 L  ── ZBMINI L in            ZBMINI L out ── L
 N  ── ZBMINI N (in)          ZBMINI N (out) ── N
 PE ── WAGO 221-412 ───────────────────────── PE
```

Leave S1/S2 unconnected. They carry mains potential; if you want a button on the box, use only a switch rated for 230 V. Switching from a Zigbee button or Home Assistant is the better option.

## Safety

- Work on mains voltage only if you are qualified to do so, and only with the plug pulled.
- **Material:** use flame-retardant filament (UL94 V-0) with at least 4 perimeters and 30 % infill. Regular PLA, PETG or ASA is not suitable for mains voltage.
- Crimp ferrules on all stranded wire ends, leave the earth conductor slightly longer than L and N.
- This is a DIY enclosure without testing or CE marking, for personal use. For lamps with a plug, a ready-made Zigbee smart plug is the simpler and certified alternative.

## Home Assistant

After pairing, the module shows up as a `switch`. The example automation of the [fairy light box](../fairy-light-box/homeassistant/automation-example.yaml) works unchanged with the ZBMINI's entity, without the delay of a sleepy device.

## Open points

- Test print: check strain relief with the real cable (the bars must clamp before they bottom out)
- Fit of the ZBMINI R2 between the stops
