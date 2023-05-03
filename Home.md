# Integrated Weather System on Mbed
### by Corey Braun, Keegan Million, and Rhea Prem

Weather beacon that uses a variety of external sensors to measure outside variables like humidity, temperature, altitude, particle count, and system positioning (accelerometer). Our system shows different screens of these outputted variables on an uLCD board. It also connects to your phone via Bluetooth to send live data and receive commands. Will also include an error check system for correct orientation of system.


***
## Component List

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


7.  Speaker - PCB Mount

<img width="184" alt="Screen Shot 2023-05-02 at 6 32 26 PM" src="https://user-images.githubusercontent.com/80563917/235799900-2bf9786d-caa1-499c-be76-4641572e1525.png">


***
## Wiring
Follow this wiring for the uLCD,

<img width="295" alt="Screen Shot 2023-04-30 at 10 40 25 PM" src="https://user-images.githubusercontent.com/80563917/235394014-1284a170-ec89-40a5-b815-58f5301cd038.png">



Follow this wiring for the BLE UART,

<img width="246" alt="Screen Shot 2023-04-30 at 10 40 32 PM" src="https://user-images.githubusercontent.com/80563917/235394025-69a4fb0a-aa4f-48e1-a814-88cac51d83c4.png">


Follow this wiring for the LSM9DS1 IMU,

<img width="159" alt="Screen Shot 2023-04-30 at 10 40 44 PM" src="https://user-images.githubusercontent.com/80563917/235394034-e4f27460-c59a-4e1d-bedc-d24369f39a7b.png">

Follow this wiring for the Sparkfun Humidity and Temperature Breakout,

<img width="184" alt="Screen Shot 2023-05-01 at 11 44 24 AM" src="https://user-images.githubusercontent.com/80563917/235480829-30b0f52b-55f2-4ba1-bea7-8156698026f4.png">


Follow this wiring for the Pressure Sensor Breakout,

<img width="226" alt="Screen Shot 2023-05-01 at 11 44 31 AM" src="https://user-images.githubusercontent.com/80563917/235480843-18b839ee-8900-4570-a492-0411c51df5d8.png">

Follow. this wiring for the Speaker,

PUT WIRING HERE

You can also use these pictures from our actual set up as reference.

<img width="456" alt="Screen Shot 2023-04-30 at 10 47 20 PM" src="https://user-images.githubusercontent.com/80563917/235394513-41222606-2820-4bd5-b735-88f11f869045.png">


