# Nicla Sense ME Setup
IDE: Arduino IDE 2.0.0-beta-9

## Steps

### Install Board core

1.  Add http://downloads.arduino.cc/packages/package_mbed_index.json to "Additional board manager URLs" field in settings
2. Boards Manager: search for Nicla to find required core: 
   ![core](graphics/nicla-sense/core.png)
3. Select board (or search for it) in the dropdown menu at the top:
   ![dropdown](graphics/nicla-sense/dropdown.png)

### Install Libraries
1. [Packages for utilizing sensors](https://docs.arduino.cc/ca179f48cffbddcae9863d07cb19054b/nicla-sense-me-libs.zip): Add **each contained** zip file manually: Sketch -> Include Library -> Add .ZIP library...
2. Add them to you sketch like this:
   ```cpp
    #include <Arduino_BHY2.h>
   ```
   **Do not include `<Arduino_BHY2_HOST.h>` as well!** The compiler does not take that well!
   <!-- THE FOLLOWING IS NOT REQUIRED IF YOU DONT INCLUDE <Arduino_BHY2_HOST.h> 
   added the following line to `\Arduino\libraries\Arduino_BHY2_HOST\src` due to another issue the compiler found (not delcared in this scope)
       ```cpp
       #define LED_BUILTIN (13)
       ```
   
   1. Install ArduinoBLE library from the Library Manager and add it to the sketch as well 
      ![ArduinoBLE](graphics/nicla-sense/ArduinoBLE.png)
       ```cpp
       #include <ArduinoBLE.h>
       ```
       - This seems to resolve a compile error I had. THis board also seems to have some relation to the Arduino 33 BLE...
   -->

## Sample Code

Can also be found in the repo under arduino/playground

```cpp
// setup board
#include "Nicla_System.h"
using namespace nicla;

// required for sensor measurements
#include <Arduino_BHY2.h>

// define sensor objects 
SensorXYZ accel(SENSOR_ID_ACC);
SensorXYZ gyro(SENSOR_ID_GYRO);
SensorTemperature temperature(SENSOR_ID_TEMP);

// define pin variable
// total of 10 digital pins and 2 analog pins
// const int LED_BUILTIN = 13;
const int inPin = 1;
const int outPin = 2;
const int pullupPin = 3;

void setup() 
{
  // setup some pins
  // pinMode(LED_BUILTIN, OUTPUT);
  pinMode(inPin, INPUT);
  pinMode(outPin, OUTPUT);
  pinMode(pullupPin, INPUT_PULLUP);

  // configure board
  Serial.begin(115200);
  BHY2.begin();

  // configure sensors: (sample rate, latency)
  // sample rate = 0 to disable the sensor
  // latency: delay from data collection in fifo before send off to host
  accel.configure(1, 0);
  gyro.configure(1, 0);
  temperature.configure(1, 0);

  // LED, seems to controllabe wihtout a pin? 'LED_BUILTIN' seems not to be required here
  begin();
  leds.begin();

  Serial.println("starting now");
}

 // setup timing
unsigned long lastCheck= millis();

void loop() 
{
  // continously update
  BHY2.update();

    // LED custom color
  if (millis() - lastCheck >= 4000) {

    int blue = 0;
    int green = 0;
    int red = 234;
    leds.setColor(blue, green, red);
  } // Check sensor values every second 
  if (millis() - lastCheck >= 10000) {
    lastCheck = millis();
    
    Serial.print(String("acceleration: ") + accel.toString());
    Serial.print(String("gyroscope: ") + gyro.toString());
    leds.setColor(off);
  }
    Serial.println(String("temperature: ") + String(double(temperature.value())));

  delay(2000);
}
```