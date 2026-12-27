# Operating Flow of the PLC Program

This document describes how the robot arm runs, step by step. It is derived from the ladder printout ([`Ladder_Printout.pdf`](../code/plc/Ladder_Printout.pdf), 4 June 2025) of the final GX Works2 project ([`Assignment.gxw`](../code/plc/Assignment.gxw)), and cross-checked against the [electrical drawing](../cad/2d/Electrical_Drawing.pdf).

## 1. Control architecture

| Item | Implementation |
|---|---|
| Controller | Mitsubishi FX1N-40MT programmable logic controller (PLC), transistor outputs. One program, `MAIN`, 288 steps |
| Axis drive | 2 stepper motors + microstep drivers, pulse/direction interface |
| Pulse outputs | `Y000` = linear axis, `Y001` = rotary axis |
| Direction | `Y002` = linear axis, `Y003` = rotary axis |
| Homing | `ZRN` zero-return instruction: 150 Hz search, 100 Hz creep. Home sensors `X007` (rotary) and `X004` (linear) |
| Positioning | `PLSR` ramped pulse instruction, 1000 ms ramp. Rotary: 3200 pulses, up to 200 Hz. Linear: 8000 pulses, up to 400 Hz |
| Pneumatics | `Y007` = air pump (through relay RL), `Y010` = push cylinder valve, `Y011` = gripper valve (ON = open, OFF = close) |
| Operator panel | Buttons: Start 1 `X000`, Start 2 `X001`, Stop `X002`, Emergency stop `X003`. Lamps: `Y004`, `Y005` (running), `Y006` (stop) |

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

## 2. Automatic cycle (recipe 1)

```mermaid
flowchart TD
    A([Power on]) --> B{"Start 1 pressed (X000)?"}
    B -- no --> B
    B -- yes --> C["Cycle latched (M0)<br/>run lamp Y004 ON"]
    C --> D{"Proximity sensor X010 ON<br/>and no Stop / Emergency stop?"}
    D -- no --> D
    D -- yes --> E["Home rotary axis (M0)<br/>air pump Y007 ON<br/>ZRN to sensor X007"]
    E --> F["Home linear axis (M1)<br/>ZRN to sensor X004"]
    F --> G["Open gripper Y011 ON, extend cylinder Y010 ON (M2)<br/>wait 2 s (T0)"]
    G --> H["Close gripper = pick part (M16)<br/>Y011 OFF, wait 2 s (T8)"]
    H --> I["Retract cylinder (M3)<br/>Y010 OFF, wait 2 s (T1)"]
    I --> J["Rotate arm (M4)<br/>PLSR 200 Hz, 3200 pulses"]
    J --> K["Move linear axis (M5)<br/>PLSR 400 Hz, 8000 pulses"]
    K --> L["Extend cylinder (M6)<br/>Y010 ON, wait 2 s (T2)"]
    L --> M["Open gripper = place part (M7)<br/>Y011 ON, wait 2 s (T3)"]
    M --> N["Pump Y007, cylinder Y010 and gripper Y011 OFF<br/>run lamp Y004 OFF"]
    N --> O(["Cycle complete<br/>ready for next part"])
```

Each step is a set/reset relay (`M0`…`M7`, `M16`). In a motion step, the completion flag `M8029` resets the current step and sets the next one. In a pneumatic step, a 2 s timer does the same. The direction outputs switch at the start of each move: OFF for homing, ON for the positioning moves.

**Recipe 2** (Start 2, `X001`) is a separate copy of the same nine steps. It uses relays `M8`–`M15` and `M17`, timers `T4`–`T7` and `T9`, and run lamp `Y005`. All its motion and timer values are the same as in recipe 1.

## 3. Safety and stop logic

```mermaid
flowchart LR
    S["Stop button<br/>X002"] --> T["Step is paused:<br/>pulse output or step timer stops"]
    S --> Y["Stop lamp Y006 ON"]
    E["Emergency stop<br/>X003"] --> T
    L["Linear limits, outer / inner<br/>X005 / X006"] --> U["Linear steps only (M1, M5):<br/>pulse output stops"]
    T --> V["Step relay stays set:<br/>the step runs again when the input clears"]
    U --> V
```

- Stop and Emergency stop are in series with every step except gripper closing (`M16` / `M17`), which has no stop contact.
- A stop does not reset the outputs. The pump, cylinder and gripper valves keep their last state.
- The proximity sensor `X010` is needed only during rotary homing (`M0` / `M8`).

## 4. Input/output (I/O) map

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

## 5. Ladder rungs

The step numbers are printed at the left of each rung in the ladder printout.

| Recipe 1 | Recipe 2 | Function |
|---|---|---|
| 0 | 145 | Start button sets the first step |
| 3 | 148 | Home the rotary axis, switch on the pump |
| 23 | 168 | Home the linear axis |
| 43–51 | 188–196 | Open the gripper and extend the cylinder |
| 54–59 | 199–204 | Close the gripper (pick) |
| 62–69 | 207–214 | Retract the cylinder |
| 72 | 217 | Rotate the arm |
| 90 | 235 | Move the linear axis |
| 110–117 | 255–262 | Extend the cylinder |
| 120–127 | 265–272 | Open the gripper (place), then switch the outputs off |
| 133 | 133 | Stop lamp (shared) |
| 135 | 278 | Run lamp |

> **Note.** The program gives pulse counts only. The microstep setting is not in the project files, so the moves are not converted to degrees or millimetres here.

## 6. Glossary for Vietnamese terms

Ladder comments are Vietnamese without diacritics:
`chay` start/run · `dung` stop · `khan cap` emergency · `ve home` return home · `xoay`/`quay` rotate · `tinh tien` linear · `tay kep` gripper · `tay gap` gripper arm · `di ra` extend · `thu ve` retract · `mo` open · `dong` close · `tha vat` release part · `van xy lanh day` push-cylinder valve · `bom` pump · `den` lamp · `cam bien` sensor · `gioi han ngoai/trong` outer/inner limit.

Electrical drawing labels:
`Nguồn lưới 220VAC-1P` 220 V AC single-phase mains · `AT/2P 10A` 2-pole 10 A circuit breaker · `Nguồn tổ ong 24VDC` 24 V DC switching power supply · `Cầu đấu` terminal block · `Bơm` pump · `CC` fuse · `RL` relay · `VL1`, `VL2` valve solenoids · `Thiết kế / Vẽ / Duyệt` Designed / Drawn / Approved.
