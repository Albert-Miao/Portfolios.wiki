## Monday:
Now that all four motors were running simultaneously, I could start actually prepping the routine to be run. Currently the generator isn't hooked up to the rest of the exhibit, so we wouldn't be receiving power from the user. Instead, we have it plugged directly to an outlet, so the routine can run without actually being connected to the generator. There's no substantial difference between the generator and outlet routine, but it does mean that I'm not going to be producing the final product for a while. 

Still, the main procedure is going to be the same. The exhibit will be going through a simple process:

1. Prepare machine for sorting:
    - Close gate servos
    - Close Ball Pump servo
    - Set Diverter to Left Position
2. Run all individual stepper motors simultaneously
    - Run Mint Sorter until two mints have fallen, then open gate servos
        - This involves putting a delay after the first mint, allowing time for it to fall and the diverter to switch to the right
    - Run Conveyor Belt until the limit switch is triggered
    - Run Ball Pump until the limit switch is triggered
    - Run Counter until the limit switch is triggered
3. Reset machine
    - Reset Diverter to left side
    - Move Ball Pump off barrier sensor (limit switch)
    - Reset steppers

The first step of this process is incredibly simple, so I quickly finished coding that today.

## Tuesday:
I've started working on the second step of the program, the part where all the steppers are going to be running simultaneously. I have to say, I am quite proud of how I organized it. I didn't really explain how it functioned before, so I figure I should put it here.

The steppers work by powering on a motor for a short period of time, a few microseconds. This small period of power rotates the motor a small amount, a _step_, each time. The Arduino manages this by running a loop a million times a second, and checking at each iteration whether the motor needs to be powered or not. By adjusting the delay between each time the motor is powered on, we can adjust the speed of the stepper.

However, this can raise a couple issues. For one, if the Arduino is too slow, it won't be able to accurately space out the intervals of the stepper, meaning the motor will be running at more random speeds. Generally, the amount it differs by is minuscule, but it becomes a problem when the stepper accelerates. When the motor is moving at a constant speed, the delay between it being powered on is constant, meaning that the effect of slower cycles on the speed is constant as well. This results in a slower speed of the motor, but it's constant, and can thus be accounted for. However, when the stepper is accelerating, the delays between it being powered on are going to change rapidly over time. Unless the Arduino can continually check if the delay has passed, the motors will receive fluctuating delays while accelerating, and can even freeze up.

Thus, when we run four stepper motors simultaneously on the OCW, we need to make sure that the Arduino checks each motor every cycle, meaning the Arduino will need to check four times as quickly as it normally does. Since the SpeedyStepper library wasn't made to run motors simultaneously, I had to write my own code to minimize delays and have the code do the checks as quickly as possible. In reality, I didn't actually have to do much thinking; I just had to remove as many delays as I possibly could, and have the program stop checking a motor when its routine was completed.

I just realized I wrote a huge series of paragraphs on something you probably didn't need to know. Sorry!

Today I was able to have the mint sorter run once, and then run on the conveyor, all while the counter was spinning.

## Wednesday:
Today was a continuation of the previous day. Mr. Gibson told me that really, the mint sorter should release mints before the sorting for new ones, so that the mint sorter and conveyor could run at the same time. Of course, this would save much time, and I quickly implemented that. However, aside from the ball pump not being connected, there were still some issues. The one bugging me today is that the mint sorter was supposed to run two mints instead of just one. This meant that after the first mint fell, I would have to reset the mint sorter, wait a full second for the mint to fall, and activate the diverter servo. However, doing so in the middle of a cycle was a huge delay, which would throw all the other steppers off their mark. I spent some time on this issue, but couldn't find an easy solution.

## Thursday:
While working on the two mint conundrum today, Mr. Harlow advised I instead get the ball pump functional. Of course, this was easy in comparison, and the code was already there from when I worked on the stepper code. All I had to do was get the positioning correct, and make sure the Ball Pump was off of the barrier sensor.

After finishing that, I realized that although there was a barrier sensor installed on the Conveyor Belt, there was actually no reason at all to even use it. Since we now know that the mints will be dropped off first thing, rather than having to wait for the Mint Sorter, the belt only needed to travel the distance from the sorter to the dispenser. Again, a quick fix, and a time saving one at that, since I didn't have to check the limit switch for the Conveyor Belt anymore.

## Friday:
I have solved the two mint conundrum! Actually, the whole time I was just being kind of a fool. See, in regards to waiting for the first mint to fall, I needed to pause the Mint Sorter, wait one second, set the diverter to the right position, and reset the latch. To avoid pausing the other steppers for one second, all I had to do was instead of using a delay, just have a check for every cycle after the first mint drops to see if a second has passed. Then from there, since the commands to stop the Mint Sorter and set the diverter take no time, I can set those commands with no issue. Finally, the resetting of the latch circuit had an issue, since the Arduino needs to display a signal long enough for the Cypress to read it. All I did though was speed up the clock on the Cypress, such that it was capable of receiving a microsecond long signal, and made the Arduino send it for only one microsecond. Thus, the most delay the steppers ever experienced was one microsecond, which is minuscule.