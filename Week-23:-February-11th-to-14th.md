## Monday:
I continued work on the ODrives alongside Blake, working to get the two ODrives running together in parallel. Writing into the tools.py file, I attempted to write a full PID loop that would adjust the velocities of each motor based on the difference in encoder values between the two.

[[images/PID.png]]

I already knew that PID refers to the error correction based on the proportion, integral, and derivative of the current error, but I had never implemented one before. After a bit of internet scouring, I decided that the easiest method would be to just estimate the integral by keeping a sum of all the previous error and the derivative by subracting the current error from the most recent past error. Even that is far more detailed than what we require, and the result was the two motors running completely smoothly.

## Tuesday:
Today I mostly messed around with the PID constants in order to more accurately keep them together. At this point everybody in the EA was absolutely livid with how annoying the ODrive calibration sound was, and Blake told me that I actually didn't need to calibrate the motors all of the time. By saving the configuration, all I would have to do in setup would be to calibrate the encoders, which emits no loud sounds at all.

[[images/022419_encoder_calibration.PNG]]

There were also a couple of other annoyances that we dealt with today. For one, the ODrives still had more trouble staying together than they should, as when one was even slightly offset, the motor lagging behind would push the axle at an angle, making it even harder to push and creating a negative feedback loop. Mr. Harlow, Mr. Shaeer, and Ms. Woods chalked it up to the misalignment of the tracks the axle moved along, so Blake and I took some time to detach and realign them.

## Wednesday:
Today,  I decided to add something extra to the current algorithm managing the speeds of the motors by have it also take into account the average speed of the two motors and setting a target for that as well. Doing so let the algorithm not only decrease the difference between the two motors, but also adjust their overall speed.

[[images/022419_cooler_PID.PNG]]

Tomorrow, I plan to start working on the third motor that travels along the horizontal of the project. Since that motor is connected to a separate motor controller, I'm going to have to figure out how to connect to two motor controllers at the same time. Shouldn't be too difficult though.

## Thursday:
I lied about it not being difficult.
As it currently stands, my laptop is perfectly capable of connecting to the two motor controllers. Running odrivetool automatically connects the two controllers to the computer, and I can control them in that custom interface. However, I have no idea how to do that in Python, such that I can control them individually during the running of a script. I've tried searching on the ODrive documentation as well as the chaos that is their Github repo, but no luck. Apparently, there exists a method to search for a specific serial number, allowing you to connect to a certain controller, but when I tried to run it, it simply froze the terminal. Hopefully, when Blake comes back we'll have a little more luck.

## Friday: No school!