The default config contains the following values:
```
verbose=true<br/>
portRangeLower=8000<br/>
portRangeUpper=8080<br/>
URLincludesPort=true<br/>
%URL%=localhost<br/>
distanceBetweenSensors=2.2<br/>
%ANGLETUTORIAL%=youtube.com<br/>
%WEIGHTTUTORIAL%=youtube.com<br/>
%NAMETUTORIAL%=youtube.com<br/>
````

`verbose` is a boolean value (true or false)
This variable tells the program if it should print extra information to standard out

`portRangeLower` is an integer value
The lower bound of the port range. Typically, this is either 80, or 800 

`portRangeUpper` is an integer value
The upper bound of the port range. This much be larger than the lower bound. This can be as low as + 1 the lower bound, but the larger the port range is, the higher the probability the program will be able to find a port to run on. If you are getting errors finding a port, increase this range. 

`URLincludesPort` is a boolean value (true or false)
If you are using this website behind a DNS record, this should be set to false. If you are not using a DNS record, this should be set to true.

`%URL%` is a String value
This is what you want the URL variable in the HTML to be stored as. This should be set to your static IP address

`distanceBetweenSensors` is a double value 
This should not change unless you physically move the location of the sensors.

`%ANGLETUTORIAL%` is a String value
This should be the URL to the video tutorial on how to set the angle

`%WEIGHTTUTORIAL%` is a String value
This should be the URL to the video tutorial on how to set the weight

`%NAMETUTORIAL%` is a String value
This should be the URL to the video tutorial on how to set the user name