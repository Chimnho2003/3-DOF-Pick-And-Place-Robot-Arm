# 3-DOF Pick-and-Place Robot Arm

**Course project · Mechatronics Engineering · Thai Nguyen University of Technology (2025)**

A three-degree-of-freedom (3-DOF) robot arm that picks a product and delivers it to a set position. A Mitsubishi FX1N-40MT programmable logic controller (PLC) drives a rotary axis and a linear lead-screw axis with stepper motors, and a pneumatic push cylinder and gripper handle the part. I designed the electrical system, wrote the ladder program and modelled and 3D-printed the custom parts.

| ⚙️ Operating flow | 🧩 PLC code | ⚡ Electrical drawing | 📐 3D parts |
|---|---|---|---|
| [Operating_Flow.md](docs/Operating_Flow.md) | [code/plc/](code/plc/) | [PDF](cad/2d/Electrical_Drawing.pdf) | [STL](cad/3d/stl/) · [NX](cad/3d/native/) |

---

## Key features

- **Two stepper-motor axes:** rotary and linear (lead screw), each driven by a microstep driver from PLC pulse outputs Y001 and Y000.
- **Automatic homing:** zero-return (`ZRN`) at 150 Hz with 100 Hz creep speed, using a home sensor on the rotary axis and a near-point (DOG) sensor on the linear axis.
- **Ramped moves:** `PLSR` pulse output with a 1000 ms acceleration ramp (rotary: 3200 pulses at 200 Hz; linear: 8000 pulses at 400 Hz).
- **Pneumatic handling:** push cylinder (Y010) and gripper valve (Y011), with 2 s timed steps.
- **Two recipes:** Start 1 and Start 2 run separate step chains with separate running lamps.
- **Safety:** Stop and Emergency stop in series with every motion and valve step; linear-axis outer and inner limit sensors.

## How it works

```mermaid
flowchart TD
    A["Start pressed<br/>proximity sensor active"] --> B["Home rotary axis, then linear axis<br/>pump ON"]
    B --> C["Extend cylinder, open gripper,<br/>close gripper on the part, retract"]
    C --> D["Rotate (3200 pulses)<br/>then move linear axis (8000 pulses)"]
    D --> E["Extend cylinder, open gripper,<br/>release the part"]
    E --> F["Pump and valves OFF<br/>cycle ends"]
```

The full I/O map, step-by-step sequence, interlocks and a block diagram are in [`docs/Operating_Flow.md`](docs/Operating_Flow.md).

## Electrical drawing

<p align="center">
  <img src="docs/images/electrical_drawing.png" alt="Electrical drawing: FX1N-40MT PLC, two microstep drivers, 24 V DC supply, sensors, valves and pump" width="900">
</p>

The drawing labels are in Vietnamese; see the [glossary](docs/Operating_Flow.md#glossary-for-vietnamese-terms).

## 3D-printed parts

<p align="center">
  <img src="docs/images/printed_parts.png" alt="Renders of the four 3D-printed parts" width="760">
</p>

| No. | Part | Original name | Size (mm) | Infill | Files |
|---|---|---|---|---|---|
| 1 | Lead-screw support pad | `PADketrucvitmeNEW` | 50 × 50 × 15 | 100 % | [STL](cad/3d/stl/LeadScrew_Support_Pad.stl) · [NX](cad/3d/native/LeadScrew_Support_Pad.prt) |
| 2 | Gripper | `tay kep` | 10 × 50 × 12 | 20 % | [STL](cad/3d/stl/Gripper.stl) · [NX](cad/3d/native/Gripper.prt) |
| 3 | Workpiece holder | `gia do phoi` | 90 × 50 × 160 | 30 % | [STL](cad/3d/stl/Workpiece_Holder.stl) · [NX](cad/3d/native/Workpiece_Holder.prt) |
| 4 | Pneumatic valve box | `hop dung van khi` | 86 × 41 × 60 | 20 % | [STL](cad/3d/stl/Pneumatic_Valve_Box.stl) · [NX](cad/3d/native/Pneumatic_Valve_Box.prt) |

Sliced in Ultimaker Cura 5.7.2 (Marlin G-code): 0.15 mm layer height, 235 °C nozzle, 50 °C bed. The G-code files are in [`cad/3d/gcode_cura_5.7.2.zip`](cad/3d/gcode_cura_5.7.2.zip).

## Tech stack

| Area | Tools / hardware |
|---|---|
| Controller | Mitsubishi FX1N-40MT PLC (transistor outputs) |
| PLC software | GX Works2, ladder diagram |
| Motion | 2 stepper motors with microstep drivers |
| Pneumatics | Push cylinder, gripper, solenoid valves, pump |
| Electrical drawing | AutoCAD |
| 3D modelling | Siemens NX 12 |
| 3D printing | Ultimaker Cura 5.7.2 |

## Repository structure

```text
README.md
docs/
  Operating_Flow.md          I/O map, sequence, interlocks, glossary
  images/                    README images
code/plc/
  Assignment.gxw             GX Works2 project (final, 4 June 2025)
  Ladder_Printout.pdf        ladder, device comments, timer settings
cad/
  2d/Electrical_Drawing.pdf  wiring diagram
  3d/native/                 Siemens NX 12 parts (.prt)
  3d/stl/                    STL meshes
  3d/gcode_cura_5.7.2.zip    sliced print files
```

## How to open the files

| File type | Software |
|---|---|
| `.gxw` | Mitsubishi GX Works2 |
| `.prt` | Siemens NX 12 or newer |
| `.stl` | Any 3D viewer (GitHub previews it in the browser) |
| `.gcode` | Ultimaker Cura or any G-code viewer |

## Notes

- Text inside the electrical drawing and the ladder comments is Vietnamese; a glossary is in [`docs/Operating_Flow.md`](docs/Operating_Flow.md#glossary-for-vietnamese-terms).
- In the final program, recipe 2 uses the same motion values as recipe 1.
- The program gives pulse counts only; microstep and lead-screw settings are not part of these files, so no conversion to degrees or millimetres is given.

## Author

**Cao Xuân Dương** (Cao Xuan Duong), Mechatronics Engineering, Thai Nguyen University of Technology
Supervisor: Dr. Ngô Ngọc Vũ (Ngo Ngoc Vu)
