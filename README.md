
# Sound and Light Sensor Circuit using ATtiny85

This project is a compact **sound and light sensing circuit** built around the **ATtiny85** microcontroller.  
It combines an **LDR (Light Dependent Resistor)** and a **condenser microphone** to detect changes in ambient light and sound levels like in the wind. The processed signals control an LED indicator through a transistor stage.

---

## ⚙️ Features
- **ATtiny85 microcontroller** for compact, low-power operation  
- **LDR sensor** for detecting light intensity  
- **Condenser microphone** for capturing sound variations  
- **Transistor driver (A9060)** to switch the LED based on sensor inputs  
- **Battery powered (3.3V)** for portable applications  
- **Minimal component count** for cost-effective design  
- **Fully designed PCB in KiCad**

---

## 🧠 Working Principle
1. The **microphone** captures sound vibrations and converts them into voltage variations.  
2. The **LDR** changes resistance with light intensity, generating a corresponding voltage signal.  
3. Both signals are processed by the **ATtiny85**, which makes logical decisions based on thresholds coded in firmware.  
4. The **LED** lights up when the sound or light intensity crosses the defined threshold.  
5. The **transistor** (A9060) acts as a switch to drive the LED safely without stressing the microcontroller.

---

## 🧩 Components Used
- ATtiny85 microcontroller  
- Condenser microphone  
- A9060 LDR 
- Resistors (10kΩ, 5.6kΩ, etc.)  
- LED  
- 3.3V Battery cell  
- KiCad for schematic and PCB design  

---

## 💡 Applications
- Ambient light and sound level monitoring  
- Automatic light/sound triggered indicator  
- Smart home or IoT sensor node prototype  
- Educational project for learning embedded system design  

---

## 🛠️ Tools Used
- **KiCad** – Circuit schematic and PCB design  
- **ATtiny85** – C/Assembly programming using Arduino IDE or AVR toolchain  

---

## 📜 License
This project is released under the **MIT License**.  
You are free to use, modify, and distribute it with attribution.

---


Designed and developed the schematic and PCB layout in KiCad.

<img width="1413" height="527" alt="image" src="https://github.com/user-attachments/assets/3eee0b96-7c4c-443c-8f59-c85f854952bb" />

<img width="1152" height="800" alt="image" src="https://github.com/user-attachments/assets/2a3d32ea-af15-4e52-ad04-aea26bce2f03" />


<img width="1258" height="876" alt="image" src="https://github.com/user-attachments/assets/9fc46a1a-6740-40d2-8a1b-234ab061f638" />


<img width="648" height="327" alt="image" src="https://github.com/user-attachments/assets/da867073-4407-454c-a7d8-53471593f53e" />
