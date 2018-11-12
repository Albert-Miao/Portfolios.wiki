## Monday:
Today, my goal was to make sure each individual component was running properly. There were 4 stepper motors that needed to be controlled by the Arduino: the rotating disc motor in the mint sorter, the conveyor belt stepper that delivered the mints to the output box, the counter stepper that reset the calorie display, and the ball pump stepper that reset the generator to the machine. The conveyor belt motor, counter motor, and ball pump motor all had barrel sensors attached to the Cypress so that they could be latched and were thus able to home to a specific position each time. The rotating disc motor would "home" by rotating continuously until a mint fell through a photodetector, stopping at that point. Today, I started making sure that each individual component was running properly. I already knew the rotating disc worked fine, so I made sure the ball pump and conveyor would run smoothly.

I realize that I still haven't put any pictures of the actual exhibit, so here you go:

[[images/2018-10-09-130752.jpg]]
[[images/2018-10-09-130806.jpg]]
[[images/2018-10-09-131107.jpg]]

## Tuesday:
After making sure the conveyor and such ran well, I got my hands on the prototype counter to test as well.

[[images/IMG_20181009_132139.jpg]]

Unfortunately, the prototype counter did not work consistently immediately, which is I suppose why it was just a prototype. Basically, the mechanism would not "catch" properly, meaning the motor would rotate without rotating the ones digit, even when the motor was rotating in the right direction. I was told that this was because of the teeth on the gears being too worn. Gibson actually pointed out an area that was chipped clean off. I decided I would hold off on making the counter run consistently until the mechanical issues with it were resolved, and instead made all the motors on the machine perform their operations sequentially.

However, that program cannot be considered the final project. The exhibit functions by having the museum visitors crank the dials and lift up the weight in the center about 4 meters off the ground. After releasing the dials, the weight falls and activates the generator, providing energy for the hardware to spit out two mints, conveyor them to the visitor, reset the dial, and reset the machine. However, the generator only provides 24 seconds of power to the machine, and the entire process of mint distribution and resetting the exhibit needs to take less than that time. When the motors run their operations sequentially, the process takes approximately 54 seconds, meaning we'll have to cut the time in half. This means I'll have to get the motors running parallel to one another.

