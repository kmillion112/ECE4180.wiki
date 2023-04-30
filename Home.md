# Integrated Weather System on Mbed
### by Corey Braun, Keegan Million, and Rhea Prem

Weather beacon that uses a variety of external sensors to measure outside variables like humidity,
temperature, altitude, particle count, and system positioning (accelerometer). Our system will then be able to show GUIs of our variables through a uLCD board and be able to connect to phones via Bluetooth to send data and receive commands. Will also include an error check system for correct orientation of system and external speaker that can notify user of weather and errors.

Sensors that we are using include...
1. uLCD-144-G2 128 by 128 Smart Color LCD with uSD card for images
2. Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy (BLE)
3. Humidity
4. Temperature
5. Particle Count
6. Accelerometer

***
## Wiring
Follow this wiring for the uLCD,


<img width="298" alt="Screen Shot 2023-04-29 at 8 57 34 PM" src="https://user-images.githubusercontent.com/80563917/235330554-b85b2477-4e6c-48b8-9734-10241e7db6c2.png">

You can also use this picture from our actual set up as reference.

Follow this wiring for the BLE UART,

<img width="242" alt="Screen Shot 2023-04-29 at 9 04 02 PM" src="https://user-images.githubusercontent.com/80563917/235330599-fdb18632-84fc-4588-b279-b3ca6ca34fcc.png">


