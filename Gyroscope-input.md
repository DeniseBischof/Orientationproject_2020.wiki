The gyroscope input was created with an [https://store.arduino.cc/arduino-nano-33-ble-sense](Arduino BLE Sense), which already has a gyroscope integrated. In order to access this, the following code was used:

> using System.IO.Ports;
> public class GetGyroscopeData : MonoBehaviour
> {
>     SerialPort sp = new SerialPort("COM10", 9600);
>     public Vector3 currentRotation;``

> void Start()
>     {
>         sp.Open();
>         sp.DtrEnable = true;
>         sp.ReadTimeout = 100; 
>         sp.WriteTimeout = 100;
>     }

> private void readSerialInput()
>     {
>         //Debug.Log(sp.ReadLine());

>         string[] splitResult = sp.ReadLine().Split(',');

>         float x = float.Parse(splitResult[0]);
>         float y = float.Parse(splitResult[1]);
>         float z = float.Parse(splitResult[2]);

>         currentRotation = new Vector3(x, y, z);
>     }

This code sends the x,y and z values over a serial port as a string. This was then simply read out by Unity via this code (simplified version):
> 

