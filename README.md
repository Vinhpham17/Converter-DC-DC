# 240W Isolated DC-DC Converter (48V to 24V)

This project features a high-efficiency isolated DC-DC converter based on the **LM5026 Active Clamp Current Mode PWM Controller**. It is designed to deliver **24V at 10A (240W)** from a nominal **48V input**.
* **Topology:** Active Clamp Forward Converter.
* **Controller:** LM5026MT.
* **Input Voltage:** 36V - 75V DC (48V Nominal).
* **Output Voltage:** 24V DC.
* **Maximum Output Current:** 10A.
* **Target Efficiency:** >90%.

* **Active Clamp:** Reduces switching losses and voltage stress on the primary MOSFET.
* **Isolated Design:** Ensures safety and noise decoupling between input and output.
* **Compact Layout:** Optimized for thermal management and EMI reduction.

I am currently in the **PCB Layout phase**. I would highly appreciate any feedback or evaluation regarding:
1.  **Switching Node (SW Node) Layout:** Minimize parasitic capacitance and inductance to reduce EMI.
2.  **Thermal Management:** Component placement for better heat dissipation at 10A load.
3.  **Grounding Strategy:** Separation of AGND and PGND for the LM5026.

---
*Developed by Vinh - Electronics Engineering Student.*
