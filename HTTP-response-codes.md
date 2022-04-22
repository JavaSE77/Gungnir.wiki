HTTP has a number of response codes to acknowledge HTTP requests. While there are a large number of them for almost any HTTP response a program could require. These are integer values sent when an HTTP request is processed by the HTTP server. Our server implements two response codes. 200 for success, and 400 for failure. 400 is only returned when there is an error with the URL sent by the client. Less commonly, this is thrown when there is an error with the program. 

Debugging HTTP response 400
* Check to see if the URL is correct
* Run unit tests to confirm server returns proper response codes
* Change verbose to true in the config and restart the server
* Using the verbose output, see if the HTTP server is understanding the request correctly
* Repull the HTML from the repo 



See the following external documentation regarding HTTP response codes:
https://developer.mozilla.org/en-US/docs/Web/HTTP/Status