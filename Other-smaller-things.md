## Arduino haptic feedback

Since I have already established a connection between the Arduino and Unity, I could simply add some code to start the vibration of the micro-vibration motor.

Arduino Code for module connected to :

```javascript
#define SENSOR 9
void loop() {
int unity= Serial.read();
  if(unity==5)
  {
    analogWrite(SENSOR, 255);
  }
  else
  {
    analogWrite(SENSOR, 0);
  }
```

Unity Code:
```javascript

public void writeSerialOutput()
{
    if (vibrate) 
    { 
        sp.Write("5");
    }
    else
    {
        sp.Write("0");
    }
}

```
