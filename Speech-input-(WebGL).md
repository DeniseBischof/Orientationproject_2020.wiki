Implementing the WebGL speech input was a bit harder, but worked out in the end. For this, I incorporated the . This plugin, however, requires a browser with the [built-in Web Speech API](https://wicg.github.io/speech-api/), like Chrome. ([Overview](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API#browser_compatibility))

Thankfully I found an [implementation](https://github.com/tgraupmann/UnityWebGLSpeechSynthesis), that worked surprisingly well. I adapted the code to my needs and integrated it into my scenes.

Sadly, there are still some bugs sometimes, which mainly happen because, in December of 2018, Chrome added a speech restriction that the speak() method can't be invoked until a web page has some user interaction. This sometimes causes the application to freeze and not work at all.

Similar to the windows speech API, we first set the words, that we want to listen for. We then iterate through every word, that the "SpeechDetectionPlugin" has found and compare it to our input strings. If they find a match, we start our predefined method.

Simplified version:

```javascript

#if UNITY_WEBGL

namespace UnityWebGLSpeechDetection
{ 
public class WebGL_VoiceCommands : MonoBehaviour
{
    private ISpeechDetectionPlugin _mSpeechDetectionPlugin = null;
        
    private List<string> _mWords = new List<string>();

        [SerializeField]
        private string[] wordsToDetect;

        public StartThisEvent ifTextFound
        {
            get { return doThis; }
            set { doThis = value; }
        }

        private void methodToDo()
        {
            // do something
        }


        IEnumerator Start()
        {

            // subscribe to events
            _mSpeechDetectionPlugin.AddListenerOnDetectionResult(HandleDetectionResult);


            foreach (string word in wordsToDetect)
            {
                _mWords.Add(word.ToLower());
            }
        }

        bool HandleDetectionResult(DetectionResult detectionResult)
        {
            if (null == detectionResult)
            {
                return false;
            }

            SpeechRecognitionResult[] results = detectionResult.results;

            if (null == results)
            {
                return false;
            }

                foreach (SpeechRecognitionAlternative alternative in alternatives)
                {
                    if (string.IsNullOrEmpty(alternative.transcript))
                    {
                        continue;
                    }
                    string lower = alternative.transcript.ToLower();

                    foreach (string word in _mWords)
                    {
                        if (lower.Contains(word))
                        {
                            methodToDo();
                            break;
                        }
                    }
                }
            }

            return false;
        }
    }
 }
#endif