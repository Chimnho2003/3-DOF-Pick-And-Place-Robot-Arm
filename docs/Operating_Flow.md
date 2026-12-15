# Operating Flow

Derived from the final PLC program [`code/plc/Assignment.gxw`](../code/plc/Assignment.gxw) (GX Works2, saved 4 June 2025) and its printout [`Ladder_Printout.pdf`](../code/plc/Ladder_Printout.pdf), cross-checked against the [electrical drawing](../cad/2d/Electrical_Drawing.pdf).

Controller: Mitsubishi FX1N-40MT Programmable Logic Controller (PLC), transistor outputs. Program size: 288 steps, one Program Organization Unit (POU) named `MAIN`.

## System block diagram

```mermaid
flowchart TD
    PSU["Power supply<br/>220 V AC mains → 24 V DC"]
    IN["Push buttons and sensors"]
    PLC["Controller<br/>Mitsubishi FX1N-40MT"]
    ACT["Actuators<br/>2 stepper motors, push cylinder, gripper, pump"]
    LAMP["Indicator lamps"]
    PSU --> IN
    PSU --> PLC
    PSU --> ACT
    IN --> PLC
    PLC --> ACT
    PLC --> LAMP
```

## Input/Output (I/O) map

| Address | Device (drawing label) | Ladder comment (Vietnamese) | Function |
|---|---|---|---|
| X000 | Start 1 | `chay 1` | Start recipe 1 |
| X001 | Start 2 | `chay 2` | Start recipe 2 |
| X002 | Pause | `dung` | Stop |
| X003 | Emergency | `khan cap` | Emergency stop |
| X004 | DOG Sensor | `cam bien dog` | Near-point (DOG) sensor for linear-axis homing |
| X005 | FLS Sensor | `gioi han ngoai` | Linear axis outer limit |
| X006 | RLS Sensor | `gioi han trong` | Linear axis inner limit |
| X007 | Rotate Limit Sensor | `cam bien home xoay` | Rotary-axis home sensor |
| X010 | Proximity Sensor | `cam bien tiem can` | Proximity sensor, condition for starting a cycle |
| Y000 | Microstep driver PUL | `cap xung dong co tinh tien` | Pulse output, linear-axis stepper motor |
| Y001 | Microstep driver PUL | `cap xung dong co xoay` | Pulse output, rotary-axis stepper motor |
| Y002 | Microstep driver DIR | `chieu cua dong co tinh tien` | Direction, linear axis |
| Y003 | Microstep driver DIR | `chieu cua dong co quay` | Direction, rotary axis |
| Y004 | green 1 | `den chay 1` | Lamp: recipe 1 running |
| Y005 | green 2 | `den chay 2` | Lamp: recipe 2 running |
| Y006 | Yellow | `den bao dung` | Lamp: stop pressed |
| Y007 | RL → pump | `bom` | Air pump (24 VDC compressor), switched through relay RL |
| Y010 | Valve solenoid | `van xy lanh day` | Push-cylinder valve (extend/retract) |
| Y011 | Valve solenoid | `van tay kep` | Gripper valve (set = open, reset = close) |

## Main sequence (recipe 1)

Each step is one internal relay (M0–M7, M16). Every motion rung also needs Stop (X002) and Emergency stop (X003) to be inactive. Timers T0–T9 are 100 ms timers set to K20 = 2.0 s.

```mermaid
flowchart TD
    S([Start 1 pressed, X000]) --> M0
    M0["M0: home rotary axis<br/>needs proximity sensor X010<br/>ZRN K150 K100, home sensor X007, pulses on Y001"]
    M0 -->|"homing done (M8029)<br/>pump Y007 ON, reset Y003"| M1
    M1["M1: home linear axis<br/>needs limits X005 / X006<br/>ZRN K150 K100, DOG sensor X004, pulses on Y000"]
    M1 -->|"homing done<br/>reset Y002"| M2
    M2["M2: open gripper (Y011 ON)<br/>extend push cylinder (Y010 ON)"]
    M2 -->|"T0 = 2 s"| M16
    M16["M16: close gripper (Y011 OFF), grip part"]
    M16 -->|"T8 = 2 s"| M3
    M3["M3: retract push cylinder (Y010 OFF)"]
    M3 -->|"T1 = 2 s"| M4
    M4["M4: rotate<br/>PLSR K200 K3200 K1000 on Y001"]
    M4 -->|"pulses done<br/>set Y003"| M5
    M5["M5: move linear axis<br/>PLSR K400 K8000 K1000 on Y000<br/>needs limits X005 / X006"]
    M5 -->|"pulses done<br/>set Y002"| M6
    M6["M6: extend push cylinder (Y010 ON)"]
    M6 -->|"T2 = 2 s"| M7
    M7["M7: open gripper (Y011 ON), release part"]
    M7 -->|"T3 = 2 s"| E
    E([Pump, cylinder and gripper valves OFF<br/>cycle ends])
```

Instruction parameters:

- `ZRN K150 K100 Xn Yn` (zero return): homing speed 150 Hz, creep speed 100 Hz, near-point sensor `Xn`, pulse output `Yn`.
- `PLSR Kf Kn Kt Yn` (pulse output with ramp): maximum frequency `f` Hz, `n` pulses in total, acceleration/deceleration time `t` ms.
  - Rotary move: 200 Hz, 3200 pulses, 1000 ms ramp.
  - Linear move: 400 Hz, 8000 pulses, 1000 ms ramp.
- `M8029` = instruction-complete flag; each motion step advances when it turns on.

The program gives pulse counts only. Microstep and lead-screw settings are not in the files, so pulses are not converted to degrees or millimetres here.

## Recipe 2

Start 2 (X001) runs the same nine steps with relays M8–M15 and M17, timers T4–T7 and T9, and running lamp Y005. In the final program, recipe 2 uses the **same** ZRN, PLSR and timer values as recipe 1 (3200 rotary pulses, 8000 linear pulses, 2 s timers).

## Interlocks and indicators

- **Stop (X002) and Emergency stop (X003):** both sit in series in every motion and valve rung. While either is active, no new homing, pulse or valve step starts.
- **Linear limits (X005, X006):** in series with linear homing (M1/M9) and the linear move (M5/M13).
- **Proximity sensor (X010):** required before rotary homing begins, so a cycle starts only when the sensor is active.
- **Lamps:** Y004 is on while any recipe-1 step (M0–M7, M16) is active; Y005 does the same for recipe 2; Y006 lights while Stop is pressed.

## Glossary for Vietnamese terms

Ladder comments are Vietnamese without diacritics:
`chay` start/run · `dung` stop · `khan cap` emergency · `ve home` return home · `xoay`/`quay` rotate · `tinh tien` linear · `tay kep` gripper · `tay gap` gripper arm · `di ra` extend · `thu ve` retract · `mo` open · `dong` close · `tha vat` release part · `van xy lanh day` push-cylinder valve · `bom` pump · `den` lamp · `cam bien` sensor · `gioi han ngoai/trong` outer/inner limit.

Electrical drawing labels:
`Nguồn lưới 220VAC-1P` 220 V AC single-phase mains · `AT/2P 10A` 2-pole 10 A circuit breaker · `Nguồn tổ ong 24VDC` 24 V DC switching power supply · `Cầu đấu` terminal block · `Bơm` pump · `CC` fuse · `RL` relay · `VL1`, `VL2` valve solenoids · `Thiết kế / Vẽ / Duyệt` Designed / Drawn / Approved.
