## Monday:
Today, Blake and I started working together to get the code to recognize multiple ODrives. After I came across the technique on Friday of connecting to a specific motor controller, Blake developed a couple lines to identify each ODrive by serial number.

[[images/Screenshot from 2019-03-05 18-55-24.png]]

Thus, I created a new class GGMotors (Gantry Game Motors) to control the exhibit that takes the x and y motors (dubbed xavier and yannie). Eventually, this class will be the framework for all the exhibit's necessary functions. I also created the easy functions that didn't need much work: homing the motors, getting the motors' velocity and position, setting the velocity and position using the ODrive's built-in functions.

## Tuesday:
I started importing the functions I had put into tools into GGMotors so that I could get the two motors on the y axis running synchronously. Using the test_pid code I had, I got the two motors running continuously, a problem if they get off even a little. I also started thinking about how to import an .svg file and convert it into a series of paths, then points, that the Gantry Game could read. After doing a little bit of research, I found out that an .svg file is just a string and some xml formatting.

## Wednesday:
Today I did some research into potential libraries that will help record information about each individual file. In its raw form, an xml file looks like this.

[[images/Screenshot from 2019-03-05 22-21-15.png]]
 
So quickly I came up with some code that would scan the xml file for the path information, and used the library svg.path to convert the resulting string into a path object that I can further mess with! The resulting object can split the path into the individual move, curve, and line objects that I can divide into points, that I can then feed into the machine!

## Thursday:
I finished up the velocity pid loop I was working on, but since I plan on having the motors target a large series of setpoints, the velocity needs to be updated based on the distance from its ideal position, so I had the code generate a series of target setpoints, so that the motors could update their velocity based on how much off they are.

[[images/Screenshot from 2019-03-05 23-09-15.png]]

## Friday:
I'm finished with the position pid, but now it just comes down to fine-tuning variables. Unfortunately, judging by how much the motors jitter when they run, it doesn't look they'll achieve the accuracy that I want. I've been trying to think about other methods of running it, but it doesn't seem like there would be a better method. I think I'll try to optimize the constants before trying anything else. I had to leave early today, as I had to work on Mock Trial preparations.

