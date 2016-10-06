#CommandController
Description: The main controller for managing the commands that are sent to it.

##Methods
###Init
Inputs:     
| Name          | Type     | Description                                     |    
|:-------------:|:--------:|:------------------------------------------------|     
|commands       | `long*`  |An array of commands                             |      
|throttle_zero  |  `int`   |The number that is neutral on the ESC            |      
|steering_zero  |  `int`   |The number that allows the car to drive straight |       
###Loop
Description: The loop that manages the timing between each command.    
Inputs: No inputs    
Outputs: No outputs    
###Start
Description: The code that starts the timing system and push starts the class.    
###Stop
Description: The code that stops the timing system and stops the class.
###isRunning
Description: Returns whether or not the command system is running.    
Inputs: No Inputs     
Outputs: Returns a `bool` 
###getThrottle
Description: The system that finds what the current throttle is supposed to be.
Inputs: No inputs
Output: 
