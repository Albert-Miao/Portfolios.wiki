## Monday:
Today I got to work on rewiring the wires that were on the machine, as well as reattaching the pen holder onto the moving components. Thus, I went and made use of the extensive soldering practice I got with the One Calorie Workout and finished up the encoder wire, then attached the wires to the motor. Most of the trouble game from fitting the ODrive, encoder, and stepper wire through one chain, but I managed to eventually after replacing the old chain with a larger one.

[[images/20190415_133408.jpg]]

However, I realized that these wires would not fit in the second energy chain that traveled along the y-axis since I would have to add another ODrive and encoder wire. Thus, we ordered a new one.

## Tuesday:
Some more setbacks, getting closer though. Since I couldn't really do anything until this afternoon, when the parts came, I quickly made the framework for the movement of the motor along the z-axis, which was really just a matter of replacing one command and the initialization of the stepper motor. I spent the rest of the morning working on my portfolios. Then, in the afternoon, I ran to the office and grabbed the packages, stealing my energy chain and tried to fit the wires through. Even with the extremely large energy chain (almost twice as wide as our previous one) it was still a hassle. With some help with Leo, the chains are through, and the wires are reattached.

## Wednesday:
I forgot to mention yesterday, but there were still some setbacks in the machine that caused some delay. For one, the energy chain bracket that held the old, thinner chain was not large enough to secure the chain in place, so Mr. Shelton helped me cut the piece eventually. Thus the energy chain was working again, but only after a while. 

Another thing that took a little bit of time was the fact the One Calorie Crew met with a film student today that we would be working with in order to make a video of sorts. We would basically recreate the process that we went through in contributing to the exhibit, so I was included with the old machining crew. I felt a little odd, make-believe contributing to the design that we had already done in order to recapture footage, but there were aspects that were new. It turns out that our discussion turned to newer things that we had to do before Maker Fair, like the making of light bulbs. Once those were done, I would be free to program the light show. Hopefully I'll be able to finish up Gantry Game (although secretly I would prefer to keep working on the Gantry Game; much more interesting programming!)

## Thursday:
Today I left early since I had a free sixth, but not before running tests on the different heights that the motor could go to and fine-tuning the system. Since there is a new method of raising and lowering the pen, I had to measure all the necessary positions that the pen would go to, as demonstrated down below.

[[images/Capture.PNG]]

This list also includes the positions that the x and y axis would be going to when picking up pens, since that information would likely also be useful. Tomorrow, I'll work on getting a routine down that would make this process a lot faster.

## Friday:
As promised, I started to work on the picking up and putting down of pens. Basically, this section was a little more tedious, as it constituted mostly just testing different values to see which ones worked rather than doing some fancy cool conceptual programming stuff. Still, it was programming, which I haven't gotten to do in weeeeeeeeeks.

There were a couple of issues that still need to be resolved. For one, I'm worried that the exact constants for the positions will end up not mattering if the homing code is not almost perfect every single time. If it's off by even a little bit, the carriage will slam onto the tops of the pens and ruin the machine. Another thing is that the gripper still takes a super long time to latch onto the pens, but hopefully, some of the new microstep code should work.
