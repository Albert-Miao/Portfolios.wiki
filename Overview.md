In high school, I was a part of the DPEA, an organization focused on promoting STEM education for youths by leading a four-year course in manufacturing, design, electrical engineering, and programming. Students in their senior year then design exhibits to shipped to major science museums around the US, such as the Exploratorium, in order to inspire younger kids to pursue an interest in STEM.

My first exhibit was the One Calorie Workout, my role being the programmer and electrical engineer.
I worked on this project for four and a half months, starting September my senior year of high school.

[OCW Portfolio](https://www.youtube.com/watch?v=y7_jRLwYJgo&feature=youtu.be)

After working on the One Calorie Workout in February, I started working on my next project, the Gantry Game, alongside it.

The Gantry Game basically functions as a 2D printer: by moving around a central chassis, holding a sharpie, along the xy plane, the machine can make incredibly detailed sharpie art.

[[images/20190320_124959.jpg]]

The machine runs off a Raspberry Pi, controlling four brushless motors and one stepper motor using two ODrive motor controllers and one SlushEngine controller. The chassis rests on a horizontal rail and moves left and right through one brushless motor, while the horizontal rail itself moves vertically using two brushless motors. On the chassis, the fourth brushless motor raises and lowers the pen, while the stepper controls a collet system that grabs onto the pens.

The goal for this project, programming wise, was to have the machine be controlled by two joysticks in the front of the exhibit and a touch screen to configure settings. There would be two modes, freehand and automatic. In freehand, the machine would run off of the two joysticks such that one controlled the x-axis and one controlled the y-axis. This way, two patrons would have to cooperate in order to correctly draw a piece. Even then, due to the imprecision of joysticks, they would most likely be unable to create a stellar drawing. Thus, in automatic mode, you should be able to take any image and convert it to a drawing.

When I first received the frame for this project, the first issue I immediately came across was that at high speeds, the fact that two motors controlled the horizontal rail meant that they would jam should one motor be slightly faster than the other, and shift the horizontal rail into a diagonal position. This was obviously not great for the project, so I programmed a short velocity control that repeated accounted for the difference between the two motors' encoder readings.

[[images/PID.png]]

Next, after connecting the motors to the motor controllers and redesigning the chassis slightly, I set about making the machine follow a defined path. This was the biggest problem of the project, as I had to determine exactly how the machine would constantly check itself to ensure it traveled along the edges of the piece properly. Eventually, I decided that I would use the photo format .svg.

An svg file does not describe pictures using the pixel's individual colors, but rather in terms of defined functions, such as lines, ellipses, and bezier curves. In terms of displaying a picture on a screen, this means that you can have a scaling image that does not become too blurry or too sharp when it is too big or too small, respectively. However, for our purposes, it means that we can capture the functions defined by the svg and convert them to coordinates the machine can draw.

I ended up deciding to have the machine move through a series of setpoints that I feed into the machine, based off the functions I retrieved from the svg. Essentially, after taking the functions defined by the svg, I define a "piece length" based on how fast I want the chassis to move, how often I want to send the motors a new command, and how large I want the image to be, and have my computer grab coordinates from the functions that were a piece length apart. From there, all I had to do was send those coordinates to the pi, and have them be loaded in discrete intervals.

In order to have an svg that will work with the conversion to coordinates code, I used a public repo titled color_trace_multi.py that allowed me to bitmap trace an image according to a specific palette of colors, specifically the colors of the sharpies in the machine. This means that I can take any image that I want, and have it be converted into something the machine can draw.

[[images/zelda.jpg]]

This exhibit was taken to Maker Faire and presented in our local DPEA showcase in May. Wherever the machine went, the children loved being able to draw with the machine, and the adults in the crowd were thoroughly impressed with not only how the machine was able to draw any image, but how it could identify the specific lines that were required to trace the image. While there is still some work that needs to be done on the machine, namely some prettying up of the UI, I'm confident that the Gantry Game will continue to impress many others.