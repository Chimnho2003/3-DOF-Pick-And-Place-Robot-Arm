# 3-DOF Pick-and-Place Robot Arm

**Course project · Mechatronics Engineering · Thai Nguyen University of Technology (2025)**

A three-degree-of-freedom (3-DOF) robot arm that picks a product and delivers it to a set position. A Mitsubishi FX1N-40MT programmable logic controller (PLC) drives a rotary axis and a linear lead-screw axis with stepper motors, and a pneumatic push cylinder and gripper handle the part. I designed the electrical system, wrote the ladder program and modelled and 3D-printed the custom parts.

<p align="center">
  <img src="docs/images/finished_system.jpg" alt="Finished system: control panel with PLC, drivers and power supply, push-button box, and the robot arm with pneumatic gripper" width="560"><br>
  <em>The finished system: push-button box (top left), control panel with the PLC, drivers and 24 VDC supply (left), and the arm with stepper motor, push cylinder and pneumatic gripper (right).</em>
</p>

| 📄 Report | ⚙️ Operating flow | 🧩 PLC code | ⚡ Electrical drawing | 📐 3D parts |
|---|---|---|---|---|
| [PDF](docs/Report_3DOF_Robot_Arm_EN.pdf) · [DOCX](docs/Report_3DOF_Robot_Arm_EN.docx) | [Operating_Flow.md](docs/Operating_Flow.md) | [code/plc/](code/plc/) | [PDF](cad/2d/Electrical_Drawing.pdf) | [STL](cad/3d/stl/) · [NX](cad/3d/native/) |

---

## Key features

- **Two stepper-motor axes:** rotary and linear (lead screw), each driven by a microstep driver from PLC pulse outputs Y001 and Y000.
- **Automatic homing:** zero-return (`ZRN`) at 150 Hz with 100 Hz creep speed, using a home sensor on the rotary axis and a near-point (DOG) sensor on the linear axis.
- **Ramped moves:** `PLSR` pulse output with a 1000 ms acceleration ramp (rotary: 3200 pulses at 200 Hz; linear: 8000 pulses at 400 Hz).
- **Pneumatic handling:** push cylinder (Y010) and gripper valve (Y011), with 2 s timed steps.
- **Two recipes:** Start 1 and Start 2 run separate step chains with separate running lamps.
- **Safety:** Stop and Emergency stop pause every motion step, and two limit sensors protect the linear axis.

## How it works

```mermaid
flowchart TD
    A["START, part detected by the proximity sensor"] --> B["Air pump ON, home the rotary axis"]
    B --> C["Home the linear axis"]
    C --> D["Open the gripper, extend the cylinder"]
    D --> E["Close the gripper (pick), retract the cylinder"]
    E --> F["Rotate the arm (3200 pulses)"]
    F --> G["Move the linear axis (8000 pulses)"]
    G --> H["Extend the cylinder, open the gripper (place)"]
    H --> I(["Cycle complete"])
```

The full step-by-step flow is in [`docs/Operating_Flow.md`](docs/Operating_Flow.md). It covers the control architecture, step relays, stop logic, the input/output (I/O) map and the ladder rungs.

## Electrical drawing

<p align="center">
  <a href="cad/2d/Electrical_Drawing.pdf"><img src="docs/images/electrical_drawing.png" alt="Preview of the electrical drawing: PLC, two microstep drivers, 24 V DC supply, sensors, valves and pump" width="860"></a><br>
  <em>Preview. Full version: <a href="cad/2d/Electrical_Drawing.pdf">Electrical_Drawing.pdf</a> (A3, 1 sheet).</em>
</p>

**List of 2D drawings**

| No. | Drawing | Content | Size | Full version |
|---|---|---|---|---|
| 1 | Electrical drawing | Mains input and 24 VDC supply, PLC inputs and outputs, two microstep drivers, lamps, valves, pump relay | A3, 1 sheet | [PDF](cad/2d/Electrical_Drawing.pdf) |

