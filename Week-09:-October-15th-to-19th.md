## Monday:
Unfortunately, I haven't gotten a chance to run a full routine of the code, as the ball pump wasn't installed last Friday, and the disc was taken out today. I did start working on the third step of the program, which was to reset the machine after dispensing the mints. To do so, I started testing the Mint Loader.

[[images/mint_loader.jpg]]

The Mint Loader consists of a long worm gear, which lifts a small platform holding hundreds of mints. Since the Mint Sorter needs to dispense two mints every cycle, and there needs to be a consistent amount of mints on the Mint Sorter disc, the Mint Loader needs to raise the platform the volume of two mints every cycle, such as to put two mints in the disc every cycle. In reality, the Mint Loader won't distribute two mints every single time, but rather cause an avalanche of mints every twenty cycles or so of mints to refill the disc. In order to get the Loader functional, I needed to measure the volume of two mints, and convert that into how many steps the stepper motor should rotate.

## Tuesday:
I didn't come to school this morning and slept _heavily_. When I did come in, I started assembling the information I needed for the number of steps the stepper motor should rotate. I measured out the volume of two mints by pouring one hundred mints into a graduated cylinder and dividing that volume by 50. Then, I measured the area of the tunnel the mints were pushed up through, and divided the volume by that amount to determine the amount the mints needed to rise up. I'll need to find out the ratio of the worm gear in order to figure out how many rotations the motor will have to under go, but I already know the ratio between rotations and steps, two hundred.

## Wednesday:
Today I talked to Mr. Gibson and found out that the worm gear's ratio. Using that, I was able to figure out the amount the gear needed to rotate, and thus the number of steps the motor needed to spin. However, when testing this value, the motor just made an extraordinarily loud noise to the annoyance of the programming team. I tried testing it using the power plank, and decided to change the microstepping to 4 from 1. This didn't seem to solve it either.

## Thursday:
I suddenly remembered that the motor had a gearbox on the front of it, meaning the amount the motor rotates doesn't actually translate from how many steps I tell the motor to run. I cornered Mr. Gibson and found out that the gearbox was a whopping 51:1! Quickly changing the number of steps from 57 to 730, I managed to get the Mint Loader to function, although the amount it rotated still seemed too little. I chalked it up to my imagination, and implemented the Mint Loader into the rest of my program.

## Friday:
Today I realized I was an absolute fool. I had been changing the microstepping within my code assuming that it was only a software feature, when I was informed that in fact, I had to perform hardware changes to match every change I made to the micro stepping.

[[images/microstepping.jpg]]

Fortunately, since all of the hardware was plugged in today, I was able to run complete tests of my code for the very first time. I am proud to say it worked beautifully! It seems to me that all remains to do is to connect the generator to the machine, and it is good to go programming wise.