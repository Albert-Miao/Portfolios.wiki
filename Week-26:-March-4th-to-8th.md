## Monday:
Today I learned that I am an egotistic fool. All of last week, I worked getting the motors to run to a series of setpoints that were dynamically generated. In this case, I ran a test that would calculate the points necessary to draw a circle. However, I attempted to do so using my own PID method.

[[images/031619_circle.PNG]]

I didn't believe that changing the pos_setpoint would be sufficient, as I thought in each step between setpoints, the motor would accelerate and decelerate too quickly and thus jitter. I also thought that the motor controller would have to do way more calculations than just adjusting the velocity, especially since the two motors controlling the y-axis need to be perfectly in sync. But Nathan was smart and convinced me to try this method before I dismissed it.

[[images/031619_circle_pos.PNG]]

Of course, because I'm dumb, this worked perfectly fine.

## Tuesday:
I started to play with some of the parameters to make the movements more smooth. Here's a picture of how the circle looks currently: 

[[images/20190304_151035.jpg]]

This is a bit better than what I was able to get with my velocity PID, but there are still areas in which it suffers. For example, as you might be able to tell by the image, the left and right sides of the circle run straight for some time before curving. This is due to the lack of quick acceleration along the x-axis, meaning it takes a while for the x-axis motor to start running while the y-axis motors continue without waiting. In addition, the faster speeds cause the drawing to be messed up as well, making ideal drawing speeds unachievable. I've tried tuning a couple of the parameters, but no luck.

## Wednesday:
I managed to make the change that allows for the circle to be drawn _perfectly_. Editing the pos_gain in the motor controller itself allows the circle to be drawn much faster, and be way more accurate.

I'm essentially ready to begin the last step of the process, so I'm going to work on attaching the stepper motor to the moving piece such that I can pick up and place down the sharpie. In doing so, I found out that the stepper that allows the gripper to move and down is missing; it's actually just holding the gearbox right now.

I also noticed that the trapezoidal trajectory has been recently implemented in the ODrive Github, so I'll try to implement that new firmware soon.

## Thursday:
Before I search for the stepper, I want to decrease the amount of mechanical trouble that is on the machine. First, and what I did today, I need to look into the new trapezoidal trajectory controller that was recently updated on the ODrive repository. Long story short, after installing the new firmware, I found out that although the motors do indeed travel way more smoothly and way faster, it doesn't respond to quick changes in setpoints well, probably because of all the calculations necessary to predict the trajectory. Certainly an interesting look into trajectory control, and will probably be used for moving to a specific position for a reset, but it is no more useful than that.

Second, I need to address several of the mechanical problems with the machine. The rails on the machine are misaligned, meaning that the distance between the rails along the y axis is inconsistent. In addition, since the two axes are independently controlled, the middle axis traveling across the two becomes tilted easily. Finally, there is a lot of give along the x-axis, meaning the movement when drawing along the x-axis is inconsistent.

## Friday:
Today I worked to find out how I could improve the x-axis movement, as I have already worked a lot on improving the y-axis. I soon discovered that the bottom of the component was missing a nut, shown (blurrily) here.

[[images/20190308_111904.jpg]]

As you might be able to tell, it is incredibly difficult to stick a nut under there! I have to basically unravel the component entirely in order to access that location. I ended up leaving the machine this week looking like this:

[[images/20190308_111839.jpg]]

Hopefully, I'll be able to get the machine moving around again, smoothly, next week.