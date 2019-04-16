## Monday: 
Today I got to work on finishing the reversal of the machine. I tightened the rails, replaced the encoders, etc etc. The majority of my work today, However, went into replacing the wires on the machine. Since the entire thing was flipped over the y-axis, the motor that controls the x-axis is now on the far side of the machine, meaning the wires that connect to that motor and encoder are now too short. Thus, I set up a bit of an extreme setup:

[[images/20190408_101253.jpg]]

And then I went to go add attachments to them. Not much of a mental task, but rather tedious. They were kind of annoying to solder, given that the motor wires needed to be placed in these golden metal caps and the encoder wires had these strange foils surrounding the five of them.

## Tuesday:
Today I reassembled the machine, and aimed to start working on the picking up and putting of pens, finally. However, before I started, I worked on testing why the commands that ran so fast on the computer ran so slowly on the pi. First, I found that the computer ran the command about four times faster than the pi, and it was one specific command. I ended up digging into the function definition and found out that the set position function worked in an inefficient way.

The way that the motor controller works, there are several modes that each axis switches into. Position control, velocity control, trapezoidal trajectory control, current control, just to name a few. I found out that the set_pos function sets the mode to position control, then sends the position. This initial switch to position control is only necessary the first time, so I rewrote the code to include a function that just switched control and rewrote the set pos function. Using this method, the Gantry Game now draws at insane speeds, has fantastic accuracy, and is very quiet (thanks to my resetting of the rails)

## Wednesday:
Well, today is my end, I suppose.

I found out that even though the carriage piece that holds the grabber can now move horizontally enough to grab the pen, the thing cannot reach down far enough to grab them. As a result, I have to do some more mechanical changes. Instead of increasing the range of the pen, I just raised the platform that the pens situated itself on.

I also found out that regardless of my sacrifices, we'll have to make the pen raising and lowering faster, since it's currently slower than my mental processes. Thus, I had to enter the dreaded _machine shop_

[[images/20190410_134627.jpg]]

I had to redesign the entire top section of the grabber, which was **not fun**

## Thursday:
Whyyyyyyyyyyyyyyyyyy

There were three parts that needed to be made: the encoder and motor bracer, the frame for the lead screw, and the spacers. I completed the bracer and spacers, but the one part I gave to somebody else to work on was mysteriously lost after it was completed. It's obviously not David's fault, but I still blame him. As such I spent half of today assembling the parts that I had, and half of it wandering around the academy looking for that dumb part.

## Friday:
Ms. Woods found the part for me (thank you!) so I finished assembling the new motor bracer component.

[[images/20190412_103928.jpg]]

Unfortunately, I still have to do a ton of rewiring, so that'll be an adventure. Basically, I'll have to take out all the wires from the energy chains, solder new brushless motor and encoder wires, and reinsert them. Since the ODrive wires are so much thicker than the stepper ones, we'll probably have to get new energy chains too :(

[[images/20190412_103930.jpg]]