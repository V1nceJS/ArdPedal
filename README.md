# ArdPedal 🎹

**ArdPedal** is a hackable, Arduino-based interface that transforms any standard analog expression pedal into a class-compliant USB MIDI controller, providing a direct and customizable link between your existing footgear and digital workstations.

<img src="https://github.com/user-attachments/assets/69c1353f-b7eb-4da1-9e52-17bcc3968976" width="250" alt="Wiring Diagram">

---

### Quick Start
Simply connect your expression pedal to the TRS jack, and plug your pedal into your computer via USB, map and **voilà**.

---

### Hardware Components

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Microcontroller** | Arduino Pro Micro | Handles native USB MIDI |
| **Input Jack** | 6.35mm (1/4") TRS | Physical pedal connection |
| **Resistor** | 1kΩ (Series) | Safety: Prevents VCC-to-GND shorts |
| **Footswitch** | 2-Pin Momentary | Extra MIDI trigger/toggle |
| **Enclosure** | Recycled Pedal | Reused from a cheap distortion pedal |

---

### The Build: Upcycled Gear
This project lives inside a **recycled distortion pedal enclosure**. By gutting a cheap pedal, I harvested the metal housing, the original potentiometers, and the **TRS input jack**. 

*Note: While most distortion pedals are mono, they might use TRS jacks at the input to disconnect the battery/power, make sure that you actually use a TRS input*
---

### Wiring Guide
To keep the board safe, the wiring includes a current-limiting resistor:

1.  **Sleeve (GND):** Connect to Arduino **GND**.
2.  **Ring (VCC):** Connect to Arduino **5V** through the **1kΩ resistor** in series (prevents shorts that might happen when plugging in the cable).
3.  **Tip (Signal):** Connect to Arduino **A0** or any other analog pin.
4.  **Footswitch:** Connect to **GND** and any **Digital Pin**

---

### Hackability
This project is built to be messed with! Since it runs on Arduino, the hardware is fully extensible. You can:

* **Reuse Harvested Pots:** Map the knobs to MIDI CCs for gain or tone control in your DAW.
* **Footswitch Functions:** Program the 2-pin switch to play/stop, bypass effects...
* **Custom Logic:** Modify the code to change MIDI channels or CC numbers.
### Images

<img src="https://github.com/user-attachments/assets/55667242-77ce-45c2-8b24-3b1e69dc8dbf" width="150" alt="Wiring Diagram">
<img src="https://github.com/user-attachments/assets/ecc82fee-615a-464a-931b-4fa7fe2a5491" width="150" alt="Wiring Diagram">
<img src="https://github.com/user-attachments/assets/d92de3fc-b155-4b97-a1d9-cc77c48efd8e" width="150" alt="Wiring Diagram">
<img src="https://github.com/user-attachments/assets/081855f4-fc59-4b9a-bffe-b0b8ea1bc605" width="150" alt="Wiring Diagram">
<img src="https://github.com/user-attachments/assets/bf39c5b8-3d37-4fd7-b11e-cee2c0e76192" width="150" alt="Wiring Diagram">


### License
This project is open-source under the **GPL-3.0 License**.
