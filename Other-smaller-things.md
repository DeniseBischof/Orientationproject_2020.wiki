## Spacial audio for mouse movement

Since the wand is currently quite hard to get (since we can't really meet) I have decided to at least give auditive feedback using spatial audio in unity.

Spatial audio is already implemented in unity, so I just had to turn it on in the audio source.

I simply added the audio source that is supposed to play while the wand is active to a game object, that is following the mouse via script. The audio listener (camera object) is in the middle of the scene, so when the object (following the mouse) moves around it emanates the sound simulating a 3D space.

Code in Unity to follow mouse:

```javascript
void LateUpdate()
    {
            Vector3 temp = Input.mousePosition;
            temp.z = 5f;
            this.transform.position = Camera.main.ScreenToWorldPoint(temp);
    }

```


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
