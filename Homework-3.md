## Review
* Oscillation
  * [Nature of Code Chapter 3](http://natureofcode.com/book/chapter-3-oscillation/)
  * [Chapter 3 Videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bR4BcLjHHTopXItSjRA7yG)
  * [Processing examples](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation)
  * [p5.js examples](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/tree/master/chp03_oscillation)
* Particle Systems
  * [Nature of Code Chapter 4](http://natureofcode.com/book/chapter-4-systems/)
  * [Chapter 4 Videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Z9hI4mSgx2FlE5w8zvjmEy)
  * [Processing examples](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp04_systems)
  * [p5.js examples](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/tree/master/chp04_systems)
* Next week we will look at [Chapter 6](http://natureofcode.com/book/chapter-6-agents/). After you finish your homework, if you have some extra time, you might scan over the text or [watch a few of the videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6YHt0dtyf4uiw8tKOxQLvlW) in advance. 

## In-class Examples
* [Polar Spiral](http://alpha.editor.p5js.org/natureofcode/sketches/Bk9KyuDul)
* [Angular Motion](http://alpha.editor.p5js.org/natureofcode/sketches/rJm6GpOOl)
* [Graph Wave](http://alpha.editor.p5js.org/natureofcode/sketches/rymjJaude)
* [XY Harmonic Motion](http://alpha.editor.p5js.org/natureofcode/sketches/S1MpTnuOe)

## Assignment: Choose one or create your own.
* Design a creature with oscillating parts (legs, wings, antennae, etc.)  Consider tying the speed of oscillation to the speed of the creature's linear motion.  Can you make it appear that the creature's internal mechanics (oscillation) drive its locomotion? [Example solution](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation/AttractionArrayWithOscillation).
* Experiment with [polar roses](http://en.wikipedia.org/wiki/Rose_%28mathematics%29) - [Video Tutorial](https://www.youtube.com/watch?v=f5QBExMNB1I)
* Create a simulation where objects are shot out of a cannon.  Each object should experience a sudden force when shot (just once) as well as gravity (always present).   Add rotation to the object to model its spin as its shot from the cannon.  How realistic can you make it look?
* Create a simulation of a vehicle that you can drive around the screen using the arrow keys: left arrow accelerates the car to the left, right to the right.  The car should point in the direction it is currently moving.
* Simulate the spaceship in the game Asteroids.   In case you aren't familiar with Asteroids, here is a brief description. A spaceship (represented as a triangle) floats in two dimensional space.   The left arrow keys turns the spaceship counter-clockwise, the right clock-wise.  The space bar applies a “thrust“ force in the direction the spaceship is pointing. [Example Solution](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation/Exercise_3_05_asteroids)
* String together a series of pendulums so that the endpoint of one is the origin point of another.
* Use trigonometry to model a box sliding down an incline with friction.  Note that the magnitude of the friction force is equal to the normal force. 
* Rework the wave examples to have a Wave class and visualize the wave using something other than circles. [Example Answer (minus the change in visualization)](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation/Exercise_3_10_OOPWave)
* Using the Spring example as a basis, create a system of multiple bobs and spring connections.  How would you have a Bob connected to a Bob with no fixed anchor? ([Sample Answer 1](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation/Exercise_3_16_springs), [Sample Answer 2](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp03_oscillation/Exercise_3_16_springs_array))
* Apply other forces (liquid drag, wind) to the spring and pendulum simulations.
* Research and implement a simulation of [Torque](http://en.wikipedia.org/wiki/Torque).
* Oscillation in other mediums
  * Oscillating colors? sizes? number of elements on the screen?
  * Use oscillation to control the timing of events on the screen: sounds, the appearance and disappearance of elements.
  * Create polyrhythms with different oscillating patterns that come in and out of phase with each other.
  * Create oscillating pitch patterns in sound.
  * Oscillate playback position or speed of a video.

### Directions
   * Document your work on the web and link to it below.  
   * If you are using Processing or some other offline tool, add a <b>copy</b> of your work to [our shared Google Drive folder](https://drive.google.com/open?id=0By7ZpDBHBRssaVRKNDF3ZnNoZ0k).  If you are using the [p5.js web editor](alpha.editor.p5js.org) or other online editor like [codepen](http://codepen.io/), you do not need to share your code this way.
   * Try to post by the evening before class if at all possible.
   * Add any questions below.

### Questions
* your question here -- your name (optional)
* vector.rotate does not give the correct angle [Sample](https://alpha.editor.p5js.org/adazhao/sketches/HJoXFxxKe)--Ada
* I think my question is I couldn’t successfully get the object to attract each other and I don’t know why it’s not working. I tried to get the mover’s object(flower) to animate according to the attractor’s radius(circle in the middle). The circle would be getting bigger and smaller in the middle. --Mint
   * return force? didn't return the correct force?
* Can we do an example of subtracting vectors in P5?-Pilar
* Is is possible to map to just one of the values of a vector? (eg. just the loc.y component of a location vector)-Pilar


### Post your work - Wednesday Section! 
* Alex - [Polar Rex] (http://www.alexfast.net/2017/02/14/polar-rectangles/)
* Anne - [slider wave](https://alpha.editor.p5js.org/AnneKGoodfriend/sketches/Sk9hmUAOe), [slider flower](https://alpha.editor.p5js.org/AnneKGoodfriend/sketches/SJnngu0ue)
* Corbin - [sounds spin] (http://stevejr.net/Peace/)
* Daniel - [physics controller](http://danielsilber-baker.com/physicsController/) - [the documentation](http://www.danielsilber-baker.com/nature_of_code-w3/)
* Ella -
* Grau - [spring sliders](http://blog.graupuche.info/NoC-week4/)
* Jinhee - [blog](http://www.jinheeahn.com/2017/03/07/week3-pendulum/)
* Diana -[Blog] (http://kyungana.com/2017/02/21/week3_gravity/)
* Manning - 
* Miao - [Rush Hour] (http://thebookofshaders.com/edit.php?log=170214232751)
* Pan - [rotation] (http://thebookofshaders.com/edit.php?log=170215045828)
* Paula - http://www.paulaleonvendagar.com/2017/02/15/back-and-forward/
* Steven - [Guitar Strings] (http://stevenraysimon.com/itp/natureCode.html)
* Shelley - [Math and Colors](http://www.shelleyhu.com/2017/02/15/week-3-math-and-colors/)
* Tong - [Mathematical Pattern] (http://www.xitongxu.com/2017/02/15/mathematical-pattern/)
* Teresa -[Foraging2] (https://alpha.editor.p5js.org/tianrandesign/sketches/HJDzRdWKx)
* Luqian -
* Yueping - [Homework 3](https://vimeo.com/204185891)

### Post your work - Tuesday Section!
* Aaron -
* Ada - [Box and Inclined Plane](https://adazhaoblog.wordpress.com/2017/02/13/box-incline/)
* Daniella - 
* Danni -
* Dong Chan - uploaded to Google drive
* Ji Young - [Circle] (https://alpha.editor.p5js.org/full/r1ObXEgKl), [Blog Post](http://www.jiyoungchun.com/2017/02/14/nature-of-code-circle/)
* Pilar -[Simple sine wave with squares](http://itp.pilargomezruiz.com/2017/02/14/simple-sine-wave/)
* Michael - 
* Oriana - 
* Tiri - [polar flower](http://alpha.editor.p5js.org/Tiri/sketches/H1c5jFgKx)
* Utsav - [Polar rose experiment] (http://www.utsavchadha.com/2017/03/04/polar-rose-contraption/), [Link to code] (https://github.com/utsavchadha/nature_of_code/tree/master/oscillators)
* Yun - [Circular Moving Objects] (http://seetheunseen.xyz/2017/natureofcode/week3/index.html)
* Yuqiao -
* Zhuoxi - [Interact with creature with mouse](https://alpha.editor.p5js.org/Zhuoxi/sketches/Hk_s2P-jx)
* Jade - 
* Mint - [Flower try to Attract](http://alpha.editor.p5js.org/wboony/sketches/rk6cXlxKe), [Flower Pattern](http://alpha.editor.p5js.org/wboony/sketches/SJLf0ylYe)
* Yeseul - [Still on the way to make a grid of springs...](https://www.flickr.com/gp/137961649@N04/0A4144)
* Jamal - [Homework 3](https://github.com/jamalCombs/cannot-find-my-way/blob/master/img/screen_capture.JPG)