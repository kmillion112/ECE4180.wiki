# Integrated Weather System on Mbed
### by Corey Braun, Keegan Million, and Rhea Prem

Weather beacon that uses a variety of external sensors to measure outside variables like humidity,
temperature, altitude, particle count, and system positioning (accelerometer). Our system will then be able to show GUIs of our variables through a uLCD board and be able to connect to phones via Bluetooth to send data and receive commands. Will also include an error check system for correct orientation of system and external speaker that can notify user of weather and errors.

Sensors that we are using include...
1. uLCD-144-G2 128 by 128 Smart Color LCD with uSD card for images
2. Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy (BLE)
3. Sparkfun Humidity and Temperature Sensor — HTU21D
5. MPL3115A2 Pressure Sensor
6. LSM9DS1 IMU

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

