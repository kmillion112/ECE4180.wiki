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

mbed | uLCD Header | uLCD Cable
5V=Vu     5V             5V
Gnd       Gnd            Gnd
TX=P9     RX             TX
RX=P10    TX             RX
P11       Reset          Reset


