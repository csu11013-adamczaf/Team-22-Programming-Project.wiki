The TableWidget class provides a way to output the flight data graphically to the screen.

## Publicly accessible variables:

* ### _int xPos_
This indicates the x co-ordinate of the upper right corner of the table widget.

* ### _int yPos_
This indicates the y co-ordinate of the upper right corner of the table widget.

* ### _int pageNumber_
This indicates the number (starting at 0) of the current page of flight data. Since only a certain amount of flights are displayed per page, this variable controls which flights are enabled. This variable must be controlled by other classes since the TableWidget class doesn't modify this variable, only reads it.

* ### _Table flightData_
This holds the data from the provided .csv file as a Table. Table is an in-built processing class which allows for .csv data to be read in and placed into a 2D-array-like structure. Processing also provides inbuilt methods for getting/setting data in the table. To access table data, use _objectName.flightData.<var/method>_
Processing table Reference: <https://processing.org/reference/Table.html>

## Publicly accessible methods:

* ### _TableWidget(int xPos, yPos, String flightData)_

This is the only constructor available for the class. It creates a TableWidget object with the specified variables:
1. _int xPos_: the x co-ordinate of the upper right corner of the table widget, specified as an _int_.
2. _int yPos_: the y co-ordinate of the upper right corner of the table widget, specified as an _int_.
3. _String flightData_: the path to the .csv file that stores the data, specified as a _String_.

This constructor also sets the font used by the table and its total, width, but these are not editable by the programmer.

* ### _void printWidget(int numberOfFlightsToDisplay)_

This is the only other publicly accessible method available for the class. It outputs Aa TableWidget with formatted data out to the screen.
1. _int numberOfFlightsToDisplay_: the number of flights to be displayed by the table widget at a time, specified as an _int_.

This method calls to other private methods _printHeader()_ and _printFlights()_ to print the various parts of the widget to the screen.
