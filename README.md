## Portable Power for Your CYD: The 2-Way 18650 Shield Mod
The ESP32-2432S028R, affectionately known in the maker community as the Cheap Yellow Display (CYD), is an incredible value-for-money touchscreen development board. However, its biggest drawback is portability. To make it truly "mobile," you need a reliable power source.

In this guide, we’ll walk through how to mount a dual 18650 battery shield to the back of the CYD, creating a chunky but powerful handheld IoT device.

### The Goal
To create a clean, integrated "sandwich" design where the CYD is powered by two 18650 batteries, providing hours of runtime, complete with a physical power switch and USB charging.
![20251226_133645](https://github.com/user-attachments/assets/bbb03a3c-f887-4785-9ebb-8f7c2e42b20e)

## 🛠 Supplies Needed
### Hardware Breakdown
| Component | Function | Link |
| ------------- | ------------- | ------------- |
| The CYD | ESP32-2432S028R (2.8-inch display) | [Link](https://s.click.aliexpress.com/e/_c3tIfA3F) |
| Battery Shield| Dual 18650 Lithium Battery Shield | [Link](https://s.click.aliexpress.com/e/_c3whpHlh) |
| Batteries| 2x 18650 Li-ion cells | |
| Connectors | 90 degree single row pin header | [Link](https://s.click.aliexpress.com/e/_c4TqOqTD) |
| Fasteners |M3 Screw kit and M3 Standoff kit | [Screws](https://s.click.aliexpress.com/e/_c3E8lDWH) and [Standoffs](https://s.click.aliexpress.com/e/_c3lNKUeX)|
| GPS module | NEO-6M GPS module with Antenna | [Link](https://s.click.aliexpress.com/e/_c3nQWsNH) |
 
### Tools & Resources
* 3D Printer: To print the custom mounting bracket.

* STL Files: Download the STL from this repo.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/60652164-a23b-4379-83f4-d54d49e6706e" />


## Step 1: 3D Printing the Mount
The secret to this build is the 3D-printed middle frame. It acts as a spacer and mounting point between the CYD and the battery shield.

1. Material: PLA, PETG, or ABS.

2. Settings: 0.2mm layer height with 20% infill is sufficient.

3. Orientation: Print with the flat side down to avoid needing excessive supports.

### Step 2: Preparing the Wiring
1. The CYD usually comes with a small 2-pin JST-PH power cable. We need to connect this to the output of the battery shield.

2. Identify and connect the 5V and GND output pads on the battery shield.

3. Important: Double-check your polarity with a multimeter before plugging it into the CYD! Reversed polarity will kill the ESP32 instantly.
![20251226_113431](https://github.com/user-attachments/assets/cdd94082-c99b-47b7-a1ee-5a0cab8b8ac1)

### Step 3: Assembly
1. Now, let's stack the components.

2. Insert the Batteries: Place your 18650 cells into the shield. Ensure the orientation is correct (+ to +).

3. Mount the Shield: Use M3 screws to attach the battery shield to the 3D-printed bracket.
![20251226_113508](https://github.com/user-attachments/assets/a7853bd4-7eba-4302-81ba-882d13518cd4)

5. Connect Power: Plug the JST connector into the power input port on the back of the CYD (usually labeled CN1).

6. Final Sandwich: Secure the CYD to the other side of the 3D-printed bracket. If you used brass heat-set inserts in the plastic, this will be very sturdy. If not, small self-tapping screws will work.
![20251226_133725](https://github.com/user-attachments/assets/fc494ab4-e09b-4f2c-b630-4ea14f3690cb)
![20251226_133737](https://github.com/user-attachments/assets/87486d52-4c92-4f9b-8040-b92a347cf669)

### Step 4: Software and Testing
Press the switch on the side of the battery shield. Your CYD should spring to life!

If you are looking for code to run on your new portable device, the LVGL library is the gold standard for creating beautiful user interfaces on this hardware.

I myself use **Marauder** firmware for CYD, **CYM**, Cheap Yellow Marauder.

## GPS version
This mounting bracket gives you the option to add a NEO-6M GPS module. 
<img width="500" alt="image" src="https://github.com/user-attachments/assets/97cbc6c6-5b63-4485-84b2-0602c7cebba9" />

Mount the GPS module with a couple of standoffs and wire it via the serial interface.
![20260221_081827](https://github.com/user-attachments/assets/f2549fe6-45fe-4510-925c-b9921287fd10)
![20260221_081849](https://github.com/user-attachments/assets/23cfdc96-7deb-42c2-ac62-687346edbcf0)

