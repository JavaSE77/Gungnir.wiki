A key piece of our design components for this project was that records would be stored for later analysis. Normally, this is done using a database. The problem with databases is that they require advanced software to view and modify. We wanted our records to be analyzed by almost anyone with a little bit of excel knowledge. This lead us to store records in a CSV file. Comma-separated Values, [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) files are a common file extension that can be opened using typical spreadsheet software, such as Microsoft Excel. Every column is separated by a comma, and every row is a separate line in the file. A sample CSV file looks like this
> ### `TestData.csv`
>
> `User,Distance,Weight,Angle,Speed,Acceleration,Force,sensorA,sensorB,SensorC,date`
>
> `TEST,1,5,45,12,2,20,121,123,127,4/1/22`

CSV files can only be so large before they become difficult to manage. To get around this issue, we do not allow a CSV file to exceed 10MB. If the size of the file exceeds 10MB, a new CSV file is created in the `records/` folder. 

> Our implementation of the CSV record keeping. 
>
> * User is the column for the name of the athlete using the machine
> * Distance is the estimated distance the slider would have flown
> * Weight is the user recorded weight of the attachment
> * Angle is the user recorded angle of the boom assembly 
> * Speed is the speed of the glider, as recorded by the sensors
> * Acceleration is the acceleration of the glider as recorded by the sensors
> * Force is the force used to throw the glider
> * sensorA is the exact time the first sensor was triggered, in miliseconds
> * sensorB is the exact time the second sensor was triggered, in miliseconds
> * sensorC is the exact time the third sensor was triggered, in miliseconds
> * date is the human-readable date when the record was recorded

> All CSV related operations are implemented by the CSV handler. It is important to note, CSV handler is not a singleton. This means that each CSV handler can point to a different CSV file. If you want to make the CSV reader use the current CSV file, use the function `pickCSVFile()`
>This function will set the CSV handler to read and write records to the most recent file.