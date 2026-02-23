## [Pixhawk Firmware](https://www.ardusub.com/quick-start/installing-ardusub.html)
Reflashing it should be very rarely necessary \
**ALWAYS CALIBRATE AFTER FLASHING**

<img  alt="image" src="https://github.com/user-attachments/assets/13181a2d-09ec-422d-bfee-b8e0a8525170" /> \
This is the thruster / frame configuration that we use

## QGroundControl
This is the software we use to analyze data from the PixHawk and to configure it / interact it with a user interface

### [Installation](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html)

### Running through the Raspberry Pi
<img alt="image" src="https://github.com/user-attachments/assets/924d4da1-f4e6-4713-96d9-038beaf31778" />


You can run the following command on the **raspberry pi** to start the MavProxy
```
mavproxy.py --master=/dev/Pixhawk --baudrate 57600 --out udp:0.0.0.0:14550
```
or alternativley run the following command in this workspace
```
make proxy-pixhawk LAPTOP_IP=192.168.2.X
```

> [!NOTE]
> If the udev rules for the pixhawk have not been installed yet, replace `/dev/Pixhawk` with `/dev/ttyACM0`

Now you should be able to see it in QGC if it all works correctly

### Misc

**To plot values**, go to Analyze Tools > MAVLink Inspector
then find the message type that contains the information you want to plot then press the tick mark to plot it

## MAVLink
MAVLink is a very lightweight messaging protocol for communicating with drones (and between onboard drone components).

This is the protocol we use to communicate with the pixhawk

- [List of all messages](https://mavlink.io/en/messages/ardupilotmega.html)
- [Description of formats for common messages](https://mavlink.io/en/services/)

## PixHawk Modes
- In Manual Mode the vehicle will only output motor controls based on the pilot input from the joysticks. There is no feedback stabilization, heading holding, or depth holding.
- In Stabilize Mode the vehicle will stabilize roll to level and it will maintain heading when not commanded to turn. The vertical control is left entirely to the pilot.
- In Depth Hold Mode the vehicle will hold depth unless you command it to dive/ascend. It will also stabilize roll to level and maintain heading when not commanded to turn.

## PixHawk Controls
This is when using it with QGroundControl
<img  alt="image" src="https://github.com/user-attachments/assets/2f2e6731-0523-4099-bb0c-ba76ecbe0f1b" />

## PixHawk Calibration

Reflashing should be very rarely necessary  
**ALWAYS CALIBRATE AFTER FLASHING**

Calibration is performed through QGroundControl with ArduSub running on the Pixhawk.

### Sensor Calibration Steps
1. Connect the Pixhawk and open QGroundControl.
2. Go to **Vehicle Setup**.
3. Select **Sensors**.
4. Follow the on-screen calibration sequence.

---

### Accelerometer
Used for stabilization and orientation reference.

Steps:
- Click **Accelerometer → Calibrate**
- Place the vehicle in each requested orientation:
  - Level
  - Left side
  - Right side
  - Nose down
  - Nose up
  - Upside down
- Hold still until each step completes.

---

### Compass
Defines heading reference.

Steps:
- Click **Compass → Calibrate**
- Slowly rotate the vehicle in all directions until calibration completes.

> [!NOTE]
> Perform compass calibration away from metal objects, batteries, and power supplies.

---

### Level Horizon
Defines the vehicle’s flat reference.

Steps:
- Place the vehicle perfectly level.
- Click **Level Horizon**.
- Confirm calibration.

---

### Pressure / Depth Sensor
Required for Depth Hold mode.

Steps:
- Ensure the vehicle is dry and at atmospheric pressure.
- Run **Pressure / Barometer Calibration**.
- Wait for confirmation.

---

### Joystick 
- Open **Joystick** setup.
- Follow stick movement prompts.
- Verify correct channel responses.

---

### Verification
After calibration:
- Open **Analyze Tools → MAVLink Inspector**
- Confirm sensor values are stable
- Test modes:
  - Manual
  - Stabilize
  - Depth Hold

---

### Recalibrate When
- Firmware is flashed
- Vehicle is transported long distance
- Heading becomes inaccurate
- Depth hold becomes unstable
- Hardware configuration changes