![IMG_7959](https://user-images.githubusercontent.com/80563917/235481953-76247be1-78b9-4a7a-935d-7334f546640d.jpg)


***
## Code
Here is a breakdown of some components of the code. 

For basic printing of all sensor data to the terminal, you can follow this example...

```
#include "MPL3115A2/MPL3115A2.h"
#include "mbed.h"
#include "HTU21D.h"
#include "MPL3115A2.h"
#include "LSM9DS1.h"

#define MPL3115A2_I2C_ADDRESS (0x60);

Serial pc(USBTX, USBRX);

HTU21D temphumid(p9, p10);

LSM9DS1 IMU(p9, p10, 0xD6, 0x3C);

AnalogIn lightSensor(p20); 

int sample_ftemp;
int sample_ctemp;
int sample_ktemp;
int sample_humid;

float lightLevel = 0;

#define PI 3.14159

#define DECLINATION -4.94 // Declination (degrees) in Atlanta,GA.

void printAttitude(float ax, float ay, float az, float mx, float my, float mz)
{
    float roll = atan2(ay, az);
    float pitch = atan2(-ax, sqrt(ay * ay + az * az));

    mx = -mx;
    float heading;
    
    if (my == 0.0)
        heading = (mx < 0.0) ? 180.0 : 0.0;
    else
        heading = atan2(mx, my)*360.0/(2.0*PI);
    
    heading -= DECLINATION;
    
    if(heading>180.0) heading = heading - 360.0;
    else if(heading<-180.0) heading = 360.0 + heading;
    else if(heading<0.0) heading = 360.0  + heading;

    pitch *= 180.0 / PI;
    roll  *= 180.0 / PI;

    pc.printf("Pitch: %f,    Roll: %f degress\n\r",pitch,roll);
    pc.printf("Magnetic Heading: %f degress\n\r",heading);
}

int main()
{
    double alt, bar, temp ;
    
    MPL3115A2 mpl(p28, p27, (0x60)) ;
    
    pc.printf("Beginning...");
    pc.printf("\n\r");

    IMU.begin();
    if (!IMU.begin()) {
        pc.printf("Failed to communicate with LSM9DS1.\n");
    }

    wait(1);

    while(1) 
    {
        sample_ftemp = temphumid.sample_ftemp();
        sample_ctemp = temphumid.sample_ctemp();
        sample_ktemp = temphumid.sample_ktemp();
        sample_humid = temphumid.sample_humid();

        alt = mpl.getAltitude();
        bar = mpl.getPressure();
        temp = mpl.getTemperature();

        lightLevel = lightSensor;

        while(!IMU.tempAvailable());
        IMU.readTemp();
        while(!IMU.magAvailable(X_AXIS));
        IMU.readMag();
        while(!IMU.accelAvailable());
        IMU.readAccel();
        while(!IMU.gyroAvailable());
        IMU.readGyro();

        pc.printf("Temperature: %d F\n\r", sample_ftemp);
        pc.printf("Temperature: %d C\n\r", sample_ctemp);
        pc.printf("Temperature: %d K\n\r", sample_ktemp);
        pc.printf("Humidity: %d %%\n\r", sample_humid);
        pc.printf("Light level %.2f %%\n\r", lightLevel);
        pc.printf("Altitude: %.2f %\n\r", alt);
        pc.printf("Barometric: %.2f %\n\r", bar);
        pc.printf("Temperature Two: %.2f %\n\r", temp);   
        pc.printf("\nIMU Temperature = %f C\n\r",25.0 + IMU.temperature/16.0);
        pc.printf("        X axis    Y axis    Z axis\n\r");
        pc.printf("gyro:  %9f %9f %9f in deg/s\n\r", IMU.calcGyro(IMU.gx), IMU.calcGyro(IMU.gy), IMU.calcGyro(IMU.gz));
        pc.printf("accel: %9f %9f %9f in Gs\n\r", IMU.calcAccel(IMU.ax), IMU.calcAccel(IMU.ay), IMU.calcAccel(IMU.az));
        pc.printf("mag:   %9f %9f %9f in gauss\n\r", IMU.calcMag(IMU.mx), IMU.calcMag(IMU.my), IMU.calcMag(IMU.mz));
        
        printAttitude(IMU.calcAccel(IMU.ax), IMU.calcAccel(IMU.ay), IMU.calcAccel(IMU.az), IMU.calcMag(IMU.mx), IMU.calcMag(IMU.my), IMU.calcMag(IMU.mz));    
        
        pc.printf("\n\r");
        
        wait(2);
    }
}
```
We are communicating over Bluetooth using the Adafruit BLE module. This allows you to communicate with your phone using the Bluefruit Connect app. We are using the control pad on the app which consists of a keypad with numbers 1-4 and all four directional arrows. 

Here is example code that will communicate with your phone via the Bluetooth module...

```
#include "mbed.h"
BusOut myled(LED1,LED2,LED3,LED4);
Serial blue(p28,p27);
AnalogIn LM61(p15);
uLCD_4DGL uLCD(p9, p10, p11); // serial tx, serial rx, reset pin;
int main()
{
    char bnum=0;
    char bhit=0;
    float tempC, tempF;
    while(1) {
        if (blue.getc()=='!') {
            if (blue.getc()=='B') { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                if (blue.getc()==char(~('!' + 'B' + bnum + bhit))) { //checksum OK?
                    myled = bnum - '0'; //current button number will appear on LEDs
                    switch (bnum) {
                        case '1': //number button 1
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '2': //number button 2
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '3': //number button 3
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '4': //number button 4
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '5': //button 5 up arrow
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '6': //button 6 down arrow
                            if (bhit=='1') {
                                //add hit code here
                            } else {
                                //add release code here
                            }
                            break;
                        case '7': //button 7 left arrow
                            if (bhit=='1') {
                                //add hit code here

                            } else {
                                //add release code here
                            }
                            break;
                        case '8': //button 8 right arrow
                            if (bhit=='1') {
                                //add hit code here

                            } else {
                                //add release code here
                            }
                            break;
                    }
                }
            }
        }
    }
}

```
We are also using the LCD screen to show different values we are reading. An example code for reading altitude data and printing to the LCD is shown below...

```
void printAttitude(float ax, float ay, float az, float mx, float my, float mz) {
    float roll = atan2(ay, az);
    float pitch = atan2(-ax, sqrt(ay * ay + az * az));

    mx = -mx;
    float heading;

    if (my == 0.0)
        heading = (mx < 0.0) ? 180.0 : 0.0;
    else
        heading = atan2(mx, my) * 360.0 / (2.0 * PI);

    heading -= DECLINATION;

    if (heading > 180.0)
        heading = heading - 360.0;
    else if (heading < -180.0)
        heading = 360.0 + heading;
    else if (heading < 0.0)
        heading = 360.0 + heading;

    pitch *= 180.0 / PI;
    roll *= 180.0 / PI;

    uLCD.printf("Pitch: %f,    Roll: %f degress\n\r", pitch, roll);
    uLCD.printf("Magnetic Heading: %f degress\n\r", heading);
}
```


A combined version of all these aspects is in the code section of the repo under the name FINALSubmit4180.

***
## Video
Here is a video demoing the entire system at work.