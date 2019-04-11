## Monday:
Today I started working on improving the jitter that was so noticeable on the pi. My main gripe with the system comes from the fact that it worked so well on my computer, yet seemed to lose its accuracy when running on the pi. The reason I find this so annoying is that there really isn't much reason for the pi to be so jittery. Regardless of whether the command to control the motor comes from my computer or the pi, the ODrive motor controller does the heavy lifting in calculating the exact currents to send, so there really shouldn't be much difference between the two. 

Complaints aside, the drawings that the machine was able to produce were extremely impressive: now that the machine could lift the pen up and down during movement, it could draw multiple forms in a single drawing, meaning it could draw stuff like:

[[images/Untitled.png]]

Which is pretty darn cool!

## Tuesday:
Today I began my expedition to find out what the limits of my artistry were! I immediately, after performing some basic slice of life cleanups, set out to draw what I had dreamed of from the very start:

_The Cool [S](https://en.wikipedia.org/wiki/Cool_S)_

And I succeeded!

[[images/20190319_081237.jpg]]

I then proceeded to draw a variety of different objects and symbols. So much power!

[[images/canada.jpg]]

[[images/tiger.jpg]]

I then set out for an even more dangerous adventure:

[[images/Albert.svg]]

## Wednesday:
It went pretty alright!

[[images/20190320_120845.jpg]]

And also:

[[images/20190320_124959.jpg]]

I've spent a lot of time gesturing at how cool the drawings are, but I should probably spend some time explaining how it works. The first step is to pull a list of evenly stepped coordinates from a certain image. Basically, if you have the right type of svg (which is just an xml file) that has a list of path parameters, you can parse the file for those strings and use the svg.path library to convert it into a Path object. Path objects can return a coordinate based on a parameter that dictates how far along the path it's traveled. For example, calling point(0.5) on a line returns the midpoint of the line. In this manner (with a little rescaling to account for individual segment length and the length of individual steps) you can get a set of evenly spaced coordinates. 

[[images/point.png]]

Then, it's just a matter of implementing the coordinates. Since the resolution of the image greatly affects the size in pixels, I've implemented a scaling variable and a couple of offsets in order to position the image in the correct location.

[[images/positions.png]]

## Thursday:
Today I worked on improving the system, and in order to do so, I started collecting a bunch of sample images to play with. I collected a wide variety of images, and found that the program would (kind of obviously) work best with line art. I thus narrowed my sample images to these:

[[images/closed_eyes.svg]]

[[images/dragon.svg]]

[[images/elephant.svg]]

[[images/turned_away.svg]]

I also took a note from Kenny and had the program have two separate functions, one to build the coordinate arrays and one to actually draw them. This shortened the time it took to draw them significantly, since the majority of the waiting time came from waiting for the pi to calculate the drawings.

## Friday:
I was away at a Mock Trial competition!




