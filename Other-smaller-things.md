* [Easy method calling](#Easy-method-calling)
* [Random Events](#Random-Events)
* [Spacial audio for mouse movement](#Spacial-audio-for-mouse-movement)
* [Arduino haptic feedback](#-Arduino-haptic-feedback)
* [Save system](#-Save-system)

## Easy method calling

In order to make the system as modular as possible, I added an interface, that would call an array of actions whenever a specific command has been called (e.g. recognized word)

I simply call the in Unity integrated event library:

``` javascript
public class StartThisEvent : UnityEvent { }

private StartThisEvent doThis = new StartThisEvent();

public StartThisEvent ifCommandFound
        {
            get { return doThis ; }
            set { doThis = value; }
        }

        private void DoThis()
        {
            UISystemProfilerApi.AddMarker("Button.onClick", this);
            doThis.Invoke();
        }
```

Using this system, I can simply drag and drop other game objects in the editor into the component field and call them from there without further scripting.

Screenshot: 

![screenshot](https://raw.githubusercontent.com/DeniseBischof/Orientationproject_2020/main/Images/methodCall.png)

## Random Events

In order to add some flavour and replayability to games, it makes sense to add some randomized actions. I simply did this by calling the Unity integrated randomizer and turn on specific behaviours or sounds/music. An example would be the music in the Wand Demo, where you a random track starts playing from 3 different songs.

``` javascript
// starting random audio clip
audioSource.clip = AudioClipArray[Random.Range(0, AudioClipArray.Length)];
audioSource.Play();
```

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
## Save system
For saving a third-party plugin was integrated in order to make implementation as easy as possible. In order to use it, lowscope saving simply has to be added to the script. Then an "OnSave()" function is created in the script, in which we can define, which parameters have to be saved. The next time, the game is started again, every variable defined in the save method will be returned through "OnLoad()".

Sadly implementing this made the WebGL games very bug. This is why I had to sadly remove it.

```javascript
using Lowscope.Saving;
using UnityEngine;
public class ExampleScript : MonoBehaviour, ISaveable
{
    public void OnLoad(string data)
    {
        this.gameObject.name = data;
    }

    public string OnSave()
    {
        return this.gameObject.name;
    }

    public bool OnSaveCondition()
    {
        return true;
    }
}
```