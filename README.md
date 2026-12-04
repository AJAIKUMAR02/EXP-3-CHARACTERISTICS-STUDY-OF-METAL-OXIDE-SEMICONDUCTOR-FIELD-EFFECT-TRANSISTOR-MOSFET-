# EXP-3-CHARACTERISTICS-STUDY-OF-METAL-OXIDE-SEMICONDUCTOR-FIELD-EFFECT-TRANSISTOR-MOSFET-
1. AIM
To simulate the drain and transfer characteristics of a MOSFET using LTspice software and to determine its drain resistance and transconductance.
2. APPARATUS / SOFTWARE REQUIRED
•	PC/Laptop
•	LTspice simulation software
•	MOSFET device/model
•	DC voltage sources
•	Voltage/current probes
3. THEORY
3.1 Transfer Characteristics
In MOSFET applications, the input signal is the gate-to-source voltage VGS and the output is the drain current ID. The ability of a MOSFET to amplify the signal is given by the output/input ratio called transconductance.
Transconductance:
gm = dID / dVGS    (with VDS kept constant)
The transfer characteristic represents the relationship between ID and VGS for a constant VDS.
3.2 Drain Characteristics
A MOSFET operates in three regions:
1.	Cut-off region
2.	Linear/Ohmic region
3.	Saturation region
Cut-off Region: The MOSFET is in cut-off when VGS < VT. The drain current is approximately zero.
Linear Region: The MOSFET operates in the linear region when VGS > VT and VDS < (VGS − VT).
Saturation Region: The MOSFET operates in saturation when VGS > VT and VDS ≥ (VGS − VT).
Drain resistance is obtained from the slope of the drain characteristic:
rd = dVDS / dID    (with VGS kept constant)
4. CIRCUIT DIAGRAM:

A. Transfer Characteristics – Connect the MOSFET circuit in LTspice. VGS is varied while maintaining a constant VDS, and the corresponding ID is observed.
<img width="1185" height="632" alt="WhatsApp Image 2026-11-26 at 10 24 54 AM" src="https://github.com/user-attachments/assets/5a9b7d35-5f26-4732-91bf-9ef26f4d9974" />

B. Drain Characteristics – Connect the MOSFET circuit in LTspice. VDS is varied for different constant values of VGS, and the corresponding ID is observed.
<img width="1191" height="643" alt="WhatsApp Image 2026-11-26 at 10 25 02 AM" src="https://github.com/user-attachments/assets/93de60ff-e87b-4046-ab6a-455a3320c527" />

6. PROCEDURE
A. Transfer Characteristics
4.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
5.	Set the required VGS and VDS values.
6.	Set the required DC sweep parameters and secondary values.
7.	Place the voltage/current probe at the required terminal of the MOSFET.
8.	Run the simulation.
9.	Observe and plot the relationship between ID and VGS.
10.	Determine the transconductance gm from the slope of the transfer characteristic.
B. Drain Characteristics
11.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
12.	Set the required VGS and VDS values.
13.	Set the required DC sweep parameters and secondary sweep values.
14.	Place the voltage/current probe at the required terminal of the MOSFET.
15.	Run the simulation.
16.	Observe and plot the relationship between ID and VDS for different values of VGS.
17.	Identify the cut-off, linear and saturation regions.
18.	Determine the drain resistance rd from the slope of the drain characteristic.
OUTPUT GRAPH:
A. Transfer Characteristics
<img width="1117" height="307" alt="WhatsApp Image 2026-11-26 at 10 25 14 AM" src="https://github.com/user-attachments/assets/c4c61e2c-5113-4ef3-86b4-e4f5533381f2" />

B. Drain Characteristics
<img width="1117" height="307" alt="WhatsApp Image 2026-11-26 at 10 25 22 AM" src="https://github.com/user-attachments/assets/93e36ae1-48fe-4967-b71c-3e86eb3f0312" />



9. RESULT
Thus, the drain and transfer characteristics of the MOSFET were simulated using LTspice. The values of transconductance (gm) and drain resistance (rd) were determined from the respective characteristics.

