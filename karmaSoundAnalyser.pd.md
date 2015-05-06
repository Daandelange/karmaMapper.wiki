# karmaSoundAnalyser.pd
This is a standalone sound analyser based on PureData Extended.  
Spreads MIR data over a LAN network using OSC.  
The `.pd` patch is located in [`/utilities/karmaSoundAnalyser.pd`](https://github.com/Karma-Kusala/karmaMapper/tree/master/utilities)
![karma Kusala Pure Data Sound Analyser](https://raw.githubusercontent.com/Karma-Kusala/karmaMapper/master/utilities/karmaSoundAnalyser/karmaSoundAnalyser.png)

## Required
It should run on Windows, Linux and Mac. Even Raspberry Pi should be able to run it.  
- [PureData Extended](https://puredata.info/) `0.4.3`  
- [Pd-Aubio](http://aubio.org/pd-aubio/) `0.4.1`  
  _If you're having trouble compiling, switch to the [dev branch on GitHub](https://github.com/piem/pd-aubio/tree/develop)_
- 

## Useful Ressources  
- http://en.flossmanuals.net/pure-data/index/  
- To route audio sources: a virtual mic like [JackAudio](http://jackaudio.org/) _(lin)_, [JackOSX](http://www.jackosx.com/) _(mac)_, [SoundFlower](https://rogueamoeba.com/freebies/soundflower/) _(mac)_.
- http://www.pd-tutorial.com/english/ch03s08.html

## Routing
Open the `.pd` patch and you'll see exactly what's mapped to what.