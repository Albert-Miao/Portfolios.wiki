## Monday:
Today, I started writing code to test the lights hooked up to the high-current ports on the One Calorie Workout. This test was as easy a digitalWrite(15, HIGH), although I did have to look at the schematics to find out exactly what ports to write to. The way the ports are currently structured, each port will have control over half of a loop of lights, each light alternating with a light from another port, such that when the ports alternate flashes, the lights looped around the front of the One Calorie Workout flash back and forth to imitate motion. I also reimplemented the Ball Pump code into the rest of the program.

## Tuesday: 
I started working on the master-slave code that will control the lighting system of the One Calorie Workout. This is where I would begin implementing the code I was working on before, the portion involving the NeoPixel work I had done. Doing so involved making the templates for the commands that would eventually control the individual running of the lights, as each project will require its own pattern.

[[images/031619_project_command.PNG]]

I ended up finishing the slave code, so I'll get the master code up and running soon.

## Wednesday:
Today I worked to make sure that the wires connected to the lights bordering the front of the OCW were functional, and doing so started to program the back and forth flashing. I also asked Taylor to extend the wire that connected to the hand lights in the front of the machine, as well as the pull sign when she was finished. Since the project was rather short (four digitalWrites; wow!) I was essentially finished until the rest of the lighting system was put in.

## Thursday:
I honestly didn't do much today. There wasn't really much left to do on the OCW without waiting for the lighting system or the generator to be implemented. I spent most of the second period finding members of OCW and asking who was working on these systems, and found out that it would take a while before any work was necessary. I decided to take sixth period off and head home.

## Friday:
Today I asked Mr. Harlow if there was anything that I could help with in the meantime while waiting for the  
OCW to be completed. He directed me to my man Blake Lazarine, who was working on implementing the ODrive motor controller with the rest of the projects. I was told that we were trying to shift from steppers to brushless motors since the movement is a lot more fluid, and while stepper motors were certainly very precise, their movements are often jerky and require constant attention from the code, whereas if we used ODrive, the trajectory would likely become a lot smoother. Blake got me started by setting up my environment, installing odrivetool and pulling his own ODrive_Ease_Lib from Github.

[[images/031619_ODrive_Ease_Lib.PNG]]