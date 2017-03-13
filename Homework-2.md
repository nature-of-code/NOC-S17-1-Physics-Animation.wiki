## Review
* Physics and Forces
  * [Nature of Code Chapter 2](http://natureofcode.com/book/chapter-2-forces/)
  * [Videos 2.1 - 2.6](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZRrqLcQ5BkBKmBLiGD8n4O)
  * [Processing examples](https://github.com/shiffman/The-Nature-of-Code-Examples/tree/master/chp02_forces)
  * [p5.js examples](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/tree/master/chp02_forces)
* Next week we will look at both [Chapter 3](http://natureofcode.com/book/chapter-3-oscillation/) and [Chapter 4](http://natureofcode.com/book/chapter-4-particle-systems/) from The Nature of Code. After you finish your homework, if you have some extra time, you might scan over the text or [watch a few of the videos](https://www.youtube.com/user/shiffman/playlists?shelf_id=6&sort=dd&view=50) in advance. It's a lot of material so I'm just going to cover a few key aspects in class.

## In-class Examples
* [Tues Particle Physics](http://alpha.editor.p5js.org/natureofcode/sketches/Sy-fhmRwx)
* [Tues Particle Attraction](http://alpha.editor.p5js.org/natureofcode/sketches/SyFkDVCwx)
* [Wed Particle Attraction Processing](https://drive.google.com/open?id=0B_wjjKDFNiwFa3k0WDlJVjhVaUk)
* [Wed Particle Attraction p5.js](http://alpha.editor.p5js.org/natureofcode/sketches/B16yYK1dx)
* [Noise Path 1](http://alpha.editor.p5js.org/natureofcode/sketches/HJUOX_1dx)
* [Noise Path 2](http://alpha.editor.p5js.org/natureofcode/sketches/ryvhHuJ_e)

## Assignment: Choose one or create your own.
* Rework your motion sketch from week 1 using vectors (`PVector` in Processing, `p5.Vector` in p5).  Try incorporating the concept of _forces_ into the environment by affecting _only_ the acceleration.   Create a formula for calculating a dynamic acceleration, one that changes over time based on any number of factors.  What happens if you make more than one object via an array.
* Using forces, simulate a helium-filled balloon floating upward (and bouncing off the top of a window).  Can you add a wind force which changes over time, perhaps according to Perlin noise?
* Create an example where instead of objects bouncing off the edge of the wall, an invisible force pushes back on the objects to keep them in the window.  Can you weight the force according to how far the object is from an edge, i.e. the closer it is, the stronger the force?   
* Create pockets of air resistance / friction in a p5 sketch.  Try using circles instead of rectangles, i.e. pockets of mud (or ice).  What if you vary the strength (drag / friction coefficient) of each circle?   What if you make some of them the opposite of drag—i.e., when you enter a given pocket you actually speed up instead of slow down?
* Can you create an example where all of the Mover objects are attracted to the mouse, but repel each other?  Think about how you need to balance the relative strength of the forces and how to most effectively use distance in your force calculations.
* Research a force not covered in class and implement it as a vector.
* Use the concept of forces to visualize some input (could be data, literal example would be get windspeed online and translate to a wind force in p5, but feel free to think more abstractly)
* Build a sketch that has both "Movers" and "Attractors".  What if you make the Attractors invisible?  Can you create a pattern / design from the trails of objects moving around attractors?  See the [Metropop Denim project by Clayton Cubitt and Tom Carden](http://processing.org/exhibition/works/metropop/) for an example.
* Model the [terminal velocity of a cat](http://www.radiolab.org/story/94843-taking-plunge/).

### Directions
   * Document your work on the web and link to it below.  
   * If you are using Processing or some other offline tool, add a <b>copy</b> of your work to [our shared Google Drive folder](https://drive.google.com/open?id=0By7ZpDBHBRssaVRKNDF3ZnNoZ0k).  If you are using the [p5.js web editor](alpha.editor.p5js.org) or other online editor like [codepen](http://codepen.io/), you do not need to share your code this way.
   * Try to post by the evening before class if at all possible.
   * Add any questions below.

### Questions
* your question here -- your name (optional)
   * an answer will appear here
* What is the difference between `setMag()` and `limit()`?
   * Let's say `v` has a magnitude of 5.  `v.setMag(10)` --> a magnitude of 10.  `v.limit(10)` --> a magnitude of 5.  `limit()` only sets the magnitude to that number if it exceeds the value whereas `setMag()` always sets the magnitude to the number.

### Post your work - Wednesday Section!
* Alex - [Using the Force] (http://www.alexfast.net/category/nature-of-code/) 
* Anne - [Button Bounce](https://alpha.editor.p5js.org/AnneKGoodfriend/sketches/H1wZB-r_g), [Click to Grow](https://alpha.editor.p5js.org/AnneKGoodfriend/sketches/rkkaDWHOe), [Many Bouncing Buttons](https://alpha.editor.p5js.org/AnneKGoodfriend/sketches/H1gBXXBOg)
* Corbin - [click around] (http://stevejr.net/AHOUSEDIVIDED/NOC_homework_week2/index.html)
* Daniel -[documentation](http://www.danielsilber-baker.com/nature-of-code-hw2/) and [just the thing (needs chrome to use audio input)](https://alpha.editor.p5js.org/full/BkGCT9Xue)
* Grau - [forces](http://blog.graupuche.info/NoC-week3/)
* Jinhee - [blog](http://www.jinheeahn.com/2017/03/06/week2-acceleration/)
* Diana -[Blog](http://kyungana.com/2017/02/08/week3_vectors-and-forces/)
* Manning - [Green Light](http://alpha.editor.p5js.org/horizonqu/sketches/H1ylTO9Kl)
* Miao -
* Pan - [drop a ball](https://alpha.editor.p5js.org/pan8915/sketches/Syg1zLd_x)
* Paula - (http://www.paulaleonvendagar.com/wp-admin/post.php?post=659&action=edit)
* Steven - [Homework 2](http://stevenraysimon.com/itp/natureCode.html)
* Mint - [Code](https://alpha.editor.p5js.org/wboony/sketches/rydEtsd_x),[Blog](http://www.worayalab.com/nature-of-code/)
* Shelley - [Force](http://www.shelleyhu.com/2017/02/08/week-2-force/)
* Tong - [Chasing](http://www.xitongxu.com/2017/02/07/chasing-fires/)
* Teresa -[Foraging](https://alpha.editor.p5js.org/tianrandesign/sketches/r1AyvGd_e)
* Luqian - [week2](http://alpha.editor.p5js.org/LuqianChen/sketches/ryR0nxO_e) 

### Post your work - Tuesday Section!
* Aaron -
* Ada - [Particles and Attractors](https://adazhaoblog.wordpress.com/category/nature-of-code/)
* Daniella - [symmetry](https://alpha.editor.p5js.org/full/ry6ERF87x)
* Danni - [mesh](https://alpha.editor.p5js.org/dannihuang/sketches/ByLFzzU_x)
* Dong Chan - 
* Ji Young - [Black Snakes] (http://alpha.editor.p5js.org/full/Hyv050Idx)
* Pilar - [Siamese Deer Squabble](http://itp.pilargomezruiz.com/2017/02/07/siamese-deer-squabble/)
* Michael - [Wind and Gravity](http://alpha.editor.p5js.org/mgs/sketches/ryBgD8vue)
* Oriana - [http://alpha.editor.p5js.org/full/Sk3YFeI9x]
* Tiri - [Firework](http://alpha.editor.p5js.org/Tiri/sketches/rktoOEvux)
* Utsav - [Moving Mandala](http://www.utsavchadha.com/2017/02/07/moving-mandala/), [code] (https://github.com/utsavchadha/nature_of_code/tree/master/attraction_basic)
* Yun - [Leaves and Drops] (https://alpha.editor.p5js.org/yunchoi/sketches/ryz0ToIOx)
* Yuqiao -[star cloud](https://alpha.editor.p5js.org/YuqiaoQin/sketches/SyFaITU_g)
* Zhuoxi - [Hairdryer and balloons](https://alpha.editor.p5js.org/Zhuoxi/sketches/SyfB6LWsl)