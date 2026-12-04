## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Mohamed adhil A | **Reg. No.:** | 26015627  |
|---|---|---|---|
| **Date:** |4-12-26 | **Batch / Section:** | 260DJ084|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram


<img width="872" height="617" alt="image" src="https://github.com/user-attachments/assets/1ad27cae-b364-44ad-b250-7c25d6cb17f5" />



### B. KCL circuit diagram

<img width="832" height="656" alt="image" src="https://github.com/user-attachments/assets/0b91d934-c873-44cd-9be5-dd1bc2298aa0" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1177" height="628" alt="BEE(kvl before)" src="https://github.com/user-attachments/assets/bdd806db-30a1-428d-b8e3-0fb8e58b7478" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1123" height="595" alt="BEE(KCLbefore)" src="https://github.com/user-attachments/assets/2b8a46ab-4654-40a6-9355-cb9fbb49a474" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68 |27.8  |55.6 |100 |
| Practical |100 |16.7 |27.8 |55.6 |100 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100| 52.63 |-1.48 |1.85 |0.56 |52.63 |
| Practical |100 |52.6 |0.53 |1.05 |0.53 | 52.6|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="602" height="456" alt="image" src="https://github.com/user-attachments/assets/c0767ed0-3a5e-457e-9c5a-50a4b59f4992" />

<img width="490" height="186" alt="image" src="https://github.com/user-attachments/assets/78ab8533-b2b6-427f-82a2-1e15709aadc0" />


 


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="532" height="553" alt="image" src="https://github.com/user-attachments/assets/9adf13e1-ed0a-4a2a-8c99-07ca7ed9d54b" />
<img width="510" height="403" alt="image" src="https://github.com/user-attachments/assets/e1bcbc5f-7dc3-44f5-b90f-29bceffcef8a" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
