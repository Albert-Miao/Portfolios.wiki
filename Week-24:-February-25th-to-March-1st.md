## Monday:
Today, Blake and I started working together to get the code to recognize multiple ODrives. After I came across the technique on Friday of connecting to a specific motor controller, Blake developed a couple lines to identify each ODrive by serial number.

Thus, I created a new class GGMotors (Gantry Game Motors) to control the exhibit that takes the x and y motors (dubbed xavier and yannie). Eventually, this class will be the framework for all the exhibit's necessary functions. I also created the easy functions that didn't need much work: homing the motors, getting the motors' velocity and position, setting the velocity and position using the ODrive's built-in functions.

## Tuesday:
I started to think about the 