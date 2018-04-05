# Discussions about psytrance audio analysis
Briefly, the audio analysis part should run independently on a [RaspberryPi](http://www.raspberrypi.org/) which is cheap, extremely portable/small and it should be performant enough for audio analysis and diffusion. Meanwhile, anything remains possible. Tests have to be done for best performance and stability.

We aim to be able to analyse psytrance music but it would be great if any music works. Many existing MIR tools don’t perform well with psytrance music.  
Note that it must also be real-time wit the less possible delay.  

Being familiar with how computers handle sound can be useful. (audio buffers, windows, etc.)  

# Collaborators
All people involved in the audio analysis part:  
 - Daan		- Dev  
 - FX23		- Psytrance Analysis Techniques (Discussions)  
 - Kévin Pouget	- Dev  


# Hardware
We aim to make it run on a [raspberryPi](http://www.raspberrypi.org/).  
It has no sound input so will need either a GPIO sound card or a USB sound card which seems to be cheaper.  
 - [MCP3002 Dual Channel ADC](http://skpang.co.uk/blog/archives/615) (cheap DIY solution)
 - [List of RPi-compatible USB sound cards](http://elinux.org/RPi_VerifiedPeripherals#USB_Sound_Cards)

# Networking
[PulseAudio](http://www.freedesktop.org/wiki/Software/PulseAudio/) analyse and transform audio streams by intercepting it between software and hardware. [ [Rpi compatible](http://dbader.org/blog/crackle-free-audio-on-the-raspberry-pi-with-mpd-and-pulseaudio) ]  

[ofxOpenVJ's FFT OSC transmitter](https://github.com/benMcChesney/ofxOpenVJ/tree/percy/ofxFFT_to_OSC) (using [ofxFFT_to_OSC](https://github.com/adenine/ofxFFT_to_OSC))

[JackOSX](http://www.jackosx.com/): fast audio routing on mac, virtual microphone (alternative: [Soundflower](https://rogueamoeba.com/freebies/soundflower/) )
[JackAudio](http://jackaudio.org/downloads/) : same but for linux


# MIR Properties (Music Information Retrieval)
Below is a list of properties that we could extract and use for animation purposes:
 - FFT Spectrum: a series of bands representing the amplitude of a given frequency domain.
 - volume / rmsVolume
 - balance // channel comparison
 - Tempo Detection
 - BPM Detections
 - Pitch Tracking
 - onSet / Bass / beat detection
 - etc. (to be completed)


Alternatively, it could be nice to experiment with extracting other variables that match our way way of perceiving music. 
 - Identify particular sounds and detect them over time ?
 - Break detection (cf: “Da Break” / “Ça Galoppe” from FX23)
 - Music complexity
 - Silence detection // new track/DJ ?
 - Musical patterns ?
 - etc.

# Audio Tools // Host Apps
 - [PureData](https://puredata.info/) ( [see this demo video](https://vimeo.com/84516862) ) (opensource Nodal sound programming interface)
 - [SuperCollider](http://supercollider.sourceforge.net/) - opensource c++ audio framework
 - Directly within [OpenFrameworks](http://openframeworks.cc/) ? ( [audioIn() event callback](http://openframeworks.cc/documentation/sound/ofSoundStream.html) )
 - [Sensomusic Usine](http://www.sensomusic.com/) [proprietary software] ( see [FX23’s video](https://www.youtube.com/watch?v=jyvkzBjq2UA) )  
 - [Ethno Tekh::Splash](https://vimeo.com/81874801) or [DataRacket](http://www.ethnotekh.com/software/data-racket/) - Analyse audio streams, send via OSC - Sound visualiser + analyser tool (proprietary?)  
 - [Essentia Algorithms](http://essentia.upf.edu/documentation/algorithms_reference.html) ( [OF Wrapper](https://github.com/leozimmerman/ofxAudioAnalyzer) )  - Algorithms for real time sound analysis. 
 - [libPD OpenFrameworks wrapper](https://github.com/danomatika/ofxPd) - Load `.pd` patches in OF.
 - [Kapture for Ableton Live](https://liine.net/en/products/kapture/) - Send your live set status over OSC.  
 - [TDAbleton](http://www.derivative.ca/wiki099/index.php?title=TDAbleton) - Send Ableton Objets via OSC.


# MIR Ressources // Docs
 - [Music Animation Machine](http://www.musanim.com/mam/hist20.html) - plenty of useful methods for extracting information from music.  
 - [TimbreID](http://williambrent.conflations.com/pages/research.html#timbreID) for Pd.  
 - [Sound Analyser](https://github.com/adamstark/Sound-Analyser) audio plugin (sends trough OSC).  

# MIR Libraries
 - [Lib Aubio](http://aubio.org/): onSet detection - beat tracking - tempo tracking -  frequency tracking