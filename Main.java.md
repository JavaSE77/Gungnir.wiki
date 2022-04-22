Main is the main classfile for our program. It contains two functions, the main function, and the function responsible for setting up the sensor array. Main also contains two static variables referenced by other class files. The two static variables are Boolean verbose and double distance. Both of these values are pulled from the config once the configuration has been read successfully. 

***

Main
> This function starts by reading in the configuration file into memory and storing the values in the configuration [singleton](https://www.tutorialspoint.com/design_pattern/singleton_pattern.htm). 

> Once the config has been read, the function tries to bind to a port. This is where errors are most likely to occur. See documentation related to ports

> After the port has been selected, the function setups handlers for the HTML pages. See separate documentation for those pages


***

Set Up Sensor Array
> The first thing this function does is get the GPIO [factory](https://www.tutorialspoint.com/design_pattern/factory_pattern.htm) 

> Once the function has the GPIO factory, the sensors are configured to use the correct pin numbers. These pin numbers are hardcoded, and should not be changed. See the documentation about GPIO pin numbers

> Once the pin numbers are setup, [event handlers](https://www.tutorialspoint.com/design_pattern/factory_pattern.htm) are registered for the GPIO factory [interrupts](https://en.wikipedia.org/wiki/Interrupt). 
