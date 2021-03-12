## Code
The gyroscope input was created with an [Arduino BLE Sense](https://store.arduino.cc/arduino-nano-33-ble-sense) which already has a gyroscope integrated. In order to access this, the following code was used:

```javascript
#include <Arduino_LSM9DS1.h>

void setup() {
  Serial.begin(9600);
  while (!Serial);
  Serial.println("Started");

  if (!IMU.begin()) {
    Serial.println("Failed to initialize IMU!");
    while (1);
  }
  Serial.print("Gyroscope sample rate = ");
  Serial.print(IMU.gyroscopeSampleRate());
  Serial.println(" Hz");
  Serial.println();
  Serial.println("Gyroscope in degrees/second");
  Serial.println("X\tY\tZ");
}

void loop() {
  float x, y, z;

  if (IMU.gyroscopeAvailable()) {
    IMU.readGyroscope(x, y, z);

    Serial.print(x);
    Serial.print(',');
    Serial.print(y);
    Serial.print(',');
    Serial.println(z);
  }
}
```


This code sends the x,y, and z values over a serial port as a string. This was then simply read out by Unity via this code (simplified version):

```javascript
using System.IO.Ports;

public class GetGyroscopeData : MonoBehaviour
{
    SerialPort sp = new SerialPort("COM10", 9600);

    public Vector3 currentRotation;

void Start()
    {
        sp.Open();
        sp.DtrEnable = true;
        sp.ReadTimeout = 100; 
        sp.WriteTimeout = 100;
    }

private void readSerialInput()
    {
        //Debug.Log(sp.ReadLine());

        string[] splitResult = sp.ReadLine().Split(',');

        float x = float.Parse(splitResult[0]);
        float y = float.Parse(splitResult[1]);
        float z = float.Parse(splitResult[2]);

        currentRotation = new Vector3(x, y, z);
}
```

Building this connection took forever, because the default data control wasn't working. It took quite a long time to find this issue and by pure chance I changed the protocol to DTR which worked.

## Microcontroller build

* [Arduino Nano 33 BLE Sense](https://store.arduino.cc/arduino-nano-33-ble-sense)
* Micro-vibration-motors
* 3D casing

The wand itself was made with a 3D printer. Sadly I did not realize, that slim objects can come loose during printing and hilarious shenanigans might ensue. More about that in the presentation.

![wand build](https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/Wand_Build.png)

<img src="https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/lol_wand.jpeg" alt="wand" width="200"/>
<img src="https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/microcontroller-motor.jpeg" alt="wand" width="200"/>
<img src="https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/what%20happened.jpeg" alt="wand" width="200"/>
<img src="https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/hmmm.jpeg" alt="wand" width="200"/>