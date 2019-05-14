In a world in where rigidbodies are the easiest form of movement, how in the world did I get movement working in a way thats very specific to Mario 64?

Using a character controller was the main way to go for this project. It was simple to get that up and running, but in order to really get that feeling of Mario 64 movement, I had to make sure these things would happen:

* Mario moves forward based on the direction of the camera.
* Mario does not instantly turn around if the opposite direction is pressed.

The basics are this:

We get the direction that the camera is currently facing. We do that by using camera calculations that gets the forward angle of the camera. Whenever there is input, Mario will rotate and move towards which direction the camera is facing. When there isn't input, Mario will stay facing in his previous direction. Alongside that, I did some lerping code that will make Mario rotate slowly, creating the turn around animation. This makes game play feel much more smoother thanks to the animation being nicer. Its a bit of juice that goes a long way.