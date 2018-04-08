## What is PWM?

Without PWM, a motor is a very simple component that has no logic to fluctuate it's speed on demand. However with PWM, you can control a motor's speed. PWM (Pulse Width Modulation) are power pulses to the motor down to the milisecond level, and is most commonly done from a micro controller (our Arduino nano). The more pulses the fast the motor spins, fewer pulses the slower the motor turns.

The down side of PWM is of course, is the loss of a motor's torque. With fewer and fewer pulses, you will lose the manufactured rated torque. The only way to combat torque loss is of course to start off with a much high torque motor (aka $). That being said, the motor we use in this tutorial will suffer from far too much torque loss when using actual PWM, so our code uses a fake PWM by delaying the code between turing motor on and off manually.

If you are using a stepper motor however, you need to use the MotorizedGrowLight_Stepper.ino in order to achive actual PWM.

Neither of the code version make use of a potentiomiter due to unknown torque loss from motor to motor setups and instead hard codes the speeds into the code... for now.

### Ok, So Why PWM?
If you run a motorized grow light system from end to end without any speed changes (no matter how fast or slow the motor speed), you will experince an uneven canopy over time. This is cause the middle of the canopy will get twice as many light passes than the outer ends of the track. However if we slow the motors down on either ends of the track with the use of PWM (or equivalent) we can ensure that the outer ends of a canopy will grow even with the inner canopy.