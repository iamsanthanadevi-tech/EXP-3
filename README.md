## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |SANTHANADEVI S | **Reg. No.:** |26018176 |
|---|---|---|---|
| **Date:** |26-11-2026 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1057" height="761" alt="Screenshot 2026-11-26 113808" src="https://github.com/user-attachments/assets/68706713-37b0-4b57-8723-24a6b4164b6b" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| *S. No.* | *Switch S1 position* | *Switch S2 position* | *Lamp status (ON / OFF)* |
| ----- | ----- | ----- | ----- |
| 1 | DOWN (0) | DOWN (0) | ON |
| 2 | DOWN (0) | UP (1) | OFF |
| 3 | UP (1) | DOWN (0) | OFF |
| 4 | UP (1) | UP (1) | ON |

## B. CROSS CONNECTION

### Circuit diagram

<img width="1045" height="648" alt="Screenshot 2026-11-26 113840" src="https://github.com/user-attachments/assets/2e55b455-37ff-4c1a-bdc1-4eb21874ab09" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| *S. No.* | *Switch S1 position* | *Switch S2 position* | *Lamp status (ON / OFF)* |
| ----- | ----- | ----- | ----- |
| 1 | DOWN (0) | DOWN (0) | OFF |
| 2 | DOWN (0) | UP (1) | ON |
| 3 | UP (1) | DOWN (0) | ON |
| 4 | UP (1) | UP (1) | OFF |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.



## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