The drawing labels are in Vietnamese; see the [glossary](docs/Operating_Flow.md#6-glossary-for-vietnamese-terms).

## PLC program

<table>
  <tr>
    <td width="50%" valign="top"><a href="code/plc/Ladder_Printout.pdf"><img src="docs/images/ladder_preview_homing.png" alt="Preview of ladder rungs 0 and 3: start and rotary homing"></a></td>
    <td width="50%" valign="top"><a href="code/plc/Ladder_Printout.pdf"><img src="docs/images/ladder_preview_motion.png" alt="Preview of ladder rungs 72 and 90: rotary and linear moves"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Rungs 0 and 3: Start 1, then home the rotary axis (<code>ZRN</code>) with the pump on</sub></td>
    <td align="center"><sub>Rungs 72 and 90: rotate the arm, then move the linear axis (<code>PLSR</code>)</sub></td>
  </tr>
</table>

<p align="center"><em>Preview: 4 rungs of the 288-step program. Full version: <a href="code/plc/Ladder_Printout.pdf">Ladder_Printout.pdf</a> (18 pages) · <a href="code/plc/Assignment.gxw">Assignment.gxw</a> (GX Works2 project).</em></p>

## 3D-printed parts

<p align="center">
  <img src="docs/images/cad_3d_parts.png" alt="Preview of the four custom 3D parts: lead-screw support pad, gripper, workpiece holder, pneumatic valve box" width="760"><br>
  <em>Preview, rendered from the STL files (not to the same scale). Full version: <a href="cad/3d/stl/">STL files</a> · <a href="cad/3d/native/">Siemens NX files</a>.</em>
</p>

| No. | Part | Original name | Size (mm) | Infill | Full version |
|---|---|---|---|---|---|
| 1 | Lead-screw support pad | `PADketrucvitmeNEW` | 50 × 50 × 15 | 100 % | [STL](cad/3d/stl/LeadScrew_Support_Pad.stl) · [NX](cad/3d/native/LeadScrew_Support_Pad.prt) |
| 2 | Gripper | `tay kep` | 10 × 50 × 12 | 20 % | [STL](cad/3d/stl/Gripper.stl) · [NX](cad/3d/native/Gripper.prt) |
| 3 | Workpiece holder | `gia do phoi` | 90 × 50 × 160 | 30 % | [STL](cad/3d/stl/Workpiece_Holder.stl) · [NX](cad/3d/native/Workpiece_Holder.prt) |
| 4 | Pneumatic valve box | `hop dung van khi` | 86 × 41 × 60 | 20 % | [STL](cad/3d/stl/Pneumatic_Valve_Box.stl) · [NX](cad/3d/native/Pneumatic_Valve_Box.prt) |

Sliced in Ultimaker Cura 5.7.2 (Marlin G-code): 0.15 mm layer height, 235 °C nozzle, 50 °C bed. The G-code files are in [`cad/3d/gcode_cura_5.7.2.zip`](cad/3d/gcode_cura_5.7.2.zip).

## Tech stack

| Area | Tools / hardware |
|---|---|
| Controller | Mitsubishi FX1N-40MT PLC (transistor outputs), OMRON LY2N-DC24 relay |
| PLC software | GX Works2, ladder diagram |
| Motion | 2 × Nidec KH56KM2U027A stepper motors (NEMA 23, 1.8°/step) with microstep drivers; lead screw (200 mm), GT2 pulleys and timing belt |
| Pneumatics | Airtac TN10X40S push cylinder (40 mm stroke), Airtac HFK16 parallel gripper, 2 × 4V210-06 5/2 solenoid valves, 24 VDC air compressor |
| Electrical drawing | AutoCAD |
| 3D modelling | Siemens NX 12 |
| 3D printing | Ultimaker Cura 5.7.2 |

## Repository structure

```text
README.md
docs/
  Report_3DOF_Robot_Arm_EN.pdf   course report (English translation)
  Report_3DOF_Robot_Arm_EN.docx  editable version
  Operating_Flow.md              I/O map, sequence, interlocks, glossary
  images/                        README photo and previews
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

- The report was written in Vietnamese and translated to English. Text inside its images (structure diagram, wiring diagram, ladder screenshots) stays in Vietnamese.
- Translation fixes: section "1.2.5" renumbered to 1.2.3 (gap in the original), lead-screw pitch "6 nm" corrected to 6 mm, and valve specification lines removed from the table of contents.
- Text inside the electrical drawing and the ladder comments is Vietnamese; a glossary is in [`docs/Operating_Flow.md`](docs/Operating_Flow.md#6-glossary-for-vietnamese-terms).
- In the final program, recipe 2 uses the same motion values as recipe 1.
- The program gives pulse counts only; microstep and lead-screw settings are not part of these files, so no conversion to degrees or millimetres is given.

## Author

**Cao Xuân Dương** (Cao Xuan Duong), Mechatronics Engineering, Thai Nguyen University of Technology
Supervisor: Dr. Ngô Ngọc Vũ (Ngo Ngoc Vu)
