# Setup
Here's how to setup the project and get it to compile/run it.
## Hardware
The karmaMapper is meant to run on a _heavy_ computer with a good CPU/GPU/RAM, but any decent computer on MAC/WINDOWS/LINUX should be able to run it.  
Some dependencies (the music analyser, a GUI, etc) can run on standalone computer like [rpi](https://www.raspberrypi.org/) (and communicate with OSC over a LAN network. Of course you can also run them all on the same computer.
## Openframeworks
[Download & install OpenFrameworks](http://openframeworks.cc/download/)  
`cd /my/dir/to/OF/apps/myApps` then  
`git clone https://github.com/Karma-Kusala/karmaMapper/`

Please also install the following **ofxAddons**:  
- [ofxAbletonLiveSet](https://github.com/satoruhiga/ofxAbletonLiveSet)
- [ofxUI](https://github.com/rezaali/ofxUI/)  
- [ofxTextBox](https://github.com/toruurakawa/ofxTextBox), depends on [ofxTrueTypeFontUC](https://github.com/hironishihara/ofxTrueTypeFontUC/)  
- [ofxVLCRemote](https://github.com/runemadsen/ofxVLCRemote) _(also enable the RC interface in `VLC < Preferences < Show All < Main Interfaces`)_

The following required addons are already included in OpenFrameworks:  
- [ofxXmlSettings](http://openframeworks.cc/documentation/ofxXmlSettings/ofxXmlSettings.html) _(already included in OF)_  
- [ofxAssimpModelLoader](http://openframeworks.cc/documentation/ofxAssimpModelLoader/ofxAssimpModelLoader.html)  
- [ofxOSC](https://github.com/openframeworks/openFrameworks/tree/master/addons/ofxOsc) - Already included in OpenFrameworks, but you have to set your project's **header search paths** to: `$(OF_PATH)/addons/ofxOsc/libs/oscpack/src` and `$(OF_PATH)/addons/ofxOsc/src`.  