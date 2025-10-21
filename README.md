# 🌞 Sunshare Arduino

---

## System Components  
- **Arduino Uno** – main microcontroller  
- **PZEM-004T (100A)** – energy and power measurement sensor  
- **16x2 I²C LCD** – display module for real-time readings  
- **Relay Module** – controls power delivery to ATS or load  
- **Breadboard and jumper wires** – circuit connections  

---

## Repository Contents  
| File / Folder | Description |
|----------------|-------------|
| `main.ino` | Complete system integrating PZEM readings, LCD display, and relay control logic |
| `test_LCD.ino` | Simple sketch to verify LCD operation |
| `test_PZEM.ino` | Standalone code to test PZEM-004T readings |
| `test_Relay.ino` | Relay functionality test (manual ON/OFF control) |
| `diagram/` | Circuit diagrams and wiring references |

---

## How to Use  
1. Connect all hardware components as shown in the provided wiring diagram.  
2. Upload the **test sketches** individually to verify each component.  
3. Once validated, upload **`main.ino`** for full system operation.  
4. Adjust the variable `energyLimit` in the code to set the desired cutoff threshold.  
5. Monitor the output on the LCD and through the Arduino Serial Monitor.

---

## Safety Precautions  
- Always **disconnect power** before modifying wiring connections.  
- The **PZEM-004T** interfaces with **AC mains voltage** — handle with care and follow proper electrical safety standards.  
- Verify that relay modules are rated appropriately for your load.  

---

## Future Enhancements  
- Integration with **Wi-Fi (ESP32 or ESP8266)** for cloud-based data logging.  
- Mobile or web dashboard for remote energy tracking.  
- Addition of **database and automation controls** for multi-source power systems.

---
