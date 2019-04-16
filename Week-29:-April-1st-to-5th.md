## Monday:
This week, I plan to work on improving the quality of the drawings coming from the Gantry Game. To uncultured minds, the drawings may seem perfect (which they are), but there are some limits to the machine. Right now, I think the best way to explain it is in terms of the robot's goals. Ideally, the exhibit should draw accurately, quickly, and quietly. Unfortunately, it seems that changing the parameters slightly leads me to only be able to pick two of the three options.

Right now, I've found a couple of parameters that I can change, both on the x and y-axis motors. They are the pos_gain (changing the weights on the position errors), vel_gain (changing the acceleration), and vel_limit. I've basically been trying different values on the different axes in order to find the optimal combination. Right now, it seems the optimal value is pos_gain = 100 and vel_gain = 0.0005

## Tuesday:
I decided to run a couple of stress tests on the machine in order to figure out what areas the machine suffered in: drawing straight lines, curves, corners, etc. This gave me an excuse to import random images from the internet that I really enjoyed and have the machine draw them, which turned out cool images like this!

[[images/20190402_151144.jpg]]

## Wednesday:
I figured I could leave the optimization for another day, and instead resolved to figure out how I could convert abstract images to svgs in the pi, such as to make the process of drawing a random image less arduous. I found out this really neat color trace program that would allow me to scan a bit map image into a vector graphic, which is exactly what I need. Interestingly enough, this method of mapping an image to an svg preserves color, which is fantastic. This means in the near future, I could convert an image entirely into a drawing including color!

[[images/20190403_150337.jpg]]

[[images/20190403_150339.jpg]]

## Thursday:
I talked with Mr. Shaeer today, and he told me to ignore the limitations of the pi and that if the computer ran faster than the pi, I should try to run it on the computer. While the computer can't use the stepper motor that raises and lowers the pen, it would be good to compare the speeds of the pi and my laptop. 

I found that the computer runs the commands a lot faster than the pi (obviously), but I couldn't figure out why. Although the computer's processing is far superior, they're running a command that just sends the raw data to the controller rather than any computation heavy work.

## Friday:
Today I set about to finally reverse the carriage system of the Gantry Game. Ms. Woods has been insisting on it for a long while, and now I finally have good enough reason to do it. You see, the Gantry Game, during assembly, was placed backward, and thus the gripper faces the front rather than the back. Before now, this wasn't a problem, but since I aim to pick to the pens now, the reversed stepper actually can't reach far enough horizontally to pick up a pen. I hate mechanical work with a vehement passion, but for the sake of the project I'll sacrifice my pride. Here's the reworked machine, without the rails tightened:

[[images/20190405_091203.jpg]]
