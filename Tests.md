This project has a number of tests for built-in functions. Some functions are not testable, or testing them would be above the time-defined scope of this project. Because of the dependencies this project requires, functions added after PI4J was added have not been tested using unit tests, and have instead been tested for functionality by hand due to the dependencies. 
What the tests do not cover:
* Physical sensors
* Sensor APIs
* User interface
* CSV record handling

What the tests do cover:
* User Settings (angle and weight)
* Configuration files
* Invalid configurations
* CSV file initialization (not reading or writing)
* Speed calculations (using seconds, does not support sensors)
* Invalid HTML strings
* HTML response codes