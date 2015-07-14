An `basicEffect` instance is bound to at least 1 `basicShape` instance and is controlled by the `AnimationController` which also passes it some environment variables (todo).  
They can also `#include` to other components such as the `musicAnalyser` so you can make them react to music or you could even connect them to physical devices or any real-world data input.

Please keep performance and optimisation in mind and prefer to do computing power consuming tasks in the GPU so it doesn't affect the main program performance too much.

Feel free to include or not your custom effects. The ones included in the repository serve for examples and sample.

_Note_:  
This [post about "equalizer" rendering](http://forum.openframeworks.cc/t/stardust-openframeworks-equalizer/19619) might be interesting.

## Structure
 - **Files**  
__Effects__ are stored in [`src/effects/myEffect.cpp`](https://github.com/Karma-Kusala/karmaMapper/tree/master/src/effects) together with its `myEffect.h` file.  __Subclasses/dependencies__ can be included in the same file or in separate files. Please name them according to your effect like `src/effects/myEffectSubClass.cpp` + `myEffectSubClass.h`  
If you effect needs __data ressources__, please store them in [`bin/data/effects/myEffect/`](https://github.com/Karma-Kusala/karmaMapper/tree/master/bin/data/effects)  
 - **Code**  
_(todo)_

## Libraries
A list with some graphic libraries, sample code and techniques that could be included as effects for animation purposes:  
 - [SuperFormula](http://en.wikipedia.org/wiki/Superformula) ([article](http://dataisnature.com/data01/index.php?paged=11), [music video demonstration](https://vimeo.com/1802478), [another animation](https://vimeo.com/9805855), [OF SuperFormula 3D implementation](https://github.com/kamend/Superformula3d/), [a 2D shader based of implementation](https://github.com/chimanaco/ofStudies/tree/master/021_superFormula2DTween))
 - [Celular Automata](http://en.wikipedia.org/wiki/Cellular_automaton)  
 - [Lissajous Waves reacting to sound](https://www.youtube.com/watch?v=rtR63-ecUNo) ([explanation](http://www.jerobeamfenderson.net/post/101351329308/how-it-works)) ([Another beautiful one](http://audiobulb.com/create/Lissajous/Lissajous.htm))
 - [Animus Visualiser](https://github.com/codygibb/animus-visualizer) ([video](https://vimeo.com/126428391))
 - Some libraries from [Neil Mendoza](http://www.neilmendoza.com/code/) (ofxPostProcessing, etc.)

## Media Client + Server for video streaming
It would be awesome to be able to stream video to a RaspberryPi computer which you can tape to a video projector.  
- [MediaPlayer_server](https://github.com/joanielemercier/MediaPlayer_server) + [MediaPlayer_client](https://github.com/joanielemercier/MediaPlayer_client)  
- [piWall](http://www.piwall.co.uk/)