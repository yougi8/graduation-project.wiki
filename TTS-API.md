# Web Speech API
[Web Speech API](https://wicg.github.io/speech-api/) supports speech recognition and speech synthesis through JavaScript for web developers. 
Developers can either receive user voice as input or use text-to-speech as output.
This is not a W3C standard, so it can be used only if the browser supports it.      
Web Speech API provides two interfaces below.
1. SpeechRecognition Interface
2. SpeechSynthesis Interface   

## The SpeechSyntehsis Interface
We used SpeechSynthesis Interface. See below for a list of compatible browsers.
![](https://github.com/yougi8/graduation-project/blob/main/images/Speech_syntehsis_API.jpg)
[Link](https://caniuse.com/?search=TTS)   
It is supported by most web browsers in use.
![](https://github.com/yougi8/graduation-project/blob/main/images/Speech_syntehsis_API2.jpg)

```
var msg = new SpeechSynthesisUtterance(); // load TTS
var voices = window.speechSynthesis.getVoices(); // load voices   

...

function speech(txt){
	if(!window.speechSynthesis){
		alert("browser does not support TTS.");
		return;
	}
	
	var lang = 'ko-KR';
	window.speechSynthesis.cancel();
	
	msg.voice = voices["Optional"];
	msg.volume = "0 to 1";
	msg.rate = "0.1 to 10";
	msg.pitch = "0 to 2";
	msg.lang = lang;
	msg.text = txt

	window.speechSynthesis.speak(msg);
}
```
It works by calling the function defined above, passing the message you want to synthesize to the parameter.