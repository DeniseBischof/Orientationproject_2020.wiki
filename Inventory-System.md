I wanted to build an inventory system, that is as simple as possible and modular.

This is an 

For this, I created an Array with all the possible items, that the player can carry. These items are then added as children to the inventory child of the player. Whenever the player picks up an item, the child is turned on via the script. When the method to show the objects is started, an enumerator is called, that waits first, for the "I am carrying" message to play, to then start to iterate through the children, to see which one is turned on and to start the assigned audio clip of the item. If no children are active, the "inventory empty" audio clip will be played.

This is the simplified version of the script:

```javascript

public class ShowInventory : MonoBehaviour
{
    public GameObject[] ObjectsInInventory;

    bool objectsAreActive;

    public void showObjects()
    {
        StartCoroutine(waitForSound());
    }



    IEnumerator waitForSound()
    {
        this.GetComponent<AudioSource>().Play("I_carry");

        while (GetComponent<AudioSource>().isPlaying)
        {
            yield return null;
        }

        for (int i = 0; i < ObjectsInInventory.Length; i++)
        {
            if (ObjectsInInventory[i].activeInHierarchy)
            {
                objectsAreActive = true;
                break;
            }
            else
            {
                objectsAreActive = false;
                break;
            }
        }

        if (objectsAreActive) { 
            foreach (GameObject gameobject in ObjectsInInventory)
            {
                while (gameobject.GetComponent<AudioSource>().isPlaying)
                {
                    yield return null;
                }
            }
        }
        else
        {
            audioSource.PlayOneShot(empty);
            while (GetComponent<AudioSource>().isPlaying)
            {
                yield return null;
            }
        }
    }
} 
```

If the player now wants to directly interact with one of these objects, he can simply say the command such as "destroy" and the name of the object. These components can be individually added to each child object in the inventory. Through this, each child can have different behaviors attached to them.

The simplified version of the destroy example:

```javascript
public class DestroyThisObject : MonoBehaviour
{
    // Voice command vars
    private Dictionary<string, Action> keyActs = new Dictionary<string, Action>();
    private KeywordRecognizer recognizer;

    public string objectName;
    public AudioClip itemDestroyed;


    // Start is called before the first frame update
    void Start()
    {
        keyActs.Add("destroy " + objectName, destroyItem);
        recognizer = new KeywordRecognizer(keyActs.Keys.ToArray());
        recognizer.OnPhraseRecognized += OnKeywordsRecognized;
        recognizer.Start();

        audioSource = GetComponent<AudioSource>();
    }

    public void destroyItem()
    {
        Debug.Log("You destroyed " + objectName);
        StartCoroutine(waitForSound());

    }

    IEnumerator waitForSound()
    {
        audioSource.PlayOneShot(itemDestroyed);

        while (GetComponent<AudioSource>().isPlaying)
        {
            yield return null;
        }

        gameObject.SetActive(false);
    }
} 