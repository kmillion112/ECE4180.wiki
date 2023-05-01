# Integrated Weather System on Mbed
### by Corey Braun, Keegan Million, and Rhea Prem

Weather beacon that uses a variety of external sensors to measure outside variables like humidity,
temperature, altitude, particle count, and system positioning (accelerometer). Our system will then be able to show GUIs of our variables through a uLCD board and be able to connect to phones via Bluetooth to send data and receive commands. Will also include an error check system for correct orientation of system and external speaker that can notify user of weather and errors.

Sensors that we are using include...
1. uLCD-144-G2 128 by 128 Smart Color LCD with uSD card for images

<img width="484" alt="Screen Shot 2023-04-30 at 10 57 51 PM" src="https://user-images.githubusercontent.com/80563917/235395472-2fea0b9d-2bb6-4229-912e-86967edfdb2d.png">

2. Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy (BLE)

<img width="470" alt="Screen Shot 2023-04-30 at 10 58 34 PM" src="https://user-images.githubusercontent.com/80563917/235395495-096056cf-08ce-425e-b633-802b8fb4e366.png">


3. Sparkfun Humidity and Temperature Sensor — HTU21D

<img width="630" alt="Screen Shot 2023-04-30 at 10 58 42 PM" src="https://user-images.githubusercontent.com/80563917/235395505-e03aef2d-195e-42b5-b00b-30b403e492fc.png">


5. MPL3115A2 Pressure Sensor

<img width="571" alt="Screen Shot 2023-04-30 at 10 58 50 PM" src="https://user-images.githubusercontent.com/80563917/235395516-b1558546-1c74-4fd1-9f5c-52c072e5cc2e.png">


6. LSM9DS1 IMU

<img width="165" alt="Screen Shot 2023-04-30 at 10 59 10 PM" src="https://user-images.githubusercontent.com/80563917/235395526-e6edbf9a-3655-4875-8887-efc40657d74f.png">


***
## Wiring
Follow this wiring for the uLCD,

<img width="295" alt="Screen Shot 2023-04-30 at 10 40 25 PM" src="https://user-images.githubusercontent.com/80563917/235394014-1284a170-ec89-40a5-b815-58f5301cd038.png">



Follow this wiring for the BLE UART,

<img width="246" alt="Screen Shot 2023-04-30 at 10 40 32 PM" src="https://user-images.githubusercontent.com/80563917/235394025-69a4fb0a-aa4f-48e1-a814-88cac51d83c4.png">


Follow this wiring for the LSM9DS1 IMU,

<img width="159" alt="Screen Shot 2023-04-30 at 10 40 44 PM" src="https://user-images.githubusercontent.com/80563917/235394034-e4f27460-c59a-4e1d-bedc-d24369f39a7b.png">

Follow this wiring for the Sparkfun Humidity and Temperature Breakout,

Follow this wiring for the Pressure Sensor Breakout,


You can also use this picture from our actual set up as reference.

<img width="456" alt="Screen Shot 2023-04-30 at 10 47 20 PM" src="https://user-images.githubusercontent.com/80563917/235394513-41222606-2820-4bd5-b735-88f11f869045.png">


***
## Code
Here is a breakdown of some components of the code. 
For basic printing of sensor data, you can follow this example...

```
#include "MPL3115A2/MPL3115A2.h"

#include "mbed.h"

#include "HTU21D.h"

#include "MPL3115A2.h"

#include "LSM9DS1.h"
```

