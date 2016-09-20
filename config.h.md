#Config.h

This header file contains all of the available constants.

##Declarations
|Name             |Description                                             |
|:---------------:|:-------------------------------------------------------|
|kMainButtonPin   | Where the main button is plugged in                    |
|kSteeringServoPin| Where the steering servo PWM pin is plugged in         |
|kThrottlePin     | Where the ESC PWM pin is plugged in                    |
|kNeutralThrottle | What PWM value causes the ESC to be neutral            |
|kStraightSteering| What PWM value is the center for the RC car            |
|kFeetToSecondConv| Currently unused                                       |
|kCompassAddress  | The address to distinguish the compass for I2C communication|
|kDelayTime       | Time to delay after button is pushed before starting to run|
|kSerialOutputTime| Time in-between each serial output                     |
|kMarginOfHeadingError| Unused|