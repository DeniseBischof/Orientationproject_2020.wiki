The first speech input I implemented, was the [microsoft speech input](https://docs.microsoft.com/de-de/windows/mixed-reality/develop/unity/voice-input-in-unity). This was originally intended to be for mixed reality applications, but worked out perfectly fine in normal desktop windows builds. The only tricky thing is, that if special windows scripts are anywhere in the project (not even the build scene) it is impossible to build it for another platform such as WebGL. As a workaround, I found out, that Unity scripts can contain platform dependent compilation which can simply be inserted into the problematic classes.

The windows speech library simply has to be imported. Then a keyword recognizer has to be created, that will contain a new dictionary with the words we will add in this example via code. The recognizer will constantly listen for the keywords, and, if found, start the assigned method.

```javascript

#if UNITY_EDITOR_WIN
using UnityEngine.Windows.Speech;

public class DestroyThisObject : MonoBehaviour
{
    // Voice command vars
    private Dictionary<string, Action> keyActs = new Dictionary<string, Action>();
    private KeywordRecognizer recognizer;

    public string[] wordsToBeRecognized;

    // Start is called before the first frame update
    void Start()
    {
        keyActs.Add(wordsToBeRecognized, someMethod);
        recognizer = new KeywordRecognizer(keyActs.Keys.ToArray());
        recognizer.OnPhraseRecognized += OnKeywordsRecognized;
        recognizer.Start();
    }

    void OnKeywordsRecognized(PhraseRecognizedEventArgs args)
    {
        Debug.Log("Command: " + args.text);
        keyActs[args.text].Invoke();
    }

    public void someMethod()
    {
         //do something
    }
}
#endif
```