## Wednesday:
I started working on getting the motors to run sequentially, which was frustrating. This is the official homing 
function for a single stepper in the DPEA Arduino libraries repository:
`````
bool FlexyStepper::moveToHomeInSteps(long directionTowardHome, float speedInStepsPerSecond,
  long maxDistanceToMoveInSteps, int homeLimitSwitchPin)
{
  float originalDesiredSpeed_InStepsPerSecond;
  bool limitSwitchFlag;

  currentlyHoming = true;

  //
  // setup the home switch input pin
  //
  pinMode(homeLimitSwitchPin, INPUT_PULLUP);


  //
  // remember the current speed setting
  //
  originalDesiredSpeed_InStepsPerSecond = desiredSpeed_InStepsPerSecond;


  //
  // if the home switch is not already set, move toward it
  //
  if (digitalRead(homeLimitSwitchPin) == HIGH)
  {
    //
    // move toward the home switch
    //
    setSpeedInStepsPerSecond(speedInStepsPerSecond);
    setTargetPositionRelativeInSteps(maxDistanceToMoveInSteps * directionTowardHome);
    limitSwitchFlag = false;
    while(!processMovement())
    {
      if (digitalRead(homeLimitSwitchPin) == LOW)
      {
        delay(1);
        if (digitalRead(homeLimitSwitchPin) == LOW)
        {
          delay(80);                // allow time for the switch to debounce
          limitSwitchFlag = true;
          break;
        }
      }
    }

    //
    // check if switch never detected
    //
    if (limitSwitchFlag == false) {
      currentlyHoming = false;
      return(false);
    }
  }

  //
  // Tells ProcessMovement that the motor is stopped
  // Without this, it will continue in the same direction, decelerate, and then go the other way
  // The lack of this line has broken many proximity sensor holders
  //
  resetVelocity();

  //
  // the switch has been detected, now move away from the switch
  //
  setTargetPositionRelativeInSteps(maxDistanceToMoveInSteps * directionTowardHome * -1);
  limitSwitchFlag = false;
  while(!processMovement())
  {
    if (digitalRead(homeLimitSwitchPin) == HIGH)
    {
      delay(1);
      if (digitalRead(homeLimitSwitchPin) == HIGH)
      {
        delay(80);                // allow time for the switch to debounce
        limitSwitchFlag = true;
        break;
      }
    }
  }

  //
  // check if switch never detected
  //
  if (limitSwitchFlag == false) {
    currentlyHoming = false;
    return(false);
  }

  //
  // Tells ProcessMovement that the motor is stopped
  // Without this, it will continue in the same direction, decelerate, and then go the other way
  // The lack of this line has broken many proximity sensor holders
  //
  resetVelocity();

  //
  // have now moved off the switch, move toward it again but slower
  //
  setSpeedInStepsPerSecond(speedInStepsPerSecond/8);
  setTargetPositionRelativeInSteps(maxDistanceToMoveInSteps * directionTowardHome);
  limitSwitchFlag = false;
  while(!processMovement())
  {
    if (digitalRead(homeLimitSwitchPin) == LOW)
    {
      delay(1);
      if (digitalRead(homeLimitSwitchPin) == LOW)
      {
        delay(80);                // allow time for the switch to debounce
        limitSwitchFlag = true;
        break;
      }
    }
  }

  //
  // check if switch never detected
  //
  if (limitSwitchFlag == false) {
    currentlyHoming = false;
    return(false);
  }


  //
  // successfully homed, set the current position to 0
  //
  setCurrentPositionInSteps(0L);
  setTargetPositionInSteps(0L);

  //
  // restore original velocity
  //
  setSpeedInStepsPerSecond(originalDesiredSpeed_InStepsPerSecond);
  currentlyHoming = false;
  return(true);
}
`````
Essentially, the code sets a target position that acts as the maximum limit for stepper travel. Then it runs a while loop containing the function "processMovement()" which moves the motor one step if enough time has passed since the last time a step has progressed. In this while loop, the Arduino continually checks the pin the sensor is connected to, and if the sensor activates, the motor stops. To get this code to work with multiple motors, I made a similar while loop would do the same processMovement and sensor check for all four motors. Unfortunately, the steps are now all split up between the four motors, meaning each one runs a quarter of the speed it expects to. I tried to multiply the speeds by 4 for each motor, but I don't believe the library was written to handle that many steps at the same time.

## Thursday:
I tried to repair yesterday's issue by using a function previously made by a DPEA senior, but it was essentially the same code I had written, and was less effective since it was written to be used generally, rather specifically for the motors the exhibit had. After trying a couple of different things, including changing the speeds, accelerations, and microstepping of the motors, as well as messing around with the delays in between the sensor checks, I discovered that the intervals between steps of the motors had to have a smooth transition. Technically, one can force the motors to run at high speeds to try and compensate for the speed loss of running multiple motors. However, doing so causes the motors to seize up at seemingly random times. I found out the intervals between steps had to have a smooth transition, and if even one step came a millisecond too late, the motor seizes up and stops, since the motor is unable to sense calculate intervals to affect speed midway through a motion. Thus, the transitions between step intervals need to be continuous. This is the reason the motors need to move slower, because otherwise the change in intervals cause by another motor having increasing steps will throw the other motor off. Through this revelation, I found out that the code I had was moving the steppers as fast as the library would allow, and I would have to use another library that processed steps at a faster rate. I found such a thing, a library called SpeedyStepper, and resolved to try this one tomorrow.

## Friday:
Success!! The One Calorie Workout now runs the mint sorter, conveyor belt, and ball pump simultaneously, and the reason the counter doesn't run is because it is currently disconnected from the hardware. I used the code as from the FlexyStepper library in its SpeedyStepper equivalent, and the Arduino was able to go through the while loop fast enough to make the differences between step intervals during sensor processing negligable. Of course, there are some tradeoffs the library makes to have a faster step. For one, I am now unable to change the speed of steppers during a motion, and thus have to make the motors stop after they have homed rather than move in a specific manner. Fortunately, I can compensate for this by having the small finishing movements of motor run sequentially after the rest of the motors are done homing. In this manner, I got all motors to run parallel, in less than 24 seconds